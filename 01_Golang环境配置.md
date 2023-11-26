### 1. windows安装Go编译器
---

在Windows系统上安装Go编译器需要以下步骤：

1. 访问Go官方网站：https://go.dev/dl/
1. 在页面上找到适合你的操作系统的下载链接，并点击下载。选择与你的系统架构（32位或64位）对应的安装包。例如，对于64位的Windows系统，你需要下载一个文件名以"windows-amd64"结尾的安装包。
1. 下载完成后，打开下载的安装包（.msi文件），双击运行。
1. 弹出的安装向导将引导你完成安装过程。点击"Next"（下一步）继续。
1. 阅读许可协议并接受，然后点击"Next"（下一步）。
1. 选择安装位置。默认情况下，Go将安装在"C:\Go"目录下，你可以选择其他位置，但最好不要使用带有空格或特殊字符的路径名。点击"Next"（下一步）。
1. 设置你的环境变量。勾选"Add Go to the PATH environment variable"（将Go添加到环境变量中）选项，这样你就可以在命令行中直接访问Go。点击"Next"（下一步）。
1. 确认安装设置，并点击"Install"（安装）开始安装。
1. 安装完成后，点击"Finish"（完成）退出安装向导。
1. 完成以上步骤后，你已经成功安装了Go编译器。你可以打开命令提示符或PowerShell窗口，并输入"go version"命令来验证安装是否成功。如果成功，你将看到Go的版本信息。现在你可以使用Go编写和运行程序了。

### 2. 程序Hello world！
---


使用Go编写一个简单的Hello World程序非常简单。按照以下步骤进行：

* 打开文本编辑器，创建一个新的文件，并将其命名为hello.go（文件扩展名必须为.go）。

* 在hello.go文件中输入以下代码：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}

```

* 保存文件为hello.go。

* 打开命令提示符或PowerShell窗口，并导航到保存了hello.go文件的目录。

* 在命令提示符或PowerShell窗口中，输入以下命令来编译和运行程序：

```
go run hello.go
```

如果一切顺利，你将在命令提示符或PowerShell窗口中看到输出：Hello, World!
恭喜！你已经成功用Go编写并运行了一个Hello World程序。如有任何其他问题，请随时向我提问。










