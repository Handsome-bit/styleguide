# Google Vimscript 完整指南

*   Nate Soares
*   Artemis Sparks
*   David Barnett

<!-- mdformat on -->

## 背景

这是深入介绍 Vimscript 的指南。如果你只是偶尔用 Vimscript 写个插件，[简版风格指南](./vimscriptguide.md)更适合你。

这份篇幅颇长的指南详细说明了各种规则的依据和细节。它给出了一套理想化的规则，对于偶尔编写脚本的人来说未免过于严格。

本指南适合希望了解简版指南为何作出某些决定，并想学习如何安全使用 Vimscript 的读者。

先提醒一句，Vimscript 是令人抓狂的深渊。当你凝视它时，它也在凝视你。请小心前行。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 可移植性

Vim 的可配置性很高。用户可以更改许多默认设置，包括是否区分大小写、正则表达式规则、替换规则等。要让 Vimscript 适用于所有用户，请遵循以下准则。

*   正则表达式始终要加上 `\m`、`\v`、`\M` 或 `\V` 之一作为前缀（以简洁为宜）。

    *   用户可以更改正则表达式的全局 magic 级别。这会改变正则表达式中原子的解析方式，包括 `.`、`*` 和 `{`。
    *   即使正则表达式不含任何受 `magic` 设置影响的字符，也必须在开头加上控制 magic 级别的原子之一。这样将来其他开发者修改正则表达式时，即使忘记添加控制原子也不会出问题。
    *   在不使用 magic 级别的场景（如调用 `substitute()`）中，建议这样做，但不强制。这样模式就能自成一体，将来用于其他场景也不易出错。
    *   对正则表达式的类型没有偏好时，选择能使其最简洁的那种。

*   避免在脚本中使用 `:s[ubstitute]`。

    *   `:substitute` 会移动光标。
    *   `:substitute` 在找不到匹配项时会输出错误消息。
    *   `g` 标志的含义取决于 `gdefault` 设置。如果确实要用 `:substitute`，必须先保存 `gdefault`，将其设为 `0` 或 `1`，完成替换后再恢复原值。
    *   如需安全地替换缓冲区中的文字，建议使用 `maktaba#buffer#Replace`。

*   处理字符串时，始终使用明确指定大小写规则的运算符（`=~#` 和 `=~?`，绝不用 `=~`）。

    *   这也适用于 `!~ == != > >= < <= is` 和 `isnot`。
    *   本条仅适用于字符串。比较数字时可以用 `==` 和 `>=`，比较可能是字符串的值时则必须用 `==#` 和 `>=#`。
    *   `=~` 等运算符的行为取决于 `ignorecase` 设置。
    *   明确希望遵循用户的 `ignorecase` 设置时可以例外，但要能说明理由。

*   把正则表达式作为函数参数时，加上 `\c` 或 `\C` 前缀。

    *   这样就能明确指定区分还是忽略大小写。
    *   使用明确指定大小写规则的运算符（如 `=~#`）比较正则表达式时，建议这样做，但不强制。
    *   这条规则适用于匹配语法、外部 API、外部消息等大多数场景。
    *   匹配缓冲区文本时不适用。此时应遵循 `ignorecase` 设置。
    *   其他明确希望遵循 `ignorecase` 设置的情况也可例外，但要能说明理由。

*   始终使用 `normal!` 代替 `normal`。

    *   如果省去 `!`，该命令就会使用用户的按键映射，你根本无法预测宏会做什么。

*   始终使用 `noremap` 系列命令。

    *   插件通常不应引入映射。确有必要时要注意，`map` 命令会遵循用户已有的映射，结果难以预料。

*   使用 `catch` 时，匹配错误码，避免匹配错误文本。

    *   错误文本可能随语言区域设置而变化。
    *   参见 `:help error-messages`。

总之，要防止用户设置影响各个命令和函数的行为。

## 语言特性指南

*   续行**可以使用**

    *   支持 vi 兼容模式的插件必须按**勘误一节**所述保存和恢复兼容选项，以便续行正常工作。

