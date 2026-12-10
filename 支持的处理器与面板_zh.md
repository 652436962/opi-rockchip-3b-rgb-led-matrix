# 支持的处理器与面板

本文档整理本仓库中 RGB LED 矩阵库的**主控平台支持范围**和**LED 面板支持范围**。

本仓库是 [rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix) 的 **Orange Pi 3B / Rockchip RK3566 适配版**，并非通用处理器或通用显示屏库。

- [支持的处理器与平台](#支持的处理器与平台)
- [支持的面板](#支持的面板)
- [快速排查流程](#快速排查流程)
- [参考资料](#参考资料)

---

## 支持的处理器与平台

### 当前适配版

| 项目 | 内容 |
| :--- | :--- |
| 主控 SoC | Rockchip RK3566 |
| 代表板卡 | Orange Pi 3B |
| CPU | 4 核 Cortex-A55 |
| GPIO 实现 | `lib/gpio-rk.cc`，直接映射 RK3566 GPIO4 寄存器 |
| GPIO 基地址 | `0xFE770000`（GPIO4） |
| 编译宏 | `lib/Makefile` 中默认 `-DORANGEPI_3B` |
| 引脚映射 | 仅 `regular` |
| 输出能力 | 单链，当前配置为 `--led-chain=1`、`--led-parallel=1` |

> 内核需关闭 `CONFIG_STRICT_DEVMEM`，否则 `/dev/mem` 的 `mmap` 会失败。

### 上游原版

上游项目支持 Raspberry Pi 全系列：

| 板卡 | 对应 SoC | 说明 |
| :--- | :--- | :--- |
| Raspberry Pi 1 / B+ | Broadcom BCM2835 | 26-pin 或 40-pin，单链 |
| Raspberry Pi Zero / Zero W | Broadcom BCM2835 | 40-pin，单链 |
| Raspberry Pi 2 | Broadcom BCM2836 | 40-pin，最多 3 路并行链 |
| Raspberry Pi 3 / Zero 2 W | Broadcom BCM2837 | 40-pin，最多 3 路并行链 |
| Raspberry Pi 4 | Broadcom BCM2711 | 40-pin，最多 3 路并行链 |
| Compute Module | BCM2835 / 2836 / 2837 等 | 最多 6 路并行链 |

如果使用的是树莓派，建议直接使用[上游原版](https://github.com/hzeller/rpi-rgb-led-matrix)，而不是本适配版。

### 其他处理器

RK3568、RK3588、全志 H3/H616 等 SoC **不能直接编译使用**。原因是本库通过 `mmap /dev/mem` 直接访问 SoC 的 GPIO 寄存器，换芯片后寄存器基地址、偏移和引脚编号都不同。

移植步骤参考 [平台适配指南](./其他板卡适配教程_zh.md)，主要包括：

1. 新建 `lib/gpio-<platform>.cc`，实现目标 SoC 的 GPIO 读写。
2. 在 `lib/gpio.cc` 中添加条件编译。
3. 在 `lib/hardware-mapping.c` 中添加引脚映射。
4. 在 `lib/Makefile` 中添加平台宏定义。
5. 编译后校准 GPIO 时序并测试面板。

### 操作系统要求

| 项目 | 要求 |
| :--- | :--- |
| 目标系统 | **Linux**，且必须在控制板本机运行 |
| 当前适配版 | Orange Pi 3B / RK3566 的 Linux 发行版，仓库未限定具体品牌 |
| 内核配置 | **必须关闭 `CONFIG_STRICT_DEVMEM`**，否则 `/dev/mem` 的 `mmap` 会失败 |
| 运行权限 | 需要以 **root** 启动；初始化完成后库会降权到 `daemon`，可用 `--led-no-drop-privs` 关闭降权 |
| 推荐系统 | 无图形界面的最小化系统，减少系统负载造成的闪烁 |
| 上游树莓派 | 推荐 **Raspbian Lite** 或 **DietPi**，上游作者更偏好 DietPi |
| 不支持 | Windows、macOS 原生环境；普通 x86 PC 无法直接驱动 GPIO |

检查当前内核配置：

```bash
grep CONFIG_STRICT_DEVMEM /boot/config-$(uname -r)
```

如果显示为 `CONFIG_STRICT_DEVMEM=y`，需要更换已关闭该选项的镜像，或重新编译内核。

> 库依赖 `/dev/mem`、`mmap` 和 POSIX 线程。Python / C# 绑定只是语言封装，不改变系统要求。
>
> 普通 Linux PC 可用于**离线预处理**：先生成视频流文件，再到开发板上播放；但不能直接用 PC 的 GPIO 驱动面板。

### 快速启动推荐

如果目标是“刷机后尽快跑起来 LED 屏”，首选 **DietPi**：

| 场景 | 推荐 | 理由 |
| :--- | :--- | :--- |
| Orange Pi 3B / RK3566 | **DietPi（Orange Pi 3B / ARMv8 / Bookworm）** | 基于 Debian，极度精简；DietPi 从 v8.25 起支持 Orange Pi 3B，v9.8 又补充了板卡 rev2.1 支持 |
| 树莓派 | **DietPi** > Raspbian Lite | 上游作者也明确表示更喜欢 DietPi；系统服务少，显示更稳定 |
| 备选 | Armbian minimal / Orange Pi 官方 minimal Debian | 可以跑，但需自行确认内核配置并清理后台服务 |

参考：[DietPi v8.25 发布说明](https://dietpi.com/docs/releases/v8_25/)、[DietPi v9.8 发布说明](https://dietpi.com/docs/releases/v9_8/)

**刷机后第一件事仍然是检查内核配置**：

```bash
grep CONFIG_STRICT_DEVMEM /boot/config-$(uname -r)
```

仓库没有验证哪个发行版的官方镜像默认关闭了该选项；如果显示 `CONFIG_STRICT_DEVMEM=y`，再轻量的系统也无法驱动面板。

为了更快启动、减少闪烁，建议：

- 不装桌面环境，全程 headless
- 关闭蓝牙、Wi-Fi、cron、NTP 周期同步等不需要的服务
- 用 systemd 让显示程序开机自启
- 需要时加 `isolcpus=3` 隔离一个核心给刷新线程

---

## 支持的面板

### 接口与尺寸

本库不是按品牌型号列白名单，而是支持符合 **HUB75 / HUB75E 16PIN** 接口的全彩 RGB LED 矩阵面板，再通过参数适配扫描方式。

| 项目 | 支持情况 |
| :--- | :--- |
| 物理接口 | HUB75 / HUB75E 16PIN |
| 常见行数 | 8、16、32、64 |
| 常见列数 | 32、64 |
| 常见规格 | 32×16、32×32、64×32、64×64 等 |
| 设置参数 | `--led-rows`、`--led-cols` |
| 逻辑电平 | Orange Pi GPIO 为 3.3V |
| 面板供电 | 独立 5V 大电流电源，32×32 全白约需 3.5A |

> 面板信号命名可能是 `R0/G0/B0`、`R1/G1/B1`，也可能是从 1 开始的 `R1/G1/B1`、`R2/G2/B2`，功能相同。

### P 规格（点间距）支持说明

`P10`、`P8`、`P6`、`P5`、`P4`、`P3`、`P2.5`、`P2` 等表示像素点间距，单位为毫米，不是接口协议。本库**不按 P 编号做白名单**，判断依据始终是 HUB75 接口、分辨率和扫描方式。

| P 规格 | 库中支持情况 | 说明 |
| :--- | :--- | :--- |
| P10 | 有专用映射 | `P10-128x4-Z`、`P10Outdoor1R1G1-1/2/3`、`P10CoremanMapper`、`P10Outdoor32x16HalfScanMapper`；源码注释对应 320×160mm 户外全彩模组、160×160mm 1R1G1B DIP 模组 |
| P8 | 有专用映射 | `P8Outdoor1R1G1`，源码注释对应 P8-5S-V3.2-HX 20×40 户外模组 |
| Q8 | 有映射名 | `QiangLiQ8`，按实际扫描方式试 `--led-multiplexing=10` |
| P6/P5/P4/P3/P2.5/P2/P1.8 等 | 没有专用映射名，但通常可用 | 只要是 HUB75/HUB75E 全彩面板，且分辨率、扫描方式能被参数覆盖，即可驱动；画面错乱时用 `--led-multiplexing` 逐个试 |
| 非 HUB75 面板 | 不支持 | HUB08、单色/双色面板、网口/串口控制卡面板不在支持范围 |

> 同一个 P 编号也可能有不同分辨率和扫描方式（例如 P10 有 32×16、16×16 等模组），所以不能只看 P10/P8 判断可用。需要确认面板上的**分辨率、扫描比例（1/4、1/8、1/16、1/32）、地址线（ABC/ABCD/ABCDE）和驱动芯片**。

### 屏幕大小限制

本库限制的是**像素矩阵规模**，不是屏幕的物理尺寸。物理尺寸由像素数和点间距决定：

```text
宽（mm） ≈ 列数 × P 值
高（mm） ≈ 行数 × P 值
```

| 项目 | 当前适配版 | 上游原版 |
| :--- | :--- | :--- |
| 单块面板行数 | 8～64，必须为偶数 | 相同 |
| 单块面板列数 | ≥16，无源码硬上限，常用 32 / 64 | 相同 |
| 级联数量 `--led-chain` | 文档按 `1` 配置，即一块面板 | 可多块级联，链越长刷新率越低 |
| 并行链 `--led-parallel` | 文档按 `1` 配置 | 最多 3 路，Compute Module 最多 6 路 |
| 可见画布 | `列数 × 级联数` 宽，`行数 × 并行数` 高 | 相同，部分像素映射器会改变可见尺寸 |

> 源码 `Options::Validate()` 限制每块面板行数为 8～64 且必须为偶数，`Framebuffer` 中也有 `rows <= 64` 的断言。列数只要求 ≥16，没有写死上限，但级联越长，刷新率、CPU 占用、电源和信号完整性都会成为实际限制。

按点间距估算的物理尺寸示例（不含边框）：

| 面板 | 估算尺寸 |
| :--- | :--- |
| P10 64×32 | 约 640×320 mm |
| P10 32×16 | 约 320×160 mm |
| P8 32×16 | 约 256×128 mm |

### 上游示例中的大尺寸

仓库自带的上游示例给出了几个大屏配置，均针对树莓派原版：

| 示例来源 | 参数 | 计算像素 | 说明 |
| :--- | :--- | :--- | :--- |
| `examples-api-use/README.md` | `--led-rows=64 --led-cols=128 --led-chain=4 --led-parallel=3 --led-pixel-mapper=V-mapper` | 512×192，约 98,304 像素 | 文档中明确写到约 98k 像素，是仓库里能找到的最大明确示例 |
| `examples-api-use/README.md` | `--led-chain=8 --led-parallel=3 --led-pixel-mapper="U-mapper;Rotate:90"` | 先 128×192，旋转后 192×128，约 24,576 像素 | 8 块面板分成两条折叠链，每条 4 块 |
| `utils/README.md` | `video-viewer --led-chain=5 --led-parallel=3` | 160×96，约 15,360 像素（按默认 32×32 面板计算） | 视频播放示例 |
| `bindings/python/README_zh.md` | `runtext.py --led-chain=4` | 128×32（默认 32×32 面板） | Python 绑定示例 |

按点间距估算，512×192 像素的大屏：

| 点间距 | 估算物理尺寸 |
| :--- | :--- |
| P10 | 约 5.12 m × 1.92 m |
| P8 | 约 4.10 m × 1.54 m |
| P4 | 约 2.05 m × 0.77 m |

> 第一行示例在原文中写作 `-led-parallel=3`（单横线），实际使用时应写 `--led-parallel=3`。
>
> 这些大尺寸示例是**上游树莓派版本**的用法，不代表当前 Orange Pi 3B 适配版支持这么大的屏。当前适配版文档仍按 `--led-chain=1 --led-parallel=1` 配置。

### 上游资料中的最大实现

[上游 README](./README.md) 主要以**像素数**描述上限，不直接给英寸；但给出了可换算的实测案例：

| 资料 | 上游说法 | 换算 |
| :--- | :--- | :--- |
| 上游 README | 单链 16K 像素已接近极限；32K 像素约 100Hz 或更低；3 链最大合理约 100K 像素，如 384×256；不建议超过 64K 像素，除非接受明显画质折衷 | 384×256 = 98,304 像素 |
| Marc MERLIN 实测 | 192×80 → 192×160 → 384×192 → 384×256，使用 128×64 的 P2 面板，作者称 384×256 为最高分辨率构建 | P2 时约 768×512 mm，即 30.2×20.2 英寸，对角线约 36.3 英寸 |
| 上游 README | Pi 2 / Pi 3 每链 12 块面板较轻松，共 36 块；理论上可到约 96 块（32 块/链），但作者注明未实测 | 按 32×32 面板计算，36 块约 36,864 像素 |

参考：[Marc MERLIN 原文](http://marc.merlins.org/perso/arduino/post_2020-03-13_RGB-Panels_-from-192x80_-to-384x192_-to-384x256-and-maybe-not-much-beyond.html)

同样按 384×256 点阵，换成不同点间距时的物理尺寸（不含边框）：

| 点间距 | 宽×高 | 对角线 |
| :--- | :--- | :--- |
| P2 | 约 0.77 × 0.51 m（30.2 × 20.2 英寸） | 约 0.92 m / 36.3 英寸 |
| P4 | 约 1.54 × 1.02 m（60.5 × 40.3 英寸） | 约 1.85 m / 72.7 英寸 |
| P8 | 约 3.07 × 2.05 m（120.9 × 80.6 英寸） | 约 3.69 m / 145.4 英寸 |
| P10 | 约 3.84 × 2.56 m（151.2 × 100.8 英寸） | 约 4.62 m / 181.7 英寸 |

> 英寸数按 1 inch = 25.4 mm 换算。上游说“再大就需要多块控制板同步输出”，所以单块树莓派控制的大屏基本止步于约 10 万像素。

### 行寻址方式

参数：`--led-row-addr-type=<0..4>`

| 值 | 含义 | 适用面板 |
| :-- | :--- | :--- |
| `0` | 默认 | 普通 ABCDE 地址线面板 |
| `1` | AB 寻址 | 只有 A/B 地址线的 64×64 面板 |
| `2` | 直接行选 | 例如 32×16 户外面板的 ABCD 寻址 |
| `3` | ABC 寻址 | 部分特殊扫描面板 |
| `4` | ABC Shift + DE 直接行选 | 部分特殊扫描面板 |

文档示例：Qiangli Q10(1/4) 这类 32×16 户外 1/4 扫描面板，可使用：

```bash
--led-row-addr-type=2 --led-multiplexing=4
```

### 多路复用映射

参数：`--led-multiplexing=<0..18>`，`0` 表示普通直驱，不为面板做像素重排。

当前源码 `lib/multiplex-mappers.cc` 注册了 18 种映射：

| 值 | 映射名称 |
| :-- | :--- |
| `1` | Stripe |
| `2` | Checkered |
| `3` | Spiral |
| `4` | ZStripe |
| `5` | ZnMirrorZStripe |
| `6` | coreman |
| `7` | Kaler2Scan |
| `8` | ZStripeUneven |
| `9` | P10-128x4-Z |
| `10` | QiangLiQ8 |
| `11` | InversedZStripe |
| `12` | P10Outdoor1R1G1BMultiplexMapper1 |
| `13` | P10Outdoor1R1G1BMultiplexMapper2 |
| `14` | P10Outdoor1R1G1BMultiplexMapper3 |
| `15` | P10CoremanMapper |
| `16` | P8Outdoor1R1G1BMultiplexMapper |
| `17` | FlippedStripe |
| `18` | P10Outdoor32x16HalfScanMapper |

> 中文 README 中写的是 `--led-multiplexing=<0..17>`，但当前源码实际注册了 18 种映射，因此可用值到 `18`。以程序 `--help` 输出为准。

这些映射主要对付户外 P8/P10 面板、1/4 或 1/8 扫描面板、Z 型排列面板等。遇到新面板时，可在 [lib/multiplex-mappers.cc](./lib/multiplex-mappers.cc) 中添加新映射后重新编译。

### 特殊驱动芯片

参数：`--led-panel-type=<name>`

| 名称 | 说明 |
| :--- | :--- |
| `FM6126A` | 需要特定初始化序列的面板驱动芯片 |
| `FM6127` | 需要特定初始化序列的面板驱动芯片 |

如果面板完全不亮，可先尝试：

```bash
--led-panel-type=FM6126A
```

### 连接与电气限制

- Orange Pi 3B 当前仅支持 `regular` GPIO 映射。
- 当前配置仅支持单链，不支持多链并行。
- 面板逻辑电平为 3.3V，部分 74HC245 面板可能无法可靠识别，表现为噪点、色彩失真或局部静止画面。
- 建议使用较短排线；信号异常时可加有源适配板或缓冲。
- 面板必须由独立 5V 电源供电，并与开发板共地。
- 多块面板级联会降低刷新率，但当前适配版按单块面板配置使用。

---

## 快速排查流程

1. **确认接口**：面板必须有 HUB75 / HUB75E 16PIN 输入口，并接到正确的输入端。
2. **确认尺寸**：按面板实际尺寸设置 `--led-rows` 和 `--led-cols`。
3. **确认供电**：5V 电源电流足够，GND 与开发板共地。
4. **完全不亮**：尝试 `--led-panel-type=FM6126A` 或 `--led-panel-type=FM6127`。
5. **画面错乱**：依次尝试 `--led-multiplexing=1` 到 `18`。
6. **行异常**：尝试 `--led-row-addr-type=1/2/3/4`。
7. **颜色或方向不对**：使用 `--led-rgb-sequence`、`--led-inverse`、`--led-pixel-mapper` 调整。

常用示例：

```bash
# 普通 64x32 HUB75 面板
sudo examples-api-use/demo -D0 --led-cols=64 --led-rows=32

# 64x64 面板，只有 A/B 地址线
sudo examples-api-use/demo -D0 --led-cols=64 --led-rows=64 --led-row-addr-type=1

# FM6126A 面板
sudo examples-api-use/demo -D0 --led-panel-type=FM6126A

# 户外面板出现错乱时逐个尝试映射
sudo examples-api-use/demo -D0 --led-cols=64 --led-rows=32 --led-multiplexing=4
```

---

## 参考资料

- [README_zh.md](./README_zh.md)
- [其他板卡适配教程_zh.md](./其他板卡适配教程_zh.md)
- [wiring_zh.md](./wiring_zh.md)
- [lib/gpio-rk.cc](./lib/gpio-rk.cc)
- [lib/gpio.cc](./lib/gpio.cc)
- [lib/hardware-mapping.c](./lib/hardware-mapping.c)
- [lib/multiplex-mappers.cc](./lib/multiplex-mappers.cc)
- [lib/options-initialize.cc](./lib/options-initialize.cc)
