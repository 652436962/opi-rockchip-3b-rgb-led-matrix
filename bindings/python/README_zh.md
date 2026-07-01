# RGB Matrix 库的 Python 绑定

## 构建

如果你的接线方式与默认不同，可以先编辑 [../../lib/Makefile](../../lib/Makefile#L26) 来指定硬件映射。

在项目根目录下执行以下命令：

### Python 3

```shell
sudo apt-get update && sudo apt-get install python3-dev python3-pillow -y
make build-python PYTHON=$(command -v python3)
sudo make install-python PYTHON=$(command -v python3)
```

### Python 2

```shell
sudo apt-get update && sudo apt-get install python2.7-dev python-pillow -y
make build-python
sudo make install-python
```

### PyPy

Cython 绑定到 PyPy 基本能用，但非常慢（比普通 Python 慢 20 倍，比 C++ 慢 160 倍），不推荐使用。

## 性能

脚本的便利性是有代价的：Python 自然比 C++ 慢。以下是循环调用 `SetPixel()` 的大致数据：

- 在 Pi 2/Pi 3 上，Python 的速度大约是 C++ 的 1/8（约 0.43M 像素/秒 vs 3.5M 像素/秒）。
- 在 Pi 1/Pi Zero 上差距更大，约 1/24。
- Python3 比 Python2.7 稍慢。
- 好消息是这是函数调用开销导致的。如果使用 `SetImage()` 批量设置像素，速度会大幅提升，因为内部使用原生方式拷贝像素。

在 Pi 1 上，约 0.015M 像素/秒意味着 32x32 矩阵最多约 15fps。级联 5 块则只有约 3fps。
在 Orange Pi 3B（4 核 Cortex-A55）上，Python 性能会有显著提升，但对于密集像素更新的场景，建议使用 `SetImage()` 或 `SwapOnVSync()` 方法。

## 使用方法

发挥 RGBMatrix 的全部性能需要 root 权限，因此所有 Python 脚本都应使用 `sudo` 运行。

示例程序在 [samples/](./samples) 目录中。所有示例使用 [samplebase.py](./samples/samplebase.py) 提供命令行解析等基础功能。所有示例都接受 `--led-rows`、`--led-chain` 等参数。

```bash
cd samples
sudo ./runtext.py --led-chain=4
```

使用不同的引脚映射（无需重新编译）：

```bash
sudo ./runtext.py --led-gpio-mapping=regular
```

### 完整图片查看器示例

```python
#!/usr/bin/env python
import time
import sys

from rgbmatrix import RGBMatrix, RGBMatrixOptions
from PIL import Image

if len(sys.argv) < 2:
    sys.exit("Require an image argument")
else:
    image_file = sys.argv[1]

image = Image.open(image_file)

# 矩阵配置
options = RGBMatrixOptions()
options.rows = 32
options.chain_length = 1
options.parallel = 1
options.hardware_mapping = 'regular'

matrix = RGBMatrix(options=options)

# 将图片适配到屏幕大小
image.thumbnail((matrix.width, matrix.height), Image.ANTIALIAS)

matrix.SetImage(image.convert('RGB'))

try:
    print("Press CTRL-C to stop.")
    while True:
        time.sleep(100)
except KeyboardInterrupt:
    sys.exit(0)
```

## API 参考

Python 绑定的完整 API 定义在 [rgbmatrix/core.pyx](rgbmatrix/core.pyx)（RGBMatrix、FrameCanvas、RGBMatrixOptions）和 [rgbmatrix/graphics.pyx](rgbmatrix/graphics.pyx)（图形绘制）。底层实现文档参见 [../../include](../../include) 目录。

### 权限说明

以 `root` 身份运行时需要注意：出于安全考虑，初始化 RGBMatrix 后默认会将用户从 `root` 切换为 `daemon`。这意味着初始化前能够执行的文件操作，初始化后可能无法执行。可以通过设置 `drop_privileges=False` 禁用此行为，但会降低安全性。
