# 工具程序

本目录包含一些实用的现成工具，无需编写代码即可使用。

每个工具除了自身的特定参数外，都支持 LED 矩阵的标准参数（如 `--led-rows`、`--led-chain` 等）。标准参数的详细说明参见[主 README](../README_zh.md#命令行参数)。

<details><summary>展开：所有工具通用的标准 LED 矩阵参数</summary>

```
--led-gpio-mapping=<name> : GPIO 映射名称。默认 "regular"
--led-rows=<rows>         : 面板行数。默认: 32。
--led-cols=<cols>         : 面板列数。默认: 32。
--led-chain=<chained>     : 级联面板数量。默认: 1。
--led-parallel=<parallel> : 并行链数量。默认: 1。
--led-multiplexing=<0..11> : 多路复用类型。默认: 0。
--led-pixel-mapper        : 像素映射器。
--led-pwm-bits=<1..11>    : PWM 比特数。默认: 11。
--led-brightness=<percent>: 亮度百分比。默认: 100。
--led-scan-mode=<0..1>    : 0 = 逐行; 1 = 隔行。默认: 0。
--led-row-addr-type=<0..4>: 行寻址类型。默认: 0。
--led-show-refresh        : 显示刷新率。
--led-inverse             : 反转颜色。
--led-rgb-sequence        : RGB 顺序调换。默认: "RGB"
--led-pwm-lsb-nanoseconds : LSB PWM 纳秒数。默认: 130
--led-pwm-dither-bits=<0..2> : 低位时间抖动。默认: 0
--led-no-hardware-pulse   : 禁用硬件脉冲生成。
--led-panel-type=<name>   : 特殊面板初始化。支持: 'FM6126A'
--led-slowdown-gpio=<0..4>: GPIO 降速。默认: 1。
--led-daemon              : 以守护进程运行。
--led-no-drop-privs       : 初始化后不降低权限。
--led-drop-priv-user      : 降低权限到该用户。默认: 'daemon'
--led-drop-priv-group     : 降低权限到该用户组。默认: 'daemon'
```
</details>

## 图片查看器

支持所有常见图片格式，包括 GIF 动画。

可以将图片或动画预先处理成 "流文件（stream）"，之后可以极快加载（以磁盘空间换取速度和更少的内存占用）。对大面板和多帧动画尤为有用。参见下文 `-O` 示例。

### 编译

需要先安装 GraphicsMagick：

```
sudo apt-get update
sudo apt-get install libgraphicsmagick++-dev libwebp-dev -y
make led-image-viewer
```

### 用法

```
usage: ./led-image-viewer [options] <image> [option] [<image> ...]
Options:
        -O<streamfile>            : 输出到流文件而非矩阵（无需 root）。
        -C                        : 居中显示图片。

以下选项影响其后出现的图片：
        -w<seconds>               : 静态图片显示时长，单位秒（默认: 1.5）。
        -t<seconds>               : 动画持续时长。
        -l<loop-count>            : 动画循环次数。
        -D<animation-delay-ms>    : 覆盖动画帧间隔（毫秒）。-1 使用默认值。
        -V<vsync-multiple>        : 仅在刷新率倍数时切换帧（配合 --led-limit-refresh 使用）。

多图片显示选项：
        -f                        : 无限循环播放文件列表。
        -s                        : 随机（shuffle）播放。

切换间隔：静态图片用 -w，动画用 -t/-l
```

### 示例

```bash
sudo ./led-image-viewer some-image.jpg       # 显示一张图片
sudo ./led-image-viewer animated.gif         # 显示 GIF 动画
sudo ./led-image-viewer -t5 animated.gif     # 显示 GIF 动画 5 秒
sudo ./led-image-viewer -l2 animated.gif     # GIF 动画播放 2 遍
sudo ./led-image-viewer -D16 animated.gif    # GIF 动画，16ms 帧间隔

# 稳定帧率（先 --led-show-refresh 确定刷新率，然后用 --led-limit-refresh 固定）
sudo ./led-image-viewer --led-limit-refresh=200 -D0 -V10 animated.gif

sudo ./led-image-viewer    -w3 foo.jpg bar.png    # 两张图片各显示 3 秒
sudo ./led-image-viewer -f -w3 foo.jpg bar.png    # 无限循环
sudo ./led-image-viewer -f -w3 *.png *.jpg        # 通配符循环
sudo ./led-image-viewer -f -s *.png               # 随机循环

# 创建预处理流文件（无需 root，但需要指定所有矩阵参数）：
./led-image-viewer --led-rows=32 --led-chain=4 --led-parallel=3 -w0.016667 *.png -Oanimation-out.stream

# 播放流文件：
sudo ./led-image-viewer --led-rows=32 --led-chain=4 --led-parallel=3 animation-out.stream
```

## 文字滚动器

在 LED 矩阵上显示滚动文字。

### 编译

```
make text-scroller
```

### 用法

```
usage: ./text-scroller [options] <text>
Options:
        -f <font-file>    : BDF 字体文件路径。
        -i <textfile>     : 从文件读取文字（支持文件内容变化时自动更新）。
        -s <speed>        : 滚动速度（每秒字符数）。正数右到左，负数左到右，0 不滚动。
        -l <loop-count>   : 循环次数。-1 无限（默认）。
        -b <on>,<off>     : 闪烁效果，亮和灭的像素数。
        -x <x-origin>     : X 方向偏移（默认: 0）
        -y <y-origin>     : Y 方向偏移（默认: 0）
        -t <track-spacing>: 字符间距（默认: 0）
        -C <r,g,b>        : 文字颜色。默认 255,255,255（白色）
        -B <r,g,b>        : 背景颜色。默认 0,0,0（黑色）
        -O <r,g,b>        : 描边颜色，用于增加对比度。
```

需要指定一个 BDF 字体文件。[../fonts](../fonts) 目录提供了一些字体。

### 示例

```bash
# 显示 "Hello World"
sudo ./text-scroller -f ../fonts/9x18.bdf "Hello World ♥"

# 从文件读取文字（文件变化时自动更新）
echo "Hello world" > input.txt
sudo ./text-scroller -f ../fonts/9x18.bdf -i input.txt

# 红色文字，4 块级联面板
sudo ./text-scroller -f ../fonts/9x18.bdf -C255,0,0 --led-chain=4 "Hello World ♥"

# 加速滚动，每秒约 20 个字符
sudo ./text-scroller -f ../fonts/9x18.bdf -C255,0,0 --led-chain=4 -s20 "The quick brown fox jumps over the lazy dog"

# 零速度，静止显示
sudo ./text-scroller -f ../fonts/9x18.bdf -C255,0,0 --led-chain=4 -s0 "No Scroll"

# 调整位置：右移 15 像素，下移 5 像素
sudo ./text-scroller -f ../fonts/9x18.bdf -C255,0,0 --led-chain=4 -s0 -x15 -y5 "Shifted"

# 蓝色背景红色文字，深蓝描边增加对比度
sudo ./text-scroller -f ../fonts/9x18.bdf -B0,0,255 -O0,0,100 -C255,0,0 --led-chain=4 "Contrast outline"

# 大字体
sudo ./text-scroller -f ../fonts/texgyre-27.bdf --led-chain=4 -y-11 "Large Font"
```

## 视频播放器

在 RGB 矩阵上播放常见视频格式（仅有画面，无声音）。

目前使用软件解码，CPU 密集，在较慢的开发板上可能出现不流畅或闪烁。建议：

- 预处理成流文件后用 `led-image-viewer` 播放（质量最好）。
- 直接播放时使用 `-T` 增加解码线程（`-T2` 或 `-T3`）。
- 先将视频转码为面板的目标分辨率。
- 使用 `-V` 与刷新率同步。
- 也可以在网络上另一台电脑上用 VLC 通过 [flaschen-taschen] 协议串流到开发板。

### 编译

```
sudo apt-get update
sudo apt-get install pkg-config libavcodec-dev libavformat-dev libswscale-dev
make video-viewer
```

### 用法

```
usage: ./video-viewer [options] <video> [<video>...]
Options:
        -F                 : 全屏（无黑边，可能影响宽高比）
        -O<streamfile>     : 输出到流文件（无需 root）
        -s <count>         : 跳过开头指定帧数
        -c <count>         : 仅显示指定帧数（不含跳过的）
        -V<vsync-multiple> : 播放帧率为矩阵刷新率的整数分之一
        -T <threads>       : 解码线程数（默认 1，最大 4）
        -v                 : 详细模式，打印视频信息
        -f                 : 无限循环
```

### 示例

```bash
# 直接播放视频
sudo ./video-viewer --led-chain=4 --led-parallel=3 -T2 myvideo.webm

# 同步刷新率播放（假设面板刷新率 200Hz，视频 25fps，200/25=8）
sudo ./video-viewer --led-chain=4 --led-parallel=3 --led-limit-refresh=200 -V8 myvideo.webm
```

### 预处理流文件

```bash
# 步骤 1：预处理（无需 root，可在更快的 PC 上执行）
./video-viewer --led-chain=5 --led-parallel=3 -T4 myvideo.mp4 -O/tmp/vid.stream

# 步骤 2：播放流文件（需要与预处理时相同的参数）
sudo ./led-image-viewer --led-chain=5 --led-parallel=3 /tmp/vid.stream
```

[youtube-dl]: https://youtube-dl.org/
[flaschen-taschen]: https://github.com/hzeller/flaschen-taschen/tree/master/server#rgb-matrix-panel-display
[vlc]: https://www.videolan.org/vlc
