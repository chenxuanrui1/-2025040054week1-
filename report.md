# C++程序设计Week1实验报告（环境搭建与 Hello World）

## 一、实验目的

1. 熟悉 Ubuntu 系统下 C++ 开发环境的搭建流程。
2. 掌握在 VSCode 中编写、编译、运行 C++ 代码的基本方法。
3. 理解 Linux 终端下 g++ 编译命令与程序运行机制。
4. 成功运行第一个 C++ 程序 Hello World，完成入门编程训练。

## 二、实验环境

- 操作系统：Ubuntu 20.04.6 LTS（focal）
- 代码编辑器：Visual Studio Code（VSCode）
- 编译工具：g++ 9.4.0
- 运行终端：VSCode 内置终端
- 代码托管：GitHub

![系统信息截图](screenshots/02_system_info.png)

## 三、实验内容与步骤

### 1. 安装 C++ 编译环境

Ubuntu 系统默认没有安装 C++ 编译器，因此首先通过终端安装 build-essential 编译工具包，包含 gcc、g++、标准库、编译依赖等所有开发必备组件。

执行安装命令：

```
sudo apt install build-essential
```

安装完成后，通过指令验证编译器是否安装成功：

```
g++ --version
```

终端正常输出版本号 `g++ 9.4.0`，说明编译环境搭建成功（验证过程见第 4 节截图）。

### 2. VSCode 配置 C++ 开发插件

打开 VSCode，在扩展商店安装微软官方 **C/C++** 插件，实现代码高亮、语法检测、代码提示、文件识别等功能，为后续编程开发提供编辑器支持。

### 3. 创建实验目录与源代码文件

在桌面新建文件夹 `week1`，使用 VSCode 打开该文件夹，新建源代码文件 `hello.cpp`，编写标准 C++ 入门代码：

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello World" << endl;
    return 0;
}
```

### 4. 终端编译 C++ 程序

进入文件所在目录，使用 g++ 编译命令对源代码进行编译，生成可执行程序：

```
g++ hello.cpp -o hello
```

编译过程无报错、无红字提示，代表代码语法正确、编译成功，目录下生成可执行文件 hello。

![编译与运行截图](screenshots/04_cpp_hello_world.png)

### 5. 运行程序

在 Ubuntu 终端中运行编译生成的程序：

```
./hello
```

终端成功输出运行结果：`Hello World`。

### 6. 使用 git 提交到 GitHub

在 `week1` 目录下初始化仓库，把源码、报告与截图提交并推送到 GitHub：

```bash
git init -b main
git add -A
git commit -m "week1: C++ env setup and Hello World report"
git remote add origin git@github.com:chenxuanrui1/-2025040054week1-.git
git push -u origin main
```

提交后仓库地址：<https://github.com/chenxuanrui1/-2025040054week1->

其中编译产物 `hello`、`hello.exe` 等已通过 `.gitignore` 排除，仓库中只保留源代码、实验报告与截图。

## 四、实验原理

1. **g++编译原理**：g++ 是 GNU 推出的 C++ 编译器，能够将人类编写的高级语言源代码，翻译为计算机可识别的二进制可执行文件。
2. **Linux运行规则**：Linux 系统没有 exe 后缀概念，运行当前目录程序必须加 `./`，代表调用当前路径下的可执行文件。
3. **程序结构原理**：`#include <iostream>` 为输入输出流头文件，负责控制台打印功能；`main()` 是程序唯一入口函数，程序从该函数开始执行。

## 五、实验结果

本次实验顺利完成 **Ubuntu 环境搭建、VSCode 配置、代码编写、终端编译与运行** 全部流程。
程序最终输出结果：

```
Hello World
```

程序运行正常，无语法错误、编译错误、运行异常，实验任务全部完成。

## 六、实验总结与心得

通过本次 Week1 实验，我从零完成了 Linux 平台下的 C++ 开发环境搭建，掌握了 g++ 编译器的安装与验证方法，熟悉了 VSCode 的基础使用。

同时我掌握了 Linux 终端编译运行 C++ 程序的核心命令，理解了 Windows 与 Linux 编译运行的区别，明白了 C++ 程序的基础语法结构与执行逻辑。

本次实验让我初步建立起 C++ 编程思维，熟悉了编程实验的完整流程，为后续循环、判断、函数、数组等进阶内容的学习打下了扎实基础。
