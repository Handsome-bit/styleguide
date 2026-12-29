# Google Common Lisp 高效编程指南

## 引言

本文是 [Lisp 风格指南](lispguide.md)的补充，介绍一些与风格无关、但对 Lisp 编程新手很重要的内容。文中讨论的三大主题包括常用优化技巧以及 Lisp 新手常遇到的陷阱。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 优化

<a id="using-libraries"></a>

### 使用库

-   优先使用现有库，避免重新实现。
-   以下情况可以重新实现一个库。

    -   有充分的文档说明性能方面的需求，或者
    -   需要现有库无法提供的专门功能。

-   除非已经确认没有任何现成的库能通过修复或补全来满足需求，否则绝对不能新建一个库。这条规则是为了抵制 NIH（“Not Invented Here”，排斥非自研方案）综合征，这种倾向在 Lisp 高手中尤其明显。

-   无论选用新库还是现有库，将第三方代码纳入代码库前都必须获得许可。必须在适当的邮件列表中讨论该库的使用，并请熟悉相关领域或 Lisp 库生态系统（如有）的人审查代码。请准备好说明，与其他可用库相比，为什么选择这个方案是合理的。

-   某些库的分发许可证与你正在编写的软件不兼容，不能把这些库视为可用的选择。要了解这些问题，或咨询了解情况的人。

### 避免内存分配

-   确保不再需要的对象变得不可达。
-   不要无谓地使用 `CONS`。

在具备自动存储管理的语言（如 Lisp 或 Java）中，人们常说的“内存泄漏”指的是存储空间实际上已不再需要，却因为仍然可达而没有被释放。

创建对象时要小心，确保用完后不再保留对它们的引用！

Common Lisp 中有一个特别容易让人中招的陷阱。如果创建一个带填充指针的数组，放入一些对象，再把填充指针重置为零，这些对象并不会被垃圾回收。Common Lisp 规范允许继续引用填充指针之后的数组项。注意，这也意味着 `VECTOR-POP` 不会从底层数组的存储空间中删除它所返回的元素。

不要无谓地 cons（即分配内存）。垃圾回收并非万能，过度分配通常会造成性能问题。

<a id="unsafe-operations"></a>

### 不安全操作

-   除非符合以下条件，否则不要定义或使用不安全操作。
    -   已经对代码做过性能分析，确实需要这些操作。
    -   有文档说明为什么使用它们是安全的。

Common Lisp 实现经常提供一些捷径，可以用不安全的方式加速某些计算。例如，有些库提供只为定长整数（fixnum）设计的算术操作，传入适当参数时可以更快得到正确结果。缺点是发生溢出时计算结果会出错，传入定长整数以外的参数还可能导致未定义行为。

例如，QPX 和 QUUX 中的 QRes 定义了以 `I` 为前缀、针对定长整数优化的运算符，如 `I+`、`I-`、`I*`、`I=`、`I<`、`I>` 等。

更一般地说，如果参数满足某些不变量（如类型正确且数值足够小），不安全操作就能比等价的安全操作更快地给出正确结果。但如果参数不满足所需的不变量，操作就可能产生未定义行为，例如让软件崩溃，或悄无声息地给出错误结果，后者有时更糟。如果软件用于驾驶飞机、操控其他人命攸关的设备，或核算巨额资金，这类未定义行为可能使人丧命或破产。然而，有时速度够不够快，决定了软件是慢到无法使用还是能完成任务，是造成净亏损还是能带来利润。

只有在性能分析结果表明确有必要做这项优化，并且有详尽文档解释其使用为何安全时，才可以定义或使用不安全操作。不安全操作应限于内部函数，而且应详细说明传入错误参数时使用这些函数的风险。只能在包内部的函数中使用不安全操作，并应在文档中说明相关声明的用法，因为用类型错误的参数调用函数可能产生未定义行为。在包导出的函数中使用 `check-type` 检验输入参数，确保不会把非法值传给内部函数。

