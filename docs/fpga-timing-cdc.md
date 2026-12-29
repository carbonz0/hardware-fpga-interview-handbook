# FPGA时序约束、跨时钟域（CDC）及底层原语笔记

在Vivado（Xilinx 7系列 / UltraScale / UltraScale+）工程里，仿真全过但上板偶发丢数，或者逻辑级数不深却怎么都修不回正Slack，排查下来问题往往落在几处约束写法和原语边界上。下面按实际调试顺序整理5个最常出错的细节。

---

## 1. `set_max_delay -datapath_only` 到底改了哪些计算项

约束跨时钟域路径（例如异步FIFO的格雷码读写指针、握手协议数据总线）时，如果只写 `set_max_delay 5.0 -from ... -to ...` 而漏掉 `-datapath_only`，Vivado仍然会按同步建立时间公式计算裕量：

$$\text{Slack} = (\text{Requirement} + T_{\text{capture\_clk}} - T_{\text{clock\_uncertainty}} - T_{\text{setup}}) - (T_{\text{launch\_clk}} + T_{\text{clk2q}} + T_{\text{net}})$$

由于源时钟和目的时钟本来就是异步的，工具计算 `T_capture_clk - T_launch_clk`（时钟路径偏斜）既没有物理意义，还会把不相干的时钟树插入延迟和不确定性混进结果里，导致本来很短的走线报出大额违例，或者反过来掩盖了数据路径本身偏长的问题。

加上 `-datapath_only` 之后，Vivado会做三处改变：
1. **去掉源时钟路径延迟、目的时钟路径延迟以及时钟偏斜（Clock Skew）**，只约束发起触发器的 `Clk->Q` 延迟、中间组合逻辑延迟和纯布线延迟；
2. **忽略 `clock_uncertainty` 和时钟相位关系**，但仍计入发起端寄存器的 `Tcko`（`Clk->Q`）；
3. **关闭该路径的保持时间（Hold）检查**。正因为如此，`-datapath_only` 不能用在同源同步路径上。

### 格雷码指针的约束写法

格雷码每次只翻转1个bit，但前提是所有bit从源寄存器到第一级同步寄存器的走线延迟差（Skew）必须小于1个源时钟周期。工程上通常会把最大延迟卡在 `min(T_src, T_dst)` 以内并留一点余量，确保目的端不会同时采到跨越两个源周期的新旧混合比特：

```tcl
# 源时钟周期8ns、目的时钟周期5ns，取较小值5ns并留余量设4.0ns
set_max_delay -datapath_only \
    -from [get_cells -hier -filter {NAME =~ *u_async_fifo/wptr_gray_reg[*]}] \
    -to   [get_cells -hier -filter {NAME =~ *u_async_fifo/wptr_sync_d1_reg[*]}] \
    4.000
```

### 一个容易忽略的优先级覆盖问题

不少工程为了清掉异步域之间的大片时序报红，会在XDC顶部加上一句 `set_clock_groups -asynchronous -group [get_clocks clk_a] -group [get_clocks clk_b]`。但在Vivado的约束优先级里，`set_clock_groups` **高于** `set_max_delay -datapath_only`。一旦全局写了 `set_clock_groups`，下面针对格雷码写的 `set_max_delay -datapath_only` 会被直接覆盖失效。布线拥塞时，工具可能把某1bit指针绕出十几纳秒的延迟，板子上电后偶发读空或写满错乱，而且很难复现。

要避免这种覆盖，有两种稳妥做法：
- 不写宽泛的 `set_clock_groups`，改用精确到同步器引脚的 `set_false_path` 处理单bit同步路径，把格雷码总线留给 `set_max_delay -datapath_only`；
- 如果工程必须保留 `set_clock_groups`，则补充 `set_bus_skew`（`set_bus_skew` 不会被 `set_clock_groups` 屏蔽）来限制同一总线各bit之间的相对偏斜。

---

## 2. `create_clock` 和 `create_generated_clock` 的边界

时序报告里出现「同源时钟跨时钟域假违例」或「上游MMCM抖动丢失」，很多时候是因为把衍生时钟误写成了主时钟：

