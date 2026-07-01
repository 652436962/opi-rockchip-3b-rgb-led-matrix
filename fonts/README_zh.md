# 提供的字体

这些是 BDF 格式的位图字体，多种字体工具均可创建。因为是位图字体，在 LED 显示器这种极低分辨率屏幕上也能保持良好效果。

本目录下的字体（除 tom-thumb.bdf 外）均为公共领域字体，帮助你快速上手 API 中的字体功能或 `utils/` 目录下的文字工具。

Tom-Thumb.bdf 采用 [MIT 许可证](http://vt100.tarunz.org/LICENSE)，由 [@robey](http://twitter.com/robey) 创建，原发布地址为 https://robey.lag.net/2010/01/23/tiny-monospace-font.html。

texgyre-27.bdf 字体使用 [otf2bdf] 工具从 TeX Gyre 字体生成：
```
otf2bdf -v -o texgyre-27.bdf -r 72 -p 27 texgyreadventor-regular.otf
```

## 创建自己的字体

字体文件是易读可编辑的 `*.bdf` 格式，不过除非你喜欢以十六进制读写像素，直接生成会更方便。

你可以使用任何字体编辑器生成 BDF 字体，或者用 [otf2bdf] 工具从其他格式转换。

从 TrueType 字体创建 30 像素高的 BDF 字体示例：

```bash
otf2bdf -v -o myfont.bdf -r 72 -p 30 /path/to/font-Bold.ttf
```

## 获取 otf2bdf

安装非常简单：

```
sudo apt-get install otf2bdf
```

## 编译 otf2bdf

如果想要从源码编译 otf2bdf，你可能注意到它的 configure 脚本使用了一种旧方式来获取 freetype 配置。由于该项目已成熟且不太活跃，可以先打个补丁：

```
sudo apt-get install -y libfreetype6-dev pkg-config autoconf
git clone https://github.com/jirutka/otf2bdf.git
cd otf2bdf
patch -p1 <<"EOF"
--- a/configure.in
+++ b/configure.in
@@ -5,8 +5,8 @@ AC_INIT(otf2bdf.c)
 AC_PROG_CC

 OLDLIBS=$LIBS
-LIBS="$LIBS `freetype-config --libs`"
-CPPFLAGS="$CPPFLAGS `freetype-config --cflags`"
+LIBS="$LIBS `pkg-config freetype2 --libs`"
+CPPFLAGS="$CPPFLAGS `pkg-config freetype2 --cflags`"
 AC_CHECK_LIB(freetype, FT_Init_FreeType, LIBS="$LIBS -lfreetype",[
              AC_MSG_ERROR([Can't find Freetype library! Compile FreeType first.])])
 AC_SUBST(LIBS)
EOF

autoconf       # 重新生成 configure 脚本
./configure    # 运行 configure
make           # 编译
sudo make install   # 安装
```

[otf2bdf]: https://github.com/jirutka/otf2bdf
