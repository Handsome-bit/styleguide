# Google 代码风格指南

每个大型开源项目都有自己的风格指南，规定如何为该项目编写代码。这些约定有时带有一定的主观性。大型代码库里的代码如果风格一致，读起来就容易得多。

“风格”涵盖的范围很广，从“变量名采用 camelCase”到“禁止使用全局变量”和“禁止使用异常”都在其中。本项目（[google/styleguide](https://github.com/google/styleguide)）汇集了 Google 编写代码时遵循的各份风格指南。如果你正在修改一个由 Google 发起的项目，项目维护者可能会请你到这里查阅适用的指南。

*   [Angular 风格指南][angular]
*   [Common Lisp 风格指南][cl]
*   [C++ 风格指南][cpp]
*   [C# 风格指南][csharp]
*   [Effective Dart][dart]
*   [Go 风格指南][go]
*   [Haskell 风格指南][haskell]
*   [HTML/CSS 风格指南][htmlcss]
*   [JavaScript 风格指南][js]
*   [Java 风格指南][java]
*   [JSON 风格指南][json]
*   [Kotlin 风格指南][kotlin]
*   [Markdown 风格指南][markdown]
*   [Objective-C 风格指南][objc]
*   [Python 风格指南][py]
*   [R 风格指南][r]
*   [Rust 风格指南][rust]
*   [Shell 风格指南][sh]
*   [Swift 风格指南][swift]
*   [TCL/TK 风格指南][tcltk]
*   [TypeScript 风格指南][ts]
*   [Verilog 风格指南][verilog]
*   [Vim script 风格指南][vim]
*   [XML 文档格式风格指南][xml]

## 源代码管理

大多数项目都通过[版本控制系统][VCS]维护，因此写好提交说明对项目的长期维护至关重要。推荐阅读[如何撰写 Git 提交说明](https://cbea.ms/git-commit/)。这篇文章主要介绍 Git 这一[源代码管理系统][SCM]，其中的原则适用于所有版本控制系统，Git 的许多约定也很容易沿用到其他系统中。

## 编辑器和工具

Google 工程师使用多种编辑器和集成开发环境。

*   Eclipse 和 IntelliJ
    *   C++：[eclipse-cpp-google-style.xml](./eclipse-cpp-google-style.xml)
    *   Java：<https://github.com/google/google-java-format>
*   Emacs：[google-c-style.el][emacs]
*   Vim：<https://github.com/google/vim-codefmt>
    *   Python：[google_python_style.vim](./google_python_style.vim)

本仓库曾托管 cpplint 工具，后来我们停止了对外发布内部更新。开源社区已经从该项目派生出一个版本，建议使用 <https://github.com/cpplint/cpplint>。

## 参与贡献

除少数例外，这些指南均由 Google 内部风格指南复制而来，供参与 Google 拥有或发起的开源项目的开发者参考。所有修改都先在内部指南中完成，随后同步到本仓库。**我们不接受外部贡献。** 拉取请求通常会直接关闭，不另作说明。

许多指南直接托管在本项目中，也有一些托管在其他项目中。有的项目同样由 Google 维护，有的则由更广泛的社区维护，Google 和其他参与者一样为其贡献代码。在报告某门语言或某份指南的问题前，请先确认该指南的托管位置。

你可以[通过 GitHub 的问题跟踪系统提交问题][gh-tracker]。对于提出疑问、从技术角度论证修改理由或指出明显错误的反馈，我们可能会回应，也可能据此修改指南。不过，我们首先考虑的是 Google 的内部需求。

## 许可协议

本项目中的风格指南采用 CC BY 3.0 许可协议，鼓励大家分享这些文档。详情请参阅 <https://creativecommons.org/licenses/by/3.0/>。

代码示例采用 Apache 2.0 许可协议。详情请参阅 <https://www.apache.org/licenses/LICENSE-2.0>。

<a rel="license" href="https://creativecommons.org/licenses/by/3.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by/3.0/88x31.png" /></a>

[angular]: https://angular.dev/style-guide
[cpp]: cppguide.md
[csharp]: csharpguide.md
[swift]: https://google.github.io/swift/
[objc]: objcguide.md
[gh-tracker]: https://github.com/google/styleguide/issues
[go]: go/
[haskell]: haskellguide.md
[java]: javaguide.md
[json]: jsoncguide.md
[kotlin]: https://developer.android.com/kotlin/style-guide
[py]: pyguide.md
[r]: Rguide.md
[rust]: rustguide.md
[sh]: shellguide.md
[tcltk]: https://wiki.tcl-lang.org/page/Dodekalogue
[htmlcss]: htmlcssguide.md
[js]: jsguide.md
[markdown]: docguide/style.md
[ts]: tsguide.md
[cl]: lispguide.md
[verilog]: verilogguide.md
[vim]: vimscriptguide.md
[emacs]: https://raw.githubusercontent.com/google/styleguide/gh-pages/google-c-style.el
[xml]: xmlguide.md
[dart]: https://www.dartlang.org/guides/language/effective-dart
[SCM]: https://en.wikipedia.org/wiki/Source_control_management
[VCS]: https://en.wikipedia.org/wiki/Version_control_system
