# Google C++ 代码风格指南（C++11 中文版）

[阅读中文指南（Markdown）](cppguide.md) · [HTML 版](cppguide.html) · [英文原文](https://github.com/google/styleguide/blob/c89900f7211ba6c36f7f0ef451f1aee625dbfe5c/cppguide.html)

大型开源项目通常都有自己的代码风格指南。统一的风格能让庞大的代码库更容易理解。
这里的“风格”既包括如何给变量命名、如何排版，也包括何时使用全局变量、是否允许使用异常等约定。

本分支译自 [google/styleguide](https://github.com/google/styleguide) 于 2019 年 9 月 4 日的
[`c89900f`](https://github.com/google/styleguide/commit/c89900f7211ba6c36f7f0ef451f1aee625dbfe5c)。
这是指南改用 C++17 前的最后一版，目标标准为 **C++11**。
译文保留了原文的 C++ 关键字、示例代码和代码注释。

## 阅读指南

在仓库中可直接阅读 [cppguide.md](cppguide.md)。下载到本地后，也可以用浏览器打开
[cppguide.html](cppguide.html)。请保留同级的 `include/` 目录，网页会从中加载样式、目录脚本和链接图标。
旧入口 [cppguide.xml](cppguide.xml) 会自动跳转到 HTML 版。

常用章节包括[头文件](cppguide.md#Header_Files)、[类](cppguide.md#Classes)、
[函数](cppguide.md#Functions)、[命名](cppguide.md#Naming)、
[注释](cppguide.md#Comments)和[代码格式](cppguide.md#Formatting)。

## 配套工具

- [cpplint](cpplint/README) 用于自动检查 C++ 代码中的风格问题。
- [google-c-style.el](google-c-style.el) 提供 Emacs 的 Google 风格配置。
- [eclipse-cpp-google-style.xml](eclipse-cpp-google-style.xml) 提供 Eclipse 的 C++ 格式化配置。

## 许可

Google 的风格指南及本中文译文采用
[知识共享署名 3.0 许可协议（CC BY 3.0）](https://creativecommons.org/licenses/by/3.0/)。
欢迎在注明出处的前提下分享。cpplint 的版权与许可条款见 [cpplint/README](cpplint/README)。
