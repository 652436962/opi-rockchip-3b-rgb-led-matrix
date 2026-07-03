# 平台适配指南

本文档说明如何将本 RGB LED 矩阵驱动库适配到新的 ARM 开发板。以当前 Orange Pi 3B (Rockchip RK3566) 的适配为参考，梳理全流程。

---

## 适配总览

```mermaid
graph TB
    A[原始 rpi-rgb-led-matrix] --> B{适配新平台}
    B --> C1[1. 新建 GPIO 底层文件]
    B --> C2[2. 修改 gpio.cc 条件编译]
    B --> C3[3. 添加硬件引脚映射]
    B --> C4[4. 修改 Makefile 编译选项]
    B --> C5[5. 调整 gpio-bits.h 类型]
    C1 & C2 & C3 & C4 & C5 --> D[编译测试]
    D --> E[校准 busy-wait 时序]
    E --> F[测试验证]
```

---

## 第一步：分析目标平台的 GPIO 子系统

在动手之前，需要收集以下关键信息：

### 1.1 确定 GPIO 控制器

查阅目标 SoC 的数据手册（Datasheet/TRM），找到：

| 项目 | Orange Pi 3B 示例 | 说明 |
| :--- | :--- | :--- |
| GPIO 控制器基地址 | `0xFE770000` (GPIO4) | 通过 `/dev/mem` mmap 访问 |
| GPIO 引脚数量 | 32 (GPIO4_A0~D7 = 0~31) | 至少需要 13 个输出引脚 |
| 寄存器偏移 | DR_L=0x00, DR_H=0x04, DDR_L=0x08, EXT_PORT=0x70 | 查芯片手册确认 |

### 1.2 确认内核要求

- **必须关闭 `CONFIG_STRICT_DEVMEM`**：否则 `/dev/mem` 的 mmap 会失败
- 确认方法：`grep CONFIG_STRICT_DEVMEM /boot/config-$(uname -r)`
- 如果开启，需要重新编译内核或寻找已关闭此选项的系统镜像

### 1.3 确认 CPU 核心数

用于设置实时线程隔离和 busy-wait 校准。Orange Pi 3B 为 4 核 Cortex-A55。

---

## 第二步：创建 GPIO 底层实现文件

### 2.1 新建 `lib/gpio-<platform>.cc`

以 `lib/gpio-rk.cc` 为模板，需实现以下内容：

#### a) 定义 SoC 寄存器地址

```c
// 示例：Rockchip RK3566 GPIO4
#define RK3566_GPIO4_BASE 0xfe770000U

// 寄存器偏移（需根据具体 SoC 数据手册调整）
#define MY_SOC_GPIO_SWPORT_DR_L_OFFSET   0x00U   // 数据寄存器低 16 位
#define MY_SOC_GPIO_SWPORT_DR_H_OFFSET   0x04U   // 数据寄存器高 16 位
#define MY_SOC_GPIO_SWPORT_DDR_L_OFFSET  0x08U   // 方向寄存器低 16 位
#define MY_SOC_GPIO_EXT_PORT_OFFSET      0x70U   // 外部端口读取寄存器
```

#### b) GPIO 模式设置

改写 `gpio_write_mode()` 函数，适配目标 SoC 的 GPIO 方向控制方式：

```c
static void gpio_write_mode(int index, int value) {
    // 根据 SoC 手册实现方向寄存器写入
    // RK3566 用法：向 DDR 寄存器的 bit[index] 写 0=输入, 1=输出
    uint32_t *reg_addr = (uint32_t*)((unsigned char*)s_GPIO_registers
                         + MY_SOC_GPIO_SWPORT_DDR_L_OFFSET
                         + ((index >> 4) << 2));
    int index_offset = index % 16;
    uint32_t reg_val = *reg_addr;
    reg_val |= 0x1 << (16 + index_offset);  // 写使能
    if (0 == value)
        reg_val &= ~(1 << index_offset);
    else
        reg_val |= (1 << index_offset);
    *reg_addr = reg_val;
}
```

> **关键区别**：BCM2835 使用 `INP_GPIO()`/`OUT_GPIO()` 宏操作功能选择寄存器；RK3566 使用 DDR 方向寄存器。你的 SoC 可能完全不同，务必参考其参考手册中的 GPIO 章节。

#### c) mmap 寄存器映射

