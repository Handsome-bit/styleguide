# Google R 风格指南

R 是一种高级编程语言，主要用于统计计算和绘图。R 编程风格指南旨在让我们的 R 代码更易于阅读、共享和验证。

Google R 风格指南源自 Hadley Wickham 编写的 [Tidyverse 风格指南](https://style.tidyverse.org/)（见[许可协议](https://creativecommons.org/licenses/by-sa/2.0/)）。Google 与公司内部的 R 用户社区共同修订了这份指南。下文介绍它与 Tidyverse 指南的主要区别及其原因。

Google 使用 [styler](https://github.com/r-lib/styler) 包处理每个签入的文件，确保代码风格一致，让审查者能专注于更重要的问题。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 语法

### 命名约定

Google 倾向于用 `BigCamelCase` 命名函数，以便与其他对象明确区分。

<div class='goodcode'></div>

```r
DoNothing <- function() {
  return(invisible(NULL))
}
```

私有函数名应以点号开头。这样有助于说明函数的来源和预期用途。

<div class='goodcode'></div>

```r
.DoNothingPrivately <- function() {
  return(invisible(NULL))
}
```

我们以前建议用 `dot.case` 命名对象。由于这种命名方式容易与 S3 方法混淆，我们正在逐步弃用它。

### 不要使用 attach()

使用 `attach()` 有许多出错的可能。

## 管道

### 向右赋值

我们不支持向右赋值。

<div class='badcode'></div>

```r
iris %>%
  dplyr::summarize(max_petal = max(Petal.Width)) -> results
```

这种约定与其他语言的做法差异很大，也让人难以在代码中找到对象的定义位置。例如，只搜索 `foo <-` 比同时搜索 `foo <-` 和 `-> foo` 容易，后者还可能跨行。

### 显式返回

不要依赖 R 的隐式返回功能。要返回对象时，最好用 `return()` 明确表达意图。

<div class='goodcode'></div>

```r
AddValues <- function(x, y) {
  return(x + y)
}
```

<div class='badcode'></div>

```r
AddValues <- function(x, y) {
  x + y
}
```

### 限定命名空间

使用外部函数时，都应显式指定其命名空间。

<div class='goodcode'></div>

```r
purrr::map()
```

不建议用 Roxygen 的 `@import` 标签将所有函数导入 NAMESPACE。Google 的 R 代码库十分庞大，导入所有函数会大大增加命名冲突的风险。

使用 `::` 会有少许性能开销，但能让人更容易看懂代码的依赖关系。以下情况例外。

*   中缀函数（`%name%`）始终需要导入。
*   必须导入某些 `rlang` 代词，尤其是 `.data`。
*   R 默认包中的函数，包括 `datasets`、`utils`、`grDevices`、`graphics`、`stats` 和 `methods`。必要时可以用 `@import` 导入整个包。

导入函数时，将 `@importFrom` 标签放在使用该外部依赖的函数上方的 Roxygen 头部注释中。

## 文档

### 包级文档

每个包都应提供包文档，保存在 `packagename-package.R` 文件中。

## 错误

### 项目符号

生成错误消息时，优先使用 ASCII 项目符号（`*`），避免使用其他 Unicode 项目符号。
