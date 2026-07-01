# 使用 Orange Pi 3B GPIO 和 Rockchip RK3566 控制 RGB LED 矩阵

本 LED 矩阵库原作者为 Henner Zeller <h.zeller@acm.org>，基于 [GNU General Public License Version 2.0](http://www.gnu.org/licenses/gpl-2.0.txt) 许可。
本项目将其适配至 **Orange Pi 3B（Rockchip RK3566）** 平台。

## 接线说明

![HUB75E 16PIN](img/16PIN-Cable-definition.jpg)

### Orange Pi 3B GPIO4 引脚对应表

| HUB75E 信号 | 排针序号 | GPIO4 编号 | HUB75E 信号 | 排针序号 | GPIO4 编号 |
| :---------: | :------: | :--------: | :---------: | :------: | :--------: |
|     16      |    R1    |    140     |     15      |    G1    |    141     |
|     14      |    B1    |    147     |     13      |   GND    |            |
|     12      |    R2    |    128     |     11      |    G2    |    130     |
|     10      |    B2    |    138     |      9      |    E     |    136     |
|      8      |    A     |    139     |      7      |    B     |    131     |
|      6      |    C     |    129     |      5      |    D     |    132     |
|      4      |   CLK    |    134     |      3      |   LAT    |    135     |
|      2      |    OE    |    144     |      1      |   GND    |            |

> **注意**：Orange Pi 需要关闭内核 `CONFIG_STRICT_DEVMEM` 选项，否则 `mmap` 无法正常工作。

## 概述

RGB LED 矩阵面板可在 Sparkfun、AdaFruit、eBay 或 AliExpress 购买。国内的玩家可以从淘宝或 1688 直接找厂商拿货。

`include/led-matrix.h` 中提供的 `RGBMatrix` 类封装了所有控制逻辑。你可以将其作为库引入自己的项目，也可以直接使用本项目提供的 demo 程序。

- **快速上手工具**：[utils/](./utils) 目录提供了一些现成的工具。
- **编写自己的程序**：[examples-api-use/](./examples-api-use) 目录包含各种参考示例。
- **编程语言绑定**：[bindings/](./bindings) 目录提供 Python 和 C# 绑定。

### 平台支持

本项目专门适配 **Orange Pi 3B（Rockchip RK3566）**。目前仅支持通过 GPIO4 单链驱动 RGB 面板。

> 原始项目支持 Raspberry Pi 全系列（Pi 1/2/3/4/Zero/Compute Module），可驱动多达 3 路并行链。如果你在树莓派上使用，请参考[原始项目](https://github.com/hzeller/rpi-rgb-led-matrix)。

## 显示器类型

市面上大部分显示器都使用相同的 Hub75 接口，但内部多路复用方式各不相同。本库提供多种参数选项进行适配。所有选项通过命令行标志或编程时的 [Options 结构体](include/led-matrix.h#L57) 进行配置。

如果你的显示器是 64x32 规格，请使用 `--led-cols=64 --led-rows=32` 等参数。

| 参数 | 说明 |
| :--- | :--- |
| `--led-cols` | LED 矩阵的列数（宽度） |
| `--led-rows` | LED 矩阵的行数（高度） |
| `--led-multiplexing` | 多路复用类型，户外高亮面板通常需要 |
| `--led-row-addr-type` | 行寻址类型，仅含 A/B 地址线的面板需设置 |
| `--led-panel-type` | 面板芯片类型，如果完全不亮可能需要设置 |

面板可以通过将前一块的输出连接到后一块的输入来实现级联。级联越长，刷新率越低。

64x64 矩阵通常有两种：5 条地址线（A、B、C、D、E），或仅 A/B 两条；后者需要 `--led-row-addr-type=1`。户外面板通常更亮更快，需要使用 `--led-multiplexing` 参数设置正确的像素映射。

部分面板使用非 HUB75 默认的芯片组，需要特殊初始化。当前支持 `--led-panel-type=FM6126A` 和 `--led-panel-type=FM6127`。

## 快速开始

1. **将矩阵连接到 Orange Pi**。请参考上方接线表连接。
2. **运行 Demo**：

```bash
make -C examples-api-use
sudo examples-api-use/demo -D0
```

3. **使用工具程序**。[utils](./utils) 目录提供了图片、GIF、视频显示等工具。
4. **编写自己的程序**。参考 [examples-api-use/](./examples-api-use) 中的 C++ 示例，或使用 Python/C# 绑定。

### 命令行参数

使用本库的程序自动支持大量命令行参数，无需重新编译即可调整配置。

#### GPIO 映射

```
--led-gpio-mapping=<gpio-mapping>: GPIO 映射名称。默认为 "regular"
```

Orange Pi 3B 目前仅支持 `regular` 映射。

#### GPIO 速度

```
--led-slowdown-gpio=<0..4>: GPIO 写入降速。默认值: 1。
```

RK3566 平台下，默认值 1 通常可以正常工作。如果面板显示异常，可以尝试增大到 2。将值设为 0（不降速）可以提高刷新率，但可能导致部分面板无法正常显示。

#### 面板连接

```
--led-rows=<行数>         : 面板行数。通常为 8、16、32 或 64。默认: 32。
--led-cols=<列数>         : 面板列数。通常为 32 或 64。默认: 32。
--led-chain=<级联数>      : 级联面板数量。默认: 1。
```

> **注意**：Orange Pi 3B 当前仅支持单链输出（`--led-chain` 和 `--led-parallel` 均为 1）。

下面是各参数含义的示意图：

[![坐标示意](img/coordinates.png)](wiring.md#chaining-parallel-chains-and-coordinate-system)

#### 面板类型

部分面板使用特殊芯片组需要初始化。如果没有任何输出，尝试：

```
--led-panel-type=FM6126A
```

#### 多路复用

户外面板具有不同的多路复用方式，像素数据默认会错乱：

```
--led-multiplexing=<0..17> : 0=直驱; 1=条纹; 2=棋盘...
```

请根据实际面板选择。如果你遇到了新的面板类型需要新映射，可以在 [lib/multiplex-mappers.cc](lib/multiplex-mappers.cc) 中实现。

```
--led-row-addr-type=<0..4>: 0=默认; 1=AB寻址面板; 2=直选行; 3=ABC寻址面板; 4=ABC Shift + DE 直选 (默认: 0)
```

适用于某些 64x64 或 32x16 面板。仅含 A、B 地址线的 64x64 面板，使用 `--led-row-addr-type=1`。含 4 条地址线（A、B、C、D）的 32x16 户外面板，使用 `--led-row-addr-type=2`。

#### 像素映射

```
--led-pixel-mapper  : 分号分隔的像素映射器列表，用于重新排列像素。
```

可选参数以冒号分隔，例如 `"U-mapper;Rotate:90"`。

| 映射器 | 参数 | 示例 |
| ------ | ---- | ---- |
| Mirror | `H` 或 `V`（水平/垂直镜像） | `Mirror:H` |
| Rotate | 旋转角度 | `Rotate:90` |
| U-mapper | - | |

#### 其他选项

```
--led-brightness=<百分比>: 亮度百分比 (默认: 100)。
```

```
--led-pwm-bits=<1..11>    : PWM 比特数 (默认: 11)。
```

LED 只能完全开或完全关，亮度感知通过 PWM 实现。默认 11 位可提供良好的 24 位色深。降低此值可减少 CPU 占用并提高刷新率，适用于只需 8 色的高对比度文本场景。

```
--led-show-refresh        : 显示当前刷新率。
```

```
--led-limit-refresh=<Hz>  : 限制刷新率到指定频率（Hz）。0=不限制。默认: 0。
```

用于在高负载系统上保持稳定的刷新率，减少可见闪烁。

```
--led-scan-mode=<0..1>    : 0 = 逐行扫描; 1 = 隔行扫描 (默认: 0)。
```

```
--led-pwm-lsb-nanoseconds : LSB 的 PWM 纳秒数 (默认: 130)。
```

较低的值可以提高帧率，但可能影响色彩精度或增加鬼影。对于全彩显示（PWM=11），推荐 100-300 之间。高对比度场景下，增大此值可以减少鬼影。

| 低 --led-pwm-lsb-nanoseconds 鬼影 | 调参后无鬼影 |
| :-------------------------------: | :----------: |
| ![](img/text-ghosting.jpg)       | ![](img/text-no-ghosting.jpg) |

```
--led-pwm-dither-bits   : 低位时间抖动 (默认: 0)
```

```
--led-inverse             : 颜色反转。
--led-rgb-sequence        : RGB 顺序调换 (默认: "RGB")。
```

## 故障排除

### 使用精简系统

建议在 Orange Pi 上使用最小化配置的系统（无图形界面）。如果系统负载较高，显示可能出现闪烁。

- 关闭不必要的系统服务。
- 使用 `--led-limit-refresh` 限制刷新率以减少闪烁。

### 必须使用 `CONFIG_STRICT_DEVMEM` 关闭的内核

本库通过 `/dev/mem` 直接访问 RK3566 的 GPIO 寄存器。内核配置中 **必须** 关闭 `CONFIG_STRICT_DEVMEM`，否则 mmap 操作失败。建议自行编译内核或使用已关闭此选项的系统镜像。

### 逻辑电平兼容性

Orange Pi GPIO 输出为 3.3V 逻辑电平。部分面板的 74HC245 芯片可能无法正确识别 3.3V 信号，表现为随机噪点、色彩失真或局部静态。建议：

- 尽量缩短扁平电缆长度。
- 使用 [电平转换适配板](./adapter/active-3) 将 3.3V 转换到 5V。
- 如果无法更换硬件，可以尝试 `--led-slowdown-gpio=2`（会降低帧率）。

### 以 root 身份运行

本库需要访问硬件寄存器，必须以 root 用户运行。库在硬件初始化完成后会自动降低权限到 `daemon` 用户。可以通过 `--led-no-drop-privs` 参数关闭此行为。

## CPU 占用

显示器的持续刷新需要大量 GPIO 写操作。Orange Pi 3B 有四核 Cortex-A55，在优化后矩阵刷新大约占用一个核心的 30-40%。

如果系统负载较高或显示出现亮度波动，可以隔离一个核心专门用于刷新：

在 `/boot/extlinux/extlinux.conf` 的内核命令行（`APPEND` 行）末尾添加：

```
isolcpus=3
```

这会将最后一个核心保留给显示刷新线程使用。

## 性能建议

- 使用 `--led-show-refresh` 观察实时刷新率。
- `--led-pwm-dither-bits=1` 提升速度，但亮度略降。
- `--led-pwm-lsb-nanoseconds=50` 提升速度，但亮度略降。
- `--led-pwm-bits=7` 或更低降低色深但提升刷新速度。
- 尽量使用较短的级联链。

对于 Orange Pi 3B 单链配置，128x64 分辨率以下通常可以获得不错的显示效果。如需更大尺寸的显示，建议使用多块开发板同步输出。

## 限制

- Orange Pi 3B 当前仅支持单链输出，无法像树莓派 40pin 版本那样驱动 3 路并行链。
- 本适配版不支持硬件 PWM 脉冲生成，使用软件定时器替代。显示效果略逊于树莓派原版的硬件 PWM。
- GPIO 引脚的切换速度存在上限，这限制了最大帧率和最大分辨率。

## 许可证

本项目基于 [GNU General Public License Version 2.0](http://www.gnu.org/licenses/gpl-2.0.txt) 许可。如果你在产品中使用本库，需要将源代码及所有修改提供给产品接收方。
