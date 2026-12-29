# Google Vimscript 风格指南

*   Nate Soares
*   Artemis Sparks
*   David Barnett

<!-- mdformat on -->

## 背景

Vimscript 是一门随性的语言，这里也用轻松的方式介绍它的风格指南。提交 Vim 插件代码时，必须遵守这些规则。有关规则的解释、依据和 Vimscript 的细节，请参阅[完整版指南](./vimscriptfull.md)。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 可移植性

写好 Vimscript 并不容易。许多命令依赖用户设置。遵循这些准则有助于让脚本适用于不同环境。

### 字符串

优先使用单引号字符串

Vimscript 中双引号字符串的语义不同，通常不符合你的需要（会破坏正则表达式）。

需要转义序列（如 `"\n"`），或确定两者差异无关紧要且需要嵌入单引号时，才使用双引号字符串。

### 字符串匹配

优先使用 `=~#` 或 `=~?` 系列运算符，避免使用 `=~` 系列。

匹配行为取决于用户的 ignorecase 和 smartcase 设置，以及比较时用的是 `=~`、`=~#` 还是 `=~?` 系列运算符。除非明确需要遵从用户的大小写设置，否则比较字符串时要显式使用 `=~#` 和 `=~?` 系列运算符。

### 正则表达式

为所有正则表达式加上 `\m\C` 前缀。

除大小写设置外，正则表达式还受用户的 nomagic 设置影响。要让所有正则表达式按启用了 nomagic 和 noignorecase 的方式工作，请加上 `\m\C` 前缀。

也可以使用其他 magic 级别（`\v`）和大小写设置（`\c`），只要有意为之且明确指定。

### 有风险的命令

避免使用有意外副作用的命令。

避免使用 `:s[ubstitute]`，因为它会移动光标并输出错误消息。优先使用更适合脚本的函数（如 `search()`）。

许多 Vim 命令都有同等功能而副作用更少的函数。内置函数列表见 `:help function-list`。

### 行为易变的命令

避免使用依赖用户设置的命令。

始终用 `normal!` 代替 `normal`。后者依赖用户的按键映射，行为难以预测。

避免使用 `:s[ubstitute]`，其行为取决于多项局部设置。

其他未列出的命令也适用这一原则。

### 捕获异常

按错误码匹配，避免按错误文本匹配。

错误文本可能随语言区域设置而变化。

## 通用准则

### 消息提示

尽量少向用户发消息。

频繁提示很烦人。只在以下情况下提示用户。

*   耗时较长的进程已启动。
*   发生错误。

### 类型检查

尽量进行严格且显式的检查。

Vimscript 对某些类型的处理既不安全也不符合直觉。例如，`0 == 'foo'` 的求值结果为真。

尽可能使用严格比较运算符。与字符串字面量比较时使用 `is#` 运算符。其他情况下优先使用 `maktaba#value#IsEqual` 或显式检查 `type()`。

使用变量前显式检查其类型。可以使用 `maktaba#ensure` 中的函数，或自行检查 `maktaba#value` 或 `type()` 并抛出错误。

对类型可能变化的变量使用 `:unlet`，尤其是在循环内赋值的变量。

### Python

谨慎使用。

只有在 Python 能提供关键功能时才使用它，例如编写多线程代码时。

### 其他语言

请用 Vimscript。

避免使用 Ruby、Lua 等其他脚本语言。我们无法保证最终用户的 Vim 编译时启用了其他语言支持。

### 样板代码

