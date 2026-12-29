<!--
AUTHORS:
Prefer only GitHub-flavored Markdown in external text.
See README.md for details.
-->

# Shell 风格指南

由多位 Google 员工共同撰写、修订和维护。

## 目录

<!-- mdformat off -->

章节 | 内容
---- | --------
[背景](#s1-background) | [使用哪种 Shell](#s1.1-which-shell-to-use) - [何时使用 Shell](#s1.2-when-to-use-shell)
[Shell 文件和解释器调用](#s2-shell-files-and-interpreter-invocation) | [文件扩展名](#s2.1-file-extensions) - [SUID/SGID](#s2.2-suid-sgid)
[环境](#s3-environment) | [标准输出与标准错误](#s3.1-stdout-vs-stderr)
[注释](#s4-comments) | [文件头](#s4.1-file-header) - [函数注释](#s4.2-function-comments) - [实现注释](#s4.3-implementation-comments) - [TODO 注释](#s4.4-todo-comments)
[格式](#s5-formatting) | [缩进](#s5.1-indentation) - [行长与长字符串](#s5.2-line-length-and-long-strings) - [管道](#s5.3-pipelines) - [控制流](#s5.4-control-flow) - [case 语句](#s5.5-case-statement) - [变量展开](#s5.6-variable-expansion) - [引号](#s5.7-quoting)
[特性与常见错误](#s6-features-and-bugs) | [ShellCheck](#s6.1-shellcheck) - [命令替换](#s6.2-command-substitution) - [测试、`[… ]` 和 `[[… ]]`](#s6.3-tests) - [字符串测试](#s6.4-testing-strings) - [文件名通配符展开](#s6.5-wildcard-expansion-of-filenames) - [eval](#s6.6-eval) - [数组](#s6.7-arrays) - [通过管道向 while 传递数据](#s6.8-pipes-to-while) - [算术运算](#s6.9-arithmetic) - [别名](#s6.10-aliases)
[命名约定](#s7-naming-conventions) | [函数名](#s7.1-function-names) - [变量名](#s7.2-variable-names) - [常量和环境变量名](#s7.3-constants-and-environment-variable-names) - [源文件名](#s7.4-source-filenames) - [使用局部变量](#s7.5-use-local-variables) - [函数位置](#s7.6-function-location) - [main](#s7.7-main)
[调用命令](#s8-calling-commands) | [检查返回值](#s8.1-checking-return-values) - [内置命令与外部命令](#s8.2-builtin-commands-vs-external-commands)
[拿不准时，保持一致](#s9-conclusion) |

<!-- mdformat on -->

<a id="s1-background"></a>

## 背景

<a id="s1.1-which-shell-to-use"></a>

### 使用哪种 Shell

编写可执行的 Shell 脚本只允许使用 Bash。

可执行文件必须以 `#!/bin/bash` 开头，尽量少加标志。用 `set` 设置 Shell 选项，确保以 `bash script_name` 方式调用脚本时功能仍然正常。

把所有可执行的 Shell 脚本限定为 *bash*，就能统一使用一门在所有机器上都已安装的脚本语言。通常也就无须刻意兼容 POSIX 或回避 Bash 特有的写法。

唯一的例外是目标环境另有硬性要求。例如某些旧操作系统或受限的执行环境可能要求特定脚本只用最基本的 Bourne shell。

<a id="s1.2-when-to-use-shell"></a>
<a id="when-to-use-shell"></a>

### 何时使用 Shell

Shell 只应用于小型实用工具或简单的封装脚本。

虽然我们不用 Shell 作主要开发语言，但 Google 内部用它编写了各种实用脚本。本指南承认这一现实，并无建议大规模部署 Shell 脚本之意。

参考以下准则。

*   如果主要是调用其他工具，只做少量数据处理，用 Shell 就可以。
*   如果重视性能，换用其他语言。
*   如果脚本超过 100 行，或控制流不够直观，*现在*就应该用结构化程度更高的语言重写。记住，脚本会不断增长。及早重写能节省日后的时间。
*   评估代码复杂度时（例如决定是否换语言），请考虑作者以外的人能否轻松维护它。

如果想把现有 Shell 程序迁移到更合适的语言，但不确定怎么做，请参阅 [Shell 迁移手册](https://github.com/google/deshell/blob/main/playbook.md)。它介绍了一套平稳替换生产代码的可靠方法。

<a id="s2-shell-files-and-interpreter-invocation"></a>

## Shell 文件和解释器调用

<a id="s2.1-file-extensions"></a>

### 文件扩展名

可执行文件应使用 `.sh` 扩展名或不加扩展名。

-   如果构建规则会重命名源文件，优先使用 `.sh` 扩展名。这样就能采用推荐的命名约定，例如源文件名为 `foo.sh`，构建规则名为 `foo`。
-   如果可执行文件要直接加入用户的 `PATH`，最好不带扩展名。运行程序时无须知道它用什么语言编写，Shell 也不要求扩展名，所以直接供用户调用的可执行文件最好省略扩展名。同时，可以考虑部署构建规则的输出是否比直接部署源文件更合适。
-   如果两种情况都不适用，两种选择均可。

库文件必须带 `.sh` 扩展名，且不应具有执行权限。

<a id="s2.2-suid-sgid"></a>

### SUID/SGID

Shell 脚本*禁止*使用 SUID 和 SGID。

Shell 存在太多安全问题，几乎无法在允许 SUID/SGID 的同时提供充分的安全保障。虽然 Bash 让以 SUID 方式运行脚本变得困难，但某些平台上仍然可行，因此这里明确禁止。

如需更高的访问权限，请使用 `sudo`。

<a id="s3-environment"></a>

## 环境

<a id="s3.1-stdout-vs-stderr"></a>

### 标准输出与标准错误

所有错误消息都应写入 `STDERR`。

这样更容易区分正常状态和实际问题。

建议编写一个函数来输出错误消息及其他状态信息。

<div class='goodcode'></div>

```shell
err() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')]: $*" >&2
}

if ! do_something; then
  err "Unable to do_something"
  exit 1
fi
```

<a id="s4-comments"></a>

## 注释

<a id="s4.1-file-header"></a>

### 文件头

在文件开头说明文件内容。

每个文件都必须有顶层注释，简要概述内容。版权声明和作者信息可选。

示例

<div class='goodcode'></div>

```shell
#!/bin/bash
#
# Perform hot backups of Oracle databases.
```

<a id="s4.2-function-comments"></a>

### 函数注释

除非函数既简短又一目了然，否则必须有函数头注释。库中的函数无论长短、复杂与否，都必须有函数头注释。

其他人应能通过阅读注释和帮助信息（如有）学会使用程序或库中的函数，无须阅读代码。

所有函数头注释都应通过以下各项描述预期的 API 行为。

*   函数功能说明。
*   Globals 列出使用和修改的全局变量。
*   Arguments 列出接受的参数。
*   Outputs 说明写入 STDOUT 或 STDERR 的内容。
*   Returns 说明返回值，默认返回最后执行命令的退出状态时可省略。

示例

<div class='goodcode'></div>

```shell
#######################################
# Cleanup files from the backup directory.
# Globals:
#   BACKUP_DIR
#   ORACLE_SID
# Arguments:
#   None
#######################################
function cleanup() {
  …
}

#######################################
# Get configuration directory.
# Globals:
#   SOMEDIR
# Arguments:
#   None
# Outputs:
#   Writes location to stdout
#######################################
function get_dir() {
  echo "${SOMEDIR}"
}

#######################################
# Delete a file in a sophisticated manner.
# Arguments:
#   File to delete, a path.
# Returns:
#   0 if thing was deleted, non-zero on error.
#######################################
function del_thing() {
  rm "$1"
}
```

<a id="s4.3-implementation-comments"></a>

### 实现注释

对代码中棘手、不明显、值得关注或重要的部分加以注释。

这符合 Google 通用的代码注释惯例。无须事事都写注释。遇到复杂算法或非常规做法时，写一段简短的注释。

<a id="s4.4-todo-comments"></a>

### TODO 注释

对于临时代码、短期解决方案或够用但不够完善的代码，使用 TODO 注释。

这与 [C++ 指南](https://google.github.io/styleguide/cppguide.html#TODO_Comments)的约定一致。

`TODO` 应包含全大写的字符串 `TODO`，后面写上最了解该 `TODO` 所述问题的人的姓名、电子邮箱地址或其他标识。主要目的是统一 `TODO` 的格式，方便搜索，以便在需要时了解更多细节。`TODO` 并不表示所列人员承诺解决问题。因此，创建 `TODO` 时几乎总是填你自己的名字。

示例

<div class='goodcode'></div>

```shell
# TODO(username): Handle the unlikely edge cases (bug ####)
```

<a id="s5-formatting"></a>

## 格式

修改现有文件时应沿用已有风格。所有新代码则必须满足以下要求。

<a id="s5.1-indentation"></a>

### 缩进

缩进 2 个空格。不用制表符。

代码块之间留空行以提高可读性。每级缩进两个空格。无论如何都不要用制表符。对于已有文件，遵循原有缩进方式。

**例外**。只有用 `<<-` 引入、以制表符缩进的 [here 文档](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Here-Documents)正文可以使用制表符。

<a id="s5.2-line-length-and-long-strings"></a>

### 行长与长字符串

每行最多 80 个字符。

如果必须写超过 80 个字符的字符串字面量，尽量使用 [here 文档](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Here-Documents)或在其中嵌入换行符。

超过 80 个字符且无法合理拆分的单词可以保留，但尽量让它独占一行，或将其提取为变量。典型例子有文件路径和网址，尤其是按字符串匹配（如 `grep`）有助于维护的内容。

<div class='goodcode'></div>

```shell
# DO use 'here document's
cat <<END
I am an exceptionally long
string.
END

# Embedded newlines are ok too
long_string="I am an exceptionally
long string."

long_file="/i/am/an/exceptionally/loooooooooooooooooooooooooooooooooooooooooooooooooooong_file"

long_string_with_long_file="i am including an exceptionally \
/very/long/file\
 in this long string."

# Long file converted into a shorter variable name with cleaner line breaking.
long_string_alt="i am an including an exceptionally ${long_file} in this long\
 string"
```

<div class='badcode'></div>

```shell
# Just because a line contains an exception doesn't mean the rest of the
# line shouldn't be wrapped like usual.

bad_long_string_with_long_file="i am including an exceptionally /very/long/file in this long string."
```

<a id="s5.3-pipelines"></a>

### 管道

一行放不下整个管道时，每个管道段各占一行。

如果整个管道能放在一行，就写在一行。

否则每行只放一段，管道符写在新行，后续各段缩进 2 个空格。统一使用 `\ ` 表示续行。这既适用于 `|` 连接的命令链，也适用于 `||` 和 `&&` 连接的逻辑组合。

<div class='goodcode'></div>

```shell
# All fits on one line
command1 | command2

# Long commands
command1 \
  | command2 \
  | command3 \
  | command4
```

这种写法有助于区分管道和普通长命令的续行，尤其是两者同时出现时。

注释要放在整个管道之前。如果注释和管道都很长、很复杂，可以考虑用辅助函数封装底层细节。

<a id="s5.4-control-flow"></a>

<!-- section was previously titled "Loops" -->

<a id="s5.4-loops"></a>
<a id="loops"></a>

### 控制流

将 `; then` 和 `; do` 与相应的 `if`、`for` 或 `while` 写在同一行。

Shell 的控制流语句略有不同，但原则与声明函数时的花括号一致。`; then` 和 `; do` 应与 `if`、`for`、`while`、`until` 或 `select` 写在同一行。`else` 应独占一行，结束语句（`fi` 和 `done`）也应各占一行，与起始语句纵向对齐。

示例

<div class='goodcode'></div>

```shell
# If inside a function remember to declare the loop variable as
# a local to avoid it leaking into the global environment:
local dir
for dir in "${dirs_to_cleanup[@]}"; do
  if [[ -d "${dir}/${SESSION_ID}" ]]; then
    log_date "Cleaning up old files in ${dir}/${SESSION_ID}"
    rm "${dir}/${SESSION_ID}/"* || error_message
  else
    mkdir -p "${dir}/${SESSION_ID}" || error_message
  fi
done
```

虽然 for 循环中可以[省略 `in "$@"`](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html#index-for)，但为清晰起见，建议始终写上。

<div class='goodcode'></div>

```shell
for arg in "$@"; do
  echo "argument: ${arg}"
done
```

<a id="s5.5-case-statement"></a>

### case 语句

*   各分支缩进 2 个空格。
*   单行分支在模式的右圆括号之后和 `;;` 之前各留一个空格。
*   较长或有多条命令的分支应拆成多行，模式、操作和 `;;` 分行写。

匹配表达式比 `case` 和 `esac` 多缩进一级。多行操作再多缩进一级。通常无须给匹配表达式加引号。模式表达式前不加左圆括号。避免使用 `;&` 和 `;;&` 这两种写法。

<div class='goodcode'></div>

```shell
case "${expression}" in
  a)
    variable="…"
    some_command "${variable}" "${other_expr}" …
    ;;
  absolute)
    actions="relative"
    another_command "${actions}" "${other_expr}" …
    ;;
  *)
    error "Unexpected expression '${expression}'"
    ;;
esac
```

只要表达式仍然易读，简单命令可以与模式<i>以及</i> `;;` 写在同一行。处理单字母选项时往往适合这样写。如果一行放不下所有操作，模式独占一行，接着写操作，最后把 `;;` 单独写在一行。若写在同一行，在模式右圆括号后和 `;;` 前各留一个空格。

<div class='goodcode'></div>

```shell
verbose='false'
aflag=''
bflag=''
files=''
while getopts 'abf:v' flag; do
  case "${flag}" in
    a) aflag='true' ;;
    b) bflag='true' ;;
    f) files="${OPTARG}" ;;
    v) verbose='true' ;;
    *) error "Unexpected option ${flag}" ;;
  esac
done
```

<a id="s5.6-variable-expansion"></a>

### 变量展开

优先级从高到低依次为保持现有风格、给变量加引号、优先用 `"${var}"` 而少用 `"$var"`。

这些是强烈推荐的准则，并非硬性规定。即便如此，也不应轻视或淡化它们的重要性。

以下按优先级排列。

*   与现有代码保持一致。
*   给变量加引号，参见下文的[引号](#quoting)一节。
*   除非确有必要或能避免严重歧义，否则不要用花括号包围单字符的 Shell 特殊参数或位置参数。

其他变量尽量都用花括号包围。

<div class='goodcode'></div>

```shell
# Section of *recommended* cases.

# Preferred style for 'special' variables:
echo "Positional: $1" "$5" "$3"
echo "Specials: !=$!, -=$-, _=$_. ?=$?, #=$# *=$* @=$@ \$=$$ …"

# Braces necessary:
echo "many parameters: ${10}"

# Braces avoiding confusion:
# Output is "a0b0c0"
set -- a b c
echo "${1}0${2}0${3}0"

# Preferred style for other variables:
echo "PATH=${PATH}, PWD=${PWD}, mine=${some_var}"
while read -r f; do
  echo "file=${f}"
done < <(find /tmp)
```

<div class='badcode'></div>

```shell
# Section of *discouraged* cases

# Unquoted vars, unbraced vars, brace-delimited single letter
# shell specials.
echo a=$avar "b=$bvar" "PID=${$}" "${1}"

# Confusing use: this is expanded as "${1}0${2}0${3}0",
# not "${10}${20}${30}
set -- a b c
echo "$10$20$30"
```

注意，`${var}` 中的花括号*不*起引号的作用。*还必须*使用双引号。

<a id="s5.7-quoting"></a>
<a id="quoting"></a>

### 引号

*   字符串含变量、命令替换、空格或 Shell 元字符时，始终加引号。例外是经过仔细考虑后确实需要不加引号的展开，或使用 Shell 内部整数（见下一条）。
*   用数组安全地引用一组元素，尤其是命令行标志。参见下文的[数组](#arrays)。
*   定义为整数的 Shell 内部只读[特殊变量](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html)可以不加引号，如 `$?`、`$#`、`$$`、`$!`。为保持一致，建议给有名称的内部整数变量（如 PPID）加引号。
*   对于表示普通单词的字符串，优先加引号。命令选项和路径名另当别论。
*   注意 `[[ … ]]` 中模式匹配的引号规则。参见下文的[测试、`[ … ]` 和 `[[ … ]]`](#tests)一节。
*   使用 `"$@"`，除非有明确理由使用 `$*`，例如只需将参数追加到消息或日志的字符串中。

<div class='goodcode'></div>

```shell
# 'Single' quotes indicate that no substitution is desired.
# "Double" quotes indicate that substitution is required/tolerated.

# Simple examples

# "quote command substitutions"
# Note that quotes nested inside "$()" don't need escaping.
flag="$(some_command and its args "$@" 'quoted separately')"

# "quote variables"
echo "${flag}"

# Use arrays with quoted expansion for lists.
declare -a FLAGS
FLAGS=( --foo --bar='baz' )
readonly FLAGS
mybinary "${FLAGS[@]}"

# It's ok to not quote internal integer variables.
if (( $# > 3 )); then
  echo "ppid=${PPID}"
fi

# "never quote literal integers"
value=32
# "quote command substitutions", even when you expect integers
number="$(generate_number)"

# "prefer quoting words", not compulsory
readonly USE_INTEGER='true'

# "quote shell meta characters"
echo 'Hello stranger, and well met. Earn lots of $$$'
echo "Process $$: Done making \$\$\$."

# "command options or path names"
# ($1 is assumed to contain a value here)
grep -li Hugo /dev/null "$1"

# Less simple examples
# "quote variables, unless proven false": ccs might be empty
git send-email --to "${reviewers}" ${ccs:+"--cc" "${ccs}"}

# Positional parameter precautions: $1 might be unset
# Single quotes leave regex as-is.
grep -cP '([Ss]pecial|\|?characters*)$' ${1:+"$1"}

# For passing on arguments,
# "$@" is right almost every time, and
# $* is wrong almost every time:
#
# * $* and $@ will split on spaces, clobbering up arguments
#   that contain spaces and dropping empty strings;
# * "$@" will retain arguments as-is, so no args
#   provided will result in no args being passed on;
#   This is in most cases what you want to use for passing
#   on arguments.
# * "$*" expands to one argument, with all args joined
#   by (usually) spaces,
#   so no args provided will result in one empty string
#   being passed on.
#
# Consult
# https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html and
# https://mywiki.wooledge.org/BashGuide/Arrays for more

(set -- 1 "2 two" "3 three tres"; echo $#; set -- "$*"; echo "$#, $@")
(set -- 1 "2 two" "3 three tres"; echo $#; set -- "$@"; echo "$#, $@")
```

<a id="s6-features-and-bugs"></a>

## 特性与常见错误

<a id="s6.1-shellcheck"></a>

### ShellCheck

[ShellCheck 项目](https://www.shellcheck.net/)能找出 Shell 脚本中的常见错误并发出警告。无论脚本大小，都建议使用。

<a id="s6.2-command-substitution"></a>

### 命令替换

使用 `$(command)` 代替反引号。

反引号嵌套时，内部的反引号需要用 `\ ` 转义。`$(command)` 嵌套时格式不变，更容易阅读。

示例

<div class='goodcode'></div>

```shell
# This is preferred:
var="$(command "$(command1)")"
```

<div class='badcode'></div>

```shell
# This is not:
var="`command \`command1\``"
```

<a id="s6.3-tests"></a>

<a id="tests"></a>

### 测试、`[ … ]` 和 `[[ … ]]`

优先使用 `[[ … ]]`，少用 `[ … ]`、`test` 和 `/usr/bin/[`。

`[[ … ]]` 可以减少错误，因为 `[[` 和 `]]` 之间不会展开路径名或分词。此外，`[[ … ]]` 支持模式匹配和正则表达式匹配，而 `[ … ]` 不支持。

<div class='goodcode'></div>

```shell
# This ensures the string on the left is made up of characters in
# the alnum character class followed by the string name.
# Note that the RHS should not be quoted here.
if [[ "filename" =~ ^[[:alnum:]]+name ]]; then
  echo "Match"
fi

# This matches the exact pattern "f*" (Does not match in this case)
if [[ "filename" == "f*" ]]; then
  echo "Match"
fi
```

<div class='badcode'></div>

```shell
# This gives a "too many arguments" error as f* is expanded to the
# contents of the current directory. It might also trigger the
# "unexpected operator" error because `[` does not support `==`, only `=`.
if [ "filename" == f* ]; then
  echo "Match"
fi
```

详细说明见 [Bash 常见问题](https://tiswww.case.edu/php/chet/bash/FAQ)中的 E14。

<a id="s6.4-testing-strings"></a>
<a id="testing-strings"></a>

### 字符串测试

尽可能使用引号代替填充字符。

Bash 能在测试中正确处理空字符串。因此，请直接测试字符串是否为空或与空字符串比较，避免添加填充字符，这样代码也更易读。

<div class='goodcode'></div>

```shell
# Do this:
if [[ "${my_var}" == "some_string" ]]; then
  do_something
fi

# -z (string length is zero) and -n (string length is not zero) are
# preferred over testing for an empty string
if [[ -z "${my_var}" ]]; then
  do_something
fi

# This is OK (ensure quotes on the empty side), but not preferred:
if [[ "${my_var}" == "" ]]; then
  do_something
fi
```

<div class='badcode'></div>

```shell
# Not this:
if [[ "${my_var}X" == "some_stringX" ]]; then
  do_something
fi
```

为避免测试意图不清，显式使用 `-z` 或 `-n`。

<div class='goodcode'></div>

```shell
# Use this
if [[ -n "${my_var}" ]]; then
  do_something
fi
```

<div class='badcode'></div>

```shell
# Instead of this
if [[ "${my_var}" ]]; then
  do_something
fi
```

判断相等时，虽然两者都有效，但为清晰起见应使用 `==` 而少用 `=`。前者有助于养成使用 `[[` 的习惯，后者容易与赋值混淆。注意，`<` 和 `>` 在 `[[ … ]]` 中按字典序比较。数值比较请使用 `(( … ))` 或 `-lt` 和 `-gt`。

<div class='goodcode'></div>

```shell
# Use this
if [[ "${my_var}" == "val" ]]; then
  do_something
fi

if (( my_var > 3 )); then
  do_something
fi

if [[ "${my_var}" -gt 3 ]]; then
  do_something
fi
```

<div class='badcode'></div>

```shell
# Instead of this
if [[ "${my_var}" = "val" ]]; then
  do_something
fi

# Probably unintended lexicographical comparison.
if [[ "${my_var}" > 3 ]]; then
  # True for 4, false for 22.
  do_something
fi
```

<a id="s6.5-wildcard-expansion-of-filenames"></a>

### 文件名通配符展开

用通配符展开文件名时，请显式指定路径。

文件名可能以 `-` 开头，因此用 `./*` 展开通配符比用 `*` 安全得多。

<div class='badcode'></div>

```shell
# Here's the contents of the directory:
# -f  -r  somedir  somefile

# Incorrectly deletes almost everything in the directory by force
psa@bilby$ rm -v *
removed directory: `somedir'
removed `somefile'
```

<div class='goodcode'></div>

```shell
# As opposed to:
psa@bilby$ rm -v ./*
removed `./-f'
removed `./-r'
rm: cannot remove `./somedir': Is a directory
removed `./somefile'
```

<a id="s6.6-eval"></a>

### eval

应避免使用 `eval`。

用 eval 给变量赋值时，输入会被改写，还可能设置一些事先无法检查的变量。

<div class='badcode'></div>

```shell
# What does this set?
# Did it succeed? In part or whole?
eval $(set_my_variables)

# What happens if one of the returned values has a space in it?
variable="$(eval some_function)"
```

<a id="s6.7-arrays"></a>
<a id="arrays"></a>

### 数组

应使用 Bash 数组保存元素列表，避免复杂的引号问题。参数列表尤其如此。不要用数组构建更复杂的数据结构（参见上文的[何时使用 Shell](#when-to-use-shell)）。

数组存储一组有序字符串，可以安全地展开为各个元素，供命令或循环使用。

避免用一个字符串表示多个命令参数，否则难免要用 `eval` 或尝试在字符串中嵌套引号。这样既不可靠也不易读，还会造成不必要的复杂性。

<div class='goodcode'></div>

```shell
# An array is assigned using parentheses, and can be appended to
# with +=( … ).
declare -a flags
flags=(--foo --bar='baz')
flags+=(--greeting="Hello ${name}")
mybinary "${flags[@]}"
```

<div class='badcode'></div>

```shell
# Don’t use strings for sequences.
flags='--foo --bar=baz'
flags+=' --greeting="Hello world"'  # This won’t work as intended.
mybinary ${flags}
```

<div class='badcode'></div>

```shell
# Command expansions return single strings, not arrays. Avoid
# unquoted expansion in array assignments because it won’t
# work correctly if the command output contains special
# characters or whitespace.

# This expands the listing output into a string, then does special keyword
# expansion, and then whitespace splitting.  Only then is it turned into a
# list of words.  The ls command may also change behavior based on the user's
# active environment!
declare -a files=($(ls /directory))

# The get_arguments writes everything to STDOUT, but then goes through the
# same expansion process above before turning into a list of arguments.
mybinary $(get_arguments)
```

<a id="s6.7.1-arrays-pros"></a>

#### 数组的优点

*   用数组表示列表可以避免令人困惑的引号语义。否则就容易误入在字符串中嵌套引号的歧途。
*   数组可以安全地存储任意字符串序列，包括含空白字符的字符串。

<a id="s6.7.2-arrays-cons"></a>

#### 数组的缺点

使用数组可能增加脚本的复杂度。

<a id="s6.7.3-arrays-decision"></a>

#### 数组使用结论

应使用数组安全地创建和传递列表。尤其是在构建一组命令参数时，用数组可避免混乱的引号问题。访问数组时，使用带引号的展开方式 `"${array[@]}"`。如果需要更高级的数据处理，请完全避免使用 Shell 脚本，参见[上文](#when-to-use-shell)。

<a id="s6.8-pipes-to-while"></a>

### 通过管道向 while 传递数据

优先使用进程替换或内置命令 `readarray`（Bash 4 及以上），避免用管道将数据传给 `while`。管道会创建子 Shell，所以管道中对变量的修改不会传回父 Shell。

通过管道向 `while` 传递数据时，隐式创建的子 Shell 可能引入难以排查的隐蔽错误。

<div class='badcode'></div>

```shell
last_line='NULL'
your_command | while read -r line; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done

# This will always output 'NULL'!
echo "${last_line}"
```

进程替换也会创建子 Shell，但可以将子 Shell 的输出重定向给 `while`，同时让 `while` 或其他命令留在当前 Shell 中。

<div class='goodcode'></div>

```shell
last_line='NULL'
while read line; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done < <(your_command)

# This will output the last non-empty line from your_command
echo "${last_line}"
```

另一种做法是用内置命令 `readarray` 将文件读入数组，再遍历数组。注意，出于相同的原因，`readarray` 也要配合进程替换使用，不能用管道。这样做的好处是生成循环输入的代码位于循环之前。

<div class='goodcode'></div>

```shell
last_line='NULL'
readarray -t lines < <(your_command)
for line in "${lines[@]}"; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done
echo "${last_line}"
```

> 注意，使用 `for var in $(...)` 这类 for 循环遍历输出时务必小心，因为输出按空白字符切分，并非逐行切分。有时可以确定输出不会含意料之外的空白字符，这时是安全的。如果无法确定，或这样写无助于提高可读性（例如 `$(...)` 中有很长的命令），用 `while read` 循环或 `readarray` 往往更安全、更清楚。

<a id="s6.9-arithmetic"></a>

### 算术运算

始终使用 `(( … ))` 或 `$(( … ))`，不要用 `let`、`$[ … ]` 或 `expr`。

绝不使用 `$[ … ]` 语法、`expr` 命令或 `let` 内置命令。

`<` 和 `>` 在 `[[ … ]]` 表达式内按字典序比较，不做数值比较（参见[字符串测试](#testing-strings)）。数值比较最好*完全不用* `[[ … ]]`，改用 `(( … ))`。

建议避免将 `(( … ))` 作为独立语句使用，在其他情况下也要留意表达式求值为零的情况。

-   启用 `set -e` 时尤其要注意。例如，`set -e; i=0; (( i++ ))` 会导致 Shell 退出。

<div class='goodcode'></div>

```shell
# Simple calculation used as text - note the use of $(( … )) within
# a string.
echo "$(( 2 + 2 )) is 4"

# When performing arithmetic comparisons for testing
if (( a < b )); then
  …
fi

# Some calculation assigned to a variable.
(( i = 10 * j + 400 ))
```

<div class='badcode'></div>

```shell
# This form is non-portable and deprecated
i=$[2 * 10]

# Despite appearances, 'let' isn't one of the declarative keywords,
# so unquoted assignments are subject to globbing wordsplitting.
# For the sake of simplicity, avoid 'let' and use (( … ))
let i="2 + 2"

# The expr utility is an external program and not a shell builtin.
i=$( expr 4 + 4 )

# Quoting can be error prone when using expr too.
i=$( expr 4 '*' 4 )
```

即使不考虑风格，Shell 内置的算术运算也比 `expr` 快很多倍。

使用变量时，`${var}` 和 `$var` 这两种形式在 `$(( … ))` 中都可以省略。Shell 会自动查找 `var`，省略 `${…}` 可让代码更简洁。这与前面始终使用花括号的规则略有冲突，所以仅作为建议。

<div class='goodcode'></div>

```shell
# N.B.: Remember to declare your variables as integers when
# possible, and to prefer local variables over globals.
local -i hundred="$(( 10 * 10 ))"
declare -i five="$(( 10 / 2 ))"

# Increment the variable "i" by three.
# Note that:
#  - We do not write ${i} or $i.
#  - We put a space after the (( and before the )).
(( i += 3 ))

# To decrement the variable "i" by five:
(( i -= 5 ))

# Do some complicated computations.
# Note that normal arithmetic operator precedence is observed.
hr=2
min=5
sec=30
echo "$(( hr * 3600 + min * 60 + sec ))" # prints 7530 as expected
```

<a id="s6.10-aliases"></a>

## 别名

虽然别名常见于 `.bashrc` 文件中，但脚本中应避免使用。正如 [Bash 手册](https://www.gnu.org/software/bash/manual/html_node/Aliases.html)所说，

> 几乎所有情况下，都应优先使用 Shell 函数而非别名。

别名用起来很麻烦，其内容需要仔细加引号和转义，而且出错了也不容易察觉。

<div class='badcode'></div>

```shell
# this evaluates $RANDOM once when the alias is defined,
# so the echo'ed string will be the same on each invocation
alias random_name="echo some_prefix_${RANDOM}"
```

函数涵盖别名的全部功能，还能做得更多，应始终优先使用。

<div class='goodcode'></div>

```shell
random_name() {
  echo "some_prefix_${RANDOM}"
}

# Note that unlike aliases function's arguments are accessed via $@
fancy_ls() {
  ls -lh "$@"
}
```

<a id="s7-naming-conventions"></a>

## 命名约定

<a id="s7.1-function-names"></a>

### 函数名

使用小写字母，单词间用下划线分隔。独立函数无须命名空间。库可以给所有函数加上库名或包名前缀，用 `::` 分隔包名，从而创建命名空间。

某些场景（如交互式 Shell 的自动补全）对冒号分隔的名称支持不佳，此时请避免使用命名空间。

函数名后必须加圆括号。关键字 `function` 可选，但整个项目内用法必须一致。

与 Google 的其他语言一样，左花括号必须与函数名在同一行，函数名和圆括号之间不留空格。

<div class='goodcode'></div>

```shell
# Single function
my_func() {
  …
}

# Part of a package
mypackage::my_func() {
  …
}
```

函数名后有“()”时，`function` 关键字是多余的，但有助于快速识别函数。

<a id="s7.2-variable-names"></a>

### 变量名

规则与函数名相同。

循环变量的名称应与被遍历的变量名相呼应。

<div class='goodcode'></div>

```shell
for zone in "${zones[@]}"; do
  something_with "${zone}"
done
```

<a id="s7.3-constants-and-environment-variable-names"></a>
<a id="s7.5-read-only-variables"></a>

### 常量、环境变量和只读变量

常量及所有导出到环境的变量都应全大写，用下划线分隔，并在文件开头声明。

<div class='goodcode'></div>

```shell
# Constant
readonly PATH_TO_FILES='/some/path'

# Both constant and exported to the environment
declare -xr ORACLE_SID='PROD'
```

为清晰起见，建议使用 `readonly` 或 `export` 代替等效的 `declare` 命令。可以依次执行两者，如下所示。

<div class='goodcode'></div>

```shell
# Constant
readonly PATH_TO_FILES='/some/path'
export PATH_TO_FILES
```

可以在运行时或条件语句中设置常量，但随后应立即将其设为只读。

<div class='goodcode'></div>

```shell
ZIP_VERSION="$(dpkg --status zip | sed -n 's/^Version: //p')"
if [[ -z "${ZIP_VERSION}" ]]; then
  ZIP_VERSION="$(pacman -Q --info zip | sed -n 's/^Version *: //p')"
fi
if [[ -z "${ZIP_VERSION}" ]]; then
  handle_error_and_quit
fi
readonly ZIP_VERSION
```

<a id="s7.4-source-filenames"></a>

### 源文件名

使用小写，必要时用下划线分隔单词。

这样做是为了与 Google 的其他代码风格一致。使用 `maketemplate` 或 `make_template`，不用 `make-template`。

<a id="s7.5-use-local-variables"></a>
<a id="s7.6-use-local-variables"></a>

### 使用局部变量

用 `local` 声明函数专用的变量。

声明时使用 `local`，确保局部变量只在函数及其调用的子函数中可见。这样可以避免污染全局命名空间，也能防止意外改写函数外可能另有用途的变量。

如果赋值来自命令替换，声明和赋值必须分成两条语句，因为内置命令 `local` 不会传递命令替换的退出码。

<div class='goodcode'></div>

```shell
my_func2() {
  local name="$1"

  # Separate lines for declaration and assignment:
  local my_var
  my_var="$(my_func)"
  (( $? == 0 )) || return

  …
}
```

<div class='badcode'></div>

```shell
my_func2() {
  # DO NOT do this:
  # $? will always be zero, as it contains the exit code of 'local', not my_func
  local my_var="$(my_func)"
  (( $? == 0 )) || return

  …
}
```

<a id="s7.6-function-location"></a>
<a id="s7.7-function-location"></a>

### 函数位置

将所有函数集中放在常量之后。不要在函数间夹杂可执行代码，否则会使代码难以理解，调试时还可能出现意外。

如果有函数，就把它们集中放在文件开头附近。声明函数之前，只允许引入文件、写 `set` 语句和设置常量。

<a id="s7.7-main"></a>
<a id="s7.8-main"></a>

### main

如果脚本足够长，已经包含至少一个其他函数，就必须定义名为 `main` 的函数。

为方便定位程序入口，将主程序放入名为 `main` 的函数，并将其作为文件中最后一个函数。这样既与其余代码保持一致，又能将更多变量声明为 `local`（主程序不在函数中就做不到这一点）。文件最后一个非注释行应调用 `main`。

<div class='goodcode'></div>

```shell
main "$@"
```

显然，只有线性流程的短脚本用 `main` 过于繁琐，因此不强制要求。

<a id="s8-calling-commands"></a>

## 调用命令

<a id="s8.1-checking-return-values"></a>

### 检查返回值

始终检查返回值，并提供有意义的返回值。

对于未使用管道的命令，用 `$?` 或直接用 `if` 语句检查即可。

示例

<div class='goodcode'></div>

```shell
if ! mv "${file_list[@]}" "${dest_dir}/"; then
  echo "Unable to move ${file_list[*]} to ${dest_dir}" >&2
  exit 1
fi

# Or
mv "${file_list[@]}" "${dest_dir}/"
if (( $? != 0 )); then
  echo "Unable to move ${file_list[*]} to ${dest_dir}" >&2
  exit 1
fi
```

Bash 还提供 `PIPESTATUS` 变量，可以检查管道各段的返回码。如果只需判断整个管道是否成功，可以采用以下写法。

<div class='goodcode'></div>

```shell
tar -cf - ./* | ( cd "${dir}" && tar -xf - )
if (( PIPESTATUS[0] != 0 || PIPESTATUS[1] != 0 )); then
  echo "Unable to tar files to ${dir}" >&2
fi
```

不过，执行任何其他命令都会覆盖 `PIPESTATUS`。如果要根据管道出错的位置采取不同措施，必须在命令运行后立即将 `PIPESTATUS` 赋给其他变量（别忘了 `[` 也是命令，会覆盖 `PIPESTATUS`）。

<div class='goodcode'></div>

```shell
tar -cf - ./* | ( cd "${DIR}" && tar -xf - )
return_codes=( "${PIPESTATUS[@]}" )
if (( return_codes[0] != 0 )); then
  do_something
fi
if (( return_codes[1] != 0 )); then
  do_something_else
fi
```

<a id="s8.2-builtin-commands-vs-external-commands"></a>

### 内置命令与外部命令

如果既能调用 Shell 内置命令，也能启动独立进程，请选择内置命令。

我们倾向于使用[*参数展开*](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html)等由 `bash` 提供的内置功能，因为它们效率更高、更健壮、可移植性更好（尤其是与 `sed` 等工具相比）。另请参阅 [`=~` 运算符](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html#index-_005b_005b)。

示例

<div class='goodcode'></div>

```shell
# Prefer this:
addition="$(( X + Y ))"
substitution="${string/#foo/bar}"
if [[ "${string}" =~ foo:(\d+) ]]; then
  extraction="${BASH_REMATCH[1]}"
fi
```

<div class='badcode'></div>

```shell
# Instead of this:
addition="$(expr "${X}" + "${Y}")"
substitution="$(echo "${string}" | sed -e 's/^foo/bar/')"
extraction="$(echo "${string}" | sed -e 's/foo:\([0-9]\)/\1/')"
```

<a id="s9-conclusion"></a>

## 拿不准时，保持一致

整个代码库采用统一风格，能让我们专注于其他更重要的问题，也便于自动化。许多以“保持一致”为由制定的规则，归根结底都是“选一种就好，别再纠结”。在这些问题上允许自由选择的潜在价值，抵不过大家为此争论的成本。

不过，一致性也有限度。在缺乏明确技术依据和长期方向时，它能帮助我们作出选择。通常不能以一致性为由固守旧风格，忽视新风格的好处，以及代码库随时间推移逐渐趋向新风格的趋势。
