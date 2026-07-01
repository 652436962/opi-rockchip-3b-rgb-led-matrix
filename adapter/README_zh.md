# Orange Pi 连接 Hub75 RGB 矩阵的 PCB 适配板

手工接线比较繁琐，这里提供了一些 PCB 适配板，配合本库代码使用可以简化接线。

- [Passive-3](./passive-3)：支持三路并行链，直连 40pin GPIO 的树莓派。简单但建议使用下面有缓冲的方案。
- [Active-3](./active-3)：支持三路并行链，带有源缓冲和 3.3V → 5V 电平转换，可靠性最佳。需要 SMD 焊接。
- [Passive-RPi1](./passive-rpi1)：适配 26pin GPIO 的树莓派 1 代，连接单块面板。

> **注意**：Orange Pi 3B 当前仅支持单链输出。如果你需要电平转换，推荐使用 [Active-3](./active-3) 适配板。

![三块面板连接][three-panels]

[three-panels]: ../img/three-parallel-panels-soic.jpg
