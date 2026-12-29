<!--* toc_depth: 3 *-->

# Go 风格决策

https://google.github.io/styleguide/go/decisions

[概览](index) | [指南](guide) | [风格决策](decisions) |
[最佳实践](best-practices)

<!--

-->

{% raw %}

**注意** 本文是介绍 Google [Go 代码风格](index)的系列文档之一，**具有[规范性](index#normative)，但不具备[权威性](index#canonical)**，应以[核心风格指南](guide)为准。详情请参阅[概览](index#about)。

<a id="about"></a>

## 关于本文

本文汇集了一系列风格决策，旨在为 Go 可读性导师提出的建议提供统一、标准的指导、解释和示例。

本文**并未涵盖所有情况**，后续还会不断扩充。如果[核心风格指南](guide)与本文建议有冲突，**以风格指南为准**，并应相应地更新本文。

全套 Go 风格文档请参阅[概览](https://google.github.io/styleguide/go#about)。

以下几节已从《风格决策》移至指南的其他部分。

*   **混合大小写** 见[指南中的混合大小写](guide#mixed-caps)
    <a id="mixed-caps"></a>

*   **格式** 见[指南中的格式](guide#formatting)
    <a id="formatting"></a>

*   **行长** 见[指南中的行长](guide#line-length)
    <a id="line-length"></a>

<a id="naming"></a>

## 命名

命名的总体原则见[核心风格指南](guide#naming)中的命名一节。以下各节进一步说明具体的命名问题。

<a id="underscores"></a>

### 下划线

Go 中的名称一般不应含有下划线。此原则有三个例外。

1.  仅由生成代码导入的包，其名称可以含有下划线。多单词包名的选择详见[包名](#package-names)。
1.  `*_test.go` 文件中的 Test、Benchmark 和 Example 函数名可以包含下划线。
1.  与操作系统或 cgo 互操作的底层库可以沿用原有标识符，参见 [`syscall`]。在大多数代码库中，这类情况应当极少见。

**注意** 源代码文件名不属于 Go 标识符，无须遵循这些约定，可以含有下划线。

[`syscall`]: https://pkg.go.dev/syscall#pkg-constants

<a id="package-names"></a>

### 包名

<a id="TOC-PackageNames"></a>

Go 包名必须简短，只能使用小写字母和数字（例如 [`k8s`]、[`oauth2`]）。多单词包名应连写，全部使用小写字母（例如用 [`tabwriter`]，不用 `tabWriter`、`TabWriter` 或 `tab_writer`）。

避免选择容易被常用局部变量名[遮蔽][shadowed]的包名。例如，`count` 是常用变量名，所以 `usercount` 比 `count` 更适合作为包名。

Go 包名不应包含下划线。若需导入名称含有下划线的包（通常来自生成代码或第三方代码），必须在导入时将其重命名为适合在 Go 代码中使用的名称。

有一种例外。仅由生成代码导入的包，其名称可以含有下划线。具体示例如下。

*   对于只测试包的导出 API 的单元测试，使用 `_test` 后缀（`testing` 包称之为[“黑盒测试”](https://pkg.go.dev/testing)）。例如，`linkedlist` 包的黑盒单元测试必须定义在名为 `linkedlist_test` 的包中（不能叫 `linked_list_test`）。

*   对定义功能测试或集成测试的包使用下划线和 `_test` 后缀。例如，链表服务的集成测试可以命名为 `linked_list_service_test`。

*   对[包级文档示例](https://go.dev/blog/examples)使用 `_test` 后缀。

[`tabwriter`]: https://pkg.go.dev/text/tabwriter
[`k8s`]: https://pkg.go.dev/k8s.io/client-go/kubernetes
[`oauth2`]: https://pkg.go.dev/golang.org/x/oauth2
[shadowed]: best-practices#shadowing

避免使用 `util`、`utility`、`common`、`helper`、`model`、`testhelper` 等信息量很少的包名，以免使用者想在[导入时重命名](#import-renaming)。可参阅以下资料。

*   [关于所谓“工具包”的建议](best-practices#util-packages)
*   [Go 技巧第 97 期《名字里有什么》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 108 期《好包名的力量》](https://google.github.io/styleguide/go/index.html#gotip)

导入包时若重命名（如 `import foopb "path/to/foo_go_proto"`），包的本地名称必须符合上述规则，因为它决定了在文件中如何引用包内的符号。如果多个文件都对同一个导入包重命名，尤其是这些文件属于相同或相邻的包时，应尽可能使用相同的本地名称以保持一致。

> **注意** 以下情况不受此规则限制。
>
> *   自动生成的 Protocol Buffer API
> *   标准库提供的操作系统接口，例如 https://pkg.go.dev/syscall#pkg-constants
>
> **手写代码须遵守更高的标准。**

另见 [Go 博客关于包名的文章](https://go.dev/blog/package-names)。

<a id="receiver-names"></a>

### 接收者名称

<a id="TOC-ReceiverNames"></a>

[接收者][Receiver]变量的名称必须满足以下要求。

*   简短（通常为一两个字母）
*   是类型本身的缩写
*   同一类型的所有接收者统一使用相同名称
*   不使用下划线，未用到时省略名称

冗长的名称                  | 更好的名称
--------------------------- | -------------------------
`func (tray Tray)`          | `func (t Tray)`
`func (info *ResearchInfo)` | `func (ri *ResearchInfo)`
`func (this *ReportWriter)` | `func (w *ReportWriter)`
`func (self *Scanner)`      | `func (s *Scanner)`

[Receiver]: https://golang.org/ref/spec#Method_declarations

<a id="constant-names"></a>

### 常量名

常量名与 Go 中的其他名称一样，必须使用[混合大小写][MixedCaps]。（[导出的][Exported]常量以大写字母开头，未导出的常量以小写字母开头。）即使与其他语言的惯例冲突，也适用这条规则。常量名应说明取值所代表的含义，不能直接从值派生。

<div class='goodcode'></div>

```go
const MaxPacketSize = 512

const (
    ExecuteBit = 1 << iota
    WriteBit
    ReadBit
)
```

[MixedCaps]: guide#mixed-caps
[Exported]: https://tour.golang.org/basics/3

请勿使用不符合混合大小写规范的常量名，也不要以 `K` 开头。

<div class='badcode'></div>

```go
const MAX_PACKET_SIZE = 512
const kMaxBufferSize = 1024
const KMaxUsersPergroup = 500
```

根据常量的作用命名，避免直接按值命名。如果常量除了表示其值以外没有其他作用，就无须定义成常量。

<div class='badcode'></div>

```go
const Twelve = 12

const (
    UserNameColumn = "username"
    GroupColumn    = "group"
)
```

> **注意** 以下情况不受此规则限制。
>
> *   自动生成的 Protocol Buffer API
> *   标准库提供的操作系统接口，例如 https://pkg.go.dev/syscall#pkg-constants
>
> **手写代码须遵守更高的标准。**

<a id="initialisms"></a>

### 首字母缩写

<a id="TOC-Initialisms"></a>

名称中的首字母缩写或缩略词（如 `URL` 和 `NATO`），各字母的大小写应一致。`URL` 应写作 `URL` 或 `url`（如 `urlPony` 或 `URLPony`），绝不能写成 `Url`。一般来说，标识符（如 `ID` 和 `DB`）的大小写也应与英文行文中的习惯一致。

*   当名称包含多个首字母缩写（如 `XMLAPI` 中有 `XML` 和 `API`）时，每个缩写内部各字母的大小写应一致，但不同缩写之间无须一致。
*   如果名称中的首字母缩写含有小写字母（如 `DDoS`、`iOS`、`gRPC`），应沿用常规行文中的写法，除非因[是否导出][exportedness]而必须改变首字母的大小写。此时整个缩写都应统一大小写（如 `ddos`、`IOS`、`GRPC`）。

[exportedness]: https://golang.org/ref/spec#Exported_identifiers

<!-- Keep this table narrow. If it must grow wider, replace with a list. -->

英文写法      | 作用域     | 正确     | 错误
------------- | ---------- | -------- | --------------------------------------
XML API       | 导出       | `XMLAPI` | `XmlApi`, `XMLApi`, `XmlAPI`, `XMLapi`
XML API       | 未导出     | `xmlAPI` | `xmlapi`, `xmlApi`
iOS           | 导出       | `IOS`    | `Ios`, `IoS`
iOS           | 未导出     | `iOS`    | `ios`
gRPC          | 导出       | `GRPC`   | `Grpc`
gRPC          | 未导出     | `gRPC`   | `grpc`
DDoS          | 导出       | `DDoS`   | `DDOS`, `Ddos`
DDoS          | 未导出     | `ddos`   | `dDoS`, `dDOS`
ID            | 导出       | `ID`     | `Id`
ID            | 未导出     | `id`     | `iD`
DB            | 导出       | `DB`     | `Db`
DB            | 未导出     | `db`     | `dB`
Txn           | 导出       | `Txn`    | `TXN`

> **注意** 以下情况不受此规则限制。
>
> *   自动生成的 Protocol Buffer API
> *   标准库提供的操作系统接口，例如 https://pkg.go.dev/syscall#pkg-constants
>
> **手写代码须遵守更高的标准。**

<a id="getters"></a>

### 取值函数

<a id="TOC-Getters"></a>

函数和方法名不应加 `Get` 或 `get` 前缀，除非所表达的概念本身就用到“get”一词（如 HTTP GET）。优先直接以名词开头，例如用 `Counts` 代替 `GetCounts`。

如果函数涉及复杂计算或远程调用，可以用 `Compute` 或 `Fetch` 等词代替 `Get`，让读者清楚调用可能耗时，也可能阻塞或失败。

> **注意** 以下情况不受此规则限制。
>
> *   自动生成的 Protocol Buffer API
> *   标准库提供的操作系统接口，例如 https://pkg.go.dev/syscall#pkg-constants
>
> **手写代码须遵守更高的标准。**

<a id="variable-names"></a>

### 变量名

<a id="TOC-VariableNames"></a>

一般经验是，名称长度应与其作用域大小成正比，与作用域内的使用次数成反比。文件作用域内创建的变量可能需要多个单词命名，而作用域仅限于一个内层代码块的变量可能只需一个单词，甚至一两个字符，就能让代码保持清晰，避免冗余信息。

下列数字仅供粗略参考，并非硬性规定。应结合上下文、[清晰性][clarity]和[简洁性][concision]自行判断。

*   小作用域包含一两项小操作，约 1 至 7 行。
*   中等作用域包含几项小操作或一项大操作，约 8 至 15 行。
*   大作用域包含一项或几项大操作，约 15 至 25 行。
*   超大作用域指超过一页的范围（例如超过 25 行）。

[clarity]: guide#clarity
[concision]: guide#concision

在小作用域中含义很清楚的名称（如用 `c` 表示计数器），放在更大的作用域中可能就不够明确，需要补充说明，让读者读到后面时还能想起用途。如果作用域内变量众多，或有多个变量表示相似的值或概念，变量名可能要比仅按作用域大小估计的更长。

概念足够明确也有助于缩短变量名。例如，假设只用一个数据库，像 `db` 这样通常仅用于很小作用域的短名，即便放在很大的作用域中也可能十分清楚。考虑到作用域的大小，用单个完整单词 `database` 也许合适，但并非必需，因为 `db` 是它非常常见的缩写，很少有其他解释。

局部变量名应反映变量的内容及其在当前上下文中的用法，不必体现值的来源。例如，最恰当的局部变量名往往与结构体或 Protocol Buffer 字段名不同。

一般可遵循以下原则。

*   先考虑 `count` 或 `options` 等单个单词的名称。
*   可以添加单词来区分相似的名称，例如 `userCount` 和 `projectCount`。
*   不要单纯为了少打字而省略字母。例如，`Sandbox` 优于 `Sbx`，尤其是导出的名称。
*   大多数变量名应省去[类型及类似类型的词][types and type-like words]。
    *   表示数量时，`userCount` 比 `numUsers` 或 `usersInt` 更好。
    *   表示切片时，`users` 比 `userSlice` 更好。
    *   如果同一作用域中某个值有两个版本，可以加入类似类型的限定词。例如，将输入存入 `ageString`，用 `age` 表示解析后的值。
*   省略根据[周围上下文][surrounding context]就能明确的词。例如，在 `UserCount` 方法的实现中，把局部变量命名为 `userCount` 可能多此一举。`count`、`users` 甚至 `c` 都同样易读。

[types and type-like words]: #repetitive-with-type
[surrounding context]: #repetitive-in-context

<a id="v"></a>

#### 单字母变量名

单字母变量名能有效减少[重复](#repetition)，但也可能无端增加代码的理解难度。只有在完整单词显而易见、写全反而会显得重复时，才使用单字母变量名。

一般可遵循以下原则。

*   [方法接收者变量][method receiver variable]优先用一个或两个字母命名。
*   对常见类型使用大家熟悉的变量名通常很有帮助。
    *   用 `r` 表示 `io.Reader` 或 `*http.Request`
    *   用 `w` 表示 `io.Writer` 或 `http.ResponseWriter`
*   整数循环变量可用单字母标识符，尤其是索引（如 `i`）和坐标（如 `x` 和 `y`）。
*   作用域较小时，循环变量的标识符可以用缩写，例如 `for _, n := range nodes { ... }`。

[method receiver variable]: #receiver-names

<a id="repetition"></a>

### 重复

<!--
Note to future editors:

Do not use the term "stutter" to refer to cases when a name is repetitive.
-->

Go 源代码应避免不必要的重复。常见原因之一是名称重复，例如含有多余的词，或重复上下文或类型已经表达的信息。若相同或相似的代码段在相近位置多次出现，代码本身也可能存在不必要的重复。

名称重复的形式有很多，包括以下几种。

<a id="repetitive-with-package"></a>

#### 包名与导出的符号名重复

为导出符号命名时，要记住包外始终能看到包名，应减少或消除两者之间的冗余信息。如果包只导出一种类型，且该类型以包本身命名，那么需要构造函数时，其标准名称为 `New`。

> **示例** 重复的名称 -> 更好的名称
>
> *   `widget.NewWidget` -> `widget.New`
> *   `widget.NewWidgetWithName` -> `widget.NewWithName`
> *   `db.LoadFromDatabase` -> `db.Load`
> *   `goatteleportutil.CountGoatsTeleported` -> `gtutil.CountGoatsTeleported` 或 `goatteleport.Count`

<a id="repetitive-with-type"></a>

#### 变量名与类型重复

编译器始终知道变量的类型，大多数情况下读者也能从用法看出变量的类型。只有当同一个值在相同作用域中出现两次时，才有必要明确变量的类型。

重复的名称                    | 更好的名称
----------------------------- | ----------------------
`var numUsers int`            | `var users int`
`var nameString string`       | `var name string`
`var primaryProject *Project` | `var primary *Project`

如果同一个值有多种形式，可以加上 `raw` 和 `parsed` 之类的词来区分，也可以注明底层表示形式。

<div class='goodcode'></div>

```go
limitRaw := r.FormValue("limit")
limit, err := strconv.Atoi(limitRaw)
```

<div class='goodcode'></div>

```go
limitStr := r.FormValue("limit")
limit, err := strconv.Atoi(limitStr)
```

<a id="repetitive-in-context"></a>

#### 局部名称与外部上下文重复

名称中包含上下文已有的信息，往往只会增加干扰。包名、方法名、类型名、函数名、导入路径，甚至文件名都能提供上下文，自然地限定其中所有名称的含义。

<div class='badcode'></div>

```go
// In package "ads/targeting/revenue/reporting"
type AdsTargetingRevenueReport struct{}

func (p *Project) ProjectName() string
```

<div class='goodcode'></div>

```go
// In package "ads/targeting/revenue/reporting"
type Report struct{}

func (p *Project) Name() string
```

<div class='badcode'></div>

```go
// In package "sqldb"
type DBConnection struct{}
```

<div class='goodcode'></div>

```go
// In package "sqldb"
type Connection struct{}
```

<div class='badcode'></div>

```go
// In package "ads/targeting"
func Process(in *pb.FooProto) *Report {
    adsTargetingID := in.GetAdsTargetingID()
}
```

<div class='goodcode'></div>

```go
// In package "ads/targeting"
func Process(in *pb.FooProto) *Report {
    id := in.GetAdsTargetingID()
}
```

判断名称是否重复时，通常应从符号使用者的角度结合上下文考虑，不宜孤立看待。例如，以下代码中的许多名称在某些情况下或许合适，但放在这里显得多余。

<div class='badcode'></div>

```go
func (db *DB) UserCount() (userCount int, err error) {
    var userCountInt64 int64
    if dbLoadError := db.LoadFromDatabase("count(distinct users)", &userCountInt64); dbLoadError != nil {
        return 0, fmt.Errorf("load user count: %s", dbLoadError)
    }
    userCount = int(userCountInt64)
    return userCount, nil
}
```

通常可以省略根据上下文或用法就能明确的信息。

<div class='goodcode'></div>

```go
func (db *DB) UserCount() (int, error) {
    var count int64
    if err := db.Load("count(distinct users)", &count); err != nil {
        return 0, fmt.Errorf("load user count: %s", err)
    }
    return int(count), nil
}
```

<a id="commentary"></a>

## 注释

注释约定（包括给什么加注释、使用什么风格、如何提供可运行示例等）旨在改善公共 API 文档的阅读体验。详情见 [Effective Go](http://golang.org/doc/effective_go.html#commentary)。

《最佳实践》中的[文档约定][documentation conventions]一节对此有进一步讨论。

**最佳实践** 开发和审查代码时使用[文档预览][doc preview]，检查文档和可运行示例是否有用，呈现方式是否符合预期。

**提示** Godoc 很少使用特殊格式。列表和代码片段通常应缩进，以免自动换行。除缩进外，一般应避免装饰性格式。

[doc preview]: best-practices#documentation-preview
[documentation conventions]:  best-practices#documentation-conventions

<a id="comment-line-length"></a>

### 注释行长

Go 注释没有固定的[行长][line length]限制。

[line length]: guide#line-length

过长的注释行应手动换行，确保在不自动折行的工具中也能轻松阅读源代码。拿不准在哪里换行时，常见的选择是 80 列或 100 列。这并非硬性上限，有时拆开较长的原样文本反而有害。具体在哪一列换行没有规定，尽量在同一文件中保持[一致](guide#consistency)。

关于注释，另见 [Go 官方博客介绍文档的文章][post from The Go Blog on documentation]。

[post from The Go Blog on documentation]: https://blog.golang.org/godoc-documenting-go-code

<div class='goodcode'></div>

```text
// This is a comment paragraph.
// The length of individual lines doesn't matter in Godoc;
// but the choice of wrapping makes it easy to read on narrow screens.
//
// Don't worry too much about the long URL:
// https://supercalifragilisticexpialidocious.example.com:8080/Animalia/Chordata/Mammalia/Rodentia/Geomyoidea/Geomyidae/
//
// Similarly, if you have other information that is made awkward
// by too many line breaks, use your judgment and include a long line
// if it helps rather than hinders.
```

避免在一行注释里塞入大量文字，这会影响阅读体验。

<div class='badcode'></div>

```text
// This is a comment paragraph. While some code editors and viewers will wrap the paragraph for the reader, others will display a very long line that will overflow most windows and require users to scroll horizontally. In addition, even on a screen capable of displaying the entire line, it is easier to read a narrower paragraph than very wide one.
//
// Don't worry too much about the long URL:
// https://supercalifragilisticexpialidocious.example.com:8080/Animalia/Chordata/Mammalia/Rodentia/Geomyoidea/Geomyidae/
```

<a id="doc-comments"></a>

### 文档注释

<a id="TOC-DocComments"></a>

所有顶层导出名称都必须有文档注释。行为或含义不明显的未导出类型或函数声明也应有文档注释。此类注释应写成以所描述对象的名称开头的[完整句子][full sentences]。为使行文更自然，可以在名称前加冠词（“a”“an”“the”）。

<div class='goodcode'></div>

```go
// A Request represents a request to run a command.
type Request struct { ...

// Encode writes the JSON encoding of req to w.
func Encode(w io.Writer, req *Request) { ...
```

文档注释会显示在 [Godoc](https://pkg.go.dev/) 和 IDE 中，因此应面向所有包使用者编写。

[full sentences]: #comment-sentences

文档注释适用于紧随其后的符号，在结构体内则适用于其后的一组字段。

<div class='goodcode'></div>

```go
// Options configure the group management service.
type Options struct {
    // General setup:
    Name  string
    Group *FooGroup

    // Dependencies:
    DB *sql.DB

    // Customization:
    LargeGroupThreshold int // optional; default: 10
    MinimumMembers      int // optional; default: 2
}
```

**最佳实践** 为未导出的代码写文档注释时，遵循与导出代码相同的惯例（即以未导出的名称开头）。这样将来只需同时替换注释和代码中的名称，就可以轻松将其导出。

<a id="comment-sentences"></a>

### 注释中的句子

<a id="TOC-CommentSentences"></a>

以完整句子写成的注释应遵循标准英语句子的大小写和标点规则。（有一个例外，如果含义明确，句首可以用小写字母开头的标识符。这种写法最好只用于段首。）

句子片段形式的注释没有这样的标点或大小写要求。

[文档注释][Documentation comments]始终应写成完整的句子，因此始终须遵循大小写和标点规则。简单的行尾注释（尤其是结构体字段的注释）可以是简短的短语，默认以字段名为主语。

<div class='goodcode'></div>

```go
// A Server handles serving quotes from the collected works of Shakespeare.
type Server struct {
    // BaseDir points to the base directory under which Shakespeare's works are stored.
    //
    // The directory structure is expected to be the following:
    //   {BaseDir}/manifest.json
    //   {BaseDir}/{name}/{name}-part{number}.txt
    BaseDir string

    WelcomeMessage  string // displayed when user logs in
    ProtocolVersion string // checked against incoming requests
    PageLength      int    // lines per page when printing (optional; default: 20)
}
```

[Documentation comments]: #doc-comments

<a id="examples"></a>

### 示例

<a id="TOC-Examples"></a>

包应清楚地记录预期用法。尽量提供[可运行示例][runnable example]，示例会显示在 Godoc 中。可运行示例应放在测试文件中，不要放到生产源文件里。参见这个例子（[Godoc]、[源码][source]）。

[runnable example]: http://blog.golang.org/examples
[Godoc]: https://pkg.go.dev/time#example-Duration
[source]: https://cs.opensource.google/go/go/+/HEAD:src/time/example_test.go

如果无法提供可运行示例，可以在代码注释中给出示例代码。与注释中的其他代码和命令行片段一样，它也应遵循标准格式约定。

<a id="named-result-parameters"></a>

### 具名返回值

<a id="TOC-NamedResultParameters"></a>

为参数命名时，应考虑函数签名在 Godoc 中的呈现方式。函数名本身和返回值类型往往已足够清楚。

<div class='goodcode'></div>

```go
func (n *Node) Parent1() *Node
func (n *Node) Parent2() (*Node, error)
```

如果函数返回两个或更多同类型的值，为它们命名可能很有帮助。

<div class='goodcode'></div>

```go
func (n *Node) Children() (left, right *Node, err error)
```

如果调用者必须对某个返回值采取行动，为其命名有助于提示该做什么。

<div class='goodcode'></div>

```go
// WithTimeout returns a context that will be canceled no later than d duration
// from now.
//
// The caller must arrange for the returned cancel function to be called when
// the context is no longer needed to prevent a resource leak.
func WithTimeout(parent Context, d time.Duration) (ctx Context, cancel func())
```

在上面的代码中，取消是调用者必须执行的特定操作。但如果返回值只写作 `(Context, func())`，就无法看出“取消函数”的含义。

当名称造成[不必要的重复](#repetitive-with-type)时，不要使用具名返回值。

<div class='badcode'></div>

```go
func (n *Node) Parent1() (node *Node)
func (n *Node) Parent2() (node *Node, err error)
```

不要为了省去函数内部的变量声明而给返回值命名。这样只让实现略微简短，却使 API 无谓地冗长。

只有小函数才可以[裸返回][Naked returns]。函数达到中等规模后，应明确写出返回值。同样，不要仅仅为了使用裸返回就给返回值命名。[清晰性](guide#clarity)始终比在函数中省几行代码更重要。

如果必须在延迟执行的闭包中修改某个返回值，始终可以为其命名。

> **提示** 在函数签名中，类型往往比名称更清晰。[Go 技巧第 38 期《将函数作为具名类型》][GoTip #38: Functions as Named Types]展示了这一点。
>
> 上面的 [`WithTimeout`] 在实际代码的返回值列表中使用 [`CancelFunc`] 代替直接写出的 `func()`，文档也就很容易写清楚了。

[Naked returns]: https://tour.golang.org/basics/7
[GoTip #38: Functions as Named Types]: https://google.github.io/styleguide/go/index.html#gotip
[`WithTimeout`]: https://pkg.go.dev/context#WithTimeout
[`CancelFunc`]: https://pkg.go.dev/context#CancelFunc

<a id="package-comments"></a>

### 包注释

<a id="TOC-PackageComments"></a>

包注释必须紧挨着包声明的上方，注释与包名之间不能有空行。例如下文所示。

<div class='goodcode'></div>

```go
// Package math provides basic constants and mathematical functions.
//
// This package does not guarantee bit-identical results across architectures.
package math
```

每个包必须有且只有一条包注释。如果包由多个文件组成，只应有一个文件包含包注释。

`main` 包的注释形式略有不同，要用 BUILD 文件中 `go_binary` 规则的名称代替包名。

<div class='goodcode'></div>

```go
// The seed_generator command is a utility that generates a Finch seed file
// from a set of JSON study configs.
package main
```

只要二进制文件的名称与 BUILD 文件中的写法完全一致，也可以使用其他注释风格。如果二进制文件名是第一个词，首字母必须大写，即使这样与命令行调用时的拼写并不完全一致。

<div class='goodcode'></div>

```go
// Binary seed_generator ...
// Command seed_generator ...
// Program seed_generator ...
// The seed_generator command ...
// The seed_generator program ...
// Seed_generator ...
```

提示

*   命令行调用示例和 API 用法示例可以成为有用的文档。为使 Godoc 格式正确，请缩进包含代码的注释行。

*   如果没有明显的主文件，或包注释特别长，可以把文档注释放在名为 `doc.go` 的文件中，文件只包含注释和包声明。

*   可以用多行注释代替多条单行注释。当文档中的某些部分适合直接从源文件复制粘贴时，这样做尤其有用，例如二进制程序的命令行示例和模板示例。

    <div class='goodcode'></div>

    ```go
    /*
    The seed_generator command is a utility that generates a Finch seed file
    from a set of JSON study configs.

        seed_generator *.json | base64 > finch-seed.base64
    */
    package template
    ```

*   供维护者阅读且适用于整个文件的注释通常放在导入声明之后。这些注释不会显示在 Godoc 中，也不受上述包注释规则的约束。

<a id="imports"></a>

## 导入

<a id="TOC-Imports"></a>

<a id="import-renaming"></a>

### 导入时重命名

通常不应在导入时重命名包，但有些情况下必须重命名，或重命名能提高可读性。

导入包的本地名称必须遵循[包命名指南](#package-names)，包括禁止使用下划线和大写字母。尽量始终对同一个导入包使用相同的本地名称，以保持[一致](guide#consistency)。

为避免与其他导入的包重名，*必须*重命名导入的包。（由此可推知，[好的包名](#package-names)应当无须重命名。）出现名称冲突时，优先重命名最贴近本地代码或最具项目特性的包。

对自动生成的 Protocol Buffer 包，*必须*重命名以去掉名称中的下划线，本地名称还必须加上 `pb` 后缀。详情见 [proto 和桩代码的最佳实践](best-practices#import-protos)。

<div class='goodcode'></div>

```go
import (
    foosvcpb "path/to/package/foo_service_go_proto"
)
```

最后，如果导入的包并非自动生成，且名称缺乏信息量（如 `util` 或 `v1`），*可以*重命名。应慎用这种做法。如果使用处周围的代码提供了足够的上下文，就不要重命名。条件允许时，优先重构包本身，改用更合适的名称。

<div class='goodcode'></div>

```go
import (
    core "github.com/kubernetes/api/core/v1"
    meta "github.com/kubernetes/apimachinery/pkg/apis/meta/v1beta1"
)
```

如果需要导入的包与你想使用的常用局部变量名（如 `url`、`ssh`）冲突，而你想给包重命名，首选做法是添加 `pkg` 后缀（如 `urlpkg`）。注意，局部变量可以遮蔽包。只有在这个变量的作用域内仍需使用该包时，才有必要重命名。

<a id="import-grouping"></a>

### 导入分组

导入应依次分为以下几组。

1.  标准库包

1.  其他包（项目内的包和随项目一并存放的依赖包）

1.  Protocol Buffer 包（如 `foopb "path/to/foo_go_proto"`）

1.  为[副作用](https://go.dev/doc/effective_go#blank_import)而导入的包（如 `_ "path/to/package"`）

<div class='goodcode'></div>

```go
package main

import (
    "fmt"
    "hash/adler32"
    "os"

    "github.com/dsnet/compress/flate"
    "golang.org/x/text/encoding"
    "google.golang.org/protobuf/proto"

    foopb "myproj/foo/proto/proto"

    _ "myproj/rpc/protocols/dial"
    _ "myproj/security/auth/authhooks"
)
```

<a id="import-blank"></a>

### 空白导入（`import _`）

<a id="TOC-ImportBlank"></a>

仅为副作用而导入的包（使用 `import _ "package"` 语法）只能在主包或需要这些包的测试中导入。

这类包的例子包括以下几种。

*   [time/tzdata](https://pkg.go.dev/time/tzdata)

*   图像处理代码中的 [image/jpeg](https://pkg.go.dev/image/jpeg)

即便库间接依赖这些包，也应避免在库包中使用空白导入。将为副作用而进行的导入限制在主包里，有助于控制依赖，也能让测试依赖其他导入包而不产生冲突或浪费构建资源。

此规则仅有以下例外。

*   可以使用空白导入跳过 [nogo 静态检查器][nogo static checker]对禁止导入项的检查。

*   在使用 `//go:embed` 编译器指令的源文件中，可以空白导入 [embed](https://pkg.go.dev/embed) 包。

**提示** 如果创建的库包在生产环境中间接依赖某个为副作用而导入的包，请在文档中说明预期用法。

[nogo static checker]: https://github.com/bazelbuild/rules_go/blob/master/go/nogo.rst

<a id="import-dot"></a>

### 点导入（`import .`）

<a id="TOC-ImportDot"></a>

`import .` 是一种语言特性，允许把另一个包导出的标识符引入当前包，使用时无须加限定符。详情参阅[语言规范](https://go.dev/ref/spec#Import_declarations)。

在 Google 代码库中**不要**使用此特性，因为这会使功能的来源难以辨认。

<div class='badcode'></div>

```go
package foo_test

import (
    "bar/testutil" // also imports "foo"
    . "foo"
)

var myThing = Bar() // Bar defined in package foo; no qualification needed.
```

<div class='goodcode'></div>

```go
package foo_test

import (
    "bar/testutil" // also imports "foo"
    "foo"
)

var myThing = foo.Bar()
```

<a id="errors"></a>

## 错误

<a id="returning-errors"></a>

### 返回错误

<a id="TOC-ReturningErrors"></a>

使用 `error` 表示函数可能失败。按惯例，`error` 是最后一个返回值。

<div class='goodcode'></div>

```go
func Good() error { /* ... */ }
```

对于可能失败的操作，返回 `nil` 错误是表示成功的惯用方式。如果函数返回了错误，除非文档明确另有说明，调用者必须将所有非错误返回值视为未指定。非错误返回值通常是各自类型的零值，但不能做此假设。

<div class='goodcode'></div>

```go
func GoodLookup() (*Result, error) {
    // ...
    if err != nil {
        return nil, err
    }
    return res, nil
}
```

返回错误的导出函数应以 `error` 类型返回错误。具体错误类型容易引发隐蔽的缺陷。具体类型的 `nil` 指针包装成接口后，接口值就不是 nil 了（参阅 [Go 常见问题中的相关条目][nil error]）。

<div class='badcode'></div>

```go
func Bad() *os.PathError { /*...*/ }
```

**提示** 接受 [`context.Context`] 参数的函数通常应返回 `error`，以便调用者判断上下文是否在函数运行期间被取消。

[nil error]: https://golang.org/doc/faq#nil_error

<a id="error-strings"></a>

### 错误字符串

<a id="TOC-ErrorStrings"></a>

错误字符串的首字母不应大写（除非以导出名称、专有名词或首字母缩写开头），末尾也不应加标点。这是因为错误字符串通常会与其他上下文组合后再显示给用户。

<div class='badcode'></div>

```go
err := fmt.Errorf("Something bad happened.")
```

<div class='goodcode'></div>

```go
err := fmt.Errorf("something bad happened")
```

完整显示消息的风格则视情况而定（如日志、测试失败信息、API 响应或其他用户界面），通常首字母应大写，除非直接引用未导出的标识符（如[测试失败信息](#identify-the-function)中）。

<div class='goodcode'></div>

```go
log.Infof("Operation aborted: %v", err)
log.Errorf("Operation aborted: %v", err)
t.Errorf("Op(%q) failed unexpectedly; err=%v", args, err)
t.Errorf("arrangeInputs(%q) = %v, want %v", args, got, want)
t.Fatalf("Connection failed: %v", err)
```

<a id="handle-errors"></a>

### 处理错误

<a id="TOC-HandleErrors"></a>

代码遇到错误时，应有意识地选择处理方式。通常不宜用 `_` 变量丢弃错误。如果函数返回错误，请采用以下一种做法。

*   立即处理并解决错误。
*   将错误返回给调用者。
*   在异常情况下调用 [`log.Fatal`]，或在万不得已时调用 `panic`。

**注意** 这里的 `log.Fatalf` 来自标准库之外的日志包。详见[日志记录](#logging)。

在极少数适合忽略或丢弃错误的情况下（如调用文档明确声明永不失败的 [`(*bytes.Buffer).Write`]），应加注释解释为何这样做是安全的。

<div class='goodcode'></div>

```go
var b *bytes.Buffer

n, _ := b.Write(p) // never returns a non-nil error
```

有关错误处理的更多讨论和示例，见 [Effective Go](http://golang.org/doc/effective_go.html#errors) 和[最佳实践](best-practices.md#error-handling)。

[`(*bytes.Buffer).Write`]: https://pkg.go.dev/bytes#Buffer.Write

<a id="in-band-errors"></a>

### 带内错误

<a id="TOC-In-Band-Errors"></a>

在 C 等语言中，函数常返回 -1、空指针或空字符串之类的值来表示错误或缺少结果。这种做法称为带内错误处理。

<div class='badcode'></div>

```go
// Lookup returns the value for key or -1 if there is no mapping for key.
func Lookup(key string) int
```

漏查带内错误值可能引入缺陷，也可能让人误判问题出在哪个函数中。

<div class='badcode'></div>

```go
// The following line returns an error that Parse failed for the input value,
// whereas the failure was that there is no mapping for missingKey.
return Parse(Lookup(missingKey))
```

Go 支持多个返回值，因而有更好的解决办法（参阅 [Effective Go 中关于多个返回值的一节][Effective Go section on multiple returns]）。函数应额外返回一个值，表明其他返回值是否有效，免去调用者检查带内错误值的麻烦。这个值可以是错误，无须说明原因时也可以是布尔值，并且应放在返回值列表末尾。

<div class='goodcode'></div>

```go
// Lookup returns the value for key or ok=false if there is no mapping for key.
func Lookup(key string) (value string, ok bool)
```

这个 API 能防止调用者误写成 `Parse(Lookup(key))`。由于 `Lookup(key)` 有两个输出，这样写会在编译时报错。

以这种方式返回错误，有助于让错误处理更加健壮、明确。

<div class='goodcode'></div>

```go
value, ok := Lookup(key)
if !ok {
    return fmt.Errorf("no value for %q", key)
}
return Parse(value)
```

一些标准库函数（如 `strings` 包中的函数）会返回带内错误值。这大大简化了字符串处理代码，代价是程序员必须更加细心。一般来说，Google 代码库中的 Go 代码应通过额外的返回值表示错误。

[Effective Go section on multiple returns]: http://golang.org/doc/effective_go.html#multiple-returns

<a id="indent-error-flow"></a>

### 缩进错误处理流程

<a id="TOC-IndentErrorFlow"></a>

先处理错误，再执行后续代码。这样读者能很快找到正常执行路径，提高了代码的可读性。同样的道理适用于任何检查条件后以终止操作（如 `return`、`panic`、`log.Fatal`）结束的代码块。

未满足终止条件时运行的代码应放在 `if` 块之后，不应缩进到 `else` 子句内。

<div class='goodcode'></div>

```go
if err != nil {
    // error handling
    return // or continue, etc.
}
// normal code
```

<div class='badcode'></div>

```go
if err != nil {
    // error handling
} else {
    // normal code that looks abnormal due to indentation
}
```

> **提示** 如果变量的使用范围超过几行代码，通常不值得采用带初始化语句的 `if` 写法。此时一般最好把声明移到外面，使用常规的 `if` 语句。
>
> <div class='goodcode'></div>
>
> ```go
> x, err := f()
> if err != nil {
>   // error handling
>   return
> }
> // lots of code that uses x
> // across multiple lines
> ```
>
> <div class='badcode'></div>
>
> ```go
> if x, err := f(); err != nil {
>   // error handling
>   return
> } else {
>   // lots of code that uses x
>   // across multiple lines
> }
> ```

详情见 [Go 技巧第 1 期《视线》][Go Tip #1: Line of Sight]和 [TotT 之减少嵌套以降低代码复杂度](https://testing.googleblog.com/2017/06/code-health-reduce-nesting-reduce.html)。

[Go Tip #1: Line of Sight]: https://google.github.io/styleguide/go/index.html#gotip

<a id="language"></a>

## 语言

<a id="literal-formatting"></a>

### 字面量格式

Go 的[复合字面量语法][composite literal syntax]非常强大，能在一个表达式中表示嵌套很深的复杂值。应尽量使用这种字面量语法，避免逐字段构造值。`gofmt` 对字面量的格式化通常很出色，但为了让字面量易读、易维护，还需要遵循一些额外规则。

[composite literal syntax]: https://golang.org/ref/spec#Composite_literals

<a id="literal-field-names"></a>

#### 字段名

对当前包之外定义的类型，结构体字面量必须指定**字段名**。

*   对其他包中的类型，写明字段名。

    <div class='goodcode'></div>

    ```go
    // https://pkg.go.dev/encoding/csv#Reader
    r := csv.Reader{
      Comma: ',',
      Comment: '#',
      FieldsPerRecord: 4,
    }
    ```

    结构体中各字段的位置和完整字段集合通常都不属于结构体的公共 API，而省略字段名时两者都必须完全正确。为避免不必要的耦合，必须指定字段名。

    <div class='badcode'></div>

    ```go
    r := csv.Reader{',', '#', 4, false, false, false, false}
    ```

*   对包内定义的类型，字段名是可选的。

    <div class='goodcode'></div>

    ```go
    okay := Type{42}
    also := internalType{4, 2}
    ```

    如果写出字段名能让代码更清晰，仍应写出，这种做法很常见。例如，字段很多的结构体在初始化时几乎总应写出字段名。

    <div class='goodcode'></div>

    ```go
    okay := StructWithLotsOfFields{
      field1: 1,
      field2: "two",
      field3: 3.14,
      field4: true,
    }
    ```

<a id="literal-matching-braces"></a>

#### 花括号对齐

右花括号所在行的缩进始终应与配对的左花括号所在行相同。单行字面量自然符合这一要求。字面量跨多行时，遵循这一要求可以让字面量中的花括号与函数和 `if` 语句等常见 Go 语法结构中的花括号以相同方式配对。

这里最常见的错误是将多行结构体字面量的右花括号和某个值写在同一行。这种情况下，应在该值之后用逗号结束本行，将右花括号放在下一行。

<div class='goodcode'></div>

```go
good := []*Type{{Key: "value"}}
```

<div class='goodcode'></div>

```go
good := []*Type{
    {Key: "multi"},
    {Key: "line"},
}
```

<div class='badcode'></div>

```go
bad := []*Type{
    {Key: "multi"},
    {Key: "line"}}
```

<div class='badcode'></div>

```go
bad := []*Type{
    {
        Key: "value"},
}
```

<a id="literal-cuddled-braces"></a>

#### 花括号紧邻

对于切片和数组字面量，只有同时满足以下两个条件时，才允许去掉花括号之间的空白，让它们紧挨在一起。

*   [缩进对齐](#literal-matching-braces)
*   内层的值也是字面量或 proto 构建器（不能是变量或其他表达式）

<div class='goodcode'></div>

```go
good := []*Type{
    { // Not cuddled
        Field: "value",
    },
    {
        Field: "value",
    },
}
```

<div class='goodcode'></div>

```go
good := []*Type{{ // Cuddled correctly
    Field: "value",
}, {
    Field: "value",
}}
```

<div class='goodcode'></div>

```go
good := []*Type{
    first, // Can't be cuddled
    {Field: "second"},
}
```

<div class='goodcode'></div>

```go
okay := []*pb.Type{pb.Type_builder{
    Field: "first", // Proto Builders may be cuddled to save vertical space
}.Build(), pb.Type_builder{
    Field: "second",
}.Build()}
```

<div class='badcode'></div>

```go
bad := []*Type{
    first,
    {
        Field: "second",
    }}
```

<a id="literal-repeated-type-names"></a>

#### 重复的类型名

切片和映射字面量中可以省去重复的类型名，有助于减少杂乱。在处理项目中不常见的复杂类型时，如果重复出现的类型名相隔很远，能提醒读者注意上下文，就有理由明确地重复写出类型名。

<div class='goodcode'></div>

```go
good := []*Type{
    {A: 42},
    {A: 43},
}
```

<div class='badcode'></div>

```go
repetitive := []*Type{
    &Type{A: 42},
    &Type{A: 43},
}
```

<div class='goodcode'></div>

```go
good := map[Type1]*Type2{
    {A: 1}: {B: 2},
    {A: 3}: {B: 4},
}
```

<div class='badcode'></div>

```go
repetitive := map[Type1]*Type2{
    Type1{A: 1}: &Type2{B: 2},
    Type1{A: 3}: &Type2{B: 4},
}
```

**提示** 想去掉结构体字面量中重复的类型名，可以运行 `gofmt -s`。

<a id="literal-zero-value-fields"></a>

#### 零值字段

只要不影响清晰性，就可以在结构体字面量中省略取[零值][Zero-value]的字段。

设计良好的 API 经常借助零值构造来提高可读性。例如，在下面的结构体中省略三个零值字段，就能突出唯一明确指定的选项。

[Zero-value]: https://golang.org/ref/spec#The_zero_value

<div class='badcode'></div>

```go
import (
  "github.com/golang/leveldb"
  "github.com/golang/leveldb/db"
)

ldb := leveldb.Open("/my/table", &db.Options{
    BlockSize: 1<<16,
    ErrorIfDBExists: true,

    // These fields all have their zero values.
    BlockRestartInterval: 0,
    Comparer: nil,
    Compression: nil,
    FileSystem: nil,
    FilterPolicy: nil,
    MaxOpenFiles: 0,
    WriteBufferSize: 0,
    VerifyChecksums: false,
})
```

<div class='goodcode'></div>

```go
import (
  "github.com/golang/leveldb"
  "github.com/golang/leveldb/db"
)

ldb := leveldb.Open("/my/table", &db.Options{
    BlockSize: 1<<16,
    ErrorIfDBExists: true,
})
```

表驱动测试中的结构体通常适合[明确写出字段名][explicit field names]，尤其是在测试结构体较为复杂时。这样一来，与测试用例无关的零值字段就可以完全省略。例如，成功用例应省略所有与错误或失败相关的字段。如果零值是理解测试用例的关键，例如测试零或 `nil` 输入时，就应写明字段名。

[explicit field names]: #literal-field-names

**简洁写法**

```go
tests := []struct {
    input      string
    wantPieces []string
    wantErr    error
}{
    {
        input:      "1.2.3.4",
        wantPieces: []string{"1", "2", "3", "4"},
    },
    {
        input:   "hostname",
        wantErr: ErrBadHostname,
    },
}
```

**明确写法**

```go
tests := []struct {
    input    string
    wantIPv4 bool
    wantIPv6 bool
    wantErr  bool
}{
    {
        input:    "1.2.3.4",
        wantIPv4: true,
        wantIPv6: false,
    },
    {
        input:    "1:2::3:4",
        wantIPv4: false,
        wantIPv6: true,
    },
    {
        input:    "hostname",
        wantIPv4: false,
        wantIPv6: false,
        wantErr:  true,
    },
}
```

<a id="nil-slices"></a>

### nil 切片

大多数情况下，`nil` 与空切片在功能上没有区别。`len` 和 `cap` 等内置函数对 `nil` 切片的行为符合预期。

<div class='goodcode'></div>

```go
import "fmt"

var s []int         // nil

fmt.Println(s)      // []
fmt.Println(len(s)) // 0
fmt.Println(cap(s)) // 0
for range s {...}   // no-op

s = append(s, 42)
fmt.Println(s)      // [42]
```

将空切片声明为局部变量时（尤其是它可能用作返回值时），优先初始化为 nil，以降低调用方引入缺陷的风险。

<div class='goodcode'></div>

```go
var t []string
```

<div class='badcode'></div>

```go
t := []string{}
```

设计 API 时，不要强迫调用方区分 nil 和空切片。

<div class='goodcode'></div>

```go
// Ping pings its targets.
// Returns hosts that successfully responded.
func Ping(hosts []string) ([]string, error) { ... }
```

<div class='badcode'></div>

```go
// Ping pings its targets and returns a list of hosts
// that successfully responded. Can be empty if the input was empty.
// nil signifies that a system error occurred.
func Ping(hosts []string) []string { ... }
```

设计接口时，应避免区分 `nil` 切片和非 `nil` 的零长度切片，因为这会引发隐蔽的编程错误。通常用 `len` 而非 `== nil` 判断是否为空即可。

以下实现将 `nil` 和零长度切片都视为“空”。

<div class='goodcode'></div>

```go
// describeInts describes s with the given prefix, unless s is empty.
func describeInts(prefix string, s []int) {
    if len(s) == 0 {
        return
    }
    fmt.Println(prefix, s)
}
```

避免像下面这样把两者的区别作为 API 的一部分。

<div class='badcode'></div>

```go
func maybeInts() []int { /* ... */ }

// describeInts describes s with the given prefix; pass nil to skip completely.
func describeInts(prefix string, s []int) {
  // The behavior of this function unintentionally changes depending on what
  // maybeInts() returns in 'empty' cases (nil or []int{}).
  if s == nil {
    return
  }
  fmt.Println(prefix, s)
}

describeInts("Here are some ints:", maybeInts())
```

进一步讨论见[带内错误][in-band errors]。

[in-band errors]: #in-band-errors

<a id="indentation-confusion"></a>

### 缩进混淆

如果换行会让本行剩余部分与缩进后的代码块对齐，请避免换行。实在无法避免时，请留出空行，将代码块中的代码与折行部分隔开。

<div class='badcode'></div>

```go
if longCondition1 && longCondition2 &&
    // Conditions 3 and 4 have the same indentation as the code within the if.
    longCondition3 && longCondition4 {
    log.Info("all conditions met")
}
```

具体准则和示例参见以下各节。

*   [函数格式](#func-formatting)
*   [条件语句和循环](#conditional-formatting)
*   [字面量格式](#literal-formatting)

<a id="func-formatting"></a>

### 函数格式

函数或方法声明的签名应写在同一行，避免[缩进混淆](#indentation-confusion)。

函数参数列表所在的行可能是 Go 源文件中最长的几行之一。然而，紧随其后的代码会改变缩进，因此一旦拆行，就很难避免让读者误以为后面的几行属于函数体。

<div class='badcode'></div>

```go
func (r *SomeType) SomeLongFunctionName(foo1, foo2, foo3 string,
    foo4, foo5, foo6 int) {
    foo7 := bar(foo1)
    // ...
}
```

对于参数原本很多的函数，如何缩短调用处的代码，参见[最佳实践](best-practices#funcargs)中的几种方案。

通常可以通过提取局部变量来缩短代码行。

<div class='goodcode'></div>

```go
local := helper(some, parameters, here)
good := foo.Call(list, of, parameters, local)
```

同样，函数和方法调用也不应仅因行长而拆行。

<div class='goodcode'></div>

```go
good := foo.Call(long, list, of, parameters, all, on, one, line)
```

<div class='badcode'></div>

```go
bad := foo.Call(long, list, of, parameters,
    with, arbitrary, line, breaks)
```

尽量避免给某个函数实参加行内注释。可以使用[选项结构体](best-practices#option-structure)，或在函数文档中补充细节。

<div class='goodcode'></div>

```go
good := server.New(ctx, server.Options{Port: 42})
```

<div class='badcode'></div>

```go
bad := server.New(
    ctx,
    42, // Port
)
```

如果无法更改 API，或者此处的调用方式不寻常，无论调用行是否过长，只要有助于理解就可以换行。

<div class='goodcode'></div>

```go
canvas.RenderHeptagon(fillColor,
    x0, y0, vertexColor0,
    x1, y1, vertexColor1,
    x2, y2, vertexColor2,
    x3, y3, vertexColor3,
    x4, y4, vertexColor4,
    x5, y5, vertexColor5,
    x6, y6, vertexColor6,
)
```

注意，上例并未在特定列处换行，而是按顶点坐标和颜色分组。

不要为了控制行长而拆开函数内的长字符串字面量。函数包含此类字符串时，可以在格式字符串后换行，把参数放在随后的一行或多行。最好根据输入的语义分组来决定换行位置，避免仅按行长决定。

<div class='goodcode'></div>

```go
log.Warningf("Database key (%q, %d, %q) incompatible in transaction started by (%q, %d, %q)",
    currentCustomer, currentOffset, currentKey,
    txCustomer, txOffset, txKey)
```

<div class='badcode'></div>

```go
log.Warningf("Database key (%q, %d, %q) incompatible in"+
    " transaction started by (%q, %d, %q)",
    currentCustomer, currentOffset, currentKey, txCustomer,
    txOffset, txKey)
```

<a id="conditional-formatting"></a>

### 条件语句和循环

不应将 `if` 语句拆行。多行 `if` 条件可能引起[缩进混淆](#indentation-confusion)。

<div class='badcode'></div>

```go
// The second if statement is aligned with the code within the if block, causing
// indentation confusion.
if db.CurrentStatusIs(db.InTransaction) &&
    db.ValuesEqual(db.TransactionKey(), row.Key()) {
    return db.Errorf(db.TransactionError, "query failed: row (%v): key does not match transaction key", row)
}
```

如果无须短路求值，可以直接提取布尔操作数。

<div class='goodcode'></div>

```go
inTransaction := db.CurrentStatusIs(db.InTransaction)
keysMatch := db.ValuesEqual(db.TransactionKey(), row.Key())
if inTransaction && keysMatch {
    return db.Error(db.TransactionError, "query failed: row (%v): key does not match transaction key", row)
}
```

还可以提取其他局部变量，尤其是在条件中已有重复内容时。

<div class='goodcode'></div>

```go
uid := user.GetUniqueUserID()
if db.UserIsAdmin(uid) || db.UserHasPermission(uid, perms.ViewServerConfig) || db.UserHasPermission(uid, perms.CreateGroup) {
    // ...
}
```

<div class='badcode'></div>

```go
if db.UserIsAdmin(user.GetUniqueUserID()) || db.UserHasPermission(user.GetUniqueUserID(), perms.ViewServerConfig) || db.UserHasPermission(user.GetUniqueUserID(), perms.CreateGroup) {
    // ...
}
```

`if` 语句包含闭包或多行结构体字面量时，应确保[花括号对齐](#literal-matching-braces)，避免[缩进混淆](#indentation-confusion)。

<div class='goodcode'></div>

```go
if err := db.RunInTransaction(func(tx *db.TX) error {
    return tx.Execute(userUpdate, x, y, z)
}); err != nil {
    return fmt.Errorf("user update failed: %s", err)
}
```

<div class='goodcode'></div>

```go
if _, err := client.Update(ctx, &userpb.UserUpdateRequest{
    ID:   userID,
    User: user,
}); err != nil {
    return fmt.Errorf("user update failed: %s", err)
}
```

同样，不要刻意在 `for` 语句中插入换行符。如果没有优雅的重构方法，保留长行也无妨。

<div class='goodcode'></div>

```go
for i, max := 0, collection.Size(); i < max && !collection.HasPendingWriters(); i++ {
    // ...
}
```

不过，往往可以找到这样的重构方法。

<div class='goodcode'></div>

```go
for i, max := 0, collection.Size(); i < max; i++ {
    if collection.HasPendingWriters() {
        break
    }
    // ...
}
```

`switch` 和 `case` 语句也应分别写在一行内。

<div class='goodcode'></div>

```go
switch good := db.TransactionStatus(); good {
case db.TransactionStarting, db.TransactionActive, db.TransactionWaiting:
    // ...
case db.TransactionCommitted, db.NoTransaction:
    // ...
default:
    // ...
}
```

<div class='badcode'></div>

```go
switch bad := db.TransactionStatus(); bad {
case db.TransactionStarting,
    db.TransactionActive,
    db.TransactionWaiting:
    // ...
case db.TransactionCommitted,
    db.NoTransaction:
    // ...
default:
    // ...
}
```

如果行太长，请将所有分支条件都缩进，并用空行分隔，避免[缩进混淆](#indentation-confusion)。

<div class='goodcode'></div>

```go
switch db.TransactionStatus() {
case
    db.TransactionStarting,
    db.TransactionActive,
    db.TransactionWaiting,
    db.TransactionCommitted:

    // ...
case db.NoTransaction:
    // ...
default:
    // ...
}
```

在比较变量与常量的条件中，将变量值放在相等运算符的左边。

<div class='goodcode'></div>

```go
if result == "foo" {
  // ...
}
```

避免把常量放在前面，这种写法不够清晰（称为[“尤达式条件语句”](https://en.wikipedia.org/wiki/Yoda_conditions)）。

<div class='badcode'></div>

```go
if "foo" == result {
  // ...
}
```

<a id="copying"></a>

### 复制

<a id="TOC-Copying"></a>

复制其他包中的结构体时要小心，避免意外的别名引用等缺陷。例如，`sync.Mutex` 等同步对象不得复制。

`bytes.Buffer` 类型包含一个 `[]byte` 切片，另有一个小型字节数组，用于优化短字符串，切片可能指向它。如果复制 `Buffer`，副本中的切片可能仍引用原对象中的数组，导致后续方法调用产生意想不到的效果。

通常，如果类型 `T` 的方法关联的是指针类型 `*T`，就不要复制该类型的值。

<div class='badcode'></div>

```go
b1 := bytes.Buffer{}
b2 := b1
```

调用接收者为值的方法时，复制可能在不知不觉中发生。编写 API 时，如果结构体中含有不应复制的字段，通常应使用指针类型作为参数和返回值。

以下写法可以接受。

<div class='goodcode'></div>

```go
type Record struct {
  buf bytes.Buffer
  // other fields omitted
}

func New() *Record {...}

func (r *Record) Process(...) {...}

func Consumer(r *Record) {...}
```

以下写法通常有误。

<div class='badcode'></div>

```go
type Record struct {
  buf bytes.Buffer
  // other fields omitted
}


func (r Record) Process(...) {...} // Makes a copy of r.buf

func Consumer(r Record) {...} // Makes a copy of r.buf
```

此建议也适用于复制 `sync.Mutex` 的情况。

<a id="dont-panic"></a>

### 避免 panic

<a id="TOC-Don-t-Panic"></a>

不要用 `panic` 进行常规错误处理。应使用 `error` 和多个返回值。详见 [Effective Go 中关于错误的一节][Effective Go section on errors]。

在 `package main` 和初始化代码中，遇到应终止程序的错误（如配置无效）时，可以考虑使用 [`log.Exit`]，因为许多此类情况下堆栈跟踪对读者没有帮助。请注意，[`log.Exit`] 会调用 [`os.Exit`]，所有延迟执行的函数都不会运行。

对于表示出现“不可能”情况的错误，也就是本该在代码审查或测试时就发现的缺陷，函数返回错误或调用 [`log.Fatal`] 都是合理的。

另见[何时可以使用 panic](best-practices.md#when-to-panic)。

**注意** 这里的 `log.Fatalf` 来自标准库之外的日志包。详见[日志记录](#logging)。

[Effective Go section on errors]: http://golang.org/doc/effective_go.html#errors
[`os.Exit`]: https://pkg.go.dev/os#Exit

<a id="must-functions"></a>

### Must 函数

失败时会终止程序的初始化辅助函数遵循 `MustXYZ`（或 `mustXYZ`）的命名约定。一般只应在程序启动初期调用这些函数，处理用户输入等情况时应优先采用常规的 Go 错误处理方式。

常见例子是仅在[包初始化时](https://golang.org/ref/spec#Package_initialization)调用、用于初始化包级变量的函数（如 [template.Must](https://golang.org/pkg/text/template/#Must) 和 [regexp.MustCompile](https://golang.org/pkg/regexp/#MustCompile)）。

<div class='goodcode'></div>

```go
func MustParse(version string) *Version {
    v, err := Parse(version)
    if err != nil {
        panic(fmt.Sprintf("MustParse(%q) = _, %v", version, err))
    }
    return v
}

// Package level "constant". If we wanted to use `Parse`, we would have had to
// set the value in `init`.
var DefaultVersion = MustParse("1.2.3")
```

只终止当前测试（使用 `t.Fatal`）的测试辅助函数也可以遵循同样的约定。由于返回错误的函数调用不能直接赋给结构体字段，此类辅助函数在创建测试值时往往很方便，例如设置[表驱动测试](#table-driven-tests)的结构体字段。

<div class='goodcode'></div>

```go
func mustMarshalAny(t *testing.T, m proto.Message) *anypb.Any {
  t.Helper()
  any, err := anypb.New(m)
  if err != nil {
    t.Fatalf("mustMarshalAny(t, m) = %v; want %v", err, nil)
  }
  return any
}

func TestCreateObject(t *testing.T) {
  tests := []struct{
    desc string
    data *anypb.Any
  }{
    {
      desc: "my test case",
      // Creating values directly within table driven test cases.
      data: mustMarshalAny(t, mypb.Object{}),
    },
    // ...
  }
  // ...
}
```

在这两种情况下，这种模式的价值在于可以在需要“值”的地方调用辅助函数。如果很难确保错误会被捕获，或者应当[检查](#handle-errors)错误（如许多请求处理程序中），就不应调用这些辅助函数。对于常量输入，这样便于测试确认 `Must` 的参数格式正确。对于非常量输入，测试可以验证错误是否得到[正确处理或传递](best-practices#error-handling)。

在测试中使用 `Must` 函数时，一般应将其[标记为测试辅助函数](#mark-test-helpers)，并在出错时调用 `t.Fatal`（其他注意事项见[测试辅助函数中的错误处理](best-practices#test-helper-error-handling)）。

只要能进行[常规错误处理](best-practices#error-handling)（包括经少量重构后可以做到的情况），就不应使用这类函数。

<div class='badcode'></div>

```go
func Version(o *servicepb.Object) (*version.Version, error) {
    // Return error instead of using Must functions.
    v := version.MustParse(o.GetVersionString())
    return dealiasVersion(v)
}
```

<a id="goroutine-lifetimes"></a>

### goroutine 的生命周期

<a id="TOC-GoroutineLifetimes"></a>

启动 goroutine 时，要明确它是否会退出，以及何时退出。

goroutine 可能因阻塞在通道的发送或接收操作上而泄漏。即使其他 goroutine 都不再引用该通道，垃圾回收器也不会终止阻塞在通道上的 goroutine。

即使没有发生泄漏，让已不再需要的 goroutine 继续运行，也可能引发其他隐蔽且难以诊断的问题。向已关闭的通道发送数据会引发 panic。

<div class='badcode'></div>

```go
ch := make(chan int)
ch <- 42
close(ch)
ch <- 13 // panic
```

在“不再需要结果”后修改仍在使用的输入可能导致数据竞争。让 goroutine 无限期运行会使内存用量难以预测。

编写并发代码时应使 goroutine 的生命周期一目了然。通常需要把与同步有关的代码限制在一个函数的作用域内，并将逻辑提取到[同步函数][synchronous functions]中。如果并发行为仍不明显，务必在文档中说明 goroutine 何时退出以及为何退出。

遵循上下文使用方面的最佳实践通常有助于说明这一点。按惯例，生命周期由 [`context.Context`] 管理。

<div class='goodcode'></div>

```go
func (w *Worker) Run(ctx context.Context) error {
    var wg sync.WaitGroup
    // ...
    for item := range w.q {
        // process returns at latest when the context is cancelled.
        wg.Add(1)
        go func() {
            defer wg.Done()
            process(ctx, item)
        }()
    }
    // ...
    wg.Wait()  // Prevent spawned goroutines from outliving this function.
}
```

上述做法还有其他变体，例如直接用 `chan struct{}` 这样的通道传递信号，或者使用同步变量、[条件变量][rethinking-slides]等。重要的是让后来的维护者清楚 goroutine 何时结束。

相比之下，以下代码没有认真考虑所启动的 goroutine 何时完成。

<div class='badcode'></div>

```go
func (w *Worker) Run() {
    // ...
    for item := range w.q {
        // process returns when it finishes, if ever, possibly not cleanly
        // handling a state transition or termination of the Go program itself.
        go process(item)
    }
    // ...
}
```

这段代码看起来可能没问题，实际却潜藏着几个问题。

*   在生产环境中，代码的行为很可能未定义。即便操作系统释放了资源，程序也可能无法正常终止。

*   由于生命周期不确定，难以对这段代码进行有意义的测试。

*   代码可能会出现上述资源泄漏问题。

另请参阅以下资料。

*   [不知道 goroutine 如何停止，就不要启动它][cheney-stop]
*   重新思考经典并发模式（[幻灯片][rethinking-slides]、[视频][rethinking-video]）
*   [Go 程序何时结束][When Go programs end]
*   [文档约定中的上下文][Documentation Conventions: Contexts]

[synchronous functions]: #synchronous-functions
[cheney-stop]: https://dave.cheney.net/2016/12/22/never-start-a-goroutine-without-knowing-how-it-will-stop
[rethinking-slides]: https://drive.google.com/file/d/1nPdvhB0PutEJzdCq5ms6UI58dp50fcAN/view
[rethinking-video]: https://www.youtube.com/watch?v=5zXAHh5tJqQ
[When Go programs end]: https://changelog.com/gotime/165
[Documentation Conventions: Contexts]: best-practices.md#documentation-conventions-contexts

<a id="interfaces"></a>

### 接口

<a id="TOC-Interfaces"></a>

等到有[实际需要](guide#simplicity)时再创建接口。关注需要的行为，避免仅仅套用“服务”“仓库”等抽象模式的名称。

*   不要仅仅为了抽象或测试，就手写新接口包装 RPC 客户端。应[使用真实的传输层](best-practices#use-real-transports)（参阅 [RPC 测试][testing RPC]）。

*   不要专为测试定义后门或导出接口的[测试替身][test double]实现。优先通过真实实现的[公共 API][public API] 测试。

*   如果使用真实实现测试不切实际，可以提供测试专用配置或测试替身。这些测试设施应放在专用包中（如 [spannertest]）。

把接口设计得小一些，便于实现和组合（[Go 技巧第 78 期《最小可用接口》][GoTip #78: Minimal Viable Interfaces]）。为接口编写适当的文档，包括契约、边界情况和预期错误。只在包内使用的接口类型应保持未导出状态。

接口应由使用方定义，不应由实现它的包定义，以确保只包含实际用到的方法。如果接口本身就是产品（一种通用协议），提供方的包可以导出接口，以免重复定义过多接口。

有句格言，函数应接受接口作为参数，返回具体类型（[Go 技巧第 49 期《接受接口，返回具体类型》][GoTip #49: Accept Interfaces, Return Concrete Types]）。返回具体类型能让调用者访问该实现的所有公共方法和字段，无须局限于预先选定的接口所定义的少数方法。调用者仍能把具体结果传给其他接受相应接口的函数。有时为了封装（如 `error` 接口）或实现命令、链式调用、工厂、[策略](https://en.wikipedia.org/wiki/Strategy_pattern)等模式，也可以返回接口。

关于接口的深入讨论，请参阅[《最佳实践》中的接口一节](best-practices#interfaces)。

[GoTip #78: Minimal Viable Interfaces]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #49: Accept Interfaces, Return Concrete Types]: https://google.github.io/styleguide/go/index.html#gotip
[testing RPC]: https://codelabs.developers.google.com/grpc/getting-started-grpc-go#3
[test double]: https://abseil.io/resources/swe-book/html/ch13.html
[spannertest]: https://pkg.go.dev/cloud.google.com/go/spanner/spannertest
[public API]: https://abseil.io/resources/swe-book/html/ch12.html#test_via_public_apis

<a id="generics"></a>

### 泛型

业务需要时可以使用泛型（正式名称为“[类型参数][Type Parameters]”）。许多场景下，使用现有语言特性（切片、映射、接口等）的常规做法同样有效，也不会增加复杂性，因此要当心过早使用泛型。参阅[尽量少用复杂机制](guide#least-mechanism)的讨论。

引入使用泛型的导出 API 时，确保有恰当的文档。强烈建议附上能说明使用动机的可运行[示例][examples]。

不要仅仅因为要实现的算法或数据结构不关心元素类型，就使用泛型。如果实际只会实例化一种类型，一开始就针对这种类型编写代码，完全不必使用泛型。日后再添加多态，比移除后来发现并无必要的抽象容易得多。

不要用泛型发明领域特定语言（DSL）。尤其要避免引入可能给读者造成沉重负担的错误处理框架。优先采用成熟的[错误处理](#errors)做法。在测试中尤其要警惕引入[断言库](#assert)或框架，以免[测试失败信息](#useful-test-failures)变得不那么有用。

一般可遵循以下原则。

*   [写代码，别忙着设计类型][Write code, don't design types]。摘自 Robert Griesemer 和 Ian Lance Taylor 在 GopherCon 上的演讲。
*   如果多个类型共有一个实用的统一接口，考虑用这个接口为解决方案建模。也许无须使用泛型。
*   否则，与其依赖 `any` 类型和大量的[类型分支](https://tour.golang.org/methods/16)，可以考虑使用泛型。

另请参阅以下资料。

*   Ian Lance Taylor 的演讲[《在 Go 中使用泛型》][Using Generics in Go]

*   Go 网站上的[泛型教程][Generics tutorial]

[Generics tutorial]: https://go.dev/doc/tutorial/generics
[Type Parameters]: https://go.dev/design/43651-type-parameters
[Using Generics in Go]: https://www.youtube.com/watch?v=nr8EpUO9jhw
[Write code, don't design types]: https://www.youtube.com/watch?v=Pa_e9EeCdy8&t=1250s

<a id="pass-values"></a>

### 按值传递

<a id="TOC-PassValues"></a>

不要仅为了节省几个字节就把指针当作函数参数。如果函数始终只通过 `*x` 读取参数 `x`，该参数就不该是指针。常见例子包括传递字符串指针（`*string`）或接口值指针（`*io.Reader`）。两种情况下值本身的大小都固定，可以直接传递。

此建议不适用于大型结构体，也不适用于可能变大的小型结构体。尤其是 Protocol Buffer 消息，通常应通过指针处理，避免按值传递。指针类型满足 `proto.Message` 接口（`proto.Marshal`、`protocmp.Transform` 等接受该接口），而且 Protocol Buffer 消息可能相当大，往往还会随时间推移而变大。

<a id="receiver-type"></a>

### 接收者类型

<a id="TOC-ReceiverType"></a>

[方法接收者][method receiver]与普通函数参数一样，可以传值，也可以传指针。选择取决于该方法应属于哪些[方法集][method set(s)]。

[method receiver]: https://golang.org/ref/spec#Method_declarations
[method set(s)]: https://golang.org/ref/spec#Method_sets

**正确性优先于速度和简单性。** 有些情况必须使用指针。其他情况下，大型类型应选指针，如果不清楚代码将来如何发展，也可用指针为将来留出余地。对于简单的[普通数据][plain old data]，使用值即可。

下面逐项说明具体情况。

*   如果接收者是切片，且方法既不会重新切片也不会重新分配切片，请使用值，避免使用指针。

    <div class='goodcode'></div>

    ```go
    type Buffer []byte

    func (b Buffer) Len() int { return len(b) }
    ```

*   如果方法需要修改接收者本身，接收者必须是指针。

    <div class='goodcode'></div>

    ```go
    type Counter int

    func (c *Counter) Inc() { *c++ }

    // See https://pkg.go.dev/container/heap.
    type Queue []Item

    func (q *Queue) Push(x Item) { *q = append([]Item{x}, *q...) }
    ```

*   如果接收者是结构体，且含有[无法安全复制](#copying)的字段，请使用指针接收者。常见例子有 [`sync.Mutex`] 和其他同步类型。

    <div class='goodcode'></div>

    ```go
    type Counter struct {
        mu    sync.Mutex
        total int
    }

    func (c *Counter) Inc() {
        c.mu.Lock()
        defer c.mu.Unlock()
        c.total++
    }
    ```

    **提示** 查看类型的 [Godoc]，了解能否安全地复制该类型。

*   如果接收者是“大型”结构体或数组，使用指针接收者可能效率更高。传递结构体相当于将其所有字段或元素作为参数传给方法。如果感觉太大，不适合[按值传递](#pass-values)，指针就是个好选择。

*   如果方法会调用修改接收者的其他函数，或与这些函数并发运行，而这些修改应对本方法不可见，就使用值，否则使用指针。

*   如果接收者是结构体或数组，且其中任一元素是指向可变对象的指针，优先使用指针接收者，让读者明确知道对象可能被修改。

    <div class='goodcode'></div>

    ```go
    type Counter struct {
        m *Metric
    }

    func (c *Counter) Inc() {
        c.m.Add(1)
    }
    ```

*   如果接收者是整数或字符串等[内置类型][built-in type]，且无须修改，请使用值。

    <div class='goodcode'></div>

    ```go
    type User string

    func (u User) String() { return string(u) }
    ```

*   如果接收者是映射、函数或通道，请使用值，避免使用指针。

    <div class='goodcode'></div>

    ```go
    // See https://pkg.go.dev/net/http#Header.
    type Header map[string][]string

    func (h Header) Add(key, value string) { /* omitted */ }
    ```

*   如果接收者是“小型”数组或结构体，天然适合作为值类型，且没有可变字段和指针，值接收者通常是正确选择。

    <div class='goodcode'></div>

    ```go
    // See https://pkg.go.dev/time#Time.
    type Time struct { /* omitted */ }

    func (t Time) Add(d Duration) Time { /* omitted */ }
    ```

*   拿不准时使用指针接收者。

一般来说，同一类型的方法最好统一使用指针接收者或统一使用值接收者。

**注意** 关于向函数传值或传指针是否会影响性能，存在很多误传。编译器可以选择传递指向栈上值的指针，也可以在栈上复制值，但多数情况下，这类考量不应比代码的可读性和正确性更重要。如果性能确实重要，务必先用符合实际的基准测试分析两种做法的性能，再判断哪一种更快。

[plain old data]: https://en.wikipedia.org/wiki/Passive_data_structure
[`sync.Mutex`]: https://pkg.go.dev/sync#Mutex
[built-in type]: https://pkg.go.dev/builtin

<a id="switch-break"></a>

### `switch` 和 `break`

<a id="TOC-SwitchBreak"></a>

不要在 `switch` 分支末尾使用不带目标标签的 `break` 语句，那是多余的。与 C 和 Java 不同，Go 中的 `switch` 分支会自动跳出，需要用 `fallthrough` 语句才能实现 C 风格的行为。如果想说明空分支的用途，请使用注释，无须写 `break`。

<div class='goodcode'></div>

```go
switch x {
case "A", "B":
    buf.WriteString(x)
case "C":
    // handled outside of the switch statement
default:
    return fmt.Errorf("unknown value: %q", x)
}
```

<div class='badcode'></div>

```go
switch x {
case "A", "B":
    buf.WriteString(x)
    break // this break is redundant
case "C":
    break // this break is redundant
default:
    return fmt.Errorf("unknown value: %q", x)
}
```

> **注意** 如果 `switch` 分支位于 `for` 循环中，在 `switch` 内使用 `break` 不会退出外层的 `for` 循环。
>
> ```go
> for {
>   switch x {
>   case "A":
>      break // exits the switch, not the loop
>   }
> }
> ```
>
> 要跳出外层循环，应给 `for` 语句加标签。
>
> ```go
> loop:
>   for {
>     switch x {
>     case "A":
>        break loop // exits the loop
>     }
>   }
> ```

<a id="synchronous-functions"></a>

### 同步函数

<a id="TOC-SynchronousFunctions"></a>

同步函数直接返回结果，并在返回前完成所有回调或通道操作。优先使用同步函数。

同步函数将 goroutine 限制在一次调用内，有助于推断其生命周期，避免泄漏和数据竞争。同步函数也更容易测试，因为调用者只需传入输入并检查输出，无须轮询或同步。

必要时，调用者可以在独立的 goroutine 中调用函数来引入并发。然而，要在调用方消除不必要的并发却相当困难，有时甚至不可能。

另请参阅以下资料。

*   Bryan Mills 的演讲《重新思考经典并发模式》（[幻灯片][rethinking-slides]、[视频][rethinking-video]）

<a id="type-aliases"></a>

### 类型别名

<a id="TOC-TypeAliases"></a>

使用*类型定义* `type T1 T2` 定义新类型。使用[*类型别名*][*type alias*] `type T1 = T2` 引用现有类型，无须定义新类型。类型别名很少使用，主要用于协助将包迁移到新的源码位置。没有必要时不要使用类型别名。

[*type alias*]: http://golang.org/ref/spec#Type_declarations

<a id="use-percent-q"></a>

### 使用 %q

<a id="TOC-UsePercentQ"></a>

Go 的格式化函数（如 `fmt.Printf`）有一个 `%q` 格式动词，可将字符串放在双引号内输出。

<div class='goodcode'></div>

```go
fmt.Printf("value %q looks like English text", someText)
```

优先使用 `%q`，避免用 `%s` 手工实现相同效果。

<div class='badcode'></div>

```go
fmt.Printf("value \"%s\" looks like English text", someText)
// Avoid manually wrapping strings with single-quotes too:
fmt.Printf("value '%s' looks like English text", someText)
```

对于供人阅读的输出，如果输入值可能为空或包含控制字符，建议使用 `%q`。直接输出空字符串可能让人很难察觉，而 `""` 一眼就能看出是空字符串。

<a id="use-any"></a>

### 使用 any

Go 1.18 引入了 `any` 类型，作为 `interface{}` 的[别名][alias]。正因为是别名，`any` 与 `interface{}` 在许多情况下等价，其余情况下通过显式转换也很容易互换。新代码优先使用 `any`。

[alias]: https://go.googlesource.com/proposal/+/master/design/18130-type-alias.md

## 常用库

<a id="flags"></a>

### 命令行标志

<a id="TOC-Flags"></a>

Google 代码库中的 Go 程序使用[标准 `flag` 包]的内部变体。它具有类似的接口，并且能与 Google 内部系统良好地互操作。Go 二进制程序中的标志名应优先使用下划线分隔单词，而保存标志值的变量应遵循 Go 的标准命名风格（[混合大小写][mixed caps]）。具体来说，标志名应使用蛇形命名法，变量名应使用对应的驼峰写法。

<div class='goodcode'></div>

```go
var (
    pollInterval = flag.Duration("poll_interval", time.Minute, "Interval to use for polling.")
)
```

<div class='badcode'></div>

```go
var (
    poll_interval = flag.Int("pollIntervalSeconds", 60, "Interval to use for polling in seconds.")
)
```

标志只能定义在 `package main` 或等价的位置。

通用包应通过 Go API 配置，避免直接介入命令行接口。不要让导入库附带导出新标志的副作用。也就是说，优先显式传入函数参数或给结构体字段赋值。极少数情况下，经过最严格的审查后，也可以使用导出的全局变量。万一确有必要打破这条规则，标志名称必须明确指出它配置的是哪个包。

如果标志是全局变量，请在导入部分之后将其单独放在一组 `var` 声明中。

关于创建带子命令的[复杂命令行界面][complex CLIs]，另有更多最佳实践讨论。

另请参阅以下资料。

*   [每周技巧第 45 期《避免使用标志，尤其是在库代码中》][totw-45]
*   [Go 技巧第 10 期《配置结构体与标志》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 80 期《依赖注入原则》](https://google.github.io/styleguide/go/index.html#gotip)

[标准 `flag` 包]: https://golang.org/pkg/flag/
[mixed caps]: guide#mixed-caps
[complex CLIs]: best-practices#complex-clis
[totw-45]: https://abseil.io/tips/45

<a id="logging"></a>

### 日志记录

Google 代码库中的 Go 程序使用标准 [`log`] 包的变体。它的接口相似但功能更强，也能与 Google 内部系统良好地互操作。该库的开源版本是 [`glog` 包]，Google 的开源项目可以使用它。本指南统一称之为 `log`。

**注意** 程序异常退出时，该库用 `log.Fatal` 终止程序并输出堆栈跟踪，用 `log.Exit` 终止程序且不输出堆栈跟踪。它没有标准库中的 `log.Panic` 函数。

**提示** `log.Info(v)` 等价于 `log.Infof("%v", v)`，其他日志级别也同样如此。无须格式化时，优先使用不带格式化的版本。

另请参阅以下资料。

*   [记录错误日志](best-practices#error-logging)和[自定义日志详细程度](best-practices#vlog)的最佳实践
*   何时以及如何用日志包[终止程序](best-practices#checks-and-panics)

[`log`]: https://pkg.go.dev/log
[`log/slog`]: https://pkg.go.dev/log/slog
[`glog` 包]: https://pkg.go.dev/github.com/golang/glog
[`log.Exit`]: https://pkg.go.dev/github.com/golang/glog#Exit
[`log.Fatal`]: https://pkg.go.dev/github.com/golang/glog#Fatal

<a id="contexts"></a>

### 上下文

<a id="TOC-Contexts"></a>

[`context.Context`] 类型的值跨 API 和进程边界传递安全凭据、跟踪信息、截止时间和取消信号。在 Google 代码库中，C++ 和 Java 使用线程局部存储，Go 程序则从传入的 RPC 和 HTTP 请求到传出的请求，沿整条函数调用链显式传递上下文。

[`context.Context`]: https://pkg.go.dev/context

传给函数或方法时，[`context.Context`] 始终是第一个参数。

```go
func F(ctx context.Context /* other arguments */) {}
```

例外情况如下。

*   HTTP 处理程序从 [`req.Context()`](https://pkg.go.dev/net/http#Request.Context) 获取上下文。
*   流式 RPC 方法从流中获取上下文。

    使用 gRPC 流的代码通过生成的服务器类型的 `Context()` 方法获取上下文，该类型实现了 `grpc.ServerStream`。参阅 [gRPC 生成代码文档](https://grpc.io/docs/languages/go/generated-code/)。

*   测试函数（如 `TestXXX`、`BenchmarkXXX`、`FuzzXXX`）从 [`(testing.TB).Context()`](https://pkg.go.dev/testing#TB.Context) 获取上下文。

*   其他入口函数（示例如下）使用 [`context.Background()`]。

    *   二进制构建目标中的 `main`
    *   通用代码和库中的 `init`

> **注意** 调用链中间的代码极少需要用 [`context.Background()`] 自行创建基础上下文。除非调用者的上下文不适用，否则始终优先接受调用者传入的上下文。
>
> 你可能会遇到为每个请求构造新上下文对象的服务器库（如 Google 的 Go 服务器框架中 Stubby、gRPC 或 HTTP 的实现）。这些上下文会立即填入传入请求的信息，因此，传给请求处理程序时，上下文附带的值已经从客户端调用者跨网络边界传递过来。此外，这些上下文的生命周期仅限于请求存续期间。请求结束时，上下文就会被取消。
>
> 除非正在实现服务器框架，否则不应在库代码中用 [`context.Background()`] 创建上下文。如果已有上下文可用，优先使用下文提到的上下文分离机制。如果认为确实需要在入口函数之外使用 [`context.Background()`]，请先在 Google Go 风格邮件列表中讨论，再确定实现方案。

将 [`context.Context`] 放在函数首个参数位置的约定也适用于测试辅助函数。

<div class='goodcode'></div>

```go
func readTestFile(ctx context.Context, t *testing.T, path string) string {}
```

不要给结构体类型添加上下文成员。对于类型上需要继续传递上下文的每个方法，应分别添加上下文参数。唯一的例外是方法签名必须匹配标准库接口或 Google 无法控制的第三方库接口。这种情况极少见，应在实现和可读性审查之前先到 Google Go 风格邮件列表中讨论。

在测试中，优先使用最内层的 [`(testing.TB).Context()`] 代替 [`context.Background()`]，为测试或子测试提供初始的 [`context.Context`]。对于辅助函数、环境或测试替身的设置函数，以及测试函数体调用的其他需要上下文的函数，都应显式传入上下文。

**注意** 在运行传给 [`(testing.TB).Cleanup`] 的清理函数之前，来自 `(testing.TB).Context()` 的上下文就会被取消。清理期间可使用 [`context.Background()`]，或用 [`context.WithoutCancel`] 保留测试上下文中的值。

[`context.WithoutCancel`]: https://pkg.go.dev/context#WithoutCancel
[`(testing.TB).Cleanup`]: https://pkg.go.dev/testing#TB.Cleanup
[`(testing.TB).Context()`]: https://pkg.go.dev/testing#TB.Context

在 Google 代码库中，如果必须启动能在父上下文取消后继续运行的后台操作，可以使用内部包实现上下文分离。关于开源替代方案的讨论，参阅[议题 #40221](https://github.com/golang/go/issues/40221)。

由于上下文不可变，同一上下文可以传给多个共享截止时间、取消信号、凭据、父级跟踪信息等的调用。

另请参阅以下资料。

*   [上下文与结构体][Contexts and structs]

[`context.Background()`]: https://pkg.go.dev/context/#Background
[Contexts and structs]: https://go.dev/blog/context-and-structs

<a id="custom-contexts"></a>

#### 自定义上下文

不要创建自定义上下文类型，也不要在函数签名中使用 [`context.Context`] 之外的接口表示上下文。这条规则没有例外。

设想每个团队都有自定义上下文。对于任意两个包 `p` 和 `q`，从包 `p` 调用包 `q` 的每个函数时，都必须确定如何把 `p.Context` 转换为 `q.Context`。手动处理既不切实际又容易出错，而且几乎不可能通过自动重构添加上下文参数。

如果需要传递应用数据，请放在参数、接收者或全局变量中，确实适合放入上下文时也可以放在 `Context` 值中。不能创建自己的上下文类型，否则会妨碍 Go 团队确保 Go 程序在生产环境中正常运行。

<a id="crypto-rand"></a>

### crypto/rand

<a id="TOC-CryptoRand"></a>

不要用 `math/rand` 包生成密钥，即使是一次性密钥也不行。不设置种子时，生成器完全可预测。使用 `time.Nanoseconds()` 作为种子时，也只有几比特的熵。应使用 `crypto/rand` 的 Reader，如果需要文本形式，就以十六进制或 base64 输出。

<div class='goodcode'></div>

```go
import (
    "crypto/rand"
    // "encoding/base64"
    // "encoding/hex"
    "fmt"

    // ...
)

func Key() string {
    buf := make([]byte, 16)
    if _, err := rand.Read(buf); err != nil {
        log.Fatalf("Out of randomness, should never happen: %v", err)
    }
    return fmt.Sprintf("%x", buf)
    // or hex.EncodeToString(buf)
    // or base64.StdEncoding.EncodeToString(buf)
}
```

**注意** 这里的 `log.Fatalf` 来自标准库之外的日志包。详见[日志记录](#logging)。

<a id="useful-test-failures"></a>

## 有用的测试失败信息

<a id="TOC-UsefulTestFailures"></a>

应当无须阅读测试源码就能诊断测试失败的原因。测试失败时，应输出有用的消息，详细说明以下内容。

*   失败原因
*   引发错误的输入
*   实际结果
*   预期结果

下面介绍实现这一目标的具体约定。

<a id="assert"></a>

### 断言库

<a id="TOC-Assert"></a>

不要创建“断言库”来辅助测试。

断言库试图把测试中的验证和失败消息生成合在一起（其他测试辅助函数也可能有相同的问题）。关于测试辅助函数和断言库的区别，参阅[最佳实践](best-practices#test-functions)。

<div class='badcode'></div>

```go
var obj BlogPost

assert.IsNotNil(t, "obj", obj)
assert.StringEq(t, "obj.Type", obj.Type, "blogPost")
assert.IntEq(t, "obj.Comments", obj.Comments, 2)
assert.StringNotEq(t, "obj.Body", obj.Body, "")
```

断言库往往会提前终止测试（如果 `assert` 调用 `t.Fatalf` 或 `panic`），或者遗漏测试中正确结果的相关信息。

<div class='badcode'></div>

```go
package assert

func IsNotNil(t *testing.T, name string, val any) {
    if val == nil {
        t.Fatalf("Data %s = nil, want not nil", name)
    }
}

func StringEq(t *testing.T, name, got, want string) {
    if got != want {
        t.Fatalf("Data %s = %q, want %q", name, got, want)
    }
}
```

复杂的断言函数往往无法提供[有用的失败消息][useful failure messages]，也无法提供测试函数内已有的上下文。断言函数和库过多会使开发体验支离破碎。该用哪个断言库？应该采用什么输出格式？这种分散的做法造成了不必要的困惑，尤其会影响库维护者和大规模变更的作者，因为他们负责修复可能引起的下游故障。请直接使用 Go，无须为测试创建领域特定语言。

断言库经常会提取比较和相等性检查逻辑。优先使用 [`cmp`] 和 [`fmt`] 等标准库。

<div class='goodcode'></div>

```go
var got BlogPost

want := BlogPost{
    Comments: 2,
    Body:     "Hello, world!",
}

if !cmp.Equal(got, want) {
    t.Errorf("Blog post = %v, want = %v", got, want)
}
```

对于领域专用的比较辅助函数，优先返回可用于测试失败消息的值或错误，避免传入 `*testing.T` 并调用它的错误报告方法。

<div class='goodcode'></div>

```go
func postLength(p BlogPost) int { return len(p.Body) }

func TestBlogPost_VeritableRant(t *testing.T) {
    post := BlogPost{Body: "I am Gunnery Sergeant Hartman, your senior drill instructor."}

    if got, want := postLength(post), 60; got != want {
        t.Errorf("Length of post = %v, want %v", got, want)
    }
}
```

**最佳实践** 如果 `postLength` 的逻辑较复杂，就值得单独对它进行直接测试，独立于所有使用它的测试。

另请参阅以下资料。

*   [相等性比较和差异](#types-of-equality)
*   [输出差异](#print-diffs)
*   关于测试辅助函数和断言辅助函数的区别，参阅[最佳实践](best-practices#test-functions)
*   [Go 常见问题][Go FAQ]中关于[测试框架][testing frameworks]以及有意不提供这类框架的一节

[useful failure messages]: #useful-test-failures
[`fmt`]: https://golang.org/pkg/fmt/
[marking test helpers]: #mark-test-helpers
[Go FAQ]: https://go.dev/doc/faq
[testing frameworks]: https://go.dev/doc/faq#testing_framework

<a id="identify-the-function"></a>

### 指明函数

在大多数测试中，即便从测试函数名似乎就能明显看出哪个函数失败，失败消息也应包含该函数名。具体来说，失败消息应写作 `YourFunc(%v) = %v, want %v`，不要只写 `got %v, want %v`。

<a id="identify-the-input"></a>

### 指明输入

大多数测试中，如果函数输入较短，失败消息应包含这些输入。如果输入的相关属性不明显（例如输入过大或难以理解），应以测试内容的描述来命名测试用例，并将描述作为错误消息的一部分输出。

<a id="got-before-want"></a>

### 先写 got，再写 want

测试输出应先给出函数的实际返回值，再输出预期值。标准输出格式为 `YourFunc(%v) = %v, want %v`。原本可能用“actual”和“expected”的地方，优先分别用“got”和“want”。

差异的方向不太直观，因此务必附上图例，便于理解失败原因。参见[输出差异一节][section on printing diffs]。由于现有代码的顺序并不一致，无论你采用哪种顺序，都应在失败消息中明确说明。

[section on printing diffs]: #print-diffs

<a id="compare-full-structures"></a>

### 比较完整结构

如果函数返回结构体（或切片、数组、映射等包含多个字段或元素的数据类型），避免在测试中手写逐字段比较结构体的代码。应构造出期望函数返回的数据，直接进行[深度比较][deep comparison]。

**注意** 如果数据中有无关字段会掩盖测试意图，则此建议不适用。

如果需要比较结构体是否近似相等（或在某种语义上等价），或结构体包含无法比较相等性的字段（如某个字段是 `io.Reader`），可以尝试用 [`cmpopts.IgnoreInterfaces`] 等 [`cmpopts`] 选项调整 [`cmp.Diff`] 或 [`cmp.Equal`] 的比较方式（[示例](https://play.golang.org/p/vrCUNVfxsvF)）。

如果函数有多个返回值，比较之前无须把它们封装到结构体中。逐个比较并输出返回值即可。

<div class='goodcode'></div>

```go
val, multi, tail, err := strconv.UnquoteChar(`\"Fran & Freddie's Diner\"`, '"')
if err != nil {
  t.Fatalf(...)
}
if val != `"` {
  t.Errorf(...)
}
if multi {
  t.Errorf(...)
}
if tail != `Fran & Freddie's Diner"` {
  t.Errorf(...)
}
```

[deep comparison]: #types-of-equality
[`cmpopts`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts
[`cmpopts.IgnoreInterfaces`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts#IgnoreInterfaces

<a id="compare-stable-results"></a>

### 比较稳定的结果

避免比较那些可能依赖于你无权维护的包的输出稳定性的结果。测试应比较与语义相关、稳定且不易受依赖项变化影响的信息。对于返回格式化字符串或序列化字节的功能，通常不能假设其输出稳定。

例如，[`json.Marshal`] 输出的具体字节可能发生变化（过去也确实变过）。如果 `json` 包改变字节序列化方式，直接比较 JSON 字符串是否相等的测试可能会失败。更健壮的做法是解析 JSON 字符串的内容，确认它在语义上等价于预期的数据结构。

[`json.Marshal`]: https://golang.org/pkg/encoding/json/#Marshal

<a id="keep-going"></a>

### 继续执行

即使发生失败，测试也应尽量继续运行，以便一次输出所有未通过的检查。这样，修复失败测试的开发者就无须每修好一个缺陷都重跑测试来找下一个缺陷。

报告不匹配时，优先调用 `t.Error`，少用 `t.Fatal`。比较函数输出的多个不同属性时，每项比较都应使用 `t.Error`。

<div class='goodcode'></div>

```go
gotMean, gotVariance, err := MyDistribution(input)
if err != nil {
  t.Fatalf("MyDistribution(%v) returned unexpected error: %v", input, err)
}
if diff := cmp.Diff(wantMean, gotMean); diff != "" {
  t.Errorf("MyDistribution(%v) returned unexpected difference in mean value (-want +got):\n%s", input, diff)
}
if diff := cmp.Diff(wantVariance, gotVariance); diff != "" {
  t.Errorf("MyDistribution(%v) returned unexpected difference in variance value (-want +got):\n%s", input, diff)
}
```

当后续失败已毫无意义，甚至可能误导排查人员时，调用 `t.Fatal` 尤其适合用来报告意外情况（如错误或输出不匹配）。注意以下代码先调用 `t.Fatalf`，*然后*调用 `t.Errorf`。

<div class='goodcode'></div>

```go
gotEncoded := Encode(input)
if gotEncoded != wantEncoded {
  t.Fatalf("Encode(%q) = %q, want %q", input, gotEncoded, wantEncoded)
  // It doesn't make sense to decode from unexpected encoded input.
}
gotDecoded, err := Decode(gotEncoded)
if err != nil {
  t.Fatalf("Decode(%q) returned unexpected error: %v", gotEncoded, err)
}
if gotDecoded != input {
  t.Errorf("Decode(%q) = %q, want %q", gotEncoded, gotDecoded, input)
}
```

对于表驱动测试，考虑采用子测试，并用 `t.Fatal` 代替 `t.Error` 加 `continue`。另见 [Go 技巧第 25 期《用子测试精简测试》](https://google.github.io/styleguide/go/index.html#gotip)。

**最佳实践** 关于何时应使用 `t.Fatal` 的更多讨论，见[最佳实践](best-practices#t-fatal)。

<a id="types-of-equality"></a>

### 相等性比较和差异

`==` 运算符使用[语言定义的比较规则][language-defined comparisons]判断相等性。标量（数值、布尔值等）按值比较，但只有部分结构体和接口可以这样比较。指针比较的是是否指向同一个变量，不比较所指向的值是否相等。

[`cmp`] 包可以比较 `==` 无法妥善处理的复杂数据结构，如切片。用 [`cmp.Equal`] 比较相等性，用 [`cmp.Diff`] 获取便于人阅读的对象差异。

<div class='goodcode'></div>

```go
want := &Doc{
    Type:     "blogPost",
    Comments: 2,
    Body:     "This is the post body.",
    Authors:  []string{"isaac", "albert", "emmy"},
}
if !cmp.Equal(got, want) {
    t.Errorf("AddPost() = %+v, want %+v", got, want)
}
```

作为通用比较库，`cmp` 可能不知道如何比较某些类型。例如，只有传入 [`protocmp.Transform`] 选项时，才能比较 Protocol Buffer 消息。

<!-- The order of want and got here is deliberate. See comment in #print-diffs. -->

<div class='goodcode'></div>

```go
if diff := cmp.Diff(want, got, protocmp.Transform()); diff != "" {
    t.Errorf("Foo() returned unexpected difference in protobuf messages (-want +got):\n%s", diff)
}
```

虽然 `cmp` 包不在 Go 标准库中，但由 Go 团队维护，相等性比较结果应能长期保持稳定。用户可以自行配置，应能满足大多数比较需求。

[language-defined comparisons]: http://golang.org/ref/spec#Comparison_operators
[`cmp`]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[`cmp.Equal`]: https://pkg.go.dev/github.com/google/go-cmp/cmp#Equal
[`cmp.Diff`]: https://pkg.go.dev/github.com/google/go-cmp/cmp#Diff
[`protocmp.Transform`]: https://pkg.go.dev/google.golang.org/protobuf/testing/protocmp#Transform

现有代码可能使用以下较早的库，为保持一致性也可以继续使用。

*   [`pretty`] 能生成美观的差异报告。不过，它刻意将显示形式相同的值视为相等。具体来说，`pretty` 不会识别 nil 切片和空切片之间的差别，无法区分字段相同的不同接口实现，甚至可以用嵌套映射作为与结构体值比较的基准。它还会先把整个值序列化为字符串再生成差异，因此不适合比较大型值。默认情况下，它会比较未导出字段，因而容易受到依赖项实现细节变化的影响。正因如此，`pretty` 不适合用于 protobuf 消息。

[`pretty`]: https://pkg.go.dev/github.com/kylelemons/godebug/pretty

新代码优先使用 `cmp`。条件允许时，也值得考虑将旧代码更新为使用 `cmp`。

旧代码可能用标准库的 `reflect.DeepEqual` 函数比较复杂结构。不要使用 `reflect.DeepEqual` 检查相等性，因为未导出字段等实现细节的变化会影响它。正在使用 `reflect.DeepEqual` 的代码应改用上述库之一。

**注意** `cmp` 包是为测试设计的，不适合生产环境。当它怀疑比较方式有误时，可能引发 panic，指导用户如何改进测试，使之不那么脆弱。由于 cmp 容易引发 panic，而意外的 panic 可能造成致命后果，因此不适合生产代码。

<a id="level-of-detail"></a>

### 详细程度

常规的失败消息是 `YourFunc(%v) = %v, want %v`，适用于大多数 Go 测试。但有些情况下可能需要增减细节。

*   执行复杂交互的测试还应描述交互。例如，如果多次调用同一个 `YourFunc`，应指明哪一次调用导致测试失败。如果还需要了解系统的其他状态，应将其写入失败输出（至少要记入日志）。
*   如果数据是包含大量样板内容的复杂结构体，可以在消息中仅描述重要部分，但不要过度隐藏数据。
*   准备工作失败时无须同样详细。例如，测试辅助函数要填充 Spanner 表，但 Spanner 服务不可用，可能就无须列出原本要存入数据库的测试输入。`t.Fatalf("Setup: Failed to set up test database: %s", err)` 通常已足以帮助解决问题。

**提示** 在开发时主动触发失败，查看失败消息的呈现方式，判断维护者能否据此有效处理失败。

以下技巧有助于清楚展示测试输入和输出。

*   输出字符串数据时，[使用 `%q` 往往很有帮助](#use-percent-q)，可以突出重要值，更容易发现异常值。
*   输出（小型）结构体时，`%+v` 可能比 `%v` 更有用。
*   验证较大的值失败时，[输出差异](#print-diffs)有助于理解失败原因。

<a id="print-diffs"></a>

### 输出差异

如果函数输出很大，测试失败时读者可能很难从消息中找出不同之处。这时应生成差异，避免同时输出返回值和预期值。

计算这类值的差异时，首选 `cmp.Diff`，尤其是在新测试和新代码中，但也可以使用其他工具。各函数的优缺点见[相等性比较的类型][types of equality]。

*   [`cmp.Diff`]

*   [`pretty.Compare`]

可以使用 [`diff`] 包比较多行字符串或字符串列表，也可以将其作为生成其他类型差异的基础。

[types of equality]: #types-of-equality
[`diff`]: https://pkg.go.dev/github.com/kylelemons/godebug/diff
[`pretty.Compare`]: https://pkg.go.dev/github.com/kylelemons/godebug/pretty#Compare

在失败消息中加上文字说明差异方向。

<!--
The reversed order of want and got in these examples is intentional, as this is
the prevailing order across the Google codebase. The lack of a stance on which
order to use is also intentional, as there is no consensus which is
"most readable."


-->

*   使用 `cmp`、`pretty` 和 `diff` 包时（如果传给函数的是 `(want, got)`），可以写成 `diff (-want +got)`，因为格式字符串中的 `-` 和 `+` 正好与差异行开头实际出现的 `-` 和 `+` 对应。如果传入函数的是 `(got, want)`，正确的图例就应为 `(-got +want)`。

*   `messagediff` 包的输出格式有所不同，使用它时（如果传给函数的是 `(want, got)`），适合写成 `diff (want -> got)`，因为箭头方向与“modified”行中的箭头方向一致。

差异会占据多行，因此输出差异前应先输出换行符。

<a id="test-error-semantics"></a>

### 测试错误语义

如果单元测试通过字符串比较或未经配置的 `cmp` 来检查特定输入是否返回特定类型的错误，日后一旦有错误消息修改措辞，测试就可能失效。由于这可能让单元测试变成变更检测器（见 [TotT 之检测变更的测试为何有害][tott-350]），不要用字符串比较来判断函数返回的错误类型。不过，可以用字符串比较检查被测包的错误消息是否具备某些属性，例如是否包含参数名。

Go 中的错误值通常一部分供人阅读，另一部分用于按语义控制流程。测试应尽量只验证能够可靠观察到的语义信息，避免验证供人调试的显示信息，因为后者将来常会变动。关于如何构造带语义的错误，参阅[错误处理最佳实践](best-practices#error-handling)。如果错误来自无法控制的依赖项且语义信息不足，请考虑向其维护者提交缺陷报告，帮助改进 API，避免依赖对错误消息的解析。

单元测试常常只关心有没有出错。这时，预期出错时只验证错误是否非 nil 就够了。如果要验证某个错误在语义上与另一个错误匹配，考虑使用 [`errors.Is`]，或配合 [`cmpopts.EquateErrors`] 使用 `cmp`。

> **注意** 如果测试使用了 [`cmpopts.EquateErrors`]，但所有 `wantErr` 的值都是 `nil` 或 `cmpopts.AnyError`，那么使用 `cmp` 就是[不必要的复杂机制](guide#least-mechanism)。把预期值字段改为 `bool` 即可简化代码，之后只需用 `!=` 做简单比较。
>
> <div class='goodcode'></div>
>
> ```go
> err := f(test.input)
> if gotErr := err != nil; gotErr != test.wantErr {
>     t.Errorf("f(%q) = %v, want error presence = %v", test.input, err, test.wantErr)
> }
> ```

另见 [Go 技巧第 13 期《设计便于检查的错误》](https://google.github.io/styleguide/go/index.html#gotip)。

[tott-350]: https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html
[`cmpopts.EquateErrors`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts#EquateErrors
[`errors.Is`]: https://pkg.go.dev/errors#Is

<a id="test-structure"></a>

## 测试结构

<a id="subtests"></a>

### 子测试

Go 标准测试库提供了[定义子测试][define subtests]的机制，让准备和清理工作、并行度控制以及测试筛选更加灵活。子测试很有用（尤其是对表驱动测试），但并非必须使用。使用子测试有一些注意事项，因此只在[需要这些功能](guide#simplicity)时使用。另见 [Go 博客关于子测试的文章](https://blog.golang.org/subtests)。

子测试最常用于表驱动测试，这类测试的顶层控制结构很清晰（只有一个循环）。即便不需要单独清理或控制并行度，也可以借助子测试来筛选测试。不过，作者需要为子测试[取一个名字](#subtest-names)，既能说明测试内容，又便于筛选。注意，即使子测试名称表意明确，仍须提供清楚的失败消息。此外，只有一个输入的简单测试无须引入子测试或表驱动测试这样的额外机制。

避免像下例那样在测试中穿插一连串子测试。这种把多个测试串在一起的写法既不利于测试分片或筛选，也可能让控制流程难以理解。

*   如果这些子测试毫不相关，就应该分成独立的测试函数。
*   如果它们的准备工作相同，但测试逻辑不同，仍然可以分成独立的测试函数。请参阅有关[测试准备代码的作用域][test setup scope]和[均摊测试准备成本][amortizing test setup costs]的最佳实践。
*   如果它们的逻辑完全相同，只有输入不同，可以考虑使用[表驱动测试](#table-driven-tests)。

与所有测试一样，子测试能否通过以及它的初始状态都不得依赖于其他用例的执行，因为必须能用 `go test -run` 标志或 Bazel [测试筛选器][test filter]表达式单独运行每个子测试。同一测试场景中共享状态的连续步骤应放在同一个测试函数体内，无须调用 `t.Run`。

<div class='badcode'></div>

```go
func TestIntegration(t *testing.T) {
  // These steps are not independent.
  // Wrapping them in t.Run is unnecessary and even harmful if the user
  // employs test sharding or filtering.
  var vm *VM
  t.Run("Provision", func(t *testing.T) {
    var err error
    vm, err = virtualmachine.Provision(testLocation)
    if err != nil {
      // BAD: don't be lazy about failure messages.
      // Identify function that failed and its inputs.
      t.Fatal(err)
    }
  })
  t.Run("Do", func(t *testing.T) {
    got, err := vm.Do("this")
    // Test the results.
    got, err = vm.Find("that")
    // Test the results.
    got, err = vm.Do("this")
    // Test the results.

    // Here too, don't rely wholly on the subtest name to identify the input.
    // Integration tests often call the same function multiple times, and
    // good failure messages also identify the role of each call.
  })
  t.Run("Teardown", func(t *testing.T) {
    // ...
  })
}
```

上述测试有个更好的写法。直接去掉外层的 `t.Run`，并确保失败消息提供充足的信息。

<div class='goodcode'></div>

```go
func TestIntegration(t *testing.T) {
  vm, err := virtualmachine.Provision(testLocation)
  if err != nil {
    t.Fatalf("Provision(%q) failed: %v", testLocation, err)
  }
  got, err := vm.Do("this")
  if err != nil {
    t.Fatalf("Cold call to Do(%q) failed: %v", "this", err)
  }
  got, err = vm.Find("that")
  if err != nil {
    t.Fatalf("Find(%q) failed: %v", "that", err)
  }
  got, err = vm.Do("this")
  if err != nil {
    t.Fatalf("Second call to Do(%q) failed: %v", "this", err)
  }
  // ...
}
```

如果需要精细控制清理工作或并行执行，即使子测试之间关联不大，也可以使用 `t.Run`。

<div class='goodcode'></div>

```go
func TestComplex(t *testing.T) {
  expensiveSetup(t)
  // The need for cleanup is what makes subtests useful here.
  // If you have no shared cleanup to do, split to separate test functions
  // and consider using sync.Once to amortize the setup cost.
  t.Cleanup(expensiveTeardown)

  t.Run("TaskA", func(t *testing.T) { /* ... */ })
  t.Run("TaskB", func(t *testing.T) { /* ... */ })
  t.Run("TaskC", func(t *testing.T) { /* ... */ })
  // If Tasks A, B, and C are actually the same but on different inputs,
  // use a table-driven test.
}
```

[define subtests]: https://pkg.go.dev/testing#hdr-Subtests_and_Sub_benchmarks
[test filter]: https://bazel.build/docs/user-manual#test-filter

<a id="subtest-names"></a>

#### 子测试名称

给子测试取名时，既要在测试输出中易读，也要方便用户在命令行中筛选测试。用 `t.Run` 创建子测试时，第一个参数用作测试的描述性名称。为了让查看日志的人读得懂测试结果，所选名称即使经过转义也应当有用且易读。可以把子测试名称看作函数标识符，避免写成一整句自然语言描述。

测试运行器会将空格替换为下划线，并转义不可打印的字符。为准确对应测试日志和源代码，建议避免在子测试名称中使用这些字符。

如果较长的说明有助于理解测试数据，可以考虑将其放入单独的字段（或许用 `t.Log` 输出，或与失败消息一起输出）。

通过给 [Go 测试运行器][Go test runner]传递标志或使用 Bazel [测试筛选器][test filter]，可以单独运行子测试，因此应选择既有描述性又便于输入的名称。

> **警告** 斜杠尤其不适合用于子测试名称，因为它在[测试筛选器中有特殊含义][special meaning for test filters]。
>
> > <div class='badcode'></div>
>
> ```sh
> # Assuming TestTime and t.Run("America/New_York", ...)
> bazel test :mytest --test_filter="Time/New_York"    # Runs nothing!
> bazel test :mytest --test_filter="Time//New_York"   # Correct, but awkward.
> ```

要[指明函数输入][identify the inputs]，请将输入写入测试失败消息，这样测试运行器就不会转义它们。

<div class='goodcode'></div>

```go
func TestTranslate(t *testing.T) {
    data := []struct {
        name, desc, srcLang, dstLang, srcText, wantDstText string
    }{
        {
            name:        "hu=en_bug-1234",
            desc:        "regression test following bug 1234. contact: cleese",
            srcLang:     "hu",
            srcText:     "cigarettát és egy öngyújtót kérek",
            dstLang:     "en",
            wantDstText: "cigarettes and a lighter please",
        }, // ...
    }
    for _, d := range data {
        t.Run(d.name, func(t *testing.T) {
            got := Translate(d.srcLang, d.dstLang, d.srcText)
            if got != d.wantDstText {
                t.Errorf("%s\nTranslate(%q, %q, %q) = %q, want %q",
                    d.desc, d.srcLang, d.dstLang, d.srcText, got, d.wantDstText)
            }
        })
    }
}
```

以下几个例子展示了应避免的做法。

<div class='badcode'></div>

```go
// Too wordy.
t.Run("check that there is no mention of scratched records or hovercrafts", ...)
// Slashes cause problems on the command line.
t.Run("AM/PM confusion", ...)
```

另见 [Go 技巧第 117 期《子测试名称》](https://google.github.io/styleguide/go/index.html#gotip)。

[Go test runner]: https://golang.org/cmd/go/#hdr-Testing_flags
[identify the inputs]: #identify-the-input
[special meaning for test filters]: https://blog.golang.org/subtests#:~:text=Perhaps%20a%20bit,match%20any%20tests

<a id="table-driven-tests"></a>

### 表驱动测试

许多不同的测试用例可以使用相似逻辑进行测试时，请采用表驱动测试。

*   测试函数实际输出是否等于预期输出时。例如，众多 [`fmt.Sprintf` 的测试]或下方的精简代码片段。
*   测试函数输出是否始终满足同一组不变量时。例如，[`net.Dial` 的测试]。

[`fmt.Sprintf` 的测试]: https://cs.opensource.google/go/go/+/master:src/fmt/fmt_test.go
[`net.Dial` 的测试]: https://cs.opensource.google/go/go/+/master:src/net/dial_test.go;l=318;drc=5b606a9d2b7649532fe25794fa6b99bd24e7697c

下面是表驱动测试的最小结构。可以按需使用不同的名称，或增加子测试、准备函数和清理函数等设施。始终记得提供[有用的测试失败信息](#useful-test-failures)。

<div class='goodcode'></div>

```go
func TestCompare(t *testing.T) {
    compareTests := []struct {
        a, b string
        want int
    }{
        {"", "", 0},
        {"a", "", 1},
        {"", "a", -1},
        {"abc", "abc", 0},
        {"ab", "abc", -1},
        {"abc", "ab", 1},
        {"x", "ab", 1},
        {"ab", "x", -1},
        {"x", "a", 1},
        {"b", "x", -1},
        // test runtime·memeq's chunked implementation
        {"abcdefgh", "abcdefgh", 0},
        {"abcdefghi", "abcdefghi", 0},
        {"abcdefghi", "abcdefghj", -1},
    }

    for _, test := range compareTests {
        got := Compare(test.a, test.b)
        if got != test.want {
            t.Errorf("Compare(%q, %q) = %v, want %v", test.a, test.b, got, test.want)
        }
    }
}
```

**注意** 上例的失败消息符合[指明函数](#identify-the-function)和[指明输入](#identify-the-input)的要求。无须[用数字标识行](#table-tests-identifying-the-row)。

如果某些测试用例的检查逻辑与其他用例不同，适合编写多个测试函数，详见 [Go 技巧第 50 期《拆分表驱动测试》][GoTip #50: Disjoint Table Tests]。

如果新增测试用例很简单（例如基本的错误检查），而且不会在表驱动测试的循环体内引入条件分支，可以将其纳入已有测试，但要谨慎使用这种逻辑。今天看似简单的代码可能在不断扩充中变得难以维护。

例如下文所示。

```go
func TestDivide(t *testing.T) {
    tests := []struct {
        dividend, divisor int
        want              int
        wantErr           bool
    }{
        {
            dividend: 4,
            divisor:  2,
            want:     2,
        },
        {
            dividend: 10,
            divisor:  2,
            want:     5,
        },
        {
            dividend: 1,
            divisor:  0,
            wantErr:  true,
        },
    }

    for _, test := range tests {
        got, err := Divide(test.dividend, test.divisor)
        if (err != nil) != test.wantErr {
            t.Errorf("Divide(%d, %d) error = %v, want error presence = %t", test.dividend, test.divisor, err, test.wantErr)
        }

        // In this example, we're only testing the value result when the tested function didn't fail.
        if err != nil {
            continue
        }

        if got != test.want {
            t.Errorf("Divide(%d, %d) = %d, want %d", test.dividend, test.divisor, got, test.want)
        }
    }
}
```

如果表中每一项都要根据输入执行专门的逻辑，较复杂的测试代码就可能[难以理解](guide#maintainability)。例如，测试的准备工作往往取决于表中用例的输入参数，而不同的准备条件又可能需要不同的错误检查逻辑。如果各测试用例的逻辑不同，但准备工作相同，通常最好不用表驱动测试。可以把共同的准备工作提取到一个测试辅助函数中，再从多个测试函数中调用它。请参阅有关[测试准备代码的作用域][test setup scope]和[均摊测试准备成本][amortizing test setup costs]的最佳实践。

表驱动测试可以和多个测试函数结合使用。例如，既要验证正常输出与预期完全一致，又要验证函数对无效输入返回非 nil 错误，最佳做法是编写两个独立的表驱动测试函数，一个检查正常无错的输出，另一个检查错误输出。

[GoTip #50: Disjoint Table Tests]: https://google.github.io/styleguide/go/index.html#gotip
[test setup scope]: best-practices#t-common-setup-scope
[amortizing test setup costs]: best-practices#t-setup-amortization

<a id="table-tests-data-driven"></a>

#### 数据驱动的测试用例

表驱动测试中的行有时会变得复杂，行中的值决定了用例内部的条件分支。此时，为了可读性，需要在测试用例之间保留一些重复代码，使意图更清晰。

<div class='goodcode'></div>

```go
type decodeCase struct {
    name   string
    input  string
    output string
    err    error
}

func TestDecode(t *testing.T) {
    // setupCodex is slow as it creates a real Codex for the test.
    codex := setupCodex(t)

    var tests []decodeCase // rows omitted for brevity

    for _, test := range tests {
        t.Run(test.name, func(t *testing.T) {
            output, err := Decode(test.input, codex)
            if got, want := output, test.output; got != want {
                t.Errorf("Decode(%q) = %v, want %v", test.input, got, want)
            }
            if got, want := err, test.err; !cmp.Equal(got, want) {
                t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
            }
        })
    }
}

func TestDecodeWithFake(t *testing.T) {
    // A fakeCodex is a fast approximation of a real Codex.
    codex := newFakeCodex()

    var tests []decodeCase // rows omitted for brevity

    for _, test := range tests {
        t.Run(test.name, func(t *testing.T) {
            output, err := Decode(test.input, codex)
            if got, want := output, test.output; got != want {
                t.Errorf("Decode(%q) = %v, want %v", test.input, got, want)
            }
            if got, want := err, test.err; !cmp.Equal(got, want) {
                t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
            }
        })
    }
}
```

在下面的反例中，请注意，仅从用例准备代码很难分辨每个用例使用哪种 `Codex`。（突出显示的部分违背了 [TotT 之数据驱动的陷阱][tott-97] 中的建议。）

<div class='badcode'></div>

```go
type decodeCase struct {
  name   string
  input  string
  codex  testCodex
  output string
  err    error
}

type testCodex int

const (
  fake testCodex = iota
  prod
)

func TestDecode(t *testing.T) {
  var tests []decodeCase // rows omitted for brevity

  for _, test := tests {
    t.Run(test.name, func(t *testing.T) {
      var codex Codex
      switch test.codex {
      case fake:
        codex = newFakeCodex()
      case prod:
        codex = setupCodex(t)
      default:
        t.Fatalf("Unknown codex type: %v", codex)
      }
      output, err := Decode(test.input, codex)
      if got, want := output, test.output; got != want {
        t.Errorf("Decode(%q) = %q, want %q", test.input, got, want)
      }
      if got, want := err, test.err; !cmp.Equal(got, want) {
        t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
      }
    })
  }
}
```

[tott-97]: https://testing.googleblog.com/2008/09/tott-data-driven-traps.html

<a id="table-tests-identifying-the-row"></a>

#### 标识行

不要用测试在表中的索引代替测试名称或输入信息。没人愿意从头数表中的条目，才能找出哪个测试用例失败。

<div class='badcode'></div>

```go
tests := []struct {
    input, want string
}{
    {"hello", "HELLO"},
    {"wORld", "WORLD"},
}
for i, d := range tests {
    if strings.ToUpper(d.input) != d.want {
        t.Errorf("Failed on case #%d", i)
    }
}
```

为测试结构体添加测试说明，并与失败消息一起输出。使用子测试时，子测试名应能有效标识所在行。

**重要** 即使 `t.Run` 限定了输出和执行的范围，也必须始终[指明输入][identify the input]。表驱动测试的行名必须遵循[子测试命名][subtest naming]准则。

[identify the input]: #identify-the-input
[subtest naming]: #subtest-names

<a id="mark-test-helpers"></a>

### 测试辅助函数

测试辅助函数是执行准备或清理工作的函数。其中发生的所有失败都应源于环境，与被测代码无关。例如，机器上没有可用端口，导致测试数据库无法启动。

如果传入 `*testing.T`，请调用 [`t.Helper`]，将辅助函数中的失败定位到调用它的那一行。如果有[上下文](#contexts)参数，此参数应紧随其后，并放在其余参数之前。

<div class='goodcode'></div>

```go
func TestSomeFunction(t *testing.T) {
    golden := readFile(t, "testdata/golden-result.txt")
    // ... tests against golden ...
}

// readFile returns the contents of a data file.
// It must only be called from the same goroutine as started the test.
func readFile(t *testing.T, filename string) string {
    t.Helper()
    contents, err := runfiles.ReadFile(filename)
    if err != nil {
        t.Fatal(err)
    }
    return string(contents)
}
```

如果这种模式会掩盖测试失败与引发失败的条件之间的联系，就不要使用。特别是，[断言库](#assert)方面的建议仍然适用，不应使用 [`t.Helper`] 实现这类库。

**提示** 关于测试辅助函数和断言辅助函数的区别，参阅[最佳实践](best-practices#test-functions)。

虽然上文谈的是 `*testing.T`，但许多建议也适用于基准测试和模糊测试辅助函数。

[`t.Helper`]: https://pkg.go.dev/testing#T.Helper

<a id="test-package"></a>

### 测试包

<a id="TOC-TestPackage"></a>

<a id="test-same-package"></a>

#### 同一包中的测试

测试可以定义在被测代码所在的包中。

要在同一个包中编写测试，请遵循以下做法。

*   把测试放入 `foo_test.go` 文件
*   测试文件使用 `package foo`
*   不显式导入被测包

<div class='goodcode'></div>

```build
go_library(
    name = "foo",
    srcs = ["foo.go"],
    deps = [
        ...
    ],
)

go_test(
    name = "foo_test",
    size = "small",
    srcs = ["foo_test.go"],
    library = ":foo",
    deps = [
        ...
    ],
)
```

同一包中的测试能访问包内未导出的标识符，有助于提高测试覆盖率和精简测试。请注意，这类测试中声明的[示例][examples]不会包含用户在自己代码中需要写出的包名。

[`library`]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_library
[examples]: #examples

<a id="test-different-package"></a>

#### 不同包中的测试

把测试定义在被测代码所在的包中并非总是合适，有时甚至不可行。此时请使用带 `_test` 后缀的包名。这是[包名](#package-names)“不得使用下划线”规则的例外。例如以下情况。

*   某个集成测试没有明显归属的库

    <div class='goodcode'></div>

    ```go
    package gmailintegration_test

    import "testing"
    ```

*   把测试定义在同一包中会产生循环依赖

    <div class='goodcode'></div>

    ```go
    package fireworks_test

    import (
      "fireworks"
      "fireworkstestutil" // fireworkstestutil also imports fireworks
    )
    ```

<a id="use-package-testing"></a>

### 使用 `testing` 包

Go 标准库提供了 [`testing` 包]。这是 Google 代码库中 Go 代码唯一允许使用的测试框架。特别要注意，不允许使用[断言库](#assert)和第三方测试框架。

`testing` 包提供了一套精简而完整的功能，足以编写良好的测试。

*   顶层测试
*   基准测试
*   [可运行示例](https://blog.golang.org/examples)
*   子测试
*   日志记录
*   普通失败和致命失败

这些功能在设计时就考虑了与[复合字面量][composite literal]和[带初始化语句的 if][if-with-initializer] 等核心语言特性的协同使用，让测试作者能够编写清晰、易读且便于维护的测试。

[`testing` 包]: https://pkg.go.dev/testing
[composite literal]: https://go.dev/ref/spec#Composite_literals
[if-with-initializer]: https://go.dev/ref/spec#If_statements

<a id="non-decisions"></a>

## 尚无定论的问题

风格指南无法就所有事项逐一作出明确规定，也无法穷举所有不表态的事项。不过，以下是可读性社区曾经讨论过但尚未达成共识的几个问题。

*   **用零值初始化局部变量**。`var i int` 与 `i := 0` 等价。另见[初始化最佳实践][initialization best practices]。
*   **空复合字面量与 `new` 或 `make` 的选择**。`&File{}` 与 `new(File)` 等价。`map[string]bool{}` 与 `make(map[string]bool)` 也等价。另见[复合类型声明最佳实践][composite declaration best practices]。
*   **调用 `cmp.Diff` 时 `got` 和 `want` 参数的顺序**。保持局部一致性，在失败消息中[附上图例](#print-diffs)。
*   **不含格式化的字符串用 `errors.New` 还是 `fmt.Errorf`**。`errors.New("foo")` 与 `fmt.Errorf("foo")` 可以互换使用。

如果由于特殊情况再次遇到这些问题，可读性导师可能会提出非强制性的意见，但一般情况下作者可按具体情形自由选择喜欢的风格。

当然，如果风格指南未涉及的事项确实需要更多讨论，欢迎作者在具体审查中或内部留言板上提问。

[composite declaration best practices]: https://google.github.io/styleguide/go/best-practices#vardeclcomposite
[initialization best practices]: https://google.github.io/styleguide/go/best-practices#vardeclinitialization

<!--

-->

{% endraw %}