*   异常**可以使用，但要谨慎**

    *   抛出异常时，消息中始终要包含错误码。
    *   优先使用 `maktaba#error` 错误码，见 `maktaba`。
    *   其次选用 Vim 错误码。参见 `:help error-messages`。
    *   用 `maktaba#error#Message` 生成自定义错误消息。
    *   对用户公开的命令和函数应捕获已知错误，在错误直接传到用户之前用 echomsg 或 `maktaba#error#Shout` 显示出来。

        <div class='goodcode'></div>

        ```
        try
          call somelibrary#FuncThatCanFail()
        catch /ERROR(NotFound):/
          call maktaba#error#Shout('Failed to do thing: %s', v:exception)
        endtry
        ```

    *   建议库函数向调用者抛出错误，由调用者处理出错情况，避免直接显示错误。务必在 vimdoc 文档注释中用 `@throws` 指令说明会抛出的错误。

*   全局变量**仅用于配置**

    *   参见插件指南。

*   消息提示**越少越好。**

    *   频繁提示的脚本很烦人。
    *   出错时提示用户。
    *   耗时较长的操作开始时提示用户。
    *   其他时候尽量不提示。

*   类型检查**尽量进行严格且显式的检查。**

    *   Vimscript 对某些类型的处理既不安全也不符合直觉。例如，`0 == 'foo'` 的求值结果为真。
    *   尽可能使用严格比较运算符。与字符串字面量比较时使用 `is#` 运算符。其他情况下优先使用 `maktaba#value#IsEqual` 或显式检查 `type()`。
    *   使用变量前显式检查其类型。可以使用 `maktaba#ensure` 中的函数，或自行检查 `maktaba#value` 或 `type()` 并抛出错误。
    *   对类型可能变化的变量使用 `:unlet`，尤其是在循环内赋值的变量。

*   函数引用（FuncRef）**大多数情况下不用。**

    *   FuncRef 的命名限制执行得不一致。有些函数名不能用作 FuncRef 名。
    *   不同版本对 FuncRef 重新赋值的支持不一致。Vim 7.2 及更早版本必须先用 unlet 解除 FuncRef 的绑定才能重新赋值。
    *   大多数需要 FuncRef 的场合用字符串也能达到同样的效果，直接传入原本用于创建 FuncRef 的字符串即可。
    *   可以考虑改用 `maktaba#function` 创建和操作函数句柄。

*   Python **谨慎使用**

    *   嵌入 Python 插件的 Python 代码很难在插件间共享，不利于代码复用。
    *   使用 Python 会引入对 Python 版本的依赖，这些版本很可能过时。
    *   例外情况是插件需要在后台执行任务。Vimscript 做不到这一点，因此可以使用 Python。

*   Ruby **不用**

    *   不能假设 Vim 支持与 Ruby 互操作。
    *   不应依赖用户安装的 Ruby 语言版本。

*   Lua **不用**

    *   原因与 Ruby 相同。

*   字典函数**鼓励使用**

    *   Vimscript 可以将函数附加到字典上。这些函数可以通过 `self` 参数访问字典的状态。
    *   在 Python 中适合用类的地方，可以使用字典函数。
    *   不要滥用这项特性。只有封装对象需要它，辅助函数或 API 函数无须使用。

其他语言特性均可自由使用。

## 结构

*   把提供的功能组织为模块化插件。

    *   插件中的每个函数都应服务于该插件的特定需求。
    *   通用工具函数应抽取到库插件中。
    *   用 `maktaba` 管理依赖。

*   `plugin-names-like-this`

    *   插件名应简洁且能说明用途。

*   每个插件必须独占一个与插件同名的目录或代码仓库。需要时可加“vim-”前缀或“.vim”后缀。

