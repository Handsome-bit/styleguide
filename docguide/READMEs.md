# README 文件

README 文件简要介绍一个目录的内容。在 GitHub 和 Gitiles 中浏览目录时，页面会显示该目录下 README 文件的内容。它为浏览代码的人提供关键信息，对初次使用的人尤其有帮助。

本文介绍如何用 Markdown 编写易读的 README 文件。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 让 README 文件正确显示

**README 文件必须命名为 `README.md`。** 文件名*必须*以 `.md` 为扩展名，且区分大小写。

例如，浏览以下目录时，页面会渲染其中的 /README.md 文件。

https://github.com/google/styleguide/tree/gh-pages

同样，Gitiles 在显示仓库首页时，会渲染 `HEAD` 指向的版本中的 `README.md` 文件。

https://gerrit.googlesource.com/gitiles/

## README 文件的存放位置

与其他 Markdown 文件不同，`README.md` 不应放在产品或库的文档目录中。请将 `README.md` 放在产品或库的代码根目录下。

一个代码包的每个顶层目录下都应有一份及时更新的 `README.md` 文件。对于向其他团队提供接口的包目录，这一点尤为重要。

## README 文件的内容

`README.md` 至少应包含指向用户文档或团队文档的链接，也可以同时提供两者的链接。

每份包级 `README.md` 都应提供以下信息或指向这些信息的链接。

1.  包或库包含哪些内容，有什么用途。
1.  联系人及联系方式。
1.  包或库的状态，例如是否已弃用、是否暂不对外发布。
1.  包或库的用法，例如示例代码、可直接复制的 `bazel` 命令等。
1.  相关文档的链接。