```c
static uint32_t *mmap_my_register() {
    int mem_fd;
    if ((mem_fd = open("/dev/mem", O_RDWR | O_SYNC)) < 0) {
        return NULL;
    }
    uint32_t *result = (uint32_t*)mmap(
        NULL,
        REGISTER_BLOCK_SIZE,            // 通常 4KB
        PROT_READ | PROT_WRITE,
        MAP_SHARED,
        mem_fd,
        MY_SOC_GPIO_BASE                // SoC 的 GPIO 基地址
    );
    close(mem_fd);
    if (result == MAP_FAILED) {
        perror("mmap error: ");
        return NULL;
    }
    return result;
}
```

#### d) GPIO::Init() 初始化

此函数的核心任务是将 `gpio_set_bits_low_` / `gpio_set_bits_high_` 等指针指向正确的寄存器。这些指针被 `gpio.h` 中内联的 `WriteSetBits()` / `WriteClrBits()` 使用。

```c
bool GPIO::Init(int slowdown) {
    if (!mmap_all_my_registers_once())
        return false;

    gpio_set_bits_low_ = s_GPIO_registers;  // 数据寄存器低 16 位
    gpio_set_bits_high_ = gpio_set_bits_low_
        + (MY_SOC_GPIO_SWPORT_DR_H_OFFSET / sizeof(uint32_t));

    // 注意：RK3566 的 WriteClrBits 通过 set_bits 的高 16 位来实现清零
    // 详见 gpio.h 中的 WriteClrBits 实现
    gpio_read_bits_low_ = s_GPIO_registers
        + (MY_SOC_GPIO_EXT_PORT_OFFSET / sizeof(uint32_t));
    gpio_read_bits_high_ = gpio_read_bits_low_
        + (MY_SOC_GPIO_SWPORT_DR_H_OFFSET / sizeof(uint32_t));

    return true;
}
```

> **重要**：要理解 `gpio.h` 中 `WriteSetBits` / `WriteClrBits` 的寄存器写入逻辑，确保寄存器指针指向正确。

#### e) busy-wait 时序校准

不同 SoC 的主频和指令执行速度不同，需要调整 busy-wait 循环参数：

```c
static void busy_wait_nanos(long nanos) {
    if (nanos < 20) return;
    // 参数需要根据实际 SoC 频率实测校准
    for (uint32_t i = (nanos - 5) * 100 / 132; i != 0; --i) {
        asm("");
    }
}
```

校准方法：用示波器或逻辑分析仪测量 GPIO 脉冲宽度，调整除法因子。

#### f) PinPulser 实现

```c
PinPulser *PinPulser::Create(GPIO *io, gpio_bits_t gpio_mask,
                             bool allow_hardware_pulsing,
                             const std::vector<int> &nano_wait_spec) {
    if (!Timers::Init()) return NULL;
    // 如果平台不支持硬件 PWM 脉冲生成，始终使用软件定时器
    return new TimerBasedPinPulser(io, gpio_mask, nano_wait_spec);
}
```

> 当前 RK3566 适配版**不支持硬件 PWM 脉冲生成**（树莓派有专门的 PWM 外设）。如果你的 SoC 有类似硬件，可以实现 `HardwarePinPulser` 以获取更好的显示效果。

#### g) 辅助函数

```c
bool GPIO::IsPi4() { return true; }  // 标记为非 Pi1 型号，使 busy-wait 使用非慢速分支

static int GetNumCores() { return 4; }  // 返回实际 CPU 核心数
```

### 2.2 完整文件清单

`lib/gpio-<platform>.cc` 必须包含以下函数/类：

| 符号 | 说明 |
| :--- | :--- |
| `mmap_all_*_registers_once()` | 一次性映射所有需要的硬件寄存器 |
| `GPIO::Init(int slowdown)` | GPIO 初始化，设置寄存器指针 |
| `GPIO::InitOutputs(...)` | 初始化输出引脚 |
| `GPIO::RequestInputs(...)` | 请求输入引脚 |
| `GPIO::IsPi4()` | 平台识别 |
| `Timers::Init()` | 定时器初始化，禁用实时限流，设置性能模式 |
| `Timers::sleep_nanos(long)` | 高精度延时（nanosleep + busy-wait 混合） |
| `busy_wait_nanos(long)` | CPU 忙等待循环 |
| `PinPulser::Create(...)` | 引脚脉冲生成器工厂 |
| `GetMicrosecondCounter()` | 微秒级时间戳 |