*   插件元数据应按 addon-info.json 格式声明（详见 [VAM 文档](https://goo.gl/CUXJZC)）。

*   函数应放在插件的 `autoload/` 子目录中。

    *   这样可延迟加载函数，缩短启动时间。
    *   这也便于 Vim 强制执行命名空间约定。

*   `plugin/` 或 `instant/` 目录下的每个文件都应以下面的样板代码开头。

    <div class='goodcode'></div>

    ```
    let [s:plugin, s:enter] = maktaba#plugin#Enter(expand('<sfile>:p'))
    if !s:enter
      finish
    endif
    ```

    （这样可防止重复进入，并允许用户选择性地禁用功能。）

*   用户应通过 `instant/flags.vim` 中定义的插件标志来配置插件。

    *   使用 `call s:plugin.Flag('FLAGNAME', DEFAULT_VALUE)` 定义标志。
    *   用户可以用 `:Glaive` 命令配置这些标志（参见 [glaive](https://github.com/google/glaive)）。

*   命令、自动命令、映射和设置更改应放在 `plugin/` 或 `ftplugin/` 子目录中。

    *   所有命令都应在 `plugin/commands.vim` 或 `ftplugin/` 文件中定义。
    *   自动命令应在 `plugin/autocmds.vim` 内的自动命令组中定义。
    *   映射应在 `plugin/mappings.vim` 中定义，默认禁用，由用户显式启用。
    *   如果插件配置了标准 Vim 设置，应在 `plugin/settings.vim` 或 `instant/settings.vim` 中完成。

*   避免使用 `after/` 子目录。

    *   `after/` 应留给用户使用。
    *   插件使用 `after/` 后，用户很难再覆盖其中的设置。

### 库与用户功能

把提供库的插件与提供命令的插件分开。

许多插件只提供用户功能（命令、自动命令等），或只提供 API（自动加载的函数）。建议将两者分开，这样其他插件就能单独引入库，避免同时引入命令、设置变更及其他影响最终用户的功能。

### 配置

不要覆盖用户设置。尽可能提供丰富的配置选项，这是 Vim 的精髓。

*   用 maktaba 标志配置插件。用户可用 `:Glaive` 命令配置这些标志。

*   设置配置变量前先检查变量是否存在。

    <div class='goodcode'></div>

    ```
    if !exists('g:myplugin_option')
      let g:myplugin_option = 1
    endif
    ```

## 风格指南

遵循 Google 通用风格约定。拿不准时参照 Google Python 风格。

### 文档

使用 [vimdoc](https://github.com/google/vimdoc)。

提供由 [vimdoc](https://github.com/google/vimdoc) 生成的帮助文件。在 .vim 文件中按 vimdoc 标准编写文档，并在 addon-info.json 文件中加入“description”“author”等字段（参见 [VAM 文档](https://goo.gl/CUXJZC)）。

### 空白

遵循 Google 通用约定。

*   缩进两个空格。
*   不用制表符。
*   除命令参数外，运算符两侧都加空格。

    *   在命令中给运算符两侧加空格往往不符合语法。Vimscript 对此检查不一。为稳妥起见，命令参数内部的运算符两侧一律不加空白。

        <div class='goodcode'></div>

        ```
        let s:variable = "concatenated " . "strings"
        command -range=% MyCommand
        ```

        <div class='badcode'></div>

        ```
        let s:variable="concatenated "."strings"
        command -range = % MyCommand
        ```

*   不要引入行尾空白。

    *   无须刻意清理已有的行尾空白。

*   每行最多 80 列。

*   续行缩进四个空格。

    <div class='goodcode'></div>

    ```
    let l:something = SomeReallyLongFunctionName(
        \ 'arg1', 0, ['XXXXX'], {'somekey': 9999999999})
    ```

*   不要浪费空格去对齐相似命令中的相同部分。这既难维护，成本又高。

    <div class='goodcode'></div>

    ```
    command -bang MyCommand call myplugin#foo()
    command MyCommand2 call myplugin#bar()
    ```

    <div class='badcode'></div>

    ```
    command -bang MyCommand  call myplugin#foo()
    command       MyCommand2 call myplugin#bar()
    ```

#### 续行

*   优先在语义边界处换行。

    <div class='goodcode'></div>

    ```
    command SomeLongCommand
        \ call some#function()
    ```

    <div class='badcode'></div>

    ```
    command SomeLongCommand call
        \ some#function()
    ```

    请自行判断。

*   表示续行的反斜杠后留一个空格。

    *   多行命令续行时，可根据需要用管道符替换这个空格，如下所示。

        <div class='goodcode'></div>

        ```
        autocommand BufEnter <buffer>
            \ if !empty(s:var)
            \|  call some#function()
            \|else
            \|  call some#function(s:var)
            \|endif
        ```

*   能避免就不要将命令拆成多行。优先使用函数调用。

#### 注释

*   在 `"` 与注释文字之间加一个空格。

    <div class='goodcode'></div>

    ```
    " I am a line comment.
    call call(s:my_function)
    ```

*   不要使用行内注释。

    *   有些命令将它们视为注释，有些却将它们视为未闭合的引号。边界情况很多，难写对，也难维护。
    *   需要行内注释时，在上一行单独写注释。
    *   注释中留空行时，空行也要写引号。

        <div class='goodcode'></div>

        ```
        " I am one continuous
        "
        " comment block
        ```

### 变量

`plugin-names-like-this`、`FunctionNamesLikeThis`、`CommandNamesLikeThis`、`augroup_names_like_this`、`variable_names_like_this`。所有变量都加上作用域前缀。

*   `variable_names_like_this`

    *   FuncRef 变量按函数看待，也按函数命名。
    *   这条古怪的约定由 Vim 本身强制执行。

*   全局变量加 `g:` 前缀

    *   Vimscript 允许创建不加前缀的全局变量。
    *   在作用域中引入无前缀的全局变量是非常糟糕的做法。
    *   全局变量只应用于插件配置。
    *   此条不适用于 `autoload` 目录中定义的函数。

*   脚本局部变量加 `s:` 前缀

    *   这样可避免插件间的命名空间冲突。
    *   脚本局部函数同样适用。

*   函数参数加 `a:` 前缀

    *   这是 Vim 本身强制执行的。

*   函数局部变量加 `l:` 前缀

    *   Vimscript 不强制执行，但这是个好习惯。
    *   有助于提醒你其他所有变量都必须加作用域前缀。
    *   `l:` 能消除函数局部变量与 Vim 预定义变量之间的歧义。例如，`count` 指的是 `v:count`，并非 `l:count`。
    *   这样将来 Vim 增加预定义变量时也不会影响你的脚本。

*   Vim 预定义变量加 `v:` 前缀

    *   Vimscript 不强制执行，但这是个好习惯。
    *   这样能说明未声明的变量来自哪里。
    *   也能提醒你这个变量不能赋值。

*   缓冲区或窗口局部变量分别加 `b:` 或 `w:` 前缀

    *   这对按缓冲区或窗口分别维护状态的插件很有用。

### 字符串

优先使用单引号。

优先使用单引号字符串。具体按以下优先级选择。

*   正则表达式一律使用单引号。

    *   `'\s*'` 与 `"\s*"` 不同。
    *   使用单引号可以避免过多的反斜杠。
    *   在单引号字符串中，两个连续单引号表示一个单引号。例如，`'example ('')'` 表示字符串 `example (')`。

*   如果字符串需要转义字符（`\n`、`\t` 等），使用双引号。

    *   单引号字符串无法表示这些转义序列。
    *   记住，正则表达式中的 `'\n'` 代表的是“\n”这两个字符，并非换行符本身。只有要在字符串中嵌入转义所代表的字符本身（例如换行符）时，才需要用双引号。

*   如果字符串中既无转义也无单引号，使用单引号字符串。

    *   Vimscript 中大多数字符串都是正则表达式，这样最能保持一致。

*   如果非正则表达式字符串含有单引号但没有双引号，就使用双引号。

    *   能不转义就不必费心转义。
    *   这与 Python 字符串规则相似。

*   如果字符串同时包含单引号和双引号，选择所需转义较少的引号。

    *   两者相同时选单引号。

### 设置

优先用全名。尽量在局部修改设置。

*   内置设置优先用全名（即用 `tabstop` 代替 `ts`）。
*   除非明确要修改全局设置，否则请设置局部选项。

    *   用 `setlocal` 和 `&l:` 代替 `set` 和 `&`。

## 使用指南

Vim 插件应提供以下一项或多项功能，乃至全部功能。**命令**、**自动命令**、**函数**、**状态栏标志**和**映射**。

### 命令

<div>

*   在 `plugin/commands.vim` 中定义。
*   CommandNamesLikeThis.
*   优先选用能说明含义的名称，不必统一前缀。
*   不要使用 `[!]`
*   把逻辑提取到函数中。

</div>

*   `CommandNamesLikeThis`

*   集中在一个代码块中定义命令，命令之间不留空行。

    *   根据含义给命令命名，即使不能保持统一前缀也无妨。

        <div class='badcode'></div>

        ```
        command WhitespaceFixTrailing
        command WhitespaceFixIndentation
        ```

        <div class='goodcode'></div>

        ```
        command FixTrailingWhitespace
        command FixIndentation
        ```

*   使用 `command`，不要加感叹号。

    *   这样在启动时就能立即告知用户命令名冲突。
    *   命令名冲突属于错误，不应悄无声息地失败。
    *   插件有防止重复进入的保护，因此同一 Vim 会话中不应尝试重新定义已有命令。

*   不要在命令中编写逻辑。

    *   交给函数处理。
    *   先传入命令的非实参参数（`<bang>`、`<register>` 等），再传入实参参数（`<f-args>` 等）。
    *   否则很难实现可变参数函数。

*   不要自动加载命令。

    *   自动加载的命令要等到同一文件中的函数被调用后才能使用。
    *   供 .vimrc 使用的命令，在采用 maktaba 的插件中应定义在 `instant/commands.vim` 文件中，其他插件则应通过自动加载函数显式安装。

<a id="commands-conventions"></a>

#### 约定

*   将 `<bang>` 通过 `'<bang>' == '!'` 传给函数。

    *   函数应接收布尔参数，避免使用字符串。

### 自动命令

<div>

*   在 `plugin/autocmds.vim` 中定义。
*   使用自动命令组。
*   `augroup_names_like_this`.
*   先清空自动命令组。
*   把逻辑提取到函数中。

</div>

*   所有自动命令都应在 `plugin/autocmds.vim` 文件中定义。

    *   这样用户就能用 `Glaive myplugin !plugin[autocmds]` 禁用你的自动命令。

*   在 `augroup` 块中声明所有自动命令。

    *   这样就能用 `autocmd!` 清除这些自动命令。

    *   如果插件只有一个 `augroup`，则 `augroup` 的名称应与插件名相同，但连字符换成下划线。

    *   否则，`augroup` 名称应以插件名加下划线开头。

*   不要在自动命令中编写逻辑。

    *   交给函数处理。

*   新建 `augroup` 时，先用 `autocmd!` 清空它。

    *   这样插件就可以重入。

### 函数

<div>

*   FunctionNamesLikeThis.
*   自动加载所有函数。
*   脚本局部函数加 `s:` 前缀
*   使用 `[!]`。
*   使用 `[abort]`。

</div>

*   `FunctionNamesLikeThis`

    *   所有脚本局部函数都加 `s:` 前缀

*   不要提供全局函数。请使用自动加载的函数。

*   顶层函数之间空两行。

*   所有函数声明都要加 `abort`。

    *   否则，函数的行为会取决于调用栈中是否存在包围此次调用的 `try..endtry` 块。
    *   `abort` 关键字能确保函数行为一致。
    *   缺少它时，函数出错后有时会尝试继续执行，有时不会。

*   使用 `function!` 并加感叹号。

    *   这样开发者可以重新载入脚本，重新加载函数时也不会报错。
    *   函数应一律为脚本局部函数或在 `autoload` 目录中定义，因此函数名不应冲突。
    *   自动加载文件中只要有函数没加感叹号，Vim 尝试重新载入文件时就会产生晦涩的错误，例如引用不存在的自动加载函数时。

*   用 `...` 表示可选参数，不要用它传递参数列表。

    *   Vimscript 函数最多接受 20 个参数。
    *   列表没有这样的长度限制。
    *   如果用 `...` 表示参数列表，传入参数过多时函数就可能出错。

*   抛出异常，避免直接打印错误。

    *   打印出来的错误无法捕获。
    *   预料到可能出错的顶层函数可以捕获错误并打印消息，但即使是这些函数，自身处理失败时也应抛出错误。

### 映射

<div>

*   在 `plugin/mappings.vim` 中提供由用户主动启用的按键映射。
*   `<Plug>` 映射可以定义在 `plugin/plugs.vim` 中（与 mappings.vim 不同，plugs.vim 默认启用，用户可以选择禁用）。

</div>

*   在 `plugin/mappings.vim` 中定义按键映射，用 `maktaba#plugin#MapPrefix` 获取前缀。

    *   在特殊文件 `plugin/mappings.vim` 中定义的映射默认禁用（由标准的 `maktaba#plugin#Enter()` 样板代码控制）。
    *   用户可以用 `Glaive myplugin plugin[mappings]` 启用按键映射。

*   所有映射都使用 `<unique>`。

    *   这样映射冲突时会提示用户，避免无声地覆盖已有映射。

*   可以使用 `<Plug>` 和插件名，在 `plugin/plugs.vim` 中提供伪映射，与标准按键映射分开。

    *   `<Plug>` 是无法通过键盘输入的序列。
    *   例如，你可以写 `noremap <Plug>namespace#MappingName some_key_sequence`，用户就能通过 `noremap <leader>x <Plug>namespace#MappingName` 使用这个伪映射。
    *   伪映射**不应**放在 `plugin/mappings.vim` 中，否则会被默认禁用。
    *   伪映射的名称应依次由 `<Plug>`、插件名、井号和唯一的映射名组成，映射名像函数名一样采用大驼峰命名法。

*   始终使用 `noremap` 系列命令。绝不使用 `map` 系列。

    *   `map` 依赖用户已有的映射，结果难以预测。

*   只有既能移动光标又能接受范围的命令才用 `noremap`。

    *   `noremap` 同时在普通、可视和操作符等待模式中创建映射。
    *   如果不需要全部模式，请显式使用 `nnoremap`、`onoremap` 或 `vnoremap`。

*   在映射中访问脚本局部对象时，始终用 `<SID>` 代替 `s:`。

    *   使用 `s:` 往往会失败，因为映射会尝试逐字输入 s 和冒号。

## 约定

### 依赖检查

在 addon-info.json 中声明依赖，并使用 `maktaba`。

在 addon-info.json 中声明依赖，能让遵循规范的插件管理器（如 VAM）确保依赖已安装。详见 [VAM 文档](https://goo.gl/CUXJZC)。

有依赖的代码在运行时调用 `maktaba#library#Require`，可以确保依赖已安装且不含不安全的非库文件。

### 状态栏标志

用 `<plugin-name>#status#Status()` 或其粒度更细的变体提供状态栏标志。

下文介绍向用户提供状态栏标志的约定。除非修改状态栏就是插件的唯一用途（如 powerline），否则插件绝不应修改用户的状态栏。

*   提供 `Info`、`Alert`、`Warning` 和 `Error` 函数，置于 `<plugin-name>#status` 命名空间下。
*   `Info` 应提供缓冲区的状态信息。
    *   例如当前 Git 分支。
*   `Alert` 应轻声提醒用户缓冲区处于非标准状态。
    *   例如开启了只读设置。
*   `Warning` 应针对缓冲区的当前状态发出警告。
    *   例如文件已在其他地方被编辑。
*   `Error` 应醒目地提示缓冲区存在严重问题。
    *   例如文件未通过语法检查。
*   遵循这些约定，用户就能轻松构建自己的状态栏，按喜好设置详细程度和颜色。
*   所有函数都应无参数，返回空字符串或用方括号包围的字符串，如 `[Google]`。示例如下。
    *   如果文件含行尾空白，检查行尾空白的插件可能返回 `[$]`。
    *   如果 Vim 处于写作模式，写作插件可能返回 `[write]`。
*   考虑提供 `<plugin-name>#status#Status` 函数。
    *   它应返回 `Error`、`Warning`、`Alert` 和 `Info` 中第一个非空的结果。
    *   这对只想看最相关标志且状态栏没有颜色的用户很有帮助。

## 禁止使用的命令

只有少数插件可以使用这些命令。一般来说，你的插件不应使用。

*   不要使用 `:match :2match` 或 `:3match`
    *   它们留给用户和 Vim 本身使用。
    *   用 `matchadd()` 创建插件独有的匹配级别。
*   不要使用 `echoerr`。
    *   `echoerr` 不会像你想的那样只显示一条红色错误消息。
    *   `echoerr` 除了显示错误消息，还会显示调用 `echoerr` 处的代码上下文。
    *   `echoerr` 最适合调试。
    *   如果想显示红色错误栏，请将 `echohl` 与 `echomsg` 配合使用。
*   用 `echomsg` 代替 `echo`。
    *   `echomsg` 输出的消息可以通过 `:messages` 命令回顾。
    *   `echo` 输出的消息在重绘时会永久消失，没来得及读完的用户会很困扰。

## 布局

`plugin/` 文件按以下顺序安排适用的部分，各部分之间留两个空行。

*   脚本常量声明
*   配置变量声明
*   其他声明（`commands.vim` 文件中的命令、`autocmds.vim` 文件中的自动命令等）

`autoload/` 文件按以下顺序安排适用的部分，各部分之间留两个空行。

*   `maktaba#library#Require` 调用
*   脚本局部变量
*   脚本局部函数
*   私有自动加载函数
*   公开自动加载函数

这只是推荐约定，不强制执行。

## 推荐的简写

使用以下简写。

*   优先用 `catch` 代替 `catch /.*/`
*   当返回值不具语义时，优先用 `return` 代替 `return 0`。

## 勘误

本节深入 Vimscript 鲜为人知的角落，解释一些你可能宁愿不必知道的语言怪癖。

### 兼容模式

如果不支持 vi 兼容模式，请妥善处理失败情况。

设置了 `compatible` 时，许多 Vim 功能不可用。其中对 Vimscript 作者影响最广的是续行。

若要让插件在开启 vi 兼容模式的 Vim 中工作，需要在每个插件文件开头保存兼容选项并清空它们，在文件末尾再恢复。详见 `:help use-cpo-save`。

依赖 maktaba 的插件一般不用担心兼容模式，因为 maktaba 目前会直接禁用它并输出警告。