在某些编译器上，通常可以将类型声明与 `OPTIMIZE` 声明结合，把 `SPEED` 设得足够高、`SAFETY` 设得足够低，从而定义新的不安全操作。除了能提高生产代码的速度，这些声明在有类型推断的编译器上还可能比 `check-type` 断言更有利于在编译时发现缺陷。如果切换到更安全、速度更慢的优化设置，这些编译器可能会把声明解释为断言。这有助于在开发期间定位代码中的动态错误，但不应用于生产代码，因为那样会违背以声明提高性能的初衷。

### DYNAMIC-EXTENT

-   将 `DYNAMIC-EXTENT` 视为不安全操作，对使用它的所有代码做性能分析，并在文档中说明为什么这样做是安全的。
-   要有把握确认底层代码不会发生使假设或文档失效的变化。

`DYNAMIC-EXTENT` 声明是[不安全操作](#unsafe-operations)的一种特例。

如果很容易看出某个对象的生命周期处在函数的“动态生存期”内，就可以通过 `DYNAMIC-EXTENT` 声明减少垃圾回收，提高性能。这意味着该对象是在调用函数之后的某个时刻创建的，无论函数如何退出，退出后都无法再访问该对象。

将变量或局部函数声明为 `DYNAMIC-EXTENT`，就是向 Lisp *断言*，凡是曾经作为该变量的值的对象，或定义该局部函数的闭包，其生命周期都处在声明该变量的（最内层）函数的动态生存期内。

随后，Lisp 实现可以自行利用这些信息加快程序运行。通常，Lisp 实现可以借此在栈上分配以下对象。

-   为存放 `&REST` 参数而创建的列表。
-   在函数中分配的列表、向量和结构体。
-   闭包。

如果断言错误，即程序员声称的情况并不成立，后果可能是*灾难性的*。Lisp 可能在函数返回后的任何时刻终止，可能永远挂起，最糟的是，可能在没有任何运行时错误的情况下产生错误结果！

即便断言目前正确，日后修改函数也可能违反断言，这进一步增加了风险。

大多数情况下，这类对象的寿命很短。现代 Lisp 实现使用分代垃圾回收器，在这种情况下效率相当高。

因此，应慎用 `DYNAMIC-EXTENT` 声明。只有满足以下条件时才能使用。

1.  有充分理由认为对整体性能的影响明显，并且
2.  断言正确无疑。
3.  将来极不可能因修改代码而导致声明不再成立。

第（1）点是避免过早优化原则的一个特例。只有在分配这类对象的频率非常高时（例如“在内层循环里”），这样的优化才有意义。

注意，通过分析函数在哪里调用、作为参数传给了哪些其他函数，相对容易确定它不会逃逸出当前调用栈帧的动态生存期。因此，将函数声明为 `DYNAMIC-EXTENT` 时应当有所警惕，但无须过度紧张。另一方面，要确定曾经与某变量绑定或赋给该变量的所有对象及其子对象都不会逃逸出当前调用栈帧的动态生存期，而且将来无论怎样修改函数也仍然如此，就困难得多。因此，将变量声明为 `DYNAMIC-EXTENT` 时要格外谨慎。

这类优化对性能的影响通常很难预测。编写可复用代码库中的函数或宏时，事先无法知道这段代码会以多高的频率运行。理想情况下，应该可以通过工具运行模拟和测试用例，查明是否能够且适合进行这类优化，但实际操作远没有应有的那么容易。这里需要权衡。如果你非常、非常确定断言成立（即所有绑定到该变量的对象及其子对象都只在指定作用域的动态生存期内使用），又看不出能节省多少时间，也不容易测量，那么加上这条声明可能比省略它更好。（理想情况下，完成这种测量应该比实际更容易。）

### REDUCE 与 APPLY

-   对于用 `CONS` 构造的列表，优先使用 `REDUCE`，少用 `APPLY`。
-   出于可读性和性能考虑，优先使用 apply。

如果第一个参数所指定的运算符的语义能保证两种写法等价，就应该使用 `REDUCE`，避免先构造列表再使用 `APPLY`。当然，如果只有 `APPLY` 能满足需求而 `REDUCE` 不能，就必须使用前者。例如下文所示。

<div class='badcode'></div>

```lisp
;; This copies the list
(apply #'+ (mapcar #'acc frobs))
```

<div class='goodcode'></div>

```lisp
;; This does the same thing while avoiding the copy
(reduce #'+ frobs :key #'acc :initial-value 0)
```

这种做法更好，因为它不会额外分配 cons 单元，也不会在 `CALL-ARGUMENTS-LIMIT` 较小的实现上冒超限风险。列表很长时，超过限制可能导致栈溢出（我们希望避免代码无谓地丧失可移植性）。

不过，使用 `REDUCE` 时必须小心，避免无谓地提高计算复杂度的量级。例如，`(REDUCE 'STRCAT ...)` 的复杂度是 *O(n\^2)*，而合适的实现只需 *O(n)*。此外，除非指定 `:FROM-END T`，否则 `(REDUCE 'APPEND ...)` 也是 *O(n\^2)*。在这些情况下，绝不能使用 `REDUCE`，也绝不能使用 `(APPLY 'STRCAT ...)` 或 `(APPLY 'APPEND ...)`。必须使用合适的库（可能需要你参与完善）提供的恰当抽象，妥善处理这些情况，又不让用户为实现细节操心。例如可参考 `UIOP:REDUCE/STRCAT`。

### NCONC 和 MAPCAN

-   不要使用 `NCONC` 或 `MAPCAN`。
    -   也不要使用循环中的 `NCONC` 功能。
    -   优先使用 `APPEND`，或采用更好的数据结构。
    -   对性能至关重要的底层代码可以例外。

几乎永远都不应使用 `NCONC`。不依赖副作用时，应使用 `APPEND`。需要更新变量时，应使用 `ALEXANDRIA:APPENDF`。一般不应依赖对当前 `CONS` 单元的 `CDR` 做手脚的技巧（有人可能会说规范暗示了这种行为，但并未保证）。如果确实依赖这种做法，必须用醒目的注释解释为什么使用 `NCONC`，而且最好重新考虑你的数据表示策略。

同理，应避免 `MAPCAN` 和 `LOOP` 中的 `NCONC` 功能，分别改用 `ALEXANDRIA:MAPPEND` 和 `LOOP` 中的 `APPEND` 功能。

很少有理由使用 `NCONC`，因为它的时间复杂度量级并不优于 `APPEND`，在没有其他代码共享被修改列表的常见情况下，空间复杂度量级也不优于 `APPEND`，引发的缺陷却可能比使用 `APPEND` 时复杂得多。

如果 `APPEND` 相比 `NCONC` 的那点性能损耗就成了程序的瓶颈，说明问题很严重，很可能选错了数据结构。应使用能在常数时间内追加元素的序列（参阅 Okasaki 的书，并把这些序列加入 lisp-interface-library），或采用更简单的方法，先把数据累积到一棵树中，等累积完成后再用线性时间一次性展平。

只有在对性能要求高的底层函数中，且已经确认列表很短、适合作为数据结构，负责产生累积结果的函数或表达式也在契约中明确保证只返回新建的列表时，才可以使用 `NCONC`、`MAPCAN` 或 `LOOP` 的 `NCONC` 功能（尤其不能使用常量引用或反引用表达式）。即便如此，也必须极少使用这些原语，并附文档说明理由。

## 常见陷阱

### 格式化条件指令

-   使用 `FORMAT` 条件指令要小心，其参数很容易忘记。

无参数，例如 `"~[Siamese~;Manx~;Persian~] Cat"` \
取一个格式化实参，应为整数，用它选择子句。子句从零开始编号。如果编号越界，就什么都不输出。可以在最后一个 `";"` 前加上 `":"` 来提供默认值。例如，在 `"~[Siamese~;Manx~;Persian~:;Alley~] Cat"` 中，越界实参会输出 `"Alley"`。

`:` 参数，例如 `"~:[Siamese~;Manx~]"` \
取一个格式化实参。如果是 `NIL`，使用第一个子句，否则使用第二个。

`@` 参数，例如 `"~@[Siamese ~a~]"` \
如果下一个格式化实参为真，使用相应子句，但不要取走实参。如果为假，取走一个格式化实参，什么都不输出。（通常子句本身会使用这个格式化实参。）

`#` 参数，例如 `"~#[ none~; ~s~; ~s and ~s~]"` \
以待格式化的实参数量作为选择子句的编号，其他方面与无参数时相同。下面是一个完整而复杂的例子。`"Items:~#[ none~; ~S~; ~S and ~S~:;~@{~#[~; and~] ~S~^ ,~}~]."`

<a id="comparison-operators"></a>

### 比较运算符

-   比较对象时应使用合适的谓词。
-   关于风格规则，另见风格指南中[比较运算符](lispguide.md#comparison-operators)一节的说明。

Lisp 提供四个通用的相等性谓词，分别是 `EQ`、`EQL`、`EQUAL` 和 `EQUALP`，它们在语义上有细微差别。此外，Lisp 还提供类型专用的谓词 `=`、`CHAR=`、`CHAR-EQUAL`、`STRING=` 和 `STRING-EQUAL`。务必了解它们的区别！

应使用 `EQL` 比较对象和符号的*同一性*。

绝不能用 `EQ` 比较数字或字符。对于 `EQL` 为真的两个数字或字符，Common Lisp 并不要求 `EQ` 也为真。

区分大小写比较字符时，使用 `CHAR=`。忽略大小写时，使用 `CHAR-EQUAL`。

区分大小写比较字符串时，使用 `STRING=`。忽略大小写时，使用 `STRING-EQUAL`。

对字符串使用 `SEARCH` 时，常见的错误是用 `STRING=` 或 `STRING-EQUAL` 作为 `:TEST` 函数。传给 `:TEST` 函数的是两个待比较的序列元素。如果序列是字符串，调用 `:TEST` 时传入的就是两个字符，因此正确的测试函数是 `CHAR=` 或 `CHAR-EQUAL`。如果使用 `STRING=` 或 `STRING-EQUAL`，结果虽然符合预期，但在某些 Lisp 实现中会慢得多。例如，CCL（至少截至 2008 年 8 月）每次比较都会创建一个仅含一个字符的字符串，开销很大。

不要对浮点数进行精确比较，因为浮点运算的不精确性会使数值产生微小“误差”。应将差值的绝对值与阈值比较。

比较数字必须使用 `=`，除非确实希望将 `0`、`0.0` 和 `-0.0` 视为不相等，此时应使用 `EQL`。不过还是那句话，通常不要对浮点数进行精确比较。

金额应使用十进制数（有理数）表示，以避免浮点运算的复杂性和舍入误差。[wu-decimal](https://web.archive.org/web/20210423223211/https://wukix.com/lisp-decimals)（[源码](https://github.com/Wukix/wu-decimal)）等库或许能帮上忙。如果这个库不合适，请再次参阅上文的[使用库](#using-libraries)。

<a id="case-and-ecase"></a>

### CASE 和 ECASE

-   只对数字、字符和符号使用 `CASE` 和 `ECASE`。
-   不要加多余的单引号。
-   使用 `OTHERWISE`，不要用 `T`。

只应使用 `CASE` 和 `ECASE` 比较数字、字符或符号（包括布尔值和关键字）。因为 `CASE` 使用 `EQL` 进行比较，字符串、路径名和结构体的比较方式可能不合预期，而且 `1` 和 `1.0` 会被视为不同。

在 `CASE` 形式中绝不能加多余的单引号。下面是一个常见错误。

<div class='badcode'></div>

```lisp
(ecase x
  ('bar :bar) ; Bad: catches QUOTE
  ('baz :baz)) ; Bad: also would catch QUOTE
```

<div class='goodcode'></div>

```lisp
(ecase x
  ((bar) :bar) ; Better: won't match QUOTE
  ((baz) :baz)) ; Better: same reason
```

这里的 `'BAR` 即 `(QUOTE BAR)`，意味着当 `X` 为 `QUOTE` 时就会执行该分支……第二个分支也是如此（尽管 `QUOTE` 会被第一个子句匹配）。这恐怕并非你真正想要的行为。

在 `CASE` 形式中，要表示“如果其他子句均未匹配就执行此子句”，必须使用 `otherwise`，不能用 `t`。要表示“匹配符号 T”而非“匹配任意值”，必须使用 `((t) ...)`。同样，要表示“匹配符号 NIL”而非“不匹配任何值”，必须使用 `((nil) ...)`。

因此，如果想把布尔值 `NIL` 和 `T` 分别映射到符号 `:BAR` 和 `:QUUX`，应避免前一种写法，采用后一种写法。

<div class='badcode'></div>

```lisp
(ecase x ; Bad: has no actual error case!
  (nil :bar)) ; Bad: matches nothing
  (t :quux)) ; Bad: matches anything
```

<div class='goodcode'></div>

```lisp
(ecase x ; Better: will actually catch non-booleans
  ((nil) :bar)) ; Better: matches NIL
  ((t) :quux)) ; Better: matches T
```

### 定义常量

-   必须用合适的定义形式定义常量值。

我们主要使用的 Lisp 系统 SBCL 非常挑剔，只要常量重新定义后的值与原值不满足 `EQL`，它就会发出条件信号。定义取值为数字、字符或符号（包括布尔值和关键字）以外类型的变量时，绝不能使用 `DEFCONSTANT`。应统一采用所在项目推荐的替代方案。

<div class='badcode'></div>

```lisp
;; Two strings or lists with the same content might not be eql
(defconstant +google-url+ "https://www.google.com/")
(defconstant +valid-colors+ '(red green blue))
```

开源库可以使用 `ALEXANDRIA:DEFINE-CONSTANT` 定义数字、字符和符号（包括布尔值和关键字）以外的常量。可以通过 `:TEST` 关键字参数指定相等性谓词。

<div class='goodcode'></div>

```lisp
;; Better, for Open-Source code:
(alexandria:define-constant +google-url+ "https://www.google.com/"
                            :test #'string=)
(alexandria:define-constant +valid-colors+ '(red green blue))
```

注意，在 SBCL 或 CMUCL 等会进行优化的实现中，以这种方式定义常量后，除非对符号执行 `UNINTERN` 并重新编译所有使用它的代码，否则无法重新定义。这可能让在 REPL 中调试或在线部署代码升级变得颇为“有趣”。考虑计划内和计划外的代码补丁后，如果你的“常量”在服务器进程的生命周期内可能发生变化，应考虑改用 `DEFPARAMETER` 或 `DEFVAR`，或者使用某种 `DEFINE-CONSTANT` 变体，基于将来某个实现全局词法变量的库，而非 `DEFCONSTANT`。这些情况下，可以保留 `+plus+` 命名约定，表明该参数旨在用作常量。

还要注意，`LOAD-TIME-VALUE` 或许能让你无须定义常量。

### EVAL-WHEN

-   使用 `EVAL-WHEN` 时，几乎总应包含 `(:compile-toplevel :load-toplevel :execute)` 中的全部选项。

Lisp 在多个阶段求值，有些阶段彼此交错。编写宏时要留意这些求值时机。参阅 [EVAL-WHEN 有害心理健康](https://fare.livejournal.com/146698.html)。

概括上述文章的观点，除非你在进行真正高级的宏编程，否则 `EVAL-WHEN` 唯一有效的组合是完整写出 `(eval-when (:compile-toplevel :load-toplevel :execute) ...)`。

每当定义将在宏中使用的函数、类型、类、常量、变量等时，都必须使用 `(eval-when (:compile-toplevel :load-toplevel :execute) ...)`。

省略 `:execute` 通常是错误的，因为这会使你无法用 `LOAD` 加载源文件来代替 fasl 文件。省略 `:load-toplevel` 通常也是错误的（修改读取表、编译时设置等情况除外），因为除非在同一 Lisp 会话中对当前文件执行过 `COMPILE-FILE`，否则将无法用 `LOAD` 加载后续文件，或交互式编译依赖编译期效果的代码。

关于变量，请注意，展开宏和运行展开后代码的可能是同一进程，也可能不是。因此，不可依赖编译期和运行期的效果在另一阶段一定可见或一定不可见。不过，宏中仍有合理使用变量的方式。

-   有些变量可以存放某种新定义形式的字典或其他元数据。如果这些元数据需要在运行时或其他文件中可见，必须确保宏除了在编译时执行注册，还要展开为能在加载时把定义注册到这些元数据结构中的代码。通常，顶层定义会展开为执行注册的代码。如果代码不在顶层展开，有时可以利用 `LOAD-TIME-VALUE` 达到不错的效果。极端情况下，可能不得不使用 `ASDF-FINALIZERS:EVAL-AT-TOPLEVEL`。
-   有些变量可以存放仅在同一文件编译时使用的临时数据，文件编译结束后即可清理。预定义的此类变量包括 `*readtable*` 或保存当前优化设置的编译器内部变量。通常可以使用 `ASDF` 的 `:AROUND-COMPILE` 钩子管理现有和新增的此类变量。

### 路径名

-   Common Lisp 的路径名相当棘手。留意陷阱，使用 `UIOP`。

在 Common Lisp 中正确处理路径名出乎意料地困难。

借助 `ASDF 3` 附带的可移植性库 `UIOP`，在 Common Lisp 中正确处理路径名并保持代码的可移植性就容易*多了*。请酌情使用。

首先，要注意 Common Lisp 的路径名语法与操作系统原生路径名语法之间的差异。前者取决于所用的实现和操作系统。在 Lisp 语法中，除了字符串内的 `#\\ ` 和 `#\"` 需要转义外，`#\.` 和 `#\*` 等特殊字符可能也要转义。相比之下，操作系统的其他系统编程语言（shell、C、脚本语言）可能只需转义一层，即写入字符串时的转义。使用 `UIOP:NATIVE-NAMESTRING` 和 `UIOP:PARSE-NATIVE-NAMESTRING` 在路径名的 Lisp 表示和操作系统表示之间转换（在 SBCL 和 CCL 等优秀实现中，这些函数运行良好，但在其他实现中可能退回使用 `NAMESTRING` 和 `PARSE-NAMESTRING`，无法正确转义通配符）。

其次，使用 `MERGE-PATHNAMES` 时，要留意对 `HOST` 组件的处理方式。这在非 Unix 平台上非常重要，在某些 Unix 实现中也是如此。最好用 `UIOP:MERGE-PATHNAMES*` 或 `UIOP:SUBPATHNAME` 代替 `MERGE-PATHNAMES`，尤其是当你对相对路径名的预期来自 Unix 或 Windows 的使用经验时。否则可能遇到古怪的缺陷。在某些实现中，将相对路径名与绝对路径名合并时，绝对路径名的主机会被覆盖，取而代之的是创建相对路径名时 `*DEFAULT-PATHNAME-DEFAULTS*` 值中的主机。

第三，要注意 `DIRECTORY` 在处理通配符、子目录、符号链接等方面无法跨实现移植。`UIOP` 在这方面也提供了若干处理路径名的通用抽象，但能力有限。如果要获得完整的可移植方案，请使用 IOLib，不过它对 Windows 的支持相对滞后。

`LOGICAL-PATHNAME` 并非可移植的抽象，不应在可移植代码中使用。很多实现即使支持它，也存在缺陷。SBCL 对它的实现很出色，但严格执行标准对允许字符的限制，因而限制了适用范围。其他实现允许这类路径名使用任意字符，却也因此不符合标准，彼此之间仍有许多不兼容之处。应使用其他路径名抽象，例如 `ASDF:SYSTEM-RELATIVE-PATHNAME` 或其底层的 `UIOP:SUBPATHNAME` 和 `UIOP:PARSE-UNIX-NAMESTRING`。

最后要注意，从为应用构建 Lisp 镜像到从镜像运行应用，期间路径可能发生变化。应仔细重置镜像，让它忘掉不再相关的构建期路径，并根据当前环境变量重新初始化所有搜索路径。例如，`ASDF` 要求使用 `UIOP:CLEAR-CONFIGURATION` 重置路径。`UIOP` 提供了在转储镜像前调用函数的钩子，可以在其中重置相关变量或对其执行 `makunbound`。

### SATISFIES

-   在类型说明符中使用 `SATISFIES` 子句时必须谨慎。

大多数 Common Lisp 实现无法根据 `SATISFIES` 类型进行优化，但许多实现能针对 `(AND FOO (SATISFIES BAR-P))` 形式的类型做简单优化，其中 `AND` 子句的第一项描述对象的结构，不含任何 `SATISFIES`，第二项则是 `SATISFIES`。

<div class='badcode'></div>

```lisp
; Can't optimize
(deftype prime-number () (satisfies prime-number-p))
```

<div class='goodcode'></div>

```lisp
;; Can optimize based on the known type
(deftype prime-number () (and integer (satisfies prime-number-p))
```

然而，`DEFTYPE` 语言中的 `AND` 与表达式语言里从左到右的短路运算符不同。它是对称的连接符，允许对子项重新排序，且不保证短路求值。因此，在上例中，不能指望用 `INTEGER` 类型检查阻止非整数参数传给 `PRIME-NUMBER-P`，供其检查是否属于该类型。实现可以在编译时调用 `SATISFIES` 指定的函数来测试各种相关对象，有些实现也*确实会*这样做。

正因如此，`SATISFIES` 子句指定的任何函数都必须接受任意类型的对象作为参数，而且必须在 `EVAL-WHEN` 内定义（它所使用的变量和调用的函数也一样）。

<div class='badcode'></div>

```lisp
;; Doesn't check if argument is an integer, and the function isn't defined at
;; compile time.
(defun prime-number-p (n)
  (let ((m (abs n)))
    (if (<= m *prime-number-cutoff*)
        (small-prime-number-p m)
        (big-prime-number-p m))))
```

<div class='goodcode'></div>

```lisp
;; Works when called at compile-time or passed a non-integer argument.
(eval-when (:compile-toplevel :load-toplevel :execute)
  (defun prime-number-p (n)
    (when (integerp n) ; Better
      (let ((m (abs n)))
        (if (<= m *prime-number-cutoff*)
            (small-prime-number-p m)
            (big-prime-number-p m))))))
```

具体来说，这意味着 Common Lisp 标准中的[示例](https://www.lispworks.com/documentation/HyperSpec/Body/t_satisf.htm)有误。`(and integer (satisfies evenp))` *并非*安全且符合标准的类型说明符，因为传入非整数作为参数时，`EVENP` 会抛出错误，无法返回 `NIL`。

最后，如果 `DEFTYPE` 代码展开为使用动态生成函数的 `SATISFIES`，还有一个陷阱。

-   无法控制实现何时会或不会展开 `DEFTYPE`。
-   展开结果本身不能包含函数定义或任何表达式语言代码。
-   无法控制展开结果何时使用，甚至可能在另一个未曾展开该定义的进程中使用。

因此，不能只在类型展开时调用 `EVAL`，靠展开过程的副作用来创建函数。解决办法是改用 `ASDF-FINALIZERS:EVAL-AT-TOPLEVEL`。请参阅 [EVAL](lispguide.md#eval) 一节的最后一点。

要让 Common Lisp“满意”可真不容易。