---

## 第三步：修改 `lib/gpio.cc` 条件编译

在 `lib/gpio.cc` 文件顶部添加条件编译：

```cpp
#ifdef MY_PLATFORM_DEFINE    // 例如 ORANGEPI_3B
#include "gpio-mysoc.cc"     // 包含你新建的 GPIO 实现
#else
// ... 原有的树莓派实现（保持不变）
#endif  // MY_PLATFORM_DEFINE
```

注意：`#endif` 必须放在文件最末尾，覆盖整个原始实现。

---

## 第四步：添加硬件引脚映射

在 `lib/hardware-mapping.c` 中添加新平台的引脚映射：

```c
#ifdef MY_PLATFORM_DEFINE
    {
        .name           = "regular",
        .output_enable  = GPIO_BIT(16),   // OE 引脚号
        .strobe         = GPIO_BIT(7),    // LAT/STB 引脚号
        .clock          = GPIO_BIT(6),    // CLK 引脚号
        .d              = GPIO_BIT(4),
        .c              = GPIO_BIT(1),
        .b              = GPIO_BIT(3),
        .a              = GPIO_BIT(11),
        .e              = GPIO_BIT(8),    // 64x64 面板需要

        // 通道 0 的 RGB 数据线（两组）
        .p0_b2          = GPIO_BIT(10),
        .p0_g2          = GPIO_BIT(2),
        .p0_r2          = GPIO_BIT(0),
        .p0_b1          = GPIO_BIT(19),
        .p0_g1          = GPIO_BIT(13),
        .p0_r1          = GPIO_BIT(12),

        // 如果支持多通道，继续添加 p1_*, p2_* ...
    },
#else
    // 原有树莓派映射
    { .name = "regular", ... },
#endif
```

**选择 GPIO 引脚的原则：**
1. 必须属于同一个 GPIO 控制器（同一个 bank），因为只 mmap 一个基地址
2. 避免与系统保留引脚冲突（如 UART、I2C、SPI 等）
3. 总共需要至少 13 个引脚用于单链（R1/G1/B1/R2/G2/B2 + A/B/C/D + CLK/LAT/OE）
4. 如果有多链需求，额外需要 6 个引脚/链

---

## 第五步：修改编译配置

### 5.1 `lib/Makefile`

添加平台宏定义：

```makefile
DEFINES+=-DMY_PLATFORM_DEFINE    # 例如 -DORANGEPI_3B
```

如果需要禁用 Compute Module 的 64 位 GPIO 支持：

```makefile
# 不要定义 -DENABLE_WIDE_GPIO_COMPUTE_MODULE
```

> Orange Pi 3B 使用 32 位 `gpio_bits_t`（`lib/gpio-bits.h` 中默认）

### 5.2 检查 `gpio-bits.h`

确保 `gpio_bits_t` 类型合适：

```c
// 对于大多数 ARM SoC，32 位就够用
typedef uint32_t gpio_bits_t;

// 仅在需要支持超过 32 个 GPIO 引脚时才使用 64 位
// #define ENABLE_WIDE_GPIO_COMPUTE_MODULE
```

如果引脚编号超过 31，需要：
1. 启用 `ENABLE_WIDE_GPIO_COMPUTE_MODULE`
2. 在 `framebuffer.cc` 中确保 `gpio_set_bits_high_` 指针被正确初始化

---

## 第六步：编译测试

```bash
# 清理并重新编译
make -C lib clean
make -C lib
make -C examples-api-use
```

常见编译错误：

| 错误 | 原因 | 解决 |
| :--- | :--- | :--- |
| `gpio_set_bits_high_` 未定义 | 64位模式未生效 | 检查 gpio-bits.h |
| `MAP_FAILED` 未声明 | 缺少 `<sys/mman.h>` | 添加头文件 |
| mmap 返回错误 | `CONFIG_STRICT_DEVMEM` 未关闭 | 重新编译内核 |

---

## 第七步：运行测试

```bash
# 以 root 运行（必须）
sudo examples-api-use/demo -D1 runtext.ppm --led-rows=32 --led-cols=64
```

### 常见问题排查