使用 [maktaba](https://github.com/google/maktaba)。

maktaba 可以省去以下样板代码。

*   创建插件
*   处理错误
*   检查依赖

### 插件布局

按功能组织模块化插件

把功能组织为一个插件，集中放在与插件同名的目录或代码仓库中，名称可加“vim-”前缀或“.vim”后缀。按需拆分成 plugin/、autoload/ 等子目录，并以 addon-info.json 格式声明元数据（详见 [VAM 文档](https://goo.gl/CUXJZC)）。

### 函数

放在 autoload/ 目录中，使用 `[!]` 和 `[abort]` 定义。

自动加载让函数按需加载，加快启动速度，并强制使用函数命名空间。

鼓励使用脚本局部函数，但同样应放在 autoload/ 中，由自动加载的函数调用。

非库类插件应对外提供命令。将命令逻辑提取为函数并自动加载。

`[!]` 让开发者重新加载函数时不会收到报错。

`[abort]` 强制函数遇错即停。

### 命令

在 plugin/commands.vim 或 ftplugin/ 目录下定义，不加 `[!]`。

通用命令放在 `plugin/commands.vim`，特定文件类型的命令放在 `ftplugin/`。

省略 `[!]` 可避免插件悄悄覆盖已有命令。命令冲突应由用户解决。

### 自动命令

放在 `plugin/autocmds.vim` 中，并用 augroup 分组。

所有自动命令都应放入自动命令组。

组名应唯一，使用插件名或以插件名为前缀。

在组内定义新的自动命令前，先用 `autocmd!` 清空该组，使插件可重入。

### 映射

放在 `plugin/mappings.vim` 中，用 `maktaba#plugin#MapPrefix` 获取前缀。

所有按键映射都应在 `plugin/mappings.vim` 中定义。

部分映射（参见 `:help using-<Plug>`）应在 `plugin/plugs.vim` 中定义。

### 设置

在局部更改设置

除非有明确理由，否则用 `:setlocal` 和 `&l:` 代替 `:set` 和 `&`。

## 风格

遵循 Google 的风格约定。拿不准时，可参照 Python 风格。

### 空白

与 Python 相似。

*   缩进两个空格
*   不要使用制表符
*   运算符两侧加空格

    这条规则不适用于命令参数。

    <div class='goodcode'></div>

    ```
    let s:variable = 'concatenated ' . 'strings'
    command -range=% MyCommand
    ```

*   不要引入行尾空白

    无须刻意清理已有的行尾空白。

    用于预填命令、等待用户输入的映射允许保留行尾空白，例如 `noremap <leader>gf :grep -f `。

*   每行最多 80 列

*   续行缩进四个空格

    <div class='goodcode'></div>

    ```
    let l:something = SomeReallyLongFunctionName(
        \ 'arg1', 0, ['XXXXX'], {'somekey': 9999999999})
    ```

*   不要对齐命令的参数

    <div class='badcode'></div>

    ```
    command -bang MyCommand  call myplugin#foo()
    command       MyCommand2 call myplugin#bar()
    ```

    <div class='goodcode'></div>

    ```
    command -bang MyCommand call myplugin#foo()
    command MyCommand2 call myplugin#bar()
    ```

### 命名

通常采用 `plugin-names-like-this`、`FunctionNamesLikeThis`、`CommandNamesLikeThis`、`augroup_names_like_this` 和 `variable_names_like_this`。始终给变量加上作用域前缀。

#### plugin-names-like-this

名称要简短明了。

#### FunctionNamesLikeThis

脚本局部函数加 `s:` 前缀

自动加载的函数不能带作用域前缀。

不要创建全局函数，请使用自动加载的函数。

#### CommandNamesLikeThis

命令名应简洁，无须统一加前缀。

#### variable_names_like_this

自动命令组按变量的规则命名。

#### 为所有变量加上作用域前缀

*   全局变量用 `g:`
*   脚本局部变量用 `s:`
*   函数参数用 `a:`
*   函数局部变量用 `l:`
*   Vim 预定义变量用 `v:`
*   缓冲区或窗口局部变量分别用 `b:` 或 `w:`

`g:`、`s:` 和 `a:` 必须始终使用。

`b:` 和 `w:` 会改变变量的语义，在需要缓冲区或窗口局部语义时使用。

为保持一致、方便未来维护并避免隐蔽的错误，建议使用 `l:` 和 `v:`。这并非硬性要求。新代码中请加上，其他地方无须特意补加。
