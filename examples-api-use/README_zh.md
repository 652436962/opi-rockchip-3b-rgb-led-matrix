# 运行示例程序

先运行一些示例来看看效果，然后再深入代码。[demo-main.cc](demo-main.cc) 包含多个测试程序。通过命令行参数你可以选择面板类型（16x32 或 32x32）、级联数量和并行路数。详细参数说明请参见[主 README 的参数章节](../README_zh.md#命令行参数)。

```
$ make
$ sudo ./demo
usage: ./demo <options> -D <demo-nr> [optional parameter]
Options:
        -D <demo-nr>              : 必须指定
        --led-gpio-mapping=<name> : GPIO 映射名称。默认 "regular"
        --led-rows=<rows>         : 面板行数。通常为 8, 16, 32 或 64。默认: 32。
        --led-cols=<cols>         : 面板列数。通常为 32 或 64。默认: 32。
        --led-chain=<chained>     : 级联面板数量。默认: 1。
        --led-parallel=<parallel> : 并行链数量，范围 1..3。默认: 1。
        --led-multiplexing=<0..17> : 多路复用类型
        --led-pixel-mapper        : 像素映射器
        --led-pwm-bits=<1..11>    : PWM 比特数。默认: 11。
        --led-brightness=<percent>: 亮度百分比。默认: 100。
        --led-scan-mode=<0..1>    : 0 = 逐行扫描; 1 = 隔行扫描。默认: 0。
        --led-row-addr-type=<0..4>: 行寻址类型。默认: 0。
        --led-show-refresh        : 显示刷新率。
        --led-limit-refresh=<Hz>  : 限制刷新率。0=不限制。默认: 0。
        --led-inverse             : 反转颜色。
        --led-rgb-sequence        : RGB 顺序调换。默认: "RGB"
        --led-pwm-lsb-nanoseconds : LSB PWM 纳秒数。默认: 130
        --led-pwm-dither-bits=<0..2> : 低位时间抖动。默认: 0
        --led-no-hardware-pulse   : 禁用硬件脉冲生成。
        --led-panel-type=<name>   : 特殊面板初始化。支持: 'FM6126A', 'FM6127'
        --led-slowdown-gpio=<0..4>: GPIO 降速。默认: 1。
        --led-daemon              : 以守护进程运行。
        --led-no-drop-privs       : 初始化后不降低权限。
Demos, 通过 -D 选择:
        0  - 旋转方块
        1  - 向前滚动图片 (-m <scroll-ms>)
        2  - 向后滚动图片 (-m <scroll-ms>)
        3  - 测试图片：方块
        4  - 脉冲颜色
        5  - 灰度块
        6  - 阿贝尔沙堆模型 (-m <time-step-ms>)
        7  - 康威生命游戏 (-m <time-step-ms>)
        8  - 兰顿蚂蚁 (-m <time-step-ms>)
        9  - 音量条 (-m <time-step-ms>)
        10 - 颜色演化 (-m <time-step-ms>)
        11 - 亮度脉冲生成器
Example:
        ./demo -D 1 runtext.ppm
```

运行 Demo 需要 root 权限以访问 GPIO 引脚；硬件初始化完成后程序会自动降低权限。

Demo 1 的示例效果——需要一张 32 像素高的 ppm 图片，会无限水平滚动：

```
$ sudo ./demo -D 1 runtext.ppm
```

[![Runtext][run-vid]](http://youtu.be/OJvEWyvO4ro)

## 其他示例

以下示例可以作为你探索 API 的起点。在 examples-api-use 目录下直接 `make` 即可全部编译。

- [minimal-example](./minimal-example.cc)：入门首选，最小的 C++ 示例。
- [image-example](./image-example.cc)：如何显示图片（需安装 GraphicsMagick 库）。
- [text-example](./text-example.cc)：从 stdin 读取文字并显示。
- [scrolling-text-example](./scrolling-text-example.cc)：滚动显示命令行传入的文字。
- [clock](./clock.cc)：显示时钟，支持自定义日期格式，可单行或多行。
- [input-example](./input-example.cc)：如何使用 LED 矩阵同时读取空闲 GPIO 引脚输入（适合交互项目）。
- [ledcat](./ledcat.cc)：兼容 LED-cat 协议，从 stdin 读取像素。
- [pixel-mover](./pixel-mover.cc)：在屏幕上显示单个像素并在终端上显示期望位置。适合测试面板、探索新的多路复用映射。支持键盘 W/S/A/D 移动像素。

## 使用 API

本代码可以独立作为库用于你自己的项目。头文件在 `include/`，库文件编译在 `lib/`。支持 C++ 原生接口和 C 接口，还有 [Python](../bindings/python) 和 [C#](../bindings/c%23) 绑定。

## 入门

核心入口是 [led-matrix.h](../include/led-matrix.h)。

通常使用 `RGBMatrix::CreateFromFlags()` 工厂方法创建 RGBMatrix 实例：

```C++
#include "led-matrix.h"

using rgb_matrix::RGBMatrix;

int main(int argc, char **argv) {
  // 设置默认选项
  RGBMatrix::Options my_defaults;
  my_defaults.hardware_mapping = "regular";
  my_defaults.chain_length = 3;
  my_defaults.show_refresh_rate = true;
  rgb_matrix::RuntimeOptions runtime_defaults;
  runtime_defaults.drop_privileges = 1;
  RGBMatrix *matrix = RGBMatrix::CreateFromFlags(&argc, &argv,
                                                 &my_defaults,
                                                 &runtime_defaults);
  if (matrix == NULL) {
    PrintMatrixFlags(stderr, my_defaults, runtime_defaults);
    return 1;
  }

  // matrix->ApplyPixelMapper(...);  // 可选

  // 处理你自己的命令行参数

  //  .. 现在使用 matrix

  delete matrix;   // 结束时务必删除以关闭 LED
}
```

`RGBMatrix` 本质上是一个画布（Canvas），提供 `SetPixel()`、`Fill()`、`Clear()` 等基本功能。如果需要更丰富的功能，可以查看 [graphics.h](../include/graphics.h) 提供的函数。

如果你要做动画，建议使用双缓冲：通过 `CreateFrameCanvas()` 创建离屏画布，然后使用 `SwapOnVSync()` 原子性切换内容。

推荐从 [minimal-example.cc](./minimal-example.cc) 开始。

### 显示文字

如果你对绘制文字和 graphics.h 中的字体绘制函数感兴趣，参考 [text-example](./text-example.cc)：

```
sudo ./text-example -f ../fonts/8x13.bdf
hello
```

### 显示时钟

```
sudo ./clock -f ../fonts/7x13.bdf --led-chain=2 -d "%A" -d "%H:%M:%S"
```

字体文件为可读可编辑的 `*.bdf` 格式。[../fonts/](../fonts) 目录提供了一些公共领域字体。如果你需要自建字体，可以使用字体编辑器或 [otf2bdf] 工具从 TrueType 字体生成：

```bash
otf2bdf -v -o myfont.bdf -r 72 -p 30 /path/to/font-Bold.ttf
```

## 集成到自己的项目

你可以通过 git submodule 方式引入本库：

```
git submodule add https://github.com/hzeller/rpi-rgb-led-matrix.git matrix
```

这会将仓库检出到 `matrix/` 子目录。库文件位于 `matrix/lib`，在顶层 Makefile 中做如下设置：

```
RGB_LIB_DISTRIBUTION=matrix
RGB_INCDIR=$(RGB_LIB_DISTRIBUTION)/include
RGB_LIBDIR=$(RGB_LIB_DISTRIBUTION)/lib
RGB_LIBRARY_NAME=rgbmatrix
RGB_LIBRARY=$(RGB_LIBDIR)/lib$(RGB_LIBRARY_NAME).a
LDFLAGS+=-L$(RGB_LIBDIR) -l$(RGB_LIBRARY_NAME) -lrt -lm -lpthread
```

添加子模块中的库编译目标：

```
# (注意：前面必须是 TAB 字符)
$(RGB_LIBRARY):
	$(MAKE) -C $(RGB_LIBDIR)
```

最终二进制文件依赖你的目标文件和 `$(RGB_LIBRARY)`：

```
my-binary : $(OBJECTS) $(RGB_LIBRARY)
	$(CXX) $(CXXFLAGS) $(OBJECTS) -o $@ $(LDFLAGS)
```

注意：确保编译时加上 `-O3` 优化。所有类型都在 `rgb_matrix` 命名空间中。

## 坐标重映射

你可以选择与物理接线不同的逻辑布局。通过 `--led-pixel-mapper` 参数或编程方式进行像素重映射。

### 标准映射器

#### U-mapper（U 形排列）

假设 4 块 32x32 面板组成一条链（128x32），你希望将它们摆成 U 形以形成 64x64 的正方形显示：

```
链连接顺序（从 LED 面看）：
    [<][<][<][<] }--- 树莓派接口

U 形排列：
    [<][<] }----- 树莓派接口
    [>][>]
```

使用 `--led-pixel-mapper=U-mapper`：

```
./demo --led-chain=4 --led-pixel-mapper="U-mapper"
```

#### V-mapper / V-mapper:Z（垂直排列）

默认链是水平排列，V-mapper 可以让它垂直堆叠。V-mapper:Z 是蛇形走线方式，每隔一块面板翻转一次，可以减少线缆长度。

#### Rotate（旋转）

将画面旋转指定角度：

```
./demo --led-pixel-mapper="Rotate:90"
```

#### Mirror（镜像）

水平或垂直镜像：

```
./demo --led-pixel-mapper="Mirror:H"
```

#### 组合使用映射器

多个映射器以分号分隔，按顺序应用：

```
./demo --led-chain=8 --led-parallel=3 --led-pixel-mapper="U-mapper;Rotate:90"
```

### 编程方式设置

```
options.pixel_mapper_config = "Rotate:90";
```

### 编写自定义映射器

你可以实现 [PixelMapper](../include/pixel-mapper.h) 接口来自定义任意像素排列方式。注册后即可在命令行中使用：

```
RegisterPixelMapper(new MyOwnPixelMapper());
RGBMatrix *matrix = RGBMatrix::CreateFromFlags(...);
```

#### 多路复用映射器

对于像素排列非直观的户外面板，可以在 [multiplex-mappers.cc](../lib/multiplex-mappers.cc) 中实现自定义 `MultiplexMapperBase` 子类，并注册到 `CreateMultiplexMapperList()` 函数中，之后即可通过 `--led-multiplexing=` 使用。

[run-vid]: ../img/running-vid.jpg
[otf2bdf]: https://github.com/jirutka/otf2bdf