- **`create_clock`**：只加在**物理输入端口**（板级晶振进入FPGA的Pin）或者没有上游时序弧的硬核时钟源（如GT收发器的 `TXOUTCLK`/`RXOUTCLK`）上。写 `create_clock` 等于告诉工具从这里重新起算，上游的时钟树延迟和输入抖动会被全部截断。
- **`create_generated_clock`**：用于描述从上游时钟经过MMCM/PLL、BUFGCE_DIV或用户寄存器分频得到的时钟。它会沿上游时钟树回溯，保留源时钟的插入延迟（Insertion Delay）和输入抖动，因此主时钟和衍生时钟之间的同步路径（比如100MHz到50MHz）才能正确执行公共时钟悲观度移除（CPPR）。注意Vivado对MMCM/PLL输出会自动推导衍生时钟，一般不需要手写；手动寄存器分频或经ODDR送出芯片的源同步时钟才需要显式声明。

```tcl
# 寄存器二分频输出
create_generated_clock -name clk_50m_div \
    -source [get_pins u_clk_div_reg/C] \
    -divide_by 2 \
    [get_pins u_clk_div_reg/Q]

# 随源同步数据送出芯片的ODDR输出时钟
create_generated_clock -name clk_rgmii_tx \
    -source [get_pins u_oddr_clk/C] \
    -divide_by 1 \
    [get_ports rgmii_txc]
```

---

## 3. 双触发器同步器为何不能用于多bit跨时钟域

单bit慢变信号打两拍（2-FF Synchronizer）的目的，是给第一级触发器留出1个目的时钟周期，让违背建立/保持时间引起的亚稳态自然衰减回稳定电平，从而拉长平均无故障时间（MTBF）。

如果把一根多bit并行总线（比如3bit二进制计数器 `3'b011 -> 3'b100`）直接接进并排的3组2-FF同步器，哪怕每个触发器都没有进入亚稳态，目的端仍可能采到源端从未出现过的非法值。问题出在**各bit物理走线延迟偏斜（Skew）和触发器采样窗口的微小差异**：

1. 源端从 `011` 跳到 `100` 时，三个bit同时翻转，但布局布线后到达各自第一级同步FF的时刻并不完全重合。例如bit2早到了0.3ns，bit1和bit0晚到了0.2ns；
2. 如果目的时钟的上升沿刚好落在这个差值窗口内，bit2已经稳定在新值 `1`，而bit1和bit0还停留在旧值 `1`；
3. 下一拍目的时钟域就会采到既不是 `011` 也不是 `100` 的撕裂值 `111`（甚至 `000`、`101` 等任意组合）。

两级触发器只处理单个bit的亚稳态传播，解决不了多个bit之间的相对到达时间差。因此多bit跨时钟域必须按信号特征选对方案：单调加减1的计数器转格雷码并加延迟约束，低频偶发配置字用Req/Ack握手，连续数据流直接走异步FIFO。

---

## 4. Xilinx LUT6拆分两个LUT5/LUT3的硬件条件

在Xilinx 7系列及UltraScale架构中，每个SLICE包含4个或8个6输入查找表（LUT6）。物理上，一个LUT6由**两个独立的5输入查找表（LUT5）加上一个由第6个输入 `I5` 控制的2:1数据选择器**构成，对外引出 `O5` 和 `O6` 两个输出端口。

综合器和布局器可以把两个小组合逻辑打包进同一个物理LUT6（Fracturable LUT6）以节省SLICE，但必须同时满足以下条件：

1. **去重后的独立输入变量总数不超过5个**：两个子函数各自最多可以有5个输入，但它们共用 `I0`–`I4` 这5根输入线，第6根输入线 `I5` 必须由工具内部固定拉高为 `1'b1`，让上半部分LUT5直通到 `O6`，下半部分LUT5输出到 `O5`；
2. **输出及后级寄存器控制集兼容**：两路逻辑分别走 `O5` 和 `O6`。如果两路输出都要紧接着锁存进同一个SLICE内的触发器，对应的时钟、复位和使能控制集必须一致，否则布局器仍会把它们拆开放到不同SLICE里；
3. **典型对照**：两个3输入逻辑 `y1 = a & b & c` 和 `y2 = b | c | d` 合并后只有 `{a, b, c, d}` 4个独立输入，满足 $\le 5$，Vivado会打包进1个LUT6；如果 `y2` 换成 `d | e | f`，总输入变成6个，超出 `I0`–`I4` 上限，就必须占用2个物理LUT6。