| 现象 | 可能原因 | 解决方法 |
| :--- | :--- | :--- |
| 面板完全不亮 | 引脚映射错误、电平不兼容 | 检查 hardware-mapping.c 引脚号、用万用表测量 |
| 面板花屏/错乱 | 时序太快、busy-wait 未校准 | 增大 `--led-slowdown-gpio=3` |
| 颜色错误 | RGB 顺序不对、反色 | 尝试 `--led-rgb-sequence=RBG` 或 `--led-inverse` |
| 随机闪烁 | 系统负载高、中断干扰 | 设置 `isolcpus=3`，关闭不必要的服务 |
| 水平条纹/鬼影 | 时序不精确 | 调整 `busy_wait_nanos` 参数 |
| 只有上半屏亮 | 行寻址类型不对 | 尝试 `--led-row-addr-type=1` |

---

## 附录 A：适配文件对照表

| 文件 | 原始（树莓派） | Orange Pi 3B 适配 | 新平台需改？ |
| :--- | :--- | :--- | :--- |
| `lib/gpio.cc` | 完整的 BCM2835 GPIO | 头部添加 `#ifdef` + `#include "gpio-rk.cc"` | **是**（添加条件编译） |
| `lib/gpio-rk.cc` | 不存在 | **新建**，RK3566 GPIO 实现 | **是**（新建新平台实现） |
| `lib/hardware-mapping.c` | 树莓派引脚映射 | 添加 `#ifdef ORANGEPI_3B` 映射 | **是**（添加新映射） |
| `lib/Makefile` | 原始编译选项 | 添加 `-DORANGEPI_3B` | **是**（添加宏定义） |
| `lib/gpio-bits.h` | 可选 64 位模式 | 使用默认 32 位 | 视情况（引脚数>31 则启用 64 位） |
| `lib/framebuffer.cc` | 通用 | 无需修改 | **否** |
| `lib/led-matrix.cc` | 通用 | 无需修改 | **否** |
| `include/gpio.h` | GPIO 类接口 | 无需修改 | **否** |

## 附录 B：关键寄存器映射速查

### BCM2835 / BCM2711 (树莓派)

```
GPIO 基地址: 0x20000000 (Pi1) / 0x3F000000 (Pi2/3) / 0xFE000000 (Pi4)
寄存器: GPFSELn (功能选择), GPSETn (置位), GPCLRn (清零), GPLEVn (读取)
```

### RK3566 (Orange Pi 3B)

```
GPIO4 基地址: 0xFE770000
SWPORT_DR_L:  +0x00   (数据寄存器低 16 位，同时 bit[31:16] 为写使能掩码)
SWPORT_DR_H:  +0x04   (数据寄存器高 16 位)
SWPORT_DDR_L: +0x08   (方向寄存器低 16 位，bit[31:16] 为写使能掩码)
EXT_PORT:     +0x70   (外部端口输入读取)
```

### 其他常见 SoC（需自行确认）

| SoC 系列 | GPIO 基地址示例 | 备注 |
| :--- | :--- | :--- |
| Allwinner H616 | 0x0300B000 | Orange Pi Zero 2 等 |
| Allwinner H3/H5 | 0x01C20800 | Orange Pi PC 等 |
| AMLogic S905 | 0xC8834000 | 部分电视盒子 |
| Rockchip RK3588 | 0xFEC40000 (GPIO0) | 更高性能型号 |

> **获取方法**：在目标开发板上执行 `cat /proc/iomem | grep -i gpio` 或查看设备树 `/proc/device-tree` 获取确切的 GPIO 基地址。

---

## 附录 C：busy-wait 校准方法

准确的时序是显示质量的关键。校准步骤：

1. **选择 GPIO 引脚**，修改 busy_wait_nanos 让它翻转引脚电平
2. **用示波器/逻辑分析仪**测量脉冲宽度
3. **调整循环参数**使实际脉冲宽度匹配目标值

```c
// 简单的校准测试代码
static void busy_wait_nanos(long nanos) {
    if (nanos < 20) return;
    // CALIBRATION_FACTOR 需要实测确定
    // 公式：循环次数 = (nanos - overhead) * CPU_MHz / CALIBRATION_FACTOR
    for (uint32_t i = (nanos - 5) * 100 / 132; i != 0; --i) {
        asm("");
    }
}
```

如果不能使用示波器，可以通过肉眼观察和以下参数组合进行经验性调整：
- `--led-slowdown-gpio=0~4`
- `--led-pwm-lsb-nanoseconds=50~300`
- `--led-pwm-dither-bits=0~2`

目标是画面无闪烁、无鬼影、色彩准确。
