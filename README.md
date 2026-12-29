# Hardware & FPGA Interview Handbook

这份手册整理了FPGA、开关电源和嵌入式硬件开发及技术面试里常被问到、实际调板也容易写错的底层细节，包括XDC时序约束、跨时钟域处理、器件选型边界、环路计算式和产线测试取舍。文中代码、约束和公式都可直接对照工程复核。

- 在线题库及延伸问答：[Offera 硬件及FPGA题库](https://www.offera.io)
- 开源协议：MIT（发现推导疏漏或有补充实测案例，欢迎提Issue或PR）

---

## 文档索引

| 方向 | 文档 | 主要内容 |
| :--- | :--- | :--- |
| FPGA时序约束及原语 | [docs/fpga-timing-cdc.md](docs/fpga-timing-cdc.md) | `set_max_delay -datapath_only`、`create_clock`和`create_generated_clock`边界、多bit CDC方案、LUT6拆分、DSP48E2级联、BRAM和分布式RAM选型 |
| 开关电源环路及软开关 | [docs/power-supply-loop-zvs.md](docs/power-supply-loop-zvs.md) | TL431加光耦环路补偿、反激RCD参数估算、LLC死区及轻载丢ZVS排查、MOSFET $R_{ds(on)} \times Q_g$ 选型权衡 |
| 嵌入式硬件SI/PI及测试 | [docs/embedded-hardware-si-pi.md](docs/embedded-hardware-si-pi.md) | 一阶RC等效噪声带宽 $\pi/2$ 推导、$kT/C$ 热噪声、去耦电容SRF及反谐振、BGA去耦布局、Boundary Scan对比针床ICT |

---

## 1. FPGA时序约束及原语速查

### 1.1 常用XDC约束片段

```tcl
# 1. 板级输入主时钟（仅加在物理端口或GT输出端）
create_clock -name clk_sys_100m -period 10.000 [get_ports clk_100m_p]

# 2. 逻辑分频产生的衍生时钟（保留上游抖动及传播延迟）
# MMCM/PLL输出在Vivado中会自动生成衍生时钟，手动寄存器分频才需要显式声明
create_generated_clock -name clk_div2 \
    -source [get_pins u_div2_reg/C] \
    -divide_by 2 \
    [get_pins u_div2_reg/Q]

# 3. 异步FIFO格雷码指针跨时钟域约束
# 必须加 -datapath_only 以剥离时钟偏斜和不确定性，且约束值不得大于源时钟周期
set_max_delay -datapath_only -from [get_cells -hier -filter {NAME =~ *wptr_gray_reg*}] \
                             -to   [get_cells -hier -filter {NAME =~ *wptr_sync1_reg*}] \
                             5.000

# 4. 异步复位同步释放：屏蔽第一级同步寄存器异步置位端的伪路径
set_false_path -from [get_ports rst_n] -to [get_pins -hier -filter {NAME =~ *rst_sync_reg[0]/PRE}]
```

### 1.2 多bit跨时钟域（CDC）方案选型

| 方案 | 适用信号 | 延迟 | 资源开销 | 常见出错位置 |
| :--- | :--- | :--- | :--- | :--- |
| 两级触发器同步（2-FF） | **仅限单bit慢变信号** | 2个目的时钟周期 | 2个FF | 直接拿去同步多bit总线，会因走线偏斜采到撕裂中间值 |
| 格雷码 + 2-FF | 每次仅加1或减1的连续计数器（如FIFO指针） | 2个目的时钟周期 | 低 | 缺少 `set_max_delay -datapath_only` 约束，或被全局 `set_clock_groups` 覆盖导致多bit偏斜超过1个源周期 |
| 握手机制（Req/Ack） | 低频、偶发配置总线 | 4–6个周期 | 中 | Req发出后源端数据没有保持稳态，提前改写导致目的端读错 |
| 异步FIFO（BRAM/LUTRAM） | 连续高吞吐数据流 | 2–3个周期 | 较高 | 满/空标志比较位宽少1位，或读写两侧复位释放未按各自时钟域同步 |

### 1.3 Xilinx 7系列 / UltraScale底层原语速查

| 原语 | 内部结构 | 硬件边界 | 使用提示 |
| :--- | :--- | :--- | :--- |
| **LUT6** | 两个LUT5加一个2:1 MUX，提供`O5`、`O6`两个输出 | 拆成两个独立LUT5时，**去重后总输入数不能超过5个**（`I5`固定拉高） | 两个3输入逻辑只要共享至少1个输入，综合器就可以合并进同一个LUT6 |
| **DSP48E2** | 27x18乘法器 + 27位预加器 + 48位ALU，带专用`ACOUT`/`BCOUT`/`PCOUT`级联线 | 走专用`PCOUT->PCIN`级联比绕回Fabric布线延迟更低，也不占用周边逻辑走线通道 | 高频FIR打开`AREG`/`BREG`/`MREG`/`PREG`流水级后，在中速等级器件上可跑到450MHz以上 |
| **BRAM (RAMB36E2)** | 硬核36Kb双口SRAM，可拆为两个18Kb | **仅支持同步读**，至少1拍读延迟（加输出寄存器为2拍），按块分配 | 容量大于约1Kb–2Kb或需要真双口缓存时优先选BRAM |
| **分布式RAM (LUTRAM)** | 由SLICEM里的LUT6配置成64x1或32x2小容量RAM | 支持**异步读**和细粒度深度，但占用SLICEM逻辑资源，深度上去后MUX树延迟明显变差 | 适合深度不超过64的小型控制FIFO或查表；可用 `(* ram_style = "distributed" *)` 指定 |

详细说明、约束反例及波形分析见 [docs/fpga-timing-cdc.md](docs/fpga-timing-cdc.md)。对应在线条目：
- [LUT6拆分两个LUT5/LUT3机制](https://www.offera.io/q/fpga-1349193)
- [set_max_delay -datapath_only作用及CDC避坑](https://www.offera.io/q/fpga-1347828)
- [双触发器同步器为何不能用于多bit跨时钟域](https://www.offera.io/q/fpga-1347896)
- [DSP48E2级联机制及流水线优化](https://www.offera.io/q/fpga-1348421)
- [BRAM和分布式RAM区别及选型场景](https://www.offera.io/q/fpga-1349059)

---

## 2. 开关电源环路及软开关公式速查

### 2.1 工程估算公式表

| 主题 | 计算式 | 设计边界 / 判据 |
| :--- | :--- | :--- |
| **反激RCD吸收参数** | $P_{lk} = \frac{1}{2} L_{lk} I_{pk}^2 f_s \cdot \frac{V_{sn}}{V_{sn} - V_{or}}$<br>$R_{sn} \approx \frac{V_{sn}^2}{P_{lk}}$, $\quad C_{sn} \ge \frac{V_{sn}}{\Delta V_{sn} \cdot R_{sn} \cdot f_s}$ | 钳位电压 $V_{sn}$ 通常取 $(1.3\text{--}1.5) V_{or}$；MOSFET漏极峰值 $V_{in,\max} + V_{sn} + V_{spike}$ 留足20%降额 |
| **TL431 + 光耦环路** | $G_{opto} = \frac{R_{pullup}}{R_{LED}} \cdot CTR$, $\quad f_{p,opto} = \frac{1}{2\pi R_{pullup} C_{opto}}$ | 选 $R_{LED}$ 时除了看环路增益，还要保证TL431阴极维持电流 $I_{K,\min} \ge 1\text{mA}$（通常在光耦LED两端并联偏置电阻兜底） |
| **LLC ZVS死区时间** | $I_{m,pk} = \frac{n V_o}{4 L_m f_s}$, $\quad t_{dead} \ge \frac{(2 C_{oss,eff} + C_{stray}) V_{in}}{I_{m,pk}}$ | 轻载时谐振电流几乎只剩励磁电流 $I_m$；如果 $L_m$ 过大或 $t_{dead}$ 过短，结电容电荷抽放不完就会丢失ZVS |
| **MOSFET选型优值（FOM）** | $\text{FOM} = R_{ds(on)} \times Q_g$（硬开关重点看 $R_{ds(on)} \times Q_{gd}$） | 同耐压同工艺下压低 $R_{ds(on)}$ 通常要增大硅片面积，会同步推高 $C_{iss}$、$Q_g$、$C_{oss}$；高频轻中载盲目选超低内阻管反而总损耗更高 |

完整极零点推导、波特图判据及实测排查见 [docs/power-supply-loop-zvs.md](docs/power-supply-loop-zvs.md)。对应在线专题：
- [TL431光耦环路补偿及排障专题](https://www.offera.io/topics/power-loop-compensation)
- [反激RCD吸收电路及尖峰估算专题](https://www.offera.io/topics/flyback-rcd-design)
- [ZVS软开关及LLC失效排障专题](https://www.offera.io/topics/llc-zvs-mosfet-drive)
- [MOSFET导通电阻Rds(on)选型权衡](https://www.offera.io/q/power-hw-p097)

---

## 3. 嵌入式硬件模拟前端、SI/PI及产线测试速查

### 3.1 一阶RC低通等效噪声带宽（ENBW）

对一阶RC低通滤波器 $H(j\omega) = \frac{1}{1 + j\omega RC}$，其 $-3\text{dB}$ 截止频率为 $f_{-3\text{dB}} = \frac{1}{2\pi RC}$。白噪声功率谱密度经该滤波器积分后，等效矩形噪声带宽为：

$$\text{ENBW} = \int_0^{\infty} |H(j2\pi f)|^2 \, df = \int_0^{\infty} \frac{1}{1 + (f / f_{-3\text{dB}})^2} \, df = \frac{\pi}{2} f_{-3\text{dB}} \approx 1.571 \, f_{-3\text{dB}} = \frac{1}{4RC}$$

代入电阻热噪声单边功率谱密度 $S_v(f) = 4kTR$，总输出均方根噪声电压中电阻 $R$ 被消去：

$$v_{n,\text{rms}} = \sqrt{4kTR \cdot \frac{1}{4RC}} = \sqrt{\frac{kT}{C}}$$

### 3.2 Boundary Scan（JTAG）对比针床ICT

| 维度 | Boundary Scan（IEEE 1149.1） | 针床ICT（In-Circuit Test） |
| :--- | :--- | :--- |
| 物理测试点 | 仅需引出4–5根JTAG引脚，无需逐网络留探针点 | 需在PCB背面布置测试点并定制弹簧针床治具 |
| 细间距BGA覆盖 | 可通过芯片内部移位寄存器逐球定位数字引脚开短路 | BGA底部焊球无法下针，高密高速网络常被迫放弃覆盖 |
| 模拟分立器件测试 | 无法直接测量阻容感具体值，主要覆盖数字互联及Flash烧录 | 可直接定量测量电阻、电容、二极管极性及电源轨对地阻抗 |
| 治具及改板成本 | 无机械治具，改板更新BSDL和网表即可 | 针床治具通常数万元起，测试点挪位就得重开治具 |
| 常见产线用法 | 研发试产Bring-up、高密BGA板卡及中小批量 | 大批量板卡常采用「有限测试点ICT测电源模拟 + JTAG测BGA数字互联」 |

去耦电容自谐振频率（SRF）、BGA去耦布局及完整推导见 [docs/embedded-hardware-si-pi.md](docs/embedded-hardware-si-pi.md)。对应在线条目：
- [一阶RC低通滤波器等效噪声带宽ENBW推导](https://www.offera.io/q/embedded-hw-1455165)
- [边界扫描Boundary Scan和ICT的区别及选型](https://www.offera.io/q/embedded-hw-1456829)
- [去耦电容及PCB SI/PI排障专题](https://www.offera.io/topics/pcb-decoupling-si-pi)

---

## 纠错及补充

如果你在板卡调试、流片准备或面试复盘里遇到具体案例、勘误或可复用的约束模板，欢迎直接提Issue或PR。
