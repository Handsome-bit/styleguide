# Google Common Lisp 风格指南

## 引言

本指南就 Common Lisp 代码的格式、结构和风格提出建议，不涉及 Common Lisp 入门教学。维护已有代码时，应权衡遵循这些建议和保持现有代码风格一致各自的好处。

欢迎就如何改进本指南提出建设性意见。如果发现本文有误，可以在 [GitHub 问题跟踪系统](https://github.com/google/styleguide/issues)中提交问题。由于本仓库包含多种语言的风格指南，请在问题标题中加上“[Lisp]”。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

### 参考资料

-   有关在 Google 高效编写 Lisp 程序的指导，请参阅 [Google Lisp 高效编程指南](lispprogrammingguide.md)。

-   关于语言的基础知识，请参阅[《实用 Common Lisp 编程》](https://www.gigamonkeys.com/book/)。

-   语言参考资料请查阅 [Common Lisp HyperSpec](https://www.lispworks.com/documentation/HyperSpec/Front/index.htm)。

-   如需更详细的风格建议，可以带着审慎的态度阅读 [Peter Norvig 和 Kent Pitman 的风格指南](https://www.cs.umd.edu/~nau/cmsc421/norvig-lisp-style.pdf)。

## 已有代码

-   边写边修正旧代码。
-   大规模修改代码风格前，应先告知其他人。

很多 Lisp 代码写于本指南问世之前。在日常编码中遇到不符合规范的地方，应顺手修正，但仅限于容易修正且不会大幅增加变更规模的情况。此时可以考虑将风格修正拆成单独的变更。

在事先告知其他开发者并与他们协调之前，绝不能批量修正违规之处，以免让本就不易的大型分支合并更加困难。

## 格式

<a id="punctuation-spelling-and-grammar"></a>

### 标点、拼写和语法

-   注释和代码中的拼写要正确。
-   注释和文档中的语法要正确。

注意标点、拼写和语法。认真写好的注释更容易阅读。

注释应和叙述性文字一样易读，正确使用大小写和标点。许多情况下，完整句子比句子片段更易读。较短的注释，如代码行尾的注释，有时可以不那么正式，但应保持风格一致。

### 行长

-   设置源代码格式时，确保每行不超过 100 个字符。

有一定的行长限制总比完全没有好。过去的文本终端让 80 列成为标准。如今，良好的风格鼓励使用表意明确的变量名和函数名，因此允许 100 列似乎更合适。

### 形式的长度

-   顶层形式应尽量短小，职责集中。

较长的顶层形式（如函数和宏）有时也很合适，因此不对长度设硬性上限。如果函数或宏超过约 40 行，考虑能否在不损害程序结构的前提下拆分。

即使很长的形式现在运行得无懈可击，几个月后有人修改时也可能加进新行为，从而引入难以发现的缺陷。让形式保持简短、简单，便于他人阅读和修改代码。

不要害怕修改已有代码。如果函数太长，以致难以调试，或者有些代码在多处都能用到，请考虑把函数拆成更小、更容易管理的部分。

### 缩进

-   使用空格缩进代码，不要使用制表符。
-   绑定形式中的绑定数据应遵循以下规则。
    -   另起一行时缩进四个空格，或
    -   在其他情况下与第一个绑定数据形式对齐。
-   绑定形式的主体应遵循以下规则。
    -   另起一行时缩进两个空格，或
    -   在其他情况下与主体中的第一个形式对齐。
-   函数调用中的参数应遵循以下规则。
    -   另起一行时与调用本身对齐，或
    -   在其他情况下与第一个参数对齐。
-   函数和宏声明中的特殊参数（`&key`、`&optional` 等）应遵循以下规则。
    -   另起一行时与特殊参数声明对齐，或
    -   在其他情况下与第一个特殊参数对齐。
-   函数的全部参数最好按以下方式排列。
    -   尽量全部放在一行，或
    -   放不下时每行一个参数。
-   loop 形式的参数（循环关键字）及这些参数各自的参数应遵循以下规则。
    -   第一个参数另起一行时缩进两个空格，或
    -   在其他情况下与第一个参数对齐。

Emacs 中 Common Lisp 的缩进功能由 cl-indent 库提供。最新版 cl-indent 随 [SLIME](https://www.common-lisp.net/project/slime/) 一起发布（位于 contrib/slime-cl-indent.el）。安装 SLIME 后，按照[这些说明](https://www.common-lisp.net/project/slime/doc/html/Loading-Contribs.html)设置 Emacs，让它自动加载 SLIME，并在调用 slime-setup 时把 slime-indentation 加入要加载的 contrib 库列表。

最好使用 SLIME 提供的默认缩进设置。必要时，可以自定义缩进参数，让现有项目整体保持一致的缩进风格。可以用 define-common-lisp-style 的 :variables 自定义参数，用 :indentation 指定某些形式的缩进方式。创建行为类似宏或特殊运算符、缩进方式与常规函数调用不同的形式（如 defun、labels 或 let）时，这一点尤其有用。为 'lisp-mode-hook 添加调用 common-lisp-set-style 的[钩子](https://www.gnu.org/software/emacs/manual/html_node/emacs/Hooks.html)，自动设置适当的风格。

用缩进让复杂的函数调用更容易阅读。如果一次调用无法放在一行内，或函数接受很多参数，可以考虑在参数之间换行，让每个参数独占一行。但换行方式不能让人难以判断函数接受多少个参数，或某个参数形式从哪里开始、在哪里结束。

<div class='badcode'></div>

```lisp
;; Ow, my eyes!
(do-something first-argument second-argument (lambda (x)
  (frob x)) fourth-argument last-argument)
```

<div class='goodcode'></div>

```lisp
;; This looks nicer.
(do-something first-argument
              second-argument
              (lambda (x) (frob x))
              fourth-argument
              last-argument)
```

按惯例，绑定形式的主体相对于该形式缩进两个空格，主体之前的绑定数据通常缩进四个空格。函数调用的各实参与第一个实参对齐。如果第一个实参独占一行，则与函数名对齐。

<div class='goodcode'></div>

```lisp
(multiple-value-bind (a b c d)
    (function-returning-four-values x y)
  (declare (ignore c))
  (something-using a)
  (also-using b d))
```

必须设置编辑器，避免在所编辑的文件中插入制表符。当不同编辑器对一个制表符代表多少个空格的理解不同时，制表符就会引起混乱。在 Emacs 中执行 `(setq-default indent-tabs-mode nil)`。

### 文件头

-   每个源文件开头都应简要描述文件内容。
-   描述之后写 `in-package` 声明。
-   避免在文件级使用 `(declaim (optimize ...))` 声明。确有需要时，在 `in-package` 声明后写出。

每个源文件开头都应简要描述该文件的内容。

描述之后，每个文件的代码主体都应以 `(in-package #:package-name)` 形式开头。

紧随 `in-package` 形式之后，应列出 `ASDF` 的 `:around-compile` 钩子没有涵盖的所有文件专用 `(declaim (optimize ...))` 声明。注意，应尽量采用作用域更小的声明，避免在文件级使用 `(declaim (optimize ...))` 声明。

<div class='goodcode'></div>

```lisp
;;;; Variable length encoding for integers and floating point numbers.

(in-package #:varint)
(declaim #.*optimize-default*)
```

文件开头不应包含作者信息。版本控制系统能提供更准确的信息，而这类署名只会引起混乱和烦恼。实际上，加入署名时的主要作者未必是最终对文件贡献最大的人，更未必是当前负责人。

不应在单个源代码文件中包含版权信息。计划作为独立文件分发的文件除外。

### 垂直空白

-   所有顶层形式之间都留一个空行
    -   简单（单行）且密切相关的形式之间可以省去空行。

顶层形式（如函数定义）之间应留一个空行。作为例外，同类、简单且密切相关的定义形式之间可以省去空行，例如一组相关的类型声明或常量定义。

<div class='goodcode'></div>

```lisp
(defconstant +mix32+ #x12b9b0a1 "pi, an arbitrary number")
(defconstant +mix64+ #x2b992ddfa23249d6 "more digits of pi")

(defconstant +golden-ratio32+ #x9e3779b9 "the golden ratio")
(defconstant +golden-ratio64+ #xe08c1d668b756f82 "more digits of the golden ratio")

(defmacro incf32 (x y)
  "Like INCF, but for integers modulo 2**32"
  `(setf ,x (logand (+ ,x ,y) #xffffffff)))
(defmacro incf64 (x y)
  "Like INCF, but for integers modulo 2**64"
  `(setf ,x (logand (+ ,x ,y) #xffffffffffffffff)))
```

可以用空行分隔复杂函数中的各个部分。不过，一般应把大函数拆成多个小函数，避免单靠增加垂直空白来改善可读性。如果不能拆分，请用 `;;` 注释说明函数中每个分隔出来的部分的作用。

### 水平空白

-   不要在左括号之后或右括号之前插入空格。
-   函数和宏的参数之间插入一个空格。
-   不要用空白字符在水平方向上对齐形式。
-   除非要结束顶层 `eval-when` 形式，否则不要把括号单独放在一行。

左括号之后或右括号之前不得有水平空白字符。

不要把右括号单独放在一行。末尾连续出现的一组右括号必须写在同一行。

<div class='badcode'></div>

```lisp
;; These parentheses pull more attention, hurting readability. This also isn't
;; conventional Lisp style.
    ( defun factorial ( limit )
      ( let (( product 1 ))
        ( loop for i from 1 upto limit
              do (setf product ( * product i ) ) )
        product
      )
    )
```

<div class='goodcode'></div>

```lisp
;; This is easier to read, and avoids a hanging-braces style that is not
;; conventionally used by Lisp programmers.
(defun factorial (limit)
  (let ((product 1))
    (loop for i from 1 upto limit
          do (setf product (* product i)))
    product))
```

形式之间只应使用一个空格。

不要用空格将连续多行中间的形式按列对齐。有一种例外，代码存在重要却不易看出的对称性，而你想强调这种对称性。

<div class='badcode'></div>

```lisp
;; The cost of maintaining this sort of formatting and the inconsistent
;; horizontal spacing outweighs the readability benefit of vertical alignment.
(let* ((low    1)
       (high   2)
       (sum    (+ (* low low) (* high high))))
  ...)
```

<div class='goodcode'></div>

```lisp
;; Consistent horizontal spacing is preferred.
(let* ((low 1)
       (high 2)
       (sum (+ (* low low) (* high high))))
  ...)
```

嵌套形式跨越多行时必须对齐。

<div class='badcode'></div>

```lisp
;; Hard to visually grasp how deeply each form is nested.
(defun munge (a b c)
(* (+ a b)
c))
```

<div class='goodcode'></div>

```lisp
;; Indentation helps the reader parse the nesting of forms.
(defun munge (a b c)
  (* (+ a b)
     c))
```

当一个 `eval-when` 形式包裹多个定义时，可以打破括号不得独占一行的规则。此时在右括号后写上注释 `; eval-when`。

## 文档

### 文档字符串

-   只要语言允许，就使用文档字符串。
-   为所有顶层函数、类型、类、变量和宏编写文档字符串。
-   记录如何使用函数，包括它的参数、返回值和副作用，无须描述代码的工作原理。
-   当泛型函数的某个特化违反文档字符串中规定的契约时，请记录该特化。务必避免违反契约。

除非某段代码已经明显到不言自明，否则请用文档字符串（docstring）为它编写文档。

文档字符串面向使用你代码的程序员。编程工具（如 IDE）或 REPL 查询（如 `(describe 'foo)`）可以从函数、类型、类、变量和宏中提取并显示文档字符串，也可以据此生成网页文档或其他参考资料。因此，文档字符串是记录 API 的理想位置。它们应说明如何使用代码（包括要避开的陷阱）。至于代码如何工作、哪里还需要完善，则放在注释里。

定义顶层函数、类型、类、变量和宏时，请提供文档字符串。一般来说，凡是语言允许的地方，都应添加文档字符串。

对函数而言，文档字符串应描述函数的契约，包括函数做什么、参数表示什么、返回什么值，以及可能发出哪些条件信号。应选择适当的抽象层次，说明预期含义，避免只讲语法。在文档字符串中，函数参数等 Lisp 符号的名称要大写。例如，“The value of LENGTH must be an integer.”（LENGTH 的值必须是整数。）

<div class='goodcode'></div>

```lisp
(defun small-prime-number-p (n)
  "True if N, an integer, is a prime number."
  ...)

(defgeneric clear-table (table)
  (:documentation
    "Like clrhash, empties TABLE of all associations, and returns TABLE."))
```

较长的文档字符串可以先用简短的一句话概括，再写详细的正文。

提到类型名称时，可以用开头的反引号和结尾的单引号将符号括起来。Emacs 会高亮该类型，提醒读者可以用 M-. 跳转到符号定义。

<div class='goodcode'></div>

```lisp
(defun bag-tag-expected-itinerary (bag-tag)
  "Return a list of `legacy-pnr-pax-segment' objects representing
  the expected itinerary of the `bag-tag' object, BAG-TAG."
  ...)
```

如果特化使方法的行为超出泛型函数文档字符串所描述的范围，就应为该泛型函数的相应方法单独编写文档。

### 不易看懂的代码

-   修复缺陷的方式不直观时，请添加注释解释改动原因并注明缺陷编号。
-   编写复杂代码时，请添加注释说明为何需要这份复杂性，以及代码在做什么。
-   如果某段代码还有工作要做，请加上 TODO。
-   尤其注意在文档中说明代码中领域特定语言（DSL）的所有声明和用法。

修复缺陷时，考虑一下修复后的代码所做的事是否明显正确。如果不明显，就必须添加注释，从修复缺陷的角度解释为什么这样写。如果有缺陷编号，也建议注明。

注释是给未来的代码维护者看的。哪怕今后只有你自己会看和改这段代码，哪怕你长生不老、永不离职，或者毫不关心离开后的事（甚至让代码在你离开时自毁），你仍可能发现给代码加注释很有用。因为几周、几个月或几年后再来看这些代码时，你会发现自己已经和写下它们时判若两人，也会感激过去的自己把代码写得这么易读。

所有复杂之处都必须加注释，让下一位开发者看得懂其中发生了什么。（又是那个“被卡车撞了怎么办”的原则。）

还要用注释指引代码读者，让他们知道在哪里能找到什么。

如果代码使用晦涩的形式完成任务，必须加注释说明该形式的目的及其完成的任务。

对于需要特别注意的事项，如未完成的代码、待办事项、疑问、故障和风险，请添加 TODO 注释，指出问题类型、性质以及如何处理的相关说明。

理想情况下，TODO 注释应引用缺陷编号。

```lisp
;; TODO(b/12345): use circular lists for fizzbuzz
```

不过，也可以写用户名或电子邮件地址。

```lisp
;; TODO(user@example.com): Refactor to provide a better API.
```

主要目的是让人能通过查询缺陷或相关人员找到更多信息。（通常应填写你自己的用户名。）

TODO 注释中涉及时间或软件发布版本时应写得具体，日期采用 [YYYY-MM-DD](https://www.w3.org/TR/NOTE-datetime) 格式，便于自动处理。

```lisp
;;--- TODO(username): Remove this code after release 1.7 or before 2012-11-30.
```

设计 DSL 时，应让熟悉该领域的人容易阅读和理解。

必须为所有 DSL 妥善编写文档。

有时 DSL 以简短为设计目标。此时，如果无法从上下文一眼看出每段程序的作用，就务必在文档中说明。

尤其是使用正则表达式时（如使用 `CL-PPCRE` 包），必须始终加上注释（通常在上一行使用双分号注释），至少大致解释该正则表达式的作用或使用目的。注释无须逐一说明每个语法细节，但应让人无须实际解析正则表达式就能跟上代码逻辑。

### 注释中的分号

-   顶层形式的注释用三个分号。
-   顶层形式内部的注释用两个分号。
-   代码行末的注释用一个分号。
-   分号和注释文字之间留一个空格。

适用于整个文件或顶层形式的注释应以三个分号开头。

在顶层形式内部，写在代码行之间的注释应以两个分号开头。

如果是行尾的补充说明，应使用一个分号。用空格将注释与所说明的代码分隔开，让注释醒目。连续几行中相互关联的行尾注释应尽量按列对齐。

<div class='goodcode'></div>

```lisp
;;; File-level comments or comments for large sections of code.

;;; Divisibility
;;; Comments that describe a group of definitions.

(defun divisorp (d n)
  (zerop (mod n d)))

(defun proper-divisors (n)
  ...)

(defun divisors (n)
  (cons n (proper-divisors n)))

;;; Prime numbers

(defun small-prime-number-p (n)
  (cond ((or (< n 2))
         nil)
        ((= n 2)   ; parenthetical remark here
         t)        ; continuation of the remark
        ((divisorp 2 n)
         nil)  ; different remark
        ;; Comment that applies to a section of code.
        (t
         (loop for i from 3 upto (sqrt n) by 2
               never (divisorp i n)))))
```

分号和注释文字之间应留一个空格。

## 命名

### 符号命名准则

-   全部使用小写字母。
-   用连字符分隔单词。
-   遵循[标点、拼写和语法](#punctuation-spelling-and-grammar)规则。
-   根据符号的用途命名，避免按内容命名。`-P` 和 `-V` 等常见后缀可以例外，但多数情况下应优先采用其他方式传达类型信息（包括声明和类型专用的访问函数）。
-   函数名、变量名和文件名应具有描述性，避免使用缩写。
-   作用域有限的变量可以自由缩写。

所有符号都使用小写。统一使用小写更容易搜索符号名，也更易读。

注意，Common Lisp 会转换大小写，符号的 `symbol-name` 将是大写。由于这种转换，试图靠大小写区分符号不会成功，只会令人困惑。虽然可以转义符号中的字符来强制保留小写，但除非与第三方软件互操作时确有需要，否则不要使用这项功能。

符号内的所有单词之间都要加连字符。如果一个标识符念起来拗口，很可能是名字没取好。

除非有充分记录且适用于全局的理由，并已获得审查提案的其他开发者的许可，否则不得用 `"/"` 或 `"."` 代替 `"-"`。

<div class='badcode'></div>

```lisp
;; Bad
(defvar *default-contextname* "main")  ; Words run together
(defvar *maximum-widget-cnt* 200)      ; Abbreviation to save two characters
```

<div class='goodcode'></div>

```lisp
;; Better
(defvar *default-context-name* "main") ; Words separated by dashes
(defvar *maximum-widget-count* 200)    ; Uses full words
```

Common Lisp 对符号中标点的使用有一套[约定](https://www.cliki.net/Naming+conventions)。不应在约定之外使用标点。

在合理范围内尽可能选用有描述性的名称。不要担心占用横向空间，让新读者立即理解代码重要得多。

对作用域很大的符号（如通过 `defvar` 或 `defun` 定义的符号），不要使用含义模糊的缩写。项目外的读者不熟悉的缩写以及领域专用的缩写，应集中写入文档。对作用域有限的符号（如在函数内绑定的符号），可以自由缩写。

<div class='badcode'></div>

```lisp
(defvar *n*)               ; Meaningless.
(defvar *nerr*)            ; Ambiguous abbreviation.
(defvar *n-comp-conns*)    ; Ambiguous abbreviation.
(defvar *wgc-connections*) ; Only your group knows what this stands for.
(defvar *pc-reader*)       ; Lots of things can be abbreviated "pc".
(defvar *cstmr-id*)        ; Deletes internal letters.
```

<div class='goodcode'></div>

```lisp
(defvar *price-count-reader*)  ; No abbreviation.
(defvar *num-errors*);         ; "num" is a widespread convention.
(defvar *num-dns-connections*) ; Most people know what "DNS" stands for.
```

变量应根据它所代表的高层概念命名，避免按该概念的底层实现细节命名。

因此，避免在变量名中嵌入 `list`、`array`、`hash-table` 等数据结构或聚合类型的名称，除非你在编写适用于任意列表、数组、哈希表等的通用算法。此时将变量命名为 `list` 或 `array` 完全没问题。

实际上，每当协议中的对象有了新的用途，就应该用 `defclass` 或 `deftype` 引入新的抽象数据类型。随后，以通用方式操作这类对象的函数就可以使用名称能反映抽象类型的变量。

例如，如果变量的值始终是一行数据（或一行数据与 `nil` 二者之一），取名 `row`、`first-row` 等就很合适。即便已经用 `deftype` 把 `row` 定义为 `string` 也没关系，因为你已经把这个细节抽象掉了，剩下的要点就是这是一行数据。此时不应把变量命名为 `string`，专门处理行内部细节以提供适当抽象的底层函数或许可以例外。

保持一致。如果变量在一个函数中名为 `row`，它的值又传给了另一个函数，那么在后一个函数中也应叫 `row`，不要改叫 `value` 之类的名称（这是真实案例）。

### 全局变量和常量

-   全局常量名应以加号开头和结尾。
-   全局变量名应以星号开头和结尾。

全局常量的名称应以加号开头和结尾。

全局变量的名称应以星号开头和结尾（这种用法下的一对星号也称为“耳罩”）。

有些项目规定，正常情况下不打算修改或绑定的参数（但在实验或特殊情况下可能需要）应以美元符号开头，结尾不加美元符号。如果你的项目有这种约定，请始终遵循。否则，应避免用这种方式命名变量。

Common Lisp 没有全局词法变量，因此用命名约定确保动态绑定的全局变量绝不会与局部变量重名。可以用另一个名称的全局变量配合 `define-symbol-macro` 模拟全局词法变量。除非先发布一个库封装这项技巧，否则不要使用。

<div class='goodcode'></div>

```lisp
(defconstant +hash-results+ #xbd49d10d10cbee50)
(defvar *maximum-search-depth* 100)
```

### 谓词名

-   单个单词的谓词名以 `"p"` 结尾。
-   多个单词的谓词名以 `"-p"` 结尾。

返回广义布尔值的函数应以 `"p"` 或 `"-p"` 结尾，表明它们是布尔谓词。`nil` 表示“假”，其他值都表示“真”。返回值除了表达谓词的真假外，不应有其他含义。一般来说，如果函数名的其余部分只有一个单词，使用 `"p"`，有多个单词则使用 `"-p"`。

这一约定的理由见 [CLtL2 中关于谓词的章节](https://www.cs.cmu.edu/Groups/AI/html/cltl/clm/node69.html)。

如果函数返回的值除了真假还有其他含义，例如 `cl:member`，即便返回值可当作[广义布尔值](https://www.lispworks.com/documentation/HyperSpec/Body/26_glo_g.htm#generalized_boolean)使用，函数名也不应加 `-p` 或 `p` 后缀。

对于布尔变量，如果没有其他方便表达其布尔类型的名称，也建议在名称后加上“-p”或“p”。

### 省略库名前缀

-   符号名称中不要以库名或包名为前缀。

为包内的符号（无论外部还是内部符号）命名时，都不要把包名作为符号名的前缀。客户端包通过包名前缀限定符号来访问它时，这种命名会显得很别扭，因为包名会出现两次（一次作为包名前缀，另一次作为符号名内部的前缀）。

<div class='badcode'></div>

```lisp
(in-package #:varint)
(defun varint-length64 () ... )

(in-package #:client-code)
(defconst +padding+ (varint:varint-length64 +end-token+))  ; varint is repeated
```

<div class='goodcode'></div>

```lisp
(in-package #:varint)
(defun length64 () ... )

(in-package #:client-code)
(defconst +padding+ (varint:length64 +end-token+))  ; reads nicely with package
```

上述规则有一种例外。如果某个变量很可能与使用当前包的其他包中的变量重名，可以为其名称添加前缀。例如，`ASDF` 导出变量 `*asdf-verbose*`，它只控制 `ASDF` 的输出详细程度，不影响整个 Lisp 程序。

对于符合标准 Lisp 惯用表达式的符号，如果包名或其一部分本来就应出现在非前缀位置，仍应保留。例如以下 Lisp 惯用表达式。

<div class='goodcode'></div>

```lisp
;; Definition of the FOOBAR concept.
(foobar:define-foobar ...)
;; Iterate over elements of FOOBAR.
(foobar:do-foobar ...)
;; Establish a lexical scope dealing with some aspect of FOOBAR.
(foobar:with-frobed-foobar ...)
;; Constructors.
(foobar:make-foobar ...)
(foobar:new-foobar ...)
```

<a id="package-names"></a>

### 包名

-   设计包名时，要让它能直接用作符号前缀。
-   不要使用点分层级包名（如 `org.library.unit`）。

选择简洁、表意明确的小写名称，必要时用连字符（`-`）分隔单词（如 `threadpool` 或 `concurrent-queue`）。“http”等广为人知的缩写也应小写。Common Lisp 的包命名空间是扁平的，没有分层名称解析，点（`.`）对语言或工具都没有特殊含义。用多段点分名称直接作符号前缀太过笨重，迫使使用者添加 `:local-nicknames`（常用 `pool` 或 `string` 等笼统的末段单词，会丢失上下文或与 `common-lisp` 符号冲突），而打印符号和回溯信息时依旧会出现冗长的点分前缀。

包前缀应与包导出的符号名称相配。例如，有一个叫 `fifo` 的抽象，若放在第一类包中，函数名可能是 `fifo-add-to`、`fifo-clear-all` 等。如果将包名设计为可用的前缀，就会有 `add-to` 和 `clear-all` 这样的名称，因为调用者会这样写。

<div class='goodcode'></div>

```lisp
(fifo:add-to ...)
(fifo:clear-all ...)
```

下面的符号命名方案既重复，也可以说有些“难看”。

<div class='badcode'></div>

```lisp
(fifo:fifo-clear-all ...)
```

包名优先使用单数形式，少用复数。

<div class='goodcode'></div>

```lisp
(threadpool:schedule-task ...)
```

上面的写法比下面的更好读。

<div class='badcode'></div>

```lisp
(threadpools:schedule-task ...)
```

### 文件名

-   Lisp 和相关源文件的名称使用连字符。
-   文件名扩展名使用“.lisp”。C 桩代码文件使用“-ci.cc”。

文件名应使用连字符（-），不要使用下划线（\_）。

文件名应尽量与包名匹配。采用每个文件一个包的策略时，文件名（去掉 `.lisp`）应与包名相同。例如，`threadpool.lisp` 定义 `threadpool` 包。

Lisp 文件名应以“.lisp”结尾。

包含外部函数接口 C 桩代码的源文件名应以“-ci.cc”结尾。

## 代码结构与组织

### 包

-   使用包，优先采用每个文件一个包的设计。

Lisp 包用于划分命名空间。通常，每个系统都有自己的命名空间。包拥有一组外部符号，为其他地方使用包的功能提供接口。

绝不应从其他包引用某个包的内部符号。也就是说，你应该永远都不需要双冒号 `::` 结构（如 `quake::hidden-function`）。如果编写真正的生产代码需要双冒号，就说明有问题需要修正。

作为例外，单元测试可以使用被测包的内部实现。

`::` 结构也适合非常临时的变通办法和 REPL 操作。不过，如果某个符号确实属于包的外部可见定义，就导出它。

为了让一个 API 可以有多种实现，有时需要公开部分内部细节。这时应另建一个包来导出这些符号，避免直接从原包导出。第一个包供普通用户使用，第二个包供实现及其扩展者使用。

-   设计包时，应让使用者通过包限定符而非 `:use` 来使用它。

添加新库包（如 `time`）时，应让使用者通过包名前缀 `time:` 访问它，无须在使用方的包定义中添加 `:use time`。相应地，应尽量避免导出名称重复包名的符号。（例如，`time:now` 优于 `time:current-time`。）当然，不可能避免所有重复。例如，导出 `time:time` 类型完全没问题。

内部实现包以及广为人知、普遍使用的“核心”包可以例外。选择哪种包会决定其中大多数外部符号的名称。

-   优先使用 `:import-from`，少用 `:use`。

定义包时，如果要访问另一个设计为无须包名前缀即可使用的包中的符号，优先使用 `:import-from` 指令，少用 `:use` 指令。`:import-from` 能更明确地表达依赖关系。不过，如果需要导入*大量*符号，`:use` 可能更合适。

-   不要使用包昵称。

绝不能使用包昵称。包昵称往往是长包名的简写，通常缩写成首字母组合。

<div class='badcode'></div>

```lisp
(defpackage :regression-test
  (:nicknames :rtest #-foo :rt))
```

这种做法会污染 Lisp 包名的全局命名空间，而且很可能造成名称冲突。此外，不同用户在各自的代码中可能选择不同的昵称，从而降低代码可读性，也给不了解 Lisp 包命名方案的自动化工具处理代码增加难度。

-   优先采用每个文件一个包的设计原则，避免库中多个文件共用一个包。

    -   这样可以减少组织代码时需要考虑的概念数量。文件、包、命名空间、单元等都一一对应。
    -   包定义中的显式依赖关系直接说明了文件、单元和包的结构。这既方便读者，也方便自动化工具根据依赖关系轻松推导出系统和构建信息。
    -   这种做法要求代码单元之间的依赖具有层次且无环。如果两个分别定义了包的文件循环依赖，加载和编译它们就会很困难。这种约束有助于改善软件架构和设计。

-   不要遮蔽 `common-lisp` 符号。

你的包不得遮蔽（因而实际上重新定义）属于 Common Lisp 语言的符号，即 `common-lisp` 包（昵称 `cl`）中的符号。以下情况可以例外，但应极其罕见，并且必须有非常充分的理由。

-   明确要用更安全或功能更全面的版本替换某个 Common Lisp 符号时。
-   定义的包无意供其他包通过“use”使用，且有充分理由导出与 Common Lisp 冲突的符号时，例如 `log:error`、`log:warn` 等。

### CLOS

-   不允许新增 CLOS 用法，但允许添加新的 print-object 方法

## 语言使用准则

### 以函数式为主的风格

-   只有在能让代码更好或更清晰时，才使用副作用。

最好将 Lisp 作为一门“以函数式为主”的语言使用。

避免修改局部变量，尝试重新绑定。

避免先创建对象再对其槽执行 SETF。优先在初始化时设置槽。

尽量让类不可变，也就是说，尽可能不给槽提供赋值函数。（仍然可以通过 `with-slots` 设置槽。）

以函数式为主的风格能大大简化线程安全的并发代码的编写，也能让代码更易于测试。由于在脑中追踪程序状态很困难，这种风格往往也更便于推理代码的行为。

### 特殊变量

-   慎用[特殊变量](https://www.lispworks.com/documentation/HyperSpec/Body/d_specia.htm#special)（如用 [`defvar`](https://www.lispworks.com/documentation/HyperSpec/Body/m_defpar.htm#defvar) 定义的变量）。

慎用特殊（动态绑定）变量，只有在不会让代码读者感到意外且好处显著时才使用。

每个特殊变量都构成状态。为了理解代码做了什么、如何做到，开发者必须在脑中追踪所有相关变量的状态。需要针对所有相关组合编写并运行测试。要隔离某项操作，必须小心地局部绑定所有相关变量，包括间接使用的模块中的变量。特殊变量还可能使宝贵的信息无法显示在回溯中。每增加一个变量都会产生开销，而且变量之间的交互可能让代码复杂度随着变量数量增加而呈指数增长。收益必须与代价相称。

不过要注意，特殊变量与 BASIC 或 C 等语言中的全局变量含义不同。特殊变量可以动态绑定到局部值，因而比所有使用者都必然相互干扰的全局值单元强大得多。

可以自然地在名称前加上“当前”的事物很适合用特殊变量表示，例如“当前数据库连接”或“当前业务数据源”。对其余代码来说，它们都是单例。将它们作为显式参数传递，往往对相关源代码的可读性或可维护性毫无帮助。

特殊变量能让编写易于重构的代码更简单。如果请求处理链有多层，每层都在处理“当前”请求，那么显式地把请求对象传给每个函数，就要求链上每个函数都有一个请求参数。将代码提取到新函数时，往往也需要给这些函数加上该参数，让代码充斥着样板内容。

把特殊变量当作每个线程各自拥有的变量。除非有适用于所有线程的默认值，否则不要提供默认的顶层绑定。每个需要该变量的执行线程都应显式绑定它。这样，任何错误使用都会导致“变量未绑定”错误，而且每个线程都会看到该变量属于自己的值。具有全局默认值的变量通常应在线程创建时重新进行局部绑定。

### 赋值

-   在同一个包中，赋值形式应与包内惯例保持一致。

处理赋值和副作用有多种风格。修改现有包时，无论它使用哪种风格，都应继续保持一致。新建包时，选用一种合理的风格。

对于在一个形式中进行多次赋值，有两种流派。第一种把尽可能多的赋值组合到单个 `setf` 或 `psetf` 形式中，尽量减少带副作用的形式数量。

<div class='goodcode'></div>

```lisp
(setf foo bar
      baz quux)
```

第二种把赋值尽量拆成独立的 `setf`（或 `setq`，见下文）形式，让人尽可能容易通过搜索 `(setf (foo ...` 定位修改某类位置的形式。

```lisp
(setf foo bar)
(setf baz quux)
```

实际上，grep 模式必须涵盖程序中可能用到的所有修改位置的形式。这个理由是否站得住脚，取决于代码其余部分的风格。遵循正在修改的包所用的约定。对于新包，推荐第一种约定。

关于 `setf` 和 `setq` 也有两种流派。第一派认为 `setq` 是过时的实现细节，完全不用它，统一采用 `setf`。第二派认为 `setf` 多加了一层复杂性，尽可能改用 `setq`（即赋值位置为变量或符号宏时）。遵循正在修改的包所用的约定。对于新包，推荐第一种约定。

以纯函数式为主的风格便于测试和维护。秉承这种精神，请考虑如何用最少的赋值完成任务。

### 断言与条件

`assert`、`check-type` 和 `etypecase` 只用于检测内部缺陷，在这种场合可以充分使用。

-   优先使用 `etypecase`，少用 `typecase`
-   用 `error` 检查来自文件的输入。
-   如果函数会发出错误信号，请在其契约中写明。
-   优先使用 `log` 记录警告，少用 `warn`。
-   不要直接调用 `signal`，改用 `error`。
-   优先使用 `handler-bind`，其次是 `restart`。
-   优先使用 `restart`，其次是 `throw` 和 `catch`。
-   避免笼统地处理条件。
    -   与当前代码无关的错误应继续向上传播。
    -   避免笼统地处理 `serious-condition`。
-   绝不在 `unwind-protect` 的清理阶段发出条件信号。
-   绝不通过重新发出信号来清理。
-   绝不返回条件或错误值，应使用 ERROR 发出信号。

`assert` 只能用于检测内部缺陷。代码应通过 `assert` 检查那些一旦不成立就意味着软件本身有问题的不变量。对于不正确的输入，应在运行时妥善处理，绝不能让它触发断言失败。`assert` 失败信息的读者是开发者。不要用 `assert` 中的 data-form 和 argument-form 指定要发出信号的条件。可以用它们输出调试消息（由于仅供调试，也就没有国际化问题）。

`check-type` 和 `etypecase` 也属于断言。它们一旦失败，就意味着发现了缺陷。对于函数输入，优先使用 `check-type`，少用 `(declare (type ...))`。

无效输入（如读取的文件不符合预期格式）不应视为违反断言。始终检查输入是否有效，无效时采取适当的措施，例如发出应用专用错误信号。

使用 `error` 发出信号，表明用户数据、请求、权限等存在问题，或向调用者报告“异常结果”。

调用 `error` 时始终明确指定条件类型。生产代码中绝不能只传一个字符串。这样才能支持国际化。

通过发出条件信号来报告异常结果的函数，应在契约（即文档、文档字符串等中的文字描述）里明确说明。如果函数发出的条件信号不在契约规定的范围内，就是缺陷。契约应明确列出条件类。随后函数可以发出属于这些条件类型中任意一种的条件信号。也就是说，发出文档列明的条件类的子类实例是可以的。

代码不得调用 `signal`。应改用 `error`。

能用 `restart` 机制时，不要使用 `throw` 和 `catch`。

能用 `handler-bind` 时，不要使用 `restart`。

不要笼统地处理所有条件（如使用 `t` 类型），也不要使用 `ignore-errors`。让未知条件继续传播，由标准的最终处理程序处理。

有些场合适合处理所有条件，但这种情况很少。问题在于，处理所有条件可能掩盖程序缺陷。如果需要处理“所有条件”，必须只处理 `error`，*不能*处理 `t`，也不能处理 `serious-condition`。

`(error (make-condition 'foo-error ...))` 与 `(error 'foo-error ...)` 等价，代码必须使用较短的形式。

不要从 `unwind-protect` 的清理形式内部发出条件信号，也不要以其他方式（如 `invoke-restart`）从清理处理程序非局部退出到处理程序之外。

不要通过重新发出信号来清理。如果这样做，而条件又未得到处理，堆栈跟踪就会停在重新发出信号的位置，隐藏剩余部分。偏偏剩下的才是我们真正关心的！

<div class='badcode'></div>

```lisp
(handler-case
  (catch 'ticket-at
    (etd-process-blocks))
  (error (c)
    (reset-parser-values)
      (error c)))  ; The origin of this error has been lost.
```

<div class='goodcode'></div>

```lisp
(unwind-protect
  (catch 'ticket-at
    (etd-process-blocks))
  (reset-parser-values))  ; The error passes through but cleanup still happens
```

不要把条件对象作为多个返回值之一。应发出条件信号来表示异常结果。

通过发出条件信号来表示异常结果，避免依赖特殊的返回类型。

### 类型检查与声明

-   在以下情况下使用 `(declare (type ...))`。
    -   声明函数契约时，仅用于非 API 函数，以及
    -   对内部底层函数做优化时。
-   在以下情况下使用 `check-type`。
    -   检查用作隐式参数的特殊变量时，
    -   声明 API 函数的契约时，以及
    -   有助于检测输入缺陷时。

如果函数使用特殊变量作为隐式参数，最好为这个特殊变量加上 `check-type`。这样既能提醒读者该变量正被隐式地当作参数使用，又有助于发现缺陷。

`(declare (type ...))` 是最不理想的机制。原因正如 Scott McKay 所说。

> 事实上，`(declare (type ...))` 的作用取决于编译器的速度、安全性等设置。在某些编译器中，当速度优先级高于安全性时，`(declare (type ...))` 会告诉编译器“请假定这些变量具有这些类型”，却*不会*生成任何类型检查。也就是说，如果某个变量的值为 `1432`，你把它声明成 `string` 类型，编译器可能真的就把它当作字符串使用。
>
> 由此可见，不要用 `(declare (type ...))` 声明任何 API 函数的契约，这种做法不合适。可以用它声明“辅助”函数的契约，但不能用于 API 函数。

在内部底层函数中，可使用适当的声明进行优化。不过，这样做时请参阅我们关于[不安全操作](lispprogrammingguide.md#unsafe-operations)的建议。

## 元语言准则

### 宏

-   用宏清晰地表达重复出现的模式。
-   函数（可以是内联函数）足以解决问题时，不要写宏。
-   避免编写过于复杂的宏。
    -   宏形式只应处理语法。
    -   尽量减少宏展开后的代码，适当时将逻辑委托给实现函数（*call-with 风格*）
-   宏通常应保持卫生性，只绑定调用者提供的符号或 `gensym` 生成的符号。
-   清楚地记录宏中不符合卫生性的部分和副作用。
-   宏的参数只求值一次。
-   包含 `body` 形式的宏即使没有参数，也要写上空的 `()`，以便将来扩展而不影响调用者。
-   不要用普通宏提升性能，应使用内联。
-   按需使用编译器宏提升性能。
-   避免用宏定义其他宏。如果必须使用，认真编写文档。
-   编写读取器宏之前，先取得开发者共识。
-   绝不让读取器宏泄漏到使用它的系统之外。

宏通过提供语法抽象让代码更清晰。代价是语法复杂度增加，而且宏展开后的形式不像函数那样容易做单元测试和调试。

能用函数解决的问题，绝不要用宏。也就是说，如果要写的内容在语义上符合函数的语义，就把它写成函数，不要写成宏。这也适用于用 `macrolet` 定义的局部宏。可以的话，改用 `flet` 或 `labels`。

尽量复用现有宏。只有表达力的提升值得付出相应的精力时，才编写复杂的宏。

复杂的宏应采用[*call-with 风格*](http://random-state.net/log/3390120648.html)，将尽可能多的逻辑委托给辅助函数（可声明为内联）。宏的 `&body` 参数通常会拼接进 lambda 表达式的主体，再将该表达式传给辅助函数。实现函数的名称应遵循在外层名称前加 `%` 的约定。例如，宏 `foo` 可以把包含主体的 lambda 和其他参数传给函数 `%foo`。

宏所绑定的符号通常应由调用者提供，或用 `gensym` 生成。由于 `gensym` 生成的是全新符号，它们不可能出现在调用者传入的其他形式中。这可以防止执行宏展开后的代码时意外遮蔽符号（即[*变量捕获*](https://www.bookshelf.jp/texi/onlisp/onlisp_10.html)）。满足这一性质的宏称为*卫生宏*。向 `gensym` 的可选参数传入字符串，可以让生成的符号具有便于阅读的名称。`alexandria:with-gensyms` 宏提供了生成这类符号的便捷方式。

如果宏在执行调用者提供的形式期间必须绑定其他符号（如全局变量），就必须在文档中清楚说明接口的这一特点。宏展开中并非由调用者传入的形式如有副作用，也应清楚地写入文档。

如果宏调用包含将在宏展开后的代码中使用的形式，该形式只应展开一次，求值次数也只应达到调用者预期的次数。重复展开代码（尤其是 `&body` 形式）会降低宏展开结果的可读性，并增大二进制文件。使用 `alexandria:once-only` 可以方便地对用户提供的形式求值，并将结果绑定到新生成的符号。采用 `call-with` 风格更容易维持这一性质，因为可以在调用辅助函数时只对形式求值一次。

如果某个形式需要在宏展开后代码的多个分支中求值，可以改为把它拼接到局部函数定义中，让各分支调用该函数。此时应使用 `flet` 为局部函数指定一个由 gensym 生成的唯一名称，并在适用时声明为 dynamic-extent。

编写带主体的宏（如 `with-xxx` 宏）时，即使没有任何参数，也应为参数预留位置。例如，定义 `with-lights-on` 时，不要采用以下结构。

<div class='badcode'></div>

```lisp
(defmacro with-lights-on (&body b)
  ...)

;; Example call
(with-lights-on
  ...)
```

应在主体参数之前加入一个空参数列表。

<div class='goodcode'></div>

```lisp
;; Macro lambda list has empty parens before body argument
(defmacro with-lights-on (() &body b)
  ...)

;; Call has empty arguments list before body forms
(with-lights-on ()
  ...)
```

这样以后就可以添加可选参数或关键字参数，无须修改所有使用该宏的地方。

<div class='goodcode'></div>

```lisp
(defmacro with-lights-on ((&keyword install-new-bulbs-p) &body b)
  ...)

;; Calls that don't use the optional parameter don't need update
(with-lights-on ()
  ...)

;; Other calls can use the new parameter
(with-lights-on (:install-new-bulbs-p t)
  ...)
```

绝不能出于性能考虑把函数改成宏。如果性能分析显示，代码留在函数体内而不内联展开会造成性能问题，请在文档中妥善记录需求和分析结果，并使用 `(declaim (inline <function-name>))`。

也可以用编译器宏指定从源码到源码的转换，以加快函数执行。要注意，这会干扰对优化后函数的跟踪。

编写用于定义宏的宏（即生成宏的宏）时，文档和注释要写得格外清楚，因为这类宏更难理解。

未取得系统开发者的共识，绝不能安装新的读取器宏。读取器宏不得从使用它的系统泄漏到该系统的客户端，或同一项目中使用的其他系统。必须用 `cl-syntax` 或 `named-readtables` 等软件控制读取器宏的使用方式。客户端应能选择是否使用与你相同的读取器宏，即便不使用这些宏，也必须能使用你的系统。

### 读取时求值

-   避免使用 `#.` 读取器宏。
    -   优先使用 `eval-when` 和 `defconstant`。
-   避免读取时的副作用。

标准读取器宏 `#.` 会读取一个对象，对其求值，并让读取器返回所得的值。

凡是其他惯用写法能做到的，就不得使用它。例如，用 `eval-when` 在编译时执行副作用，用普通宏返回编译时计算出的表达式，或者用 `load-time-value` 在加载时计算。

读取时求值常用来简便地实现编译时求值（其实是“读取时”，但在这里效果相同）。如果采用这种做法，求值绝不能有任何副作用，也绝不能依赖任何可变的全局状态。足够聪明的编译器本来就能自行完成“常量折叠”。当编译器不够聪明且这一区别确实重要时，应把 `#.` 视为强制进行常量折叠的一种手段。

`#.` 的另一个用途是在既非表达式也非（准）引用的位置（如 lambda 列表中）执行类似宏的展开。不过，如果发现自己经常这么做，可能就该定义一些宏，替换现有的 lambda 列表使用方，使其能识别相应扩展。

每次准备使用 `#.` 时，都应考虑用 `defconstant` 及其变体给该值起个能解释其含义的名字，必要时可将它放在 `eval-when` 中。

### EVAL

-   生产代码中绝不能在运行时使用 `eval`。

真正适合使用 `eval` 的地方少之又少，而且它很容易被误用，因此必须咨询代码审查者。

如果代码在运行时操作符号并需要获取某个符号的值，应使用 `symbol-value`，不要使用 `eval`。

很多时候，真正需要做的是编写宏，无须使用 `eval`。

你可能想用 `eval` 作为捷径，给语言的安全子集中的表达式求值。但要对这种 `eval` 用法的所有可能输入进行妥善检查和净化，往往比构建专用求值器需要更仔细的审查。绝不能在运行时这样使用 `eval`。

以下场合可以使用 `eval`。

-   交互式开发工具的实现。
-   构建基础设施。
-   测试框架内部的后门。（生产代码中绝不能有这类后门。）
-   在编译时折叠常量的宏。
-   向元数据结构注册定义的宏。有时会在将注册形式包含在宏展开结果中的同时，也在编译时对其求值，以便其他宏能立即使用这些定义。

注意，最后一种情况下，如果宏不在顶层使用，可能就无法在展开时提供这些定义。在 `deftype` 展开或宏使用的辅助函数中也可能遇到相同的现象。此时，可能确实需要在宏中使用 `asdf-finalizers:eval-at-toplevel`。它会在宏展开时对定义执行 `EVAL`，使其立即可用，还会把形式另存起来，放入 `(asdf-finalizers:final-forms)` 中。后者需要你写在正在编译的文件末尾（或需要这些形式的位置之前）。这样，即使加载 fasl 的进程没有编译过它，加载时也会和编译时一样产生副作用。两种情况下，该形式在加载时都可用。`asdf-finalizers` 会在你漏写该形式时抛出错误，确保它不被遗漏。

### INTERN 和 UNINTERN

-   绝不在运行时使用 `intern` 或 `unintern`。

绝不能在运行时使用 `intern`。它不仅会分配内存，还会创建不会被回收的永久符号，或允许访问内部符号。这会带来内存泄漏、拒绝服务攻击、未经授权访问内部实现、与其他符号冲突等风险。

不要仅仅为了将字符串与关键字比较就对其执行 `intern`。请使用 `string=` 或 `string-equal`。

<div class='badcode'></div>

```lisp
(member (intern str :keyword) $keys)  ; intern has undesired side-effects
```

<div class='goodcode'></div>

```lisp
  (member str $keys :test #'string-equal)
;; Compares without interning
```

注意，传入符号时，string-equal 会用其 `symbol-name` 进行比较。

绝不能在运行时使用 `unintern`。它可能破坏依赖动态绑定的代码，也会加大调试难度。既然不能动态地 intern 任何新符号，自然也无须动态地 unintern 任何符号。

当然，可以在某些宏的实现中于编译时使用 `intern`。即使如此，通常也更适合使用建立在它之上的抽象，如 `alexandria:symbolicate` 或 `alexandria:format-symbol`，创建所需的符号。

## 数据表示

### 使用 NIL

-   用 `nil` 表示假，或表示一个本来不可能取 `nil` 的值尚未指定。
-   用符号表示某个值不存在，或表示一个本来可以取 `nil` 的值尚未指定。

`nil` 可以有几种不同的解释。

-   “假”。此时使用 `nil`。应使用运算符 `not` 或谓词函数 `null` 检查表示假的 `nil`。
-   “空列表”。此时使用 `nil`。已知参数是正规列表时，应使用 `endp` 检查空列表，否则使用 `null`。
-   表示某个值尚未指定。此时，如果代码中任何地方都没有歧义风险，可以使用 `nil`，否则应使用明确且有描述性的符号。
-   表示已知某个值不存在。此时应使用明确且有描述性的符号，避免使用 `nil`。

绝不能在数据表示中引入令调试者头疼的歧义。只要有歧义风险，就应为每种情况选用明确且有描述性的符号或关键字，不要让其中任何一种情况用 `nil` 表示。如果确实使用 `nil`，必须确保文档清楚说明了区别。

在许多场合，与其用一个特定的值表示“我不知道”，不如返回多个值，一个是已知的值（如有），另一个表明是否已知或找到了该值。

使用数据库类时，记住 `nil` 未必总要映射到 `null`，反过来也一样！数据库和 Lisp 的需求可能不同。

### 列表

-   只用列表存放同类元素。
-   只将列表用于顺序访问。
-   使用列表表示将在编译或加载时转换为数据结构的字面常量。
-   优先使用正规列表，少用非正规列表
-   用 `first`、`second` 等和 `rest` 访问正规列表。
-   用 `car` 和 `cdr` 访问非正规列表。
-   除非集合非常小，否则避免用列表表示集合。

虽然早在 1958 年 LISP 是“LISt Processing”（列表处理）的缩写，但它的后继者 Common Lisp 自 20 世纪 80 年代以来就已是具备现代数据结构的现代编程语言。程序中必须使用适当的数据结构。

虽然 Common Lisp 让内置的（单向链表）`list` 数据结构特别容易使用，但绝不能在不合适的地方滥用它。

尽量只把列表用作存放同类元素的容器。

只有当列表的性能特征适合当前算法时，才可使用列表，即按顺序遍历列表的全部内容。

有一种适合使用列表的例外情况，即事先知道列表会一直很短（如少于 16 个元素）。

对于宏以及宏在编译时使用的函数，列表往往（但不总是）合适。事实上，Common Lisp 不仅以列表形式传递源代码，宏展开和编译过程通常也会按顺序将全部源代码遍历一遍。（注意，高级宏系统使用能跟踪源码位置和作用域的抽象语法对象，没有直接使用列表。不过 Common Lisp 目前还没有这类高级宏系统。）

另一种适合使用列表的例外情况是引入字面常量，随后在编译时或加载时将其转换为更合适的数据结构。最好提供一个名称较短的函数，用这类字面量构建程序的数据结构。

在列表不适用的许多场合，[cl-containers](https://cliki.net/cl-containers) 或 [lisp-interface-library](https://cliki.net/lisp-interface-library) 等库提供了丰富的数据结构，应能满足程序的各种基本需求。如果现有库无法满足要求，参阅[使用库](lispprogrammingguide.md#using-libraries)一节的说明。

当列表是合适的数据结构时，优先使用正规列表。只有在作用范围有限且性能至关重要时才使用非正规列表。

对于正规列表，用 `first` 访问第一个元素，`second` 访问第二个元素，依此类推。用 `rest` 访问列表尾部，用 `endp` 检查是否到达列表末尾。

对于非正规列表，用 `car` 访问第一个元素，用 `cdr` 访问列表尾部，用 `consp` 检查是否到达列表末尾。

有一种例外，手动解构列表时可以使用 `cdadr` 等变体，代替多个列表访问函数的组合。在这种情况下，使用 `car` 和 `cdr` 代替 `first` 和 `rest` 也有道理。不过请记住，此时可能更适合采用 `destructuring-bind` 或 `optima:match` 等高级构造。

除关联列表外，这种情况应很少见，因为在适用的地方应当使用结构体和类，需要树时应使用数据结构库。

除非知道列表会很小，否则用列表表示集合并不明智，因为访问操作的复杂度是 *O(n)*，达不到 *O(log n)*。对于可能任意增大的集合，应使用平衡二叉树，例如采用 `lisp-interface-library` 的实现。

<div class='badcode'></div>

```lisp
(member foo (union list-1 list-2))  ; Slow O(n) best-case and creates a new list
```

<div class='goodcode'></div>

```lisp
(or (member foo list-1) (member foo list-2))  ; O(n) average-case
```

实际上，`union` 不仅会做不必要的内存分配，在某些实现中还可能达到 *O(n\^2)*，即使是 *O(n)* 时也相当慢。

### 数组

-   非顺序访问同类型元素的集合时使用数组。
-   随机访问很重要时使用数组。

在列表上使用 `elt` 的复杂度为 *O(n)*。如果需要随机访问某个对象的元素，请改用数组和 `aref`。

如果代码位于关键路径之外，且已知列表很小，则可以例外。

### 结构体和类

-   用结构体或类组合不同类型的值。
-   返回多个不会立即解构的值时，使用结构体或类。

不得用列表在函数调用中传入或传出多个类型不同的独立值。有时用列表充当小型临时结构体很方便，例如“列表的第一个元素是 FOO，第二个是 BAR”。但这类小约定难以记住，因此应尽量少用。只有在解构函数的参数列表，或创建参数列表以便对其 `apply` 某个函数时，才可以这样使用列表。

传递由多个异构值组成的对象，正确做法是使用 `defstruct` 或 `defclass` 定义的结构。

只有在函数返回少量值，且这些值应由调用者立即使用、无须一起作为参数传给后续函数时，才应使用多值返回。

### 序对

-   尽量少用序对，仅在表示恰好两个类型相同、关系密切的值时使用。
-   用 `car` 和 `cdr` 访问序对。
-   序对配合使用 `null` 和 `nil`。

当一个 cons 单元用于存放一对相关对象时，使用 `car` 和 `cdr`。此时用 `null` 检查是否为 `nil`。

## 各种形式的正确用法

必须遵循常用函数、宏和特殊形式的正确用法。

### 定义函数

-   避免使用 `&aux` 和 `&allow-other-keys`。
-   避免同时使用 `&optional` 和 `&key` 参数。
-   避免在函数内过度嵌套绑定形式
    -   可以改为拆分函数。
    -   考虑使用 `nest` 宏。

应避免使用 `&allow-other-keys`，因为它会模糊函数的契约。从调用者的角度来看，几乎所有实际函数（无论是否泛型）都允许一组固定的关键字，这些关键字属于契约的一部分。实现泛型函数的某个方法时，如果不需要知道部分关键字参数的值，就应对所有未使用的参数显式地 `(declare (ignore ...))`。除非明确希望在用匹配该特定方法的参数调用泛型函数时，禁用对所有方法所允许关键字的检查，否则绝不能使用 `&allow-other-keys`。注意，泛型函数的契约应写在 `defgeneric` 中，不能写在 `defmethod` 中，因为在泛型函数的调用者看来，后者基本上属于“实现细节”。

有一种情况适合使用 `&allow-other-keys`。你为其他一些可能变化（在计算过程或开发期间）的函数编写包装函数，并将属性列表作为 `&REST` 参数传递。

应避免使用 `&aux` 参数。

应避免同时使用 `&optional` 和 `&key` 参数，因为只指定部分可选参数时就无法使用关键字参数。如果函数同时有 `&optional` 和 `&key` 参数，那么 `&optional` 参数的默认值绝不能是 `nil` 以外的值。

为使库的可移植性最大化，最好在 `defmethod` 定义中对所有未使用的必需参数使用 `(declare (ignorable ...))`。有些实现会在你对这些参数使用 `(declare (ignore ...))` 时发出警告，另一些实现却会在你未对其使用 `(declare (ignore ...))` 时发出警告。`(declare (ignorable ...))` 在所有实现上都可用。

应避免在函数内过度嵌套绑定形式。如果函数最终嵌套很深，或许应将其拆成几个函数或宏。如果它在概念上确实是一个整体，可以考虑使用 `fare-utils:nest` 等宏，至少减少所需的缩进。在通常只有 4 层或更少嵌套的短函数中使用 `nest` 并不妥当，但在极少数有 10 层以上嵌套的长函数中不用它也不妥当。请自行判断并咨询审查者。

### \#'FUN 与 'FUN

-   引用函数应使用 `#'FUN`，避免用 `'FUN`，除非符合以下情况。
    -   要访问全局函数绑定，或
    -   需要动态链接。

前者读作 `(function fun)`，引用函数对象，采用词法作用域。后者读作 `(quote fun)`，引用符号，调用时使用该符号的全局 `fdefinition`。

使用接受函数参数的函数时（如 `mapcar`、`apply`，以及接受 `:test` 和 `:key` 参数的函数），引用函数应使用 `#'`，不要只用单引号。

有一种例外，如果预计全局函数绑定会更新，因此明确需要动态链接，就可以用单引号。

另一种例外是，明确希望访问全局函数绑定，并避开可能遮蔽它的词法绑定。这种情况不应经常出现，因为既然还想用被遮蔽的函数，遮蔽它通常就不是个好主意。给词法函数换个名字即可。

必须直接使用 `(lambda ...)`，不要加函数引用记号 `#'`。这与 `#'symbol` 和 `'symbol` 之间的区别不同，这里语义没有变化。较短的宏形式会展开成函数引用形式，因此无须使用较长的写法。

### 条件表达式

-   只有一个分支时使用 `when` 和 `unless`。
-   有两个分支时使用 `if`。
-   如果其中一个分支需要 `progn`，不要用 `if`，优先采用下文介绍的其他形式。
-   优先使用 `cond`、`case` 或其变体，避免嵌套的 `if` 语句。
-   满足以下条件时，优先使用 `and` 和 `or`。
    -   这样能让代码更简洁。
    -   除了 `or` 的最后一个子句中可选的 `error` 外，没有其他副作用。
-   优先使用 `ecase` 和 `etypecase`，少用 `case` 和 `typecase`。
-   不要使用 `ccase` 或 `ctypecase`。
-   有关使用 `case` 和 `ecase` 时的常见陷阱，另见[常见陷阱](lispprogrammingguide.md#case-and-ecase)一节。

只有一个分支时用 `when` 和 `unless`，两个分支时用 `if`，多个分支时用 `cond`。

不过，不要在 `if` 分支中使用 `progn`，可以改用 `cond`、`when` 或 `unless`。

注意，在 Common Lisp 中，`when` 和 `unless` 在相应条件未满足时都返回 `nil`。可以利用这一点。不过，如果有特别的理由需要强调返回值，也可以用 `if` 显式返回 `nil`。同样，可以在 COND 末尾加上兜底子句 `(t nil)`，或在 CASE 末尾加上 `(otherwise nil)`，强调条件表达式的返回值很重要且这种情况确实会用到。如果只是为了副作用而使用条件表达式，就应省略兜底子句。

如果代码没有副作用，而且使用 `and` 和 `or` 比使用 `if`、`cond`、`when` 或 `unless` 更简洁，就应优先使用前两者。也可以在 `or` 的最后一个子句中用 `error` 产生副作用。

应优先使用 `ecase` 和 `etypecase`，少用 `case` 和 `typecase`。尽早发现错误值更好。

<div class='badcode'></div>

```lisp
(case x ; Bad: silently returns NIL on mismatch
  ((bar) :bar)
  ((baz) :baz))
```

<div class='goodcode'></div>

```lisp
(ecase x ; Better: will error on mismatch
  ((bar) :bar)
  ((baz) :baz))
```

应完全避免使用 `ccase` 和 `ctypecase`。至少，在服务器进程中不要使用它们，除非你有相当健全的错误处理基础设施，并确保这样做不会泄漏敏感数据。这些形式旨在用于交互式环境，如果导致数据或控制权落入攻击者手中，后果可能相当“有趣”。

<a id="comparison-operators"></a>

### 比较运算符

-   恰当使用 `eq` 和 `eql`。其他条件相同时，非性能关键代码优先使用 `eql`。
-   使用 `string=` 或 `string-equal` 的 `:START` 和 `:END` 参数，避免使用 `subseq`。
-   使用 `zerop`、`plusp` 或 `minusp`，避免直接与 `0` 或 `0.0` 比较。
-   有关正确用法，另见编程指南中的[比较运算符](lispprogrammingguide.md#comparison-operators)。

在 `eq` 和 `eql` 之间选择时，除非正在编写性能至关重要的底层代码，否则应使用 `eql`。使用 `eql` 能减少一类令人尴尬的错误（即比较数字或字符时可能发生的错误）。相较于 `eq`，它可能会有微小的性能开销，不过在 SBCL 下，这些开销经常会在编译时完全消除。`eq` 等价于结合类型声明使用 `eql`，为了优化而使用它时，应当和其他[不安全操作](lispprogrammingguide.md#unsafe-operations)一样对待。

此外，应使用 `string=` 或 `string-equal` 的 `:start` 和 `:end` 参数来代替 `subseq`。例如，`(string-equal (subseq s1 2 6) s2)` 应改为 `(string-equal s1 s2 :start1 2 :end1 6)`。这样更清楚，也不会额外分配内存。

应使用 `zerop`、`plusp` 或 `minusp`，避免将值直接与 `0` 或 `0.0` 比较。

### 迭代

-   在简单情况下优先使用 `dolist` 或 `dotimes` 形式，少用 `loop`。
-   优先使用 `loop` 内的 `with`，少用 `let` 绑定。
    -   除非使用 `let` 能让代码更清楚。
    -   也可以使用 `let` 来避免 `finally (return ...)` 形式。
-   不要在迭代宏的主体中给迭代变量赋值。
-   一般情况下，`loop` 关键字优先使用不带修饰的符号，保持一致性或宏展开的情况除外。

简单情况下，如果不打算用到 `loop` 的绑定、收集或从块中返回等功能，就应使用 `dolist` 或 `dotimes` 等更简单的形式来代替 `loop`。

如果能少嵌套一层 `let`，请使用 `loop` 的 `with` 子句。如果使用 `let` 能让代码在 `loop` 之后返回某个绑定变量时更清晰，也可以用它来避免笨拙的 `finally (return ...)` 形式。

在 `dotimes` 的主体中，不要给迭代变量赋值。

大多数系统都使用当前包中不带修饰的符号作为 `loop` 关键字，避免使用 `keyword` 包中的 `:keywords`。优先采用这一做法，以下情况除外。

*   这样做不符合周围代码的约定。
*   `loop` 形式由宏生成，使用不带修饰的关键字会降低宏展开结果的可读性。

### I/O

-   使用日志工具，不要直接写入 `*standard-output*` 或 `*error-output*`。
-   生产接口不要使用 `print-object`。
-   能用一个 `format` 解决时，不要使用多个 `write-` 形式。
-   输出单个字符时优先使用 `write-char`。
-   优先使用 `princ-to-string`，少用 `(format nil "~A" value)`。
-   在格式字符串中使用 `~<NEWLINE>` 或 `~@<NEWLINE>`，以满足编辑器的行长限制。
-   使用 `"~:@(~A~)"` 或 `"~(~A~)"` 改变格式控制参数的大小写。

编写服务器时，代码不得向 `*standard-output*` 或 `*error-output*` 等标准流输出。必须使用合适的日志框架输出调试消息。我们运行的是服务器，没有控制台！

代码不得使用 `print-object` 与用户交流。`print-object` 只用于调试。修改任何 `print-object` 方法都不得破坏任何公共接口。

用一个 `format` 字符串就能解决时，不应连续使用多个 `write-xxx`。使用 format 便于将来有需要时将格式控制字符串参数化。

输出一个字符应使用 `write-char`，不要用 `write-string` 输出只含一个字符的字符串。

不应使用 `(format nil "~A" value)`，应改用 `princ-to-string`。

在格式字符串中应使用 `~<Newline>` 或 `~@<Newline>`，避免字符串在 100 列宽的编辑器窗口中自动折行，也可以用它们缩进某些部分或子句，提高可读性。

不应对格式控制参数使用 `string-upcase` 或 `string-downcase`，应改用 `"~:@(~A~)"` 或 `"~(~A~)"`。
