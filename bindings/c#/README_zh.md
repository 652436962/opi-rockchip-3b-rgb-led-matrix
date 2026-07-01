# RGB Matrix 库的 C# 绑定

## 构建

构建 C# 封装需要先安装 **.NET SDK**。

### 安装 .NET SDK

多数情况下 `sudo apt install dotnet6` 即可。对于较老的发行版，请参考[官方文档](https://learn.microsoft.com/dotnet/core/install/linux)。

然后在 `bindings/c#` 目录下执行：

```bash
dotnet build
```

运行示例程序：

```bash
sudo dotnet run
```

示例程序位于 `c#/examples/` 下的各个子目录中。