---

## 5. DSP48E2级联通道及高频流水线配置

在UltraScale / UltraScale+器件里，每个DSP48E2硬核集成：
- 27位预加器（`D + A`，适合对称系数FIR滤波器减少一半乘法器）；
- 27x18有符号乘法器；
- 48位累加/逻辑单元（ALU）；
- 沿整列DSP硬核纵向贯穿的专用硬连线级联通道：`ACIN/ACOUT`（30位）、`BCIN/BCOUT`（18位）、`PCIN/PCOUT`（48位）以及 `CARRYCASCOUT`。

### 为什么累加链不要绕回Fabric

如果把多个DSP的 `P` 输出拉回到通用布线资源（Fabric）再用加法树汇总，通常会带来三个直接后果：
1. **路径延迟明显增加**：出硬核进开关盒（Switch Box）再进下一个DSP的布线延迟，远高于相邻硬核之间直连的 `PCOUT -> PCIN` 专用金属线；
2. **布线拥塞和动态功耗上升**：48位宽总线穿行Fabric会挤占周边逻辑的走线轨道，翻转电容也更大；
3. **长进位链拖慢主频**：在Fabric里搭48位加法器需要跨越多级SLICE的 `CARRY8`，主频超过300MHz后就很容易出现建立时间违例。

### 高频流水线寄存器检查项

要让DSP48E2在UltraScale中速器件上跑到450MHz–600MHz区间，综合后建议通过 `report_timing` 确认以下内部寄存器已真正吸收进DSP硬核，而不是留在外围的SLICE FF里：
- 输入级：`AREG = 2`（或至少1）、`BREG = 2`（配合级联延迟对齐）、`DREG = 1`、`ADREG = 1`（使用预加器时）；
- 乘法输出级：`MREG = 1`（这一级最关键，漏开的话乘法器直通ALU的长路径会把最高主频压低一大截）；
- 累加输出级：`PREG = 1`（驱动 `PCOUT` 进入下一级DSP）。

---

## 6. BRAM和分布式RAM（LUTRAM）选型边界

| 对比项 | Block RAM (RAMB18E2 / RAMB36E2) | 分布式RAM (SLICEM LUTRAM) |
| :--- | :--- | :--- |
| 物理资源 | 芯片专用硬核SRAM列，不消耗逻辑LUT | 仅占用 `SLICEM` 中的LUT6（`SLICEL`不支持） |
| 读操作时序 | **同步读**，最少1个时钟周期延迟（打开`DOA_REG`为2拍） | 支持**异步组合读**（当拍出数），也可外接FF做同步读 |
| 最小颗粒度 | 18Kb（约2KB）起步，存几十字节会整块占用 | 单个LUT6即可配成 `64x1` 或 `32x2` |
| 大深度时序 | 硬核内部完成地址译码，深度大时主频稳定 | 深度超过128–256后需要额外LUT搭多级MUX树，布线延迟迅速变差 |
| 适用场景 | 图像行缓存、以太网帧缓冲、深异步FIFO、系数ROM | 深度16–64的小型控制FIFO、寄存器堆、零拍查表 |

在Verilog中可以通过 `ram_style` 属性显式约束综合器，防止小容量FIFO吃掉整块BRAM，或大容量缓存摊平耗尽SLICEM：

```verilog
(* ram_style = "block" *)       reg [31:0] frame_buf [0:1023];
(* ram_style = "distributed" *) reg [15:0] cmd_fifo  [0:31];
```

---

## 参考及延伸条目

上述5个主题的详细问答拆解可对照以下页面：
- [LUT6拆分两个LUT5/LUT3机制详解](https://www.offera.io/q/fpga-1349193)
- [set_max_delay -datapath_only作用及CDC避坑](https://www.offera.io/q/fpga-1347828)
- [双触发器同步器为何不能用于多bit跨时钟域](https://www.offera.io/q/fpga-1347896)
- [DSP48E2级联机制及流水线优化](https://www.offera.io/q/fpga-1348421)
- [BRAM和分布式RAM区别及选型场景](https://www.offera.io/q/fpga-1349059)
