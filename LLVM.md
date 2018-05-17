[获取LLVM的源码](https://opensource.apple.com/tarballs/clang/clang-800.0.42.1.tar.gz)

其中LLVM主要的子项目包括：

| 名称 | 描述 |  
| :------------ |:---------------:|
| LLVM Core | 包含一个现在的源代码/目标设备无关的优化器，一集一个针对很多主流(甚至于一些非主流)的CPU的汇编代码生成支持。包含一个现在的源代码/目标设备无关的优化器，一集一个针对很多主流(甚至于一些非主流)的CPU的汇编代码生成支持。
| Clang | 一个C/C++/Objective-C编译器，致力于提供令人惊讶的快速编译，极其有用的错误和警告信息，提供一个可用于构建很棒的源代码级别的工具。
| dragonegg | gcc插件，可将GCC的优化和代码生成器替换为LLVM的相应工具。
| LLDB | 基于LLVM提供的库和Clang构建的优秀的本地调试器。
| libc++、libc++ ABI | 符合标准的，高性能的C++标准库实现，以及对C++11的完整支持。
| compiler-rt | 针对"__fixunsdfdi"和其他目标机器上没有一个核心IR(intermediate representation)对应的短原生指令序列时，提供高度调优过的底层代码生成支持。
| OpenMP | Clang中对多平台并行编程的runtime支持。
| vmkit | 基于LLVM的Java和.NET虚拟机实现
| polly | 支持高级别的循环和数据本地化优化支持的LLVM框架。
| libclc | OpenCL(开放运算语言)标准库的实现。
| klee | 基于LLVM编译基础设施的符号化虚拟机。
| SAFECode | 内存安全的C/C++编译器。
| lld |	clang/llvm内置的链接器。
	
下载源码完成后解压目录，接下来就是要做编译LLVM的工作了。首先来对这些源码生成一个Xcode工程，源码项目的编译是由cmake管理，安装[cmake](https://cmake.org/cmake-tutorial/)：

```
解压：tar xvf cmake-2.8.8.tar.gz
进入解压目录：cd cmake-2.8.8
./bootstrap
make
make install
```

一个已经安装了的CMake也可以用于编译新版本的CMake：
```
cmake .
make
make install
```
注：make install 一步是可选的，CMake 可以在编译目录下运行。


						
