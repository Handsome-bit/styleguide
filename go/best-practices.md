<!--* toc_depth: 3 *-->

# Go 风格最佳实践

https://google.github.io/styleguide/go/best-practices

[概览](index) | [指南](guide) | [风格决策](decisions) |
[最佳实践](best-practices)

<!--

-->

{% raw %}

**注意** 本文是介绍 Google [Go 代码风格](index)的系列文档之一，**既不具备[规范性](index#normative)，也不具备[权威性](index#canonical)**，是[核心风格指南](guide)的辅助文档。详情请参阅[概览](index#about)。

<a id="about"></a>

## 关于本文

本文提供**如何妥善运用《Go 风格指南》的建议**。这些建议针对常见情况，未必适用于所有场合。本文尽可能列出多种备选方案，并说明如何判断各自的适用条件。

全套风格指南文档请参阅[概览](index#about)。

<a id="naming"></a>

## 命名

<a id="function-names"></a>

### 函数名和方法名

<a id="function-name-repetition"></a>

#### 避免重复

为函数或方法选择名称时，请考虑读者将在什么上下文中看到这个名称。以下建议有助于避免调用处出现过多[重复](decisions#repetition)。

*   函数名和方法名中通常可以省略以下信息。

    *   输入和输出的类型（不会发生冲突时）
    *   方法接收者的类型
    *   输入或输出是否为指针

*   函数名不要[重复包名](decisions#repetitive-with-package)。

    <div class='badcode'></div>

    ```go
    package yamlconfig

    func ParseYAMLConfig(input string) (*Config, error)
    ```

    <div class='goodcode'></div>

    ```go
    package yamlconfig

    func Parse(input string) (*Config, error)
    ```

*   方法名不要重复方法接收者的名称。

    <div class='badcode'></div>

    ```go
    func (c *Config) WriteConfigTo(w io.Writer) (int64, error)
    ```

    <div class='goodcode'></div>

    ```go
    func (c *Config) WriteTo(w io.Writer) (int64, error)
    ```

*   不要重复作为参数传入的变量名。

    <div class='badcode'></div>

    ```go
    func OverrideFirstWithSecond(dest, source *Config) error
    ```

    <div class='goodcode'></div>

    ```go
    func Override(dest, source *Config) error
    ```

*   不要重复返回值的名称和类型。

    <div class='badcode'></div>

    ```go
    func TransformToJSON(input *Config) *jsonconfig.Config
    ```

    <div class='goodcode'></div>

    ```go
    func Transform(input *Config) *jsonconfig.Config
    ```

如果需要区分名称相似的函数，可以加入额外信息。

<div class='goodcode'></div>

```go
func (c *Config) WriteTextTo(w io.Writer) (int64, error)
func (c *Config) WriteBinaryTo(w io.Writer) (int64, error)
```

<a id="function-name-conventions"></a>

#### 命名约定

为函数和方法选取名称时，还有一些常见约定。

*   主要作用是返回某个结果的函数，用名词或名词短语命名。

    <div class='goodcode'></div>

    ```go
    func (c *Config) JobName(key string) (value string, ok bool)
    ```

    由此可知，函数名和方法名应[避免使用 `Get` 前缀](decisions#getters)。

    <div class='badcode'></div>

    ```go
    func (c *Config) GetJobName(key string) (value string, ok bool)
    ```

*   主要作用是执行某个操作的函数，用动词或动词短语命名。

    <div class='goodcode'></div>

    ```go
    func (c *Config) WriteDetail(w io.Writer) (int64, error)
    ```

*   功能相同、仅涉及的类型不同的函数，在名称末尾加上类型名。

    <div class='goodcode'></div>

    ```go
    func ParseInt(input string) (int, error)
    func ParseInt64(input string) (int64, error)
    func AppendInt(buf []byte, value int) []byte
    func AppendInt64(buf []byte, value int64) []byte
    ```

    如果有明显的“主要”版本，可以从该版本的名称中省略类型。

    <div class='goodcode'></div>

    ```go
    func (c *Config) Marshal() ([]byte, error)
    func (c *Config) MarshalText() (string, error)
    ```

<a id="naming-doubles"></a>

### 测试替身和辅助包

为提供测试辅助函数、尤其是[测试替身][test doubles]的包和类型[命名][naming]时，可以遵循一些原则。测试替身可以是桩（stub）、假实现（fake）、模拟对象（mock）或间谍对象（spy）。

下面的例子主要使用桩。如果你的代码使用假实现或其他类型的测试替身，请相应调整名称。

[naming]: guide#naming
[test doubles]: https://abseil.io/resources/swe-book/html/ch13.html#basic_concepts

假设有一个职责集中的包，其中的生产代码类似如下。

```go
package creditcard

import (
    "errors"

    "path/to/money"
)

// ErrDeclined indicates that the issuer declines the charge.
var ErrDeclined = errors.New("creditcard: declined")

// Card contains information about a credit card, such as its issuer,
// expiration, and limit.
type Card struct {
    // omitted
}

// Service allows you to perform operations with credit cards against external
// payment processor vendors like charge, authorize, reimburse, and subscribe.
type Service struct {
    // omitted
}

func (s *Service) Charge(c *Card, amount money.Money) error { /* omitted */ }
```

<a id="naming-doubles-helper-package"></a>

#### 创建测试辅助包

假设你想创建一个包，存放另一个包的测试替身。这里以上文的 `package creditcard` 为例。

一种做法是基于生产包引入一个新的 Go 测试用包。稳妥的命名方式是在原包名后加上 `test`（“creditcard” + “test”）。

<div class='goodcode'></div>

```go
package creditcardtest
```

除非另有明确说明，以下各节的所有示例都在 `package creditcardtest` 中。

<a id="naming-doubles-simple"></a>

#### 简单情况

你想为 `Service` 添加一组测试替身。`Card` 实质上只是个单纯的数据类型，与 Protocol Buffer 消息类似，在测试中无须特殊处理，所以不需要替身。如果预计只给一种类型（如 `Service`）编写测试替身，可以用简洁的方式命名。

<div class='goodcode'></div>

```go
import (
    "path/to/creditcard"
    "path/to/money"
)

// Stub stubs creditcard.Service and provides no behavior of its own.
type Stub struct{}

func (Stub) Charge(*creditcard.Card, money.Money) error { return nil }
```

这种命名显然优于 `StubService`，更胜过很不理想的 `StubCreditCardService`，因为原包名及其领域类型已经暗示了 `creditcardtest.Stub` 代表什么。

最后，如果用 Bazel 构建该包，请确保包的新 `go_library` 规则标记为 `testonly`。

<div class='goodcode'></div>

```build
go_library(
    name = "creditcardtest",
    srcs = ["creditcardtest.go"],
    deps = [
        ":creditcard",
        ":money",
    ],
    testonly = True,
)
```

上述做法符合惯例，其他工程师也比较容易理解。

另请参阅以下资料。

*   [Go 技巧第 42 期《为测试编写桩》](https://google.github.io/styleguide/go/index.html#gotip)

<a id="naming-doubles-multiple-behaviors"></a>

#### 测试替身有多种行为

当一种桩不够用时（例如还需要一个总是失败的桩），建议根据模拟的行为为桩命名。这里把 `Stub` 重命名为 `AlwaysCharges`，再引入新桩 `AlwaysDeclines`。

<div class='goodcode'></div>

```go
// AlwaysCharges stubs creditcard.Service and simulates success.
type AlwaysCharges struct{}

func (AlwaysCharges) Charge(*creditcard.Card, money.Money) error { return nil }

// AlwaysDeclines stubs creditcard.Service and simulates declined charges.
type AlwaysDeclines struct{}

func (AlwaysDeclines) Charge(*creditcard.Card, money.Money) error {
    return creditcard.ErrDeclined
}
```

<a id="naming-doubles-multiple-types"></a>

#### 为多种类型提供多个替身

现在假设 `package creditcard` 包含多个值得为其创建替身的类型，如下例中的 `Service` 和 `StoredValue`。

```go
package creditcard

type Service struct {
    // omitted
}

type Card struct {
    // omitted
}

// StoredValue manages customer credit balances.  This applies when returned
// merchandise is credited to a customer's local account instead of processed
// by the credit issuer.  For this reason, it is implemented as a separate
// service.
type StoredValue struct {
    // omitted
}

func (s *StoredValue) Credit(c *Card, amount money.Money) error { /* omitted */ }
```

这种情况下，给测试替身起更明确的名称更合适。

<div class='goodcode'></div>

```go
type StubService struct{}

func (StubService) Charge(*creditcard.Card, money.Money) error { return nil }

type StubStoredValue struct{}

func (StubStoredValue) Credit(*creditcard.Card, money.Money) error { return nil }
```

<a id="naming-doubles-local-variables"></a>

#### 测试中的局部变量

如果测试中的变量指向替身，应根据上下文选择最能把替身与其他生产类型区分开的名称。考虑以下待测生产代码。

```go
package payment

import (
    "path/to/creditcard"
    "path/to/money"
)

type CreditCard interface {
    Charge(*creditcard.Card, money.Money) error
}

type Processor struct {
    CC CreditCard
}

var ErrBadInstrument = errors.New("payment: instrument is invalid or expired")

func (p *Processor) Process(c *creditcard.Card, amount money.Money) error {
    if c.Expired() {
        return ErrBadInstrument
    }
    return p.CC.Charge(c, amount)
}
```

在测试中，`CreditCard` 的“间谍对象”测试替身与生产类型并列出现，给名称加前缀可能会更清晰。

<div class='goodcode'></div>

```go
package payment

import "path/to/creditcardtest"

func TestProcessor(t *testing.T) {
    var spyCC creditcardtest.Spy
    proc := &Processor{CC: spyCC}

    // declarations omitted: card and amount
    if err := proc.Process(card, amount); err != nil {
        t.Errorf("proc.Process(card, amount) = %v, want nil", err)
    }

    charges := []creditcardtest.Charge{
        {Card: card, Amount: amount},
    }

    if got, want := spyCC.Charges, charges; !cmp.Equal(got, want) {
        t.Errorf("spyCC.Charges = %v, want %v", got, want)
    }
}
```

这样比不加前缀更清楚。

<div class='badcode'></div>

```go
package payment

import "path/to/creditcardtest"

func TestProcessor(t *testing.T) {
    var cc creditcardtest.Spy

    proc := &Processor{CC: cc}

    // declarations omitted: card and amount
    if err := proc.Process(card, amount); err != nil {
        t.Errorf("proc.Process(card, amount) = %v, want nil", err)
    }

    charges := []creditcardtest.Charge{
        {Card: card, Amount: amount},
    }

    if got, want := cc.Charges, charges; !cmp.Equal(got, want) {
        t.Errorf("cc.Charges = %v, want %v", got, want)
    }
}
```

<a id="shadowing"></a>

### 遮蔽

**注意** 本节使用两个非正式术语，分别是*覆盖（stomping）*和*遮蔽（shadowing）*。它们都不是 Go 语言规范中的正式概念。

和许多编程语言一样，Go 有可变变量，给变量赋值会改变其值。

<div class='goodcode'></div>

```go
func abs(i int) int {
    if i < 0 {
        i *= -1
    }
    return i
}
```

用 `:=` 运算符进行[短变量声明][short variable declarations]时，有些情况下不会创建新变量。可以称之为*覆盖*。当原值不再需要时，这样做没有问题。

<div class='goodcode'></div>

```go
// innerHandler is a helper for some request handler, which itself issues
// requests to other backends.
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    // Unconditionally cap the deadline for this part of request handling.
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()
    ctxlog.Info(ctx, "Capped deadline in inner request")

    // Code here no longer has access to the original context.
    // This is good style if when first writing this, you anticipate
    // that even as the code grows, no operation legitimately should
    // use the (possibly unbounded) original context that the caller provided.

    // ...
}
```

不过，在新作用域中使用短变量声明要小心，因为这样会引入新变量。可以说新变量*遮蔽*了原变量。代码块结束后，代码引用的又是原变量。下面尝试根据条件缩短截止时间的写法就有缺陷。

<div class='badcode'></div>

```go
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    // Attempt to conditionally cap the deadline.
    if *shortenDeadlines {
        ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
        defer cancel()
        ctxlog.Info(ctx, "Capped deadline in inner request")
    }

    // BUG: "ctx" here again means the context that the caller provided.
    // The above buggy code compiled because both ctx and cancel
    // were used inside the if statement.

    // ...
}
```

正确的版本可以这样写。

<div class='goodcode'></div>

```go
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    if *shortenDeadlines {
        var cancel func()
        // Note the use of simple assignment, = and not :=.
        ctx, cancel = context.WithTimeout(ctx, 3*time.Second)
        defer cancel()
        ctxlog.Info(ctx, "Capped deadline in inner request")
    }
    // ...
}
```

在称为覆盖的情况下，由于没有新变量，赋入的类型必须与原变量的类型匹配。遮蔽则引入了全新的实体，所以类型可以不同。有意遮蔽有时很有用，但只要能提高[清晰性](guide#clarity)，也随时可以改用新名称。

除非作用域很小，否则不宜让变量与标准库包重名，因为这会导致无法访问包里的普通函数和值。反过来，为自己的包命名时，也要避免选择可能需要[在导入时重命名](decisions#import-renaming)，或在调用方导致原本合适的变量名发生遮蔽的名称。

<div class='badcode'></div>

```go
func LongFunction() {
    url := "https://example.com/"
    // Oops, now we can't use net/url in code below.
}
```

[short variable declarations]: https://go.dev/ref/spec#Short_variable_declarations

<a id="util-packages"></a>

### 工具包

Go 包的名称在 `package` 声明中指定，与导入路径分开。包名对可读性的影响比路径更大。

Go 包名应[与包提供的功能相关](decisions#package-names)。仅给包取名 `util`、`helper`、`common` 等通常不太合适（但这些词可以作为名称的*一部分*）。缺乏信息量的名称让代码更难读，过于泛用的名称也容易引起无谓的[导入冲突](decisions#import-renaming)。

不妨考虑一下调用处读起来是什么样子。

<div class='goodcode'></div>

```go
db := spannertest.NewDatabaseFromFile(...)

_, err := f.Seek(0, io.SeekStart)

b := elliptic.Marshal(curve, x, y)
```

即使不知道导入列表（`cloud.google.com/go/spanner/spannertest`、`io` 和 `crypto/elliptic`），你也能大致看出它们分别做什么。如果名称不那么具体，读起来就可能是这样。

<div class='badcode'></div>

```go
db := test.NewDatabaseFromFile(...)

_, err := f.Seek(0, common.SeekStart)

b := helper.Marshal(curve, x, y)
```

<a id="package-size"></a>

## 包的大小

如果想知道 Go 包多大合适、相关类型应放在同一包中还是拆到不同包中，可以先读 [Go 博客关于包名的文章][blog-pkg-names]。虽然标题谈的是包名，内容却不限于命名。文章给出了一些有用的提示，也引用了几篇实用的文章和演讲。

还有以下一些考虑因素和说明。

用户会在同一页上看到整个包的 [godoc]，包中各类型导出的方法按类型分组。Godoc 还会把构造函数和它们返回的类型归在一起。如果*客户端代码*很可能需要让两个不同类型的值交互，把它们放在同一包里可能更方便用户。

包内代码可以访问包中未导出的标识符。如果几个相关类型的*实现*紧密耦合，将其放在同一个包里就能保留这种耦合，同时避免让实现细节混入公共 API。检验耦合程度的一个好办法是，设想有位用户在使用两个主题密切相关的包。如果想实际使用任意一个包就必须同时导入两个包，通常就应将它们合并。标准库在这种范围划分和分层方面通常示范得很好。

话虽如此，把整个项目放在一个包里很可能让包过大。如果某个概念相对独立，给它单设一个小包可以方便使用。客户端看到的简短包名与导出的类型名相结合，构成有意义的标识符，如 `bytes.Buffer`、`ring.New`。更多示例见[关于包名的博客文章][blog-pkg-names]。

Go 风格对文件大小要求灵活，因为维护者可以在包内把代码从一个文件移到另一个文件而不影响调用者。不过，一般而言，单个文件长达数千行或存在许多极小的文件，通常都不理想。Go 没有其他一些语言中“一种类型一个文件”的约定。经验法则是，每个文件的职责应足够集中，让维护者能判断所需内容在哪个文件里。文件也应足够小，打开后能轻松找到所需内容。标准库通常把大包拆成几个源文件，按文件组织相关代码。[`bytes` 包]的源码就是一个好例子。包文档很长时，可专门用一个名为 `doc.go` 的文件，只放[包文档](decisions#package-comments)和包声明，但这不是硬性要求。

在 Google 代码库和使用 Bazel 的项目中，Go 代码的目录布局与开源 Go 项目不同。一个目录内可以有多个 `go_library` 目标。如果预计将来要开源项目，就很有理由给每个包单独安排目录。

以下示例展示了如何在实践中运用这些思路，仅供参考，并非权威标准。

*   小型包只包含一个内聚的概念，内容恰到好处，无须增减。

    *   [`csv` 包][package `csv`]负责 CSV 数据编解码，职责由 [reader.go] 和 [writer.go] 分担。
    *   [`expvar` 包][`expvar` 包]提供程序白盒遥测功能，所有代码都在 [expvar.go] 中。

*   中型包集中处理一个较大领域及其多项职责。

    *   [`flag` 包][package `flag`]的命令行标志管理功能全部位于 [flag.go]。

*   大型包将几个密切相关的领域分布到多个文件中。

    *   [`http` 包][package `http`]提供 HTTP 的核心功能。[client.go][http-client] 支持 HTTP 客户端，[server.go][http-client] 支持 HTTP 服务器，[cookie.go] 管理 Cookie。
    *   [`os` 包][package `os`]提供跨平台的操作系统抽象。[exec.go] 管理子进程，[file.go] 管理文件，[tempfile.go] 处理临时文件。

另请参阅以下资料。

*   [测试替身包](#naming-doubles)
*   [组织 Go 代码（博客文章）][Organizing Go Code (Blog Post)]
*   [组织 Go 代码（演讲）][Organizing Go Code (Presentation)]

[blog-pkg-names]: https://go.dev/blog/package-names
[`bytes` 包]: https://go.dev/src/bytes/
[Organizing Go Code (Blog Post)]: https://go.dev/blog/organizing-go-code
[Organizing Go Code (Presentation)]: https://go.dev/talks/2014/organizeio.slide
[package `csv`]: https://pkg.go.dev/encoding/csv
[reader.go]: https://go.googlesource.com/go/+/refs/heads/master/src/encoding/csv/reader.go
[writer.go]: https://go.googlesource.com/go/+/refs/heads/master/src/encoding/csv/writer.go
[`expvar` 包]: https://pkg.go.dev/expvar
[expvar.go]: https://go.googlesource.com/go/+/refs/heads/master/src/expvar/expvar.go
[package `flag`]: https://pkg.go.dev/flag
[flag.go]: https://go.googlesource.com/go/+/refs/heads/master/src/flag/flag.go
[godoc]: https://pkg.go.dev/
[package `http`]: https://pkg.go.dev/net/http
[http-client]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/client.go
[http-server]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/server.go
[cookie.go]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/cookie.go
[package `os`]: https://pkg.go.dev/os
[exec.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/exec.go
[file.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/file.go
[tempfile.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/tempfile.go

<a id="imports"></a>

## 导入

<a id="import-protos"></a>

### Protocol Buffer 消息和桩

由于 proto 库具有跨语言特性，导入方式与常规 Go 导入有所不同。重命名 proto 导入的约定取决于生成包的规则。

*   `go_proto_library` 规则通常使用 `pb` 后缀。
*   `go_grpc_library` 规则通常使用 `grpc` 后缀。

经常使用单个单词描述包。

<div class='goodcode'></div>

```go
import (
    foopb "path/to/package/foo_service_go_proto"
    foogrpc "path/to/package/foo_service_go_grpc"
)
```

请遵循[包名](https://google.github.io/styleguide/go/decisions#package-names)风格指南。优先使用完整单词。短名称虽好，但要避免歧义。拿不准时，取 proto 包名中 _go 之前的部分，再加上 pb 后缀。

<div class='goodcode'></div>

```go
import (
    pushqueueservicepb "path/to/package/push_queue_service_go_proto"
)
```

**注意** 过去的指南鼓励使用“xpb”甚至“pb”等极短的名称。新代码应优先选择描述性更强的名称。已有代码中的短名称不宜作为范例，也无须修改。

<a id="import-order"></a>

### 导入顺序

参阅[《Go 风格决策》中的导入分组](decisions.md#import-grouping)。

<a id="error-handling"></a>

## 错误处理

在 Go 中，[错误就是值][errors are values]，由代码创建，也由代码使用。错误可以有以下用途。

*   转换为供人查看的诊断信息
*   供维护者使用
*   供最终用户解读

错误消息还会出现在多种地方，包括日志消息、错误转储和渲染后的用户界面。

处理错误（产生或使用错误）的代码应有明确的意图。人们容易随手忽略错误返回值，或不加思考地把它向上传递。不过，始终值得考虑当前调用栈帧中的函数是否最适合处理该错误。这是一个很大的话题，很难给出绝对的建议。请自行判断，同时记住以下几点。

*   创建错误值时，决定是否赋予它某种[结构](#error-structure)。
*   处理错误时，考虑[添加信息](#error-extra-info)，说明你掌握但调用方或被调用方可能不知道的情况。
*   另请参阅[记录错误日志](#error-logging)的建议。

通常不宜忽略错误，但有一个合理的例外。协调一组相关操作时，往往只有第一个错误有用。对于一组操作都可能失败或被成组取消的情况，[`errgroup`] 包提供了方便的抽象。

[errors are values]: https://go.dev/blog/errors-are-values
[`errgroup`]: https://pkg.go.dev/golang.org/x/sync/errgroup

另请参阅以下资料。

*   [Effective Go 中的错误处理](https://go.dev/doc/effective_go#errors)
*   [Go 博客关于错误的文章](https://go.dev/blog/go1.13-errors)
*   [`errors` 包](https://pkg.go.dev/errors)
*   [`upspin.io/errors` 包](https://commandcenter.blogspot.com/2017/12/error-handling-in-upspin.html)
*   [Go 技巧第 89 期《何时用标准状态码表示错误》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 48 期《错误哨兵值》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 13 期《设计便于检查的错误》](https://google.github.io/styleguide/go/index.html#gotip)

<a id="error-structure"></a>

### 错误结构

如果调用者需要检查错误（例如区分不同的错误情况），就给错误值赋予结构，以便通过程序检查，无须调用者匹配字符串。此建议既适用于生产代码，也适用于关心不同错误情况的测试。

最简单的结构化错误是不带参数的全局值。

```go
type Animal string

var (
    // ErrDuplicate occurs if this animal has already been seen.
    ErrDuplicate = errors.New("duplicate")

    // ErrMarsupial occurs because we're allergic to marsupials outside Australia.
    // Sorry.
    ErrMarsupial = errors.New("marsupials are not supported")
)

func process(animal Animal) error {
    switch {
    case seen[animal]:
        return ErrDuplicate
    case marsupial(animal):
        return ErrMarsupial
    }
    seen[animal] = true
    // ...
    return nil
}
```

调用者只需将函数返回的错误值与某个已知错误值比较。

<div class='goodcode'></div>

```go
func handlePet(...) {
    switch err := process(an); err {
    case ErrDuplicate:
        return fmt.Errorf("feed %q: %v", an, err)
    case ErrMarsupial:
        // Try to recover with a friend instead.
        alternate = an.BackupAnimal()
        return handlePet(..., alternate, ...)
    }
}
```

上例使用哨兵值，要求错误与预期值相等（按 `==` 的含义）。许多情况下这就足够了。如果 `process` 返回经过包装的错误（见下文），可以使用 [`errors.Is`]。

<div class='goodcode'></div>

```go
func handlePet(...) {
    switch err := process(an); {
    case errors.Is(err, ErrDuplicate):
        return fmt.Errorf("feed %q: %v", an, err)
    case errors.Is(err, ErrMarsupial):
        // ...
    }
}
```

不要试图根据字符串形式区分错误。（详情见 [Go 技巧第 13 期《设计便于检查的错误》](https://google.github.io/styleguide/go/index.html#gotip)。）

<div class='badcode'></div>

```go
func handlePet(...) {
    err := process(an)
    if regexp.MatchString(`duplicate`, err.Error()) {...}
    if regexp.MatchString(`marsupial`, err.Error()) {...}
}
```

如果错误中还有调用者需要用程序获取的信息，最好用结构化方式呈现。例如，[`os.PathError`] 类型的文档规定，操作失败时的路径名存放在调用者可以轻松访问的结构体字段中。

也可以酌情采用其他错误结构，例如项目中定义的包含错误码和详细说明字符串的结构体。[`status` 包][status]是一种常见的封装方式。如果选择这种做法（并非必须），请使用[标准错误码][canonical codes]。要判断使用状态码是否合适，请参阅 [Go 技巧第 89 期《何时用标准状态码表示错误》](https://google.github.io/styleguide/go/index.html#gotip)。

[`os.PathError`]: https://pkg.go.dev/os#PathError
[`errors.Is`]: https://pkg.go.dev/errors#Is
[`errors.As`]: https://pkg.go.dev/errors#As
[`package cmp`]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[status]: https://pkg.go.dev/google.golang.org/grpc/status
[canonical codes]: https://pkg.go.dev/google.golang.org/grpc/codes

<a id="error-extra-info"></a>

### 向错误中添加信息

给错误添加信息时，避免重复底层错误已提供的信息。例如，`os` 包的错误中已包含路径信息。

<div class='goodcode'></div>

```go
if err := os.Open("settings.txt"); err != nil {
  return fmt.Errorf("load launch code settings: %v", err)
}

// Output:
//
// load launch code settings: open settings.txt: no such file or directory
```

这里的“load launch code settings”为 `os.Open` 错误补充了与当前函数上下文相关的具体含义，没有重复底层文件路径信息。

<div class='badcode'></div>

```go
if err := os.Open("settings.txt"); err != nil {
  return fmt.Errorf("could not open settings.txt: %v", err)
}

// Output:
//
// could not open settings.txt: open settings.txt: no such file or directory
```

如果附注只是说明发生了失败，没有补充新信息，就不要添加。错误的存在已足以告知调用者操作失败。

<div class='badcode'></div>

```go
return fmt.Errorf("failed: %v", err) // just return err instead
```

包装错误时，消息应包含失败的操作及相关上下文，省去无信息量的词语。“failed to”“couldn't”“unable to”等词没有提供有用信息，还会使错误链重复啰嗦（如 `failed to X: failed to Y: failed to Z: error`）。

<div class='badcode'></div>

```go
func (s *server) setupTLS(certPath string) error {
  data, err := os.ReadFile(certPath)
  if err != nil {
    return fmt.Errorf("failed to setup TLS: %v", err)
  }
  if err := s.validateCert(data); err != nil {
    return fmt.Errorf("failed to setup TLS: %v", err)
  }
  if err := s.applyCert(data); err != nil {
    return fmt.Errorf("failed to setup TLS: %v", err)
  }
  return nil
}
```

单个函数可能执行多个操作，因此要指明哪一个失败了。

<div class='goodcode'></div>

```go
func (s *server) setupTLS(certPath string) error {
  data, err := os.ReadFile(certPath)
  if err != nil {
    // Note: os.ReadFile already includes the file path in its error
    // (e.g., "open cert.pem: no such file"), so we don't repeat it here.
    return fmt.Errorf("load certificate: %v", err)
  }
  if err := s.validateCert(data); err != nil {
    return fmt.Errorf("verify signature from %s: %v", certPath, err)
  }
  if err := s.applyCert(data); err != nil {
    return fmt.Errorf("apply certificate from %s: %v", certPath, err)
  }
  return nil
}
```

使用 `fmt.Errorf` [包装错误时如何选择 `%v` 和 `%w`](https://go.dev/blog/go1.13-errors#whether-to-wrap)需要细致权衡。这一选择会显著影响应用程序中错误的传递、处理、检查和文档编写方式。核心原则是让错误值对观察者有用，无论观察者是人还是代码。

1.  **用 `%v` 做简单附注或创建新错误**

    `%v` 动词是将任意 Go 值（包括错误）格式化为字符串的通用工具。与 `fmt.Errorf` 一起使用时，它把错误的字符串表示（即 `Error()` 方法的返回值）嵌入新的错误值，丢弃原错误中的结构化信息。适合使用 `%v` 的例子如下。

    *   添加有用且不重复的上下文，如上例所示。

    *   记录或显示错误。主要目标是给用户或在日志中呈现便于阅读的错误消息，且不打算让调用者通过 `errors.Is` 或 `errors.As` 以编程方式检查错误。（注意，这里一般不建议使用 `errors.Unwrap`，因为它无法处理多重错误。）

    *   创建全新、独立的错误。有时需要把错误转换成新的错误消息，隐藏原错误的具体细节。在 RPC、IPC、存储等系统边界，这种做法格外有用，因为这里需要把领域特定的错误转换到标准错误空间中。

        <div class='goodcode'></div>

        ```go
        func (*FortuneTeller) SuggestFortune(context.Context, *pb.SuggestionRequest) (*pb.SuggestionResponse, error) {
          // ...
          if err != nil {
            return nil, fmt.Errorf("find fortune database: %v", err)
          }
        }
        ```

        也可以在上例中明确标注 RPC 状态码 `Internal`。

        <div class='goodcode'></div>

        ```go
        import (
          "google.golang.org/grpc/codes"
          "google.golang.org/grpc/status"
        )

        func (*FortuneTeller) SuggestFortune(context.Context, *pb.SuggestionRequest) (*pb.SuggestionResponse, error) {
          // ...
          if err != nil {
            // Or use fmt.Errorf with the %w verb if deliberately wrapping an
            // error which the caller is meant to unwrap.
            return nil, status.Errorf(codes.Internal, "couldn't find fortune database", status.ErrInternal)
          }
        }
        ```

1.  **用 `%w`（包装）支持程序检查和错误链**

    `%w` 动词专为包装错误而设计。它创建的新错误提供 `Unwrap()` 方法，允许调用者使用 `errors.Is` 和 `errors.As` 以编程方式检查错误链。适合使用 `%w` 的例子如下。

    *   在添加上下文的同时保留原始错误供程序检查。这是应用程序内部辅助函数中的主要用法。你想为错误补充上下文（如失败时正在执行什么操作），同时仍允许调用者检查底层错误是否为某个特定的哨兵错误或某种类型。

        <div class='goodcode'></div>

        ```go
        func (s *Server) internalFunction(ctx context.Context) error {
          // ...
          if err != nil {
            return fmt.Errorf("find remote file: %w", err)
          }
        }
        ```

        这样，如果底层错误是 `fs.ErrNotExist`，即使经过包装，高层函数仍可用 `errors.Is(err, fs.ErrNotExist)` 检查。

        在系统与 RPC、IPC 或存储等外部系统交互的地方，将领域特定错误转换到标准化的错误空间（如 gRPC 状态码）通常比简单地用 `%w` 包装原始底层错误更合适。客户端通常不关心具体的内部文件系统错误，关心的是标准结果（如 `Internal`、`NotFound`、`PermissionDenied`）。

    *   明确为暴露的底层错误编写文档和测试时。如果包的 API 保证调用者能解包并检查某些底层错误（例如“该函数可能返回包装在更一般的错误中的 `ErrInvalidConfig`”），使用 `%w` 就很合适。这构成包的契约的一部分。

另请参阅以下资料。

*   [错误文档约定](#documentation-conventions-errors)
*   [关于错误包装的博客文章](https://blog.golang.org/go1.13-errors)

<a id="error-percent-w"></a>

### 错误中 %w 的位置

*如果*要用 `%w` 格式动词[包装错误](https://go.dev/blog/go1.13-errors)，优先将 `%w` 放在错误字符串的末尾。

可以用 `%w` 动词包装错误，也可以把错误放进实现了 `Unwrap() error` 的[结构化错误](https://google.github.io/styleguide/go/index.html#gotip)中（如 [`fs.PathError`](https://pkg.go.dev/io/fs#PathError)）。

包装后的错误形成错误链，每增加一层包装，就在链首添加一个新条目。可以用 `Unwrap() error` 方法遍历错误链。例如下文所示。

```go
err1 := fmt.Errorf("err1")
err2 := fmt.Errorf("err2: %w", err1)
err3 := fmt.Errorf("err3: %w", err2)
```

这样会形成如下形式的错误链。

```mermaid
flowchart LR
  err3 == err3 wraps err2 ==> err2;
  err2 == err2 wraps err1 ==> err1;
```

无论 `%w` 动词放在哪里，返回的错误始终代表错误链的头部，`%w` 对应的错误则是它的下一个子节点。同样，`Unwrap() error` 始终从最新的错误向最早的错误遍历。

但 `%w` 动词的位置会影响错误链的输出顺序，可能从新到旧、从旧到新，也可能两者都不是。

<div class='goodcode'></div>

```go
err1 := fmt.Errorf("err1")
err2 := fmt.Errorf("err2: %w", err1)
err3 := fmt.Errorf("err3: %w", err2)
fmt.Println(err3) // err3: err2: err1
// err3 is a newest-to-oldest error chain, that prints newest-to-oldest.
```

<div class='badcode'></div>

```go
err1 := fmt.Errorf("err1")
err2 := fmt.Errorf("%w: err2", err1)
err3 := fmt.Errorf("%w: err3", err2)
fmt.Println(err3) // err1: err2: err3
// err3 is a newest-to-oldest error chain, that prints oldest-to-newest.
```

<div class='badcode'></div>

```go
err1 := fmt.Errorf("err1")
err2 := fmt.Errorf("err2-1 %w err2-2", err1)
err3 := fmt.Errorf("err3-1 %w err3-2", err2)
fmt.Println(err3) // err3-1 err2-1 err1 err2-2 err3-2
// err3 is a newest-to-oldest error chain, that neither prints newest-to-oldest
// nor oldest-to-newest.
```

因此，为了让错误文本反映错误链结构，优先采用 `[...]: %w` 形式，将 `%w` 动词放在末尾。

<a id="error-percent-w-sentinel-placement"></a>

#### 哨兵错误的位置

包装哨兵错误是上述规则的一个例外。哨兵错误为失败提供主要分类，帮助观察者快速理解失败的性质（如“未找到”或“参数无效”），无须解析整条错误消息。尽早在错误字符串中标明错误类型很有好处。

哨兵错误的例子包括 os 错误（如 [`os.ErrInvalid`]）和包级错误。

在这些情况下，将 `%w` 动词放在错误字符串的开头，能立即标明错误类别，提高可读性。

<div class='goodcode'></div>

```go
package parser

var ErrParse = fmt.Errorf("parse error")

// This is another package error that could be returned.
var ErrParseInvalidHeader = fmt.Errorf("%w: invalid header", ErrParse)

func parseHeader() error {
  err := checkHeader()
  return fmt.Errorf("%w: invalid character in header: %v", ErrParseInvalidHeader, err)
}

err := fmt.Errorf("%w: find fortune database: %v", ErrInternal, err)
```

将状态放在开头，可以让最相关的分类信息最醒目。

<div class='badcode'></div>

```go
package parser

var ErrParse = fmt.Errorf("parse error")

// This is another package error that could be returned.
var ErrParseInvalidHeader = fmt.Errorf("%w: invalid header", ErrParse)

func parseHeader() error {
  err := checkHeader()
  return fmt.Errorf("invalid character in header: %v: %w", err, ErrParseInvalidHeader)
}

var ErrInternal = status.Error(codes.Internal, "internal")
err2 := fmt.Errorf("find fortune database: %v: %w", err, ErrInternal)
```

如果放在末尾，类别信息会埋没在具体的错误细节中，阅读错误文本时更难辨认。

[`os.ErrInvalid`]: https://pkg.go.dev/os#ErrInvalid

另请参阅以下资料。

*   [Go 技巧第 48 期《错误哨兵值》][Go Tip #48: Error Sentinel Values]
*   [Go 技巧第 106 期《错误命名约定》][Go Tip #106: Error Naming Conventions]

[commentary]: decisions#commentary
[Go Tip #48: Error Sentinel Values]: https://google.github.io/styleguide/go/index.html#gotip
[Go Tip #106: Error Naming Conventions]: https://google.github.io/styleguide/go/index.html#gotip

<a id="error-logging"></a>

### 记录错误日志

函数有时需要将错误告知外部系统，却无须把它传给调用者。记录日志是很自然的选择，但要留意记录哪些错误以及如何记录。

*   和[良好的测试失败消息][good test failure messages]一样，日志消息应清楚地表达出了什么问题，并提供相关信息帮助维护者诊断问题。

*   避免重复。如果要返回错误，通常最好把它交给调用者处理，不要自行记录。调用者可以选择记录错误，也可以用 [`rate.Sometimes`] 限制日志频率。其他选择包括尝试恢复，甚至[终止程序][stopping the program]。无论哪种情况，让调用者掌握控制权都有助于避免日志泛滥。

    不过，这种做法的缺点是日志记录的源代码位置都是调用者所在的行。

*   小心处理[个人身份信息][PII]。许多日志接收端都不适合存放最终用户的敏感信息。

*   慎用 `log.Error`。ERROR 级别的日志会触发刷新，开销高于较低级别的日志，可能严重影响代码性能。在错误和警告级别之间选择时，记住一条最佳实践，错误级别的消息应能据以采取行动，不能只因它比警告“更严重”就选用这个级别。

*   在 Google 内部，通过配置监控系统来发出告警，比把消息写入日志、指望有人注意到更有效。这种做法与标准库的 [`expvar` 包]类似，但并不完全相同。

[good test failure messages]: https://google.github.io/styleguide/go/decisions#useful-test-failures
[stopping the program]: #checks-and-panics
[`rate.Sometimes`]: https://pkg.go.dev/golang.org/x/time/rate#Sometimes
[PII]: https://en.wikipedia.org/wiki/Personal_data
[`expvar` 包]: https://pkg.go.dev/expvar

<a id="vlog"></a>

#### 自定义日志详细程度

善用详细日志（[`log.V`]）。详细日志有助于开发和跟踪。可以为各个详细级别设定约定，例如以下做法。

*   用 `V(1)` 记录少量补充信息
*   用 `V(2)` 跟踪更多信息
*   用 `V(3)` 转储大量内部状态

为尽量降低详细日志的开销，要确保关闭 `log.V` 时不会意外调用开销大的函数。`log.V` 提供两套 API，其中较方便的一套可能意外产生这种开销。拿不准时，采用稍长一些的写法。

<div class='goodcode'></div>

```go
for _, sql := range queries {
  log.V(1).Infof("Handling %v", sql)
  if log.V(2) {
    log.Infof("Handling %v", sql.Explain())
  }
  sql.Run(...)
}
```

<div class='badcode'></div>

```go
// sql.Explain called even when this log is not printed.
log.V(2).Infof("Handling %v", sql.Explain())
```

[`log.V`]: https://pkg.go.dev/github.com/golang/glog#V

<a id="program-init"></a>

### 程序初始化

程序初始化错误（如标志或配置有误）应逐层上报到 `main`，由它调用 `log.Exit`，并提供说明如何修复问题的错误信息。这种情况通常不应使用 `log.Fatal`，因为指向检查位置的堆栈跟踪往往不如人工编写、能指导行动的消息有用。

<a id="checks-and-panics"></a>

### 程序检查和 panic

如[避免使用 panic 的决策][decision against panics]所述，标准错误处理应围绕错误返回值组织。库应优先把错误返回给调用者，避免直接终止程序，尤其对于暂时性的错误。

有时必须检查不变量的一致性，并在不变量遭到破坏时终止程序。一般只有在不变量检查失败意味着内部状态已无法恢复时才这样做。在 Google 代码库中，最可靠的做法是调用 `log.Fatal`。此时用 `panic` 并不可靠，因为延迟执行的函数可能死锁或进一步破坏内部或外部状态。

同样，不要为了避免崩溃就随意捕获 panic，这样做可能让已损坏的状态继续传播。离 panic 发生处越远，你对程序状态的了解越少，程序可能还持有锁或其他资源。之后可能出现其他意料之外的故障，让问题更难诊断。不要在代码中试图处理意外的 panic，应通过监控工具发现意外故障，并优先修复相关缺陷。

**注意** 标准库的 [`net/http` 服务器]违背了这一建议，会捕获请求处理程序中的 panic。经验丰富的 Go 工程师普遍认为这是个历史错误。抽查其他语言的应用服务器日志时，常能看到大量无人处理的长堆栈跟踪。自己的服务器应避免这个陷阱。

[decision against panics]: https://google.github.io/styleguide/go/decisions#dont-panic
[`net/http` 服务器]: https://pkg.go.dev/net/http#Server

<a id="when-to-panic"></a>

### 何时使用 panic

标准库在 API 被误用时会引发 panic。例如，如果访问某个值的方式表明调用者可能误解了它，[`reflect`] 在许多这类情况下会引发 panic。这类似于访问切片越界元素等语言基本操作错误引发的 panic。代码审查和测试应该能发现这些缺陷，它们不应出现在生产代码中。这些 panic 起到不依赖其他库的不变量检查作用，因为标准库无法使用 Google 代码库中[支持日志级别的 `log` 包]。

[`reflect`]: https://pkg.go.dev/reflect
[支持日志级别的 `log` 包]: decisions#logging

另一种不常见但适合用 panic 的情形，是把它用作包的内部实现细节，并且在调用链中始终有与之匹配的 recover。解析器等嵌套很深、耦合紧密的内部函数组可以从这种设计中受益，因为在其中逐层传递错误返回值只会徒增复杂性。

这种设计的关键是**绝不允许这些 panic 越过包边界**，它们也不属于包的 API。通常会在顶层延迟执行的函数中通过 `recover`，在公共 API 边界上将传播到此处的 panic 转换为返回的错误。这要求引发和捕获 panic 的代码能够区分自身引发的 panic 与其他来源的 panic。

<div class='goodcode'></div>

```go
type syntaxError struct {
  msg string
}

func parseInt(in string) int {
  n, err := strconv.Atoi(in)
  if err != nil {
    panic(&syntaxError{"not a valid integer"})
  }
}

func Parse(in string) (_ *Node, err error) {
  defer func() {
    if p := recover(); p != nil {
      sErr, ok := p.(*syntaxError)
      if !ok {
        panic(p) // Propagate the panic since it is outside our code's domain.
      }
      err = fmt.Errorf("syntax error: %v", sErr.msg)
    }
  }()
  ... // Parse input calling parseInt internally to parse integers
}
```

> **警告** 采用这种模式的代码必须妥善管理在这些由 defer 管理的区域内运行的代码所用的资源（如关闭、释放或解锁）。
>
> 参阅 [Go 技巧第 81 期《在 API 设计中避免资源泄漏》][Go Tip #81: Avoiding Resource Leaks in API Design]

当编译器无法识别不可达代码时，也会使用 panic，例如调用 `log.Fatal` 这类不会返回的函数时。

<div class='goodcode'></div>

```go
func answer(i int) string {
    switch i {
    case 42:
        return "yup"
    case 54:
        return "base 13, huh"
    default:
        log.Fatalf("Sorry, %d is not the answer.", i)
        panic("unreachable")
    }
}
```

[解析标志之前不要调用 `log` 函数。](https://pkg.go.dev/github.com/golang/glog#pkg-overview)如果必须在包初始化函数（`init` 或 [“must”函数](decisions#must-functions)）中终止程序，可以用 panic 代替致命日志调用。

另请参阅以下资料。

*   语言规范中的[处理 panic](https://go.dev/ref/spec#Handling_panics) 和[运行时 panic](https://go.dev/ref/spec#Run_time_panics)
*   [Defer、Panic 和 Recover](https://go.dev/blog/defer-panic-and-recover)
*   [论 Go 中 panic 的使用与误用](https://eli.thegreenplace.net/2018/on-the-uses-and-misuses-of-panics-in-go/)

[Go Tip #81: Avoiding Resource Leaks in API Design]: https://google.github.io/styleguide/go/index.html#gotip

<a id="documentation"></a>

## 文档

<a id="documentation-conventions"></a>

### 约定

本节补充《风格决策》中的[注释][commentary]一节。

与文档有误或完全没有文档的 Go 代码相比，采用大家熟悉的风格编写文档的代码更易读，也更不容易被误用。可运行[示例][examples]会显示在 Godoc 和 Code Search 中，是解释代码用法的出色方式。

[examples]: decisions#examples

<a id="documentation-conventions-params"></a>

#### 参数和配置

文档无须逐一列出每个参数。这适用于以下各项。

*   函数和方法参数
*   结构体字段
*   设置选项的 API

对于容易出错或不直观的字段和参数，文档要解释它们为什么值得注意。

在下面的代码片段中，突出显示的注释几乎没有给读者增加有用的信息。

<div class='badcode'></div>

```go
// Sprintf formats according to a format specifier and returns the resulting
// string.
//
// format is the format, and data is the interpolation data.
func Sprintf(format string, data ...any) string
```

然而，下面这个片段展示了与上例相似的情景，其中的注释却指出了不易察觉或对读者确有帮助的内容。

<div class='goodcode'></div>

```go
// Sprintf formats according to a format specifier and returns the resulting
// string.
//
// The provided data is used to interpolate the format string. If the data does
// not match the expected format verbs or the amount of data does not satisfy
// the format specification, the function will inline warnings about formatting
// errors into the output string as described by the Format errors section
// above.
func Sprintf(format string, data ...any) string
```

决定文档写什么、写多细时，请考虑可能的读者。维护者、团队新人、外部用户，甚至半年后的你自己，所期待的信息都可能与初写文档时你想到的略有不同。

另请参阅以下资料。

*   [Go 技巧第 41 期《指明函数调用参数》][GoTip #41: Identify Function Call Parameters]
*   [Go 技巧第 51 期《配置模式》][GoTip #51: Patterns for Configuration]

[commentary]: decisions#commentary
[GoTip #41: Identify Function Call Parameters]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #51: Patterns for Configuration]: https://google.github.io/styleguide/go/index.html#gotip

<a id="documentation-conventions-contexts"></a>

#### 上下文

默认约定是，取消上下文参数会中断收到该参数的函数。如果函数可以返回错误，按惯例就会返回 `ctx.Err()`。

无须再重申这一点。

<div class='badcode'></div>

```go
// Run executes the worker's run loop.
//
// The method will process work until the context is cancelled and accordingly
// returns an error.
func (Worker) Run(ctx context.Context) error
```

既然已有此约定，下面的写法更好。

<div class='goodcode'></div>

```go
// Run executes the worker's run loop.
func (Worker) Run(ctx context.Context) error
```

如果上下文行为与惯例不同或不直观，且符合以下任一情况，就应在文档中明确说明。

*   上下文取消时，函数返回 `ctx.Err()` 以外的错误。

    <div class='goodcode'></div>

    ```go
    // Run executes the worker's run loop.
    //
    // If the context is cancelled, Run returns a nil error.
    func (Worker) Run(ctx context.Context) error
    ```

*   函数还有其他可能中断它或影响其生命周期的机制。

    <div class='goodcode'></div>

    ```go
    // Run executes the worker's run loop.
    //
    // Run processes work until the context is cancelled or Stop is called.
    // Context cancellation is handled asynchronously internally: run may return
    // before all work has stopped. The Stop method is synchronous and waits
    // until all operations from the run loop finish. Use Stop for graceful
    // shutdown.
    func (Worker) Run(ctx context.Context) error

    func (Worker) Stop()
    ```

*   函数对上下文的生命周期、派生关系或附带的值有特殊要求。

    <div class='goodcode'></div>

    ```go
    // NewReceiver starts receiving messages sent to the specified queue.
    // The context should not have a deadline.
    func NewReceiver(ctx context.Context) *Receiver

    // Principal returns a human-readable name of the party who made the call.
    // The context must have a value attached to it from security.NewContext.
    func Principal(ctx context.Context) (name string, ok bool)
    ```

    **警告** 设计 API 时，避免向调用者提出这类要求（如上下文不能有截止时间）。上例仅说明无法避免时该如何编写文档，并不提倡这种模式。

<a id="documentation-conventions-concurrency"></a>

#### 并发

Go 用户通常假定概念上的只读操作可以安全地并发执行，无须额外同步。

在下面的 Godoc 中，可以放心删去额外的并发说明。

```go
// Len returns the number of bytes of the unread portion of the buffer;
// b.Len() == len(b.Bytes()).
//
// It is safe to be called concurrently by multiple goroutines.
func (*Buffer) Len() int
```

对于修改状态的操作，用户则不会假定可以安全地并发执行，需要自行考虑同步。

同样，这里的额外并发说明也可以放心删去。

```go
// Grow grows the buffer's capacity.
//
// It is not safe to be called concurrently by multiple goroutines.
func (*Buffer) Grow(n int)
```

如果符合以下任一情况，强烈建议在文档中说明。

*   操作究竟是只读还是会修改状态并不明确。

    <div class='goodcode'></div>

    ```go
    package lrucache

    // Lookup returns the data associated with the key from the cache.
    //
    // This operation is not safe for concurrent use.
    func (*Cache) Lookup(key string) (data []byte, ok bool)
    ```

    为什么？按键查找时如果命中缓存，LRU 缓存内部就会发生变化。并非所有读者都清楚其实现方式。

*   API 提供同步机制。

    <div class='goodcode'></div>

    ```go
    package fortune_go_proto

    // NewFortuneTellerClient returns an *rpc.Client for the FortuneTeller service.
    // It is safe for simultaneous use by multiple goroutines.
    func NewFortuneTellerClient(cc *rpc.ClientConn) *FortuneTellerClient
    ```

    为什么？Stubby 提供了同步机制。

    **注意** 如果 API 是一个类型，且该 API 全面提供同步机制，按惯例只需在类型定义处说明其语义。

*   API 使用用户自行实现接口的类型，而接口的使用方有特定的并发要求。

    <div class='goodcode'></div>

    ```go
    package health

    // A Watcher reports the health of some entity (usually a backend service).
    //
    // Watcher methods are safe for simultaneous use by multiple goroutines.
    type Watcher interface {
        // Watch sends true on the passed-in channel when the Watcher's
        // status has changed.
        Watch(changed chan<- bool) (unwatch func())

        // Health returns nil if the entity being watched is healthy, or a
        // non-nil error explaining why the entity is not healthy.
        Health() error
    }
    ```

    为什么？多个 goroutine 能否安全地使用某个 API，是该 API 契约的一部分。

<a id="documentation-conventions-cleanup"></a>

#### 清理

在文档中说明 API 对显式清理的所有要求。否则，调用者可能无法正确使用 API，导致资源泄漏和其他潜在缺陷。

指出哪些清理工作由调用者负责。

<div class='goodcode'></div>

```go
// NewTicker returns a new Ticker containing a channel that will send the
// current time on the channel after each tick.
//
// Call Stop to release the Ticker's associated resources when done.
func NewTicker(d Duration) *Ticker

func (*Ticker) Stop()
```

如果清理资源的方法可能不够明确，请说明具体做法。

<div class='goodcode'></div>

```go
// Get issues a GET to the specified URL.
//
// When err is nil, resp always contains a non-nil resp.Body.
// Caller should close resp.Body when done reading from it.
//
//    resp, err := http.Get("http://example.com/")
//    if err != nil {
//        // handle error
//    }
//    defer resp.Body.Close()
//    body, err := io.ReadAll(resp.Body)
func (c *Client) Get(url string) (resp *Response, err error)
```

另请参阅以下资料。

*   [Go 技巧第 110 期《不要混用 Exit 和 Defer》][GoTip #110: Don’t Mix Exit With Defer]

[GoTip #110: Don’t Mix Exit With Defer]: https://google.github.io/styleguide/go/index.html#gotip

<a id="documentation-conventions-errors"></a>

#### 错误

在文档中列出函数返回给调用者的重要错误哨兵值或错误类型，让调用者能预先了解哪些情况可以在自己的代码中处理。

<div class='goodcode'></div>

```go
package os

// Read reads up to len(b) bytes from the File and stores them in b. It returns
// the number of bytes read and any error encountered.
//
// At end of file, Read returns 0, io.EOF.
func (*File) Read(b []byte) (n int, err error) {
```

函数返回特定错误类型时，请准确说明该错误是否采用指针接收者。

<div class='goodcode'></div>

```go
package os

type PathError struct {
    Op   string
    Path string
    Err  error
}

// Chdir changes the current working directory to the named directory.
//
// If there is an error, it will be of type *PathError.
func Chdir(dir string) error {
```

记录返回值是否采用指针接收者，有助于调用者使用 [`errors.Is`]、[`errors.As`] 和 [`package cmp`] 正确比较错误，因为非指针值与指针值并不等价。

**注意** `Chdir` 示例中的返回类型写作 `error`，而非 `*PathError`，这是由 [nil 接口值的工作方式](https://go.dev/doc/faq#nil_error)决定的。

如果某种行为适用于包内大多数错误，请在[包文档](decisions#package-comments)中写明整体错误处理约定。

<div class='goodcode'></div>

```go
// Package os provides a platform-independent interface to operating system
// functionality.
//
// Often, more information is available within the error. For example, if a
// call that takes a file name fails, such as Open or Stat, the error will
// include the failing file name when printed and will be of type *PathError,
// which may be unpacked for more information.
package os
```

合理运用这些做法，只需很少的工作就能[给错误补充信息](#error-extra-info)，也有助于调用者避免添加冗余附注。

另请参阅以下资料。

*   [Go 技巧第 106 期《错误命名约定》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 89 期《何时用标准状态码表示错误》](https://google.github.io/styleguide/go/index.html#gotip)

<a id="documentation-preview"></a>

### 预览

Go 提供了[文档服务器](https://pkg.go.dev/golang.org/x/pkgsite/cmd/pkgsite)。建议在代码审查前和审查过程中都预览代码生成的文档，有助于确认 [godoc 格式][godoc formatting]渲染正确。

[godoc formatting]: #godoc-formatting

<a id="godoc-formatting"></a>

### Godoc 格式

[Godoc] 为[设置文档格式][format documentation]提供了一些专门的语法。

*   段落之间必须用空行分隔。

    <div class='goodcode'></div>

    ```go
    // LoadConfig reads a configuration out of the named file.
    //
    // See some/shortlink for config file format details.
    ```

*   测试文件可以包含[可运行示例][runnable examples]，在 godoc 中会附在相应文档之后。

    <div class='goodcode'></div>

    ```go
    func ExampleConfig_WriteTo() {
      cfg := &Config{
        Name: "example",
      }
      if err := cfg.WriteTo(os.Stdout); err != nil {
        log.Exitf("Failed to write config: %s", err)
      }
      // Output:
      // {
      //   "name": "example"
      // }
    }
    ```

*   将行额外缩进两个空格，就能让它们按原样显示。

    <div class='goodcode'></div>

    ```go
    // Update runs the function in an atomic transaction.
    //
    // This is typically used with an anonymous TransactionFunc:
    //
    //   if err := db.Update(func(state *State) { state.Foo = bar }); err != nil {
    //     //...
    //   }
    ```

    不过请注意，很多时候把代码放在可运行示例中比放在注释中更合适。

    利用这种原样显示的格式，可以呈现 godoc 原生不支持的格式，如列表和表格。

    <div class='goodcode'></div>

    ```go
    // LoadConfig reads a configuration out of the named file.
    //
    // LoadConfig treats the following keys in special ways:
    //   "import" will make this configuration inherit from the named file.
    //   "env" if present will be populated with the system environment.
    ```

*   如果单独一行以大写字母开头，除圆括号和逗号外不含其他标点，后面还跟着另一段文字，就会显示为标题。

    <div class='goodcode'></div>

    ```go
    // The following line is formatted as a heading.
    //
    // Using headings
    //
    // Headings come with autogenerated anchor tags for easy linking.
    ```

[Godoc]: https://pkg.go.dev/
[format documentation]: https://go.dev/doc/comment
[runnable examples]: decisions#examples

<a id="signal-boost"></a>

### 突出容易忽略的细节

有时一行代码看起来像常见写法，实际却有区别。很典型的例子是检查 `err == nil`（因为 `err != nil` 常见得多）。以下两个条件检查就很难区分。

<div class='goodcode'></div>

```go
if err := doSomething(); err != nil {
    // ...
}
```

<div class='badcode'></div>

```go
if err := doSomething(); err == nil {
    // ...
}
```

可以添加注释来“突出”条件。

<div class='goodcode'></div>

```go
if err := doSomething(); err == nil { // if NO error
    // ...
}
```

注释能提醒读者注意条件的不同之处。

<a id="vardecls"></a>

## 变量声明

<a id="vardeclinitialization"></a>

### 初始化

为保持一致，使用非零值初始化新变量时优先用 `:=`，少用 `var`。

<div class='goodcode'></div>

```go
i := 42
```

<div class='badcode'></div>

```go
var i = 42
```

<a id="vardeclzero"></a>

### 以零值声明变量

以下声明使用了[零值][zero value]。

<div class='goodcode'></div>

```go
var (
    coords Point
    magic  [4]byte
    primes []int
)
```

[zero value]: https://golang.org/ref/spec#The_zero_value

若想表达一个**已经准备好供稍后使用**的空值，应使用零值声明变量。用复合字面量显式初始化可能显得笨重。

<div class='badcode'></div>

```go
var (
    coords = Point{X: 0, Y: 0}
    magic  = [4]byte{0, 0, 0, 0}
    primes = []int(nil)
)
```

零值声明的一种常见用途是在反序列化时用变量接收输出。

<div class='goodcode'></div>

```go
var coords Point
if err := json.Unmarshal(data, &coords); err != nil {
```

需要指针类型的变量时，也可以用以下形式使用零值。

<div class='goodcode'></div>

```go
msg := new(pb.Bar) // or "&pb.Bar{}"
if err := proto.Unmarshal(data, msg); err != nil {
```

如果结构体需要锁或其他[不得复制](decisions#copying)的字段，可以把该字段设为值类型，利用零值初始化。这样一来，包含它的类型就必须通过指针传递，不能传值。该类型的方法必须使用指针接收者。

<div class='goodcode'></div>

```go
type Counter struct {
    // This field does not have to be "*sync.Mutex". However,
    // users must now pass *Counter objects between themselves, not Counter.
    mu   sync.Mutex
    data map[string]int64
}

// Note this must be a pointer receiver to prevent copying.
func (c *Counter) IncrementBy(name string, n int64)
```

结构体和数组等复合类型的局部变量即使含有这种不可复制的字段，也可以使用值类型。不过，如果函数要返回该复合值，或者每次访问最终都需要取地址，最好一开始就把变量声明为指针类型。同样，protobuf 消息也应声明为指针类型。

<div class='goodcode'></div>

```go
func NewCounter(name string) *Counter {
    c := new(Counter) // "&Counter{}" is also fine.
    registerCounter(name, c)
    return c
}

var msg = new(pb.Bar) // or "&pb.Bar{}".
```

这是因为 `*pb.Something` 满足 [`proto.Message`] 接口，而 `pb.Something` 不满足。

<div class='badcode'></div>

```go
func NewCounter(name string) *Counter {
    var c Counter
    registerCounter(name, &c)
    return &c
}

var msg = pb.Bar{}
```

[`proto.Message`]: https://pkg.go.dev/google.golang.org/protobuf/proto#Message

> **重要** 映射类型在修改前必须显式初始化。不过，读取零值映射完全没有问题。
>
> 对于映射和切片类型，如果代码对性能特别敏感，且事先知道大小，参阅[大小提示](#vardeclsize)一节。

<a id="vardeclcomposite"></a>

### 复合字面量

以下是使用[复合字面量][composite literal]的声明。

<div class='goodcode'></div>

```go
var (
    coords   = Point{X: x, Y: y}
    magic    = [4]byte{'I', 'W', 'A', 'D'}
    primes   = []int{2, 3, 5, 7, 11}
    captains = map[string]string{"Kirk": "James Tiberius", "Picard": "Jean-Luc"}
)
```

已知初始元素或成员时，应使用复合字面量声明值。

相较于[零值初始化](#vardeclzero)，使用复合字面量声明空值或没有成员的值可能在视觉上显得杂乱。

如果需要指向零值的指针，有两种选择，空复合字面量和 `new`。两者都可以，但 `new` 关键字能提醒读者，如果需要非零值，复合字面量就不适用了。

<div class='goodcode'></div>

```go
var (
  buf = new(bytes.Buffer) // non-empty Buffers are initialized with constructors.
  msg = new(pb.Message) // non-empty proto messages are initialized with builders or by setting fields one by one.
)
```

[composite literal]: https://golang.org/ref/spec#Composite_literals

<a id="vardeclsize"></a>

### 大小提示

以下声明利用大小提示预先分配容量。

<div class='goodcode'></div>

```go
var (
    // Preferred buffer size for target filesystem: st_blksize.
    buf = make([]byte, 131072)
    // Typically process up to 8-10 elements per run (16 is a safe assumption).
    q = make([]Node, 0, 16)
    // Each shard processes shardSize (typically 32000+) elements.
    seen = make(map[string]bool, shardSize)
)
```

在编写对性能敏感且高效利用资源的代码时，**结合对代码及其集成情况的实测分析**，给出大小提示和预分配都是重要步骤。

大多数代码无须大小提示或预分配，可让运行时按需扩展切片或映射。如果已知最终大小（如在映射和切片间转换），可以预分配，但这不是可读性要求。规模小时，可能不值得为此增添代码。

**警告** 预分配超过实际需求的内存可能在整个机群中造成内存浪费，甚至损害性能。拿不准时，参阅 [Go 技巧第 3 期《Go 代码基准测试》][GoTip #3: Benchmarking Go Code]，默认采用[零值初始化](#vardeclzero)或[复合字面量声明](#vardeclcomposite)。

[GoTip #3: Benchmarking Go Code]: https://google.github.io/styleguide/go/index.html#gotip

<a id="decl-chan"></a>

### 通道方向

尽可能指定[通道方向][channel direction]。

<div class='goodcode'></div>

```go
// sum computes the sum of all of the values. It reads from the channel until
// the channel is closed.
func sum(values <-chan int) int {
    // ...
}
```

这样可以避免在未指定方向时容易犯的疏忽性编程错误。

<div class='badcode'></div>

```go
func sum(values chan int) (out int) {
    for v := range values {
        out += v
    }
    // values must already be closed for this code to be reachable, which means
    // a second close triggers a panic.
    close(values)
}
```

指定方向后，编译器就能发现这类简单错误。这也有助于通过类型传达一定的所有权信息。

另见 Bryan Mills 的演讲《重新思考经典并发模式》（[幻灯片][rethinking-concurrency-slides]、[视频][rethinking-concurrency-video]）。

[rethinking-concurrency-slides]: https://drive.google.com/file/d/1nPdvhB0PutEJzdCq5ms6UI58dp50fcAN/view?usp=sharing
[rethinking-concurrency-video]: https://www.youtube.com/watch?v=5zXAHh5tJqQ
[channel direction]: https://go.dev/ref/spec#Channel_types

<a id="funcargs"></a>

## 函数参数列表

不要让函数签名过长。参数越多，单个参数的作用越不明确，相邻的同类型参数也越容易混淆。参数多的函数不易记住，调用处的代码也更难读。

设计 API 时，如果一个配置选项很多的函数的签名越来越复杂，考虑将它拆成几个更简单的函数。必要时它们可以共用一个（未导出的）实现。

如果函数需要许多输入，考虑把部分参数放入[选项结构体][option struct]，或者采用更高级的[可变参数选项][variadic options]技巧。选择策略时，首先考虑各种预期用法下函数调用的写法。

以下建议主要适用于导出的 API，它们的要求比未导出的 API 更高。在你的场景中可能无须使用这些技巧。请自行判断，权衡[清晰性][clarity]和[尽量少用复杂机制][least mechanism]两条原则。

另见 [Go 技巧第 24 期《使用适合具体场景的构造方式》](https://google.github.io/styleguide/go/index.html#gotip)

[option struct]: #option-structure
[variadic options]: #variadic-options
[clarity]: guide#clarity
[least mechanism]: guide#least-mechanism

<a id="option-structure"></a>

### 选项结构体

选项结构体将函数或方法的部分或全部参数集中在一个结构体类型中，再作为最后一个参数传给函数或方法。（只有在导出函数中使用时，才应导出该结构体。）

使用选项结构体有多种好处。

*   结构体字面量同时列出每个参数的字段名和值，一目了然，也不易弄反。
*   可以省去无关或取“默认值”的字段。
*   调用者可以共用选项结构体，并为它编写辅助函数。
*   结构体比函数参数更便于逐字段编写清晰的文档。
*   选项结构体可以随时间扩展，不影响调用处的代码。

下面是一个可以改进的函数示例。

<div class='badcode'></div>

```go
func EnableReplication(ctx context.Context, config *replicator.Config, primaryRegions, readonlyRegions []string, replicateExisting, overwritePolicies bool, replicationInterval time.Duration, copyWorkers int, healthWatcher health.Watcher) {
    // ...
}
```

上面的函数可以用选项结构体改写如下。

<div class='goodcode'></div>

```go
type ReplicationOptions struct {
    Config              *replicator.Config
    PrimaryRegions      []string
    ReadonlyRegions     []string
    ReplicateExisting   bool
    OverwritePolicies   bool
    ReplicationInterval time.Duration
    CopyWorkers         int
    HealthWatcher       health.Watcher
}

func EnableReplication(ctx context.Context, opts ReplicationOptions) {
    // ...
}
```

这样就可以在另一个包中按以下方式调用函数。

<div class='goodcode'></div>

```go
func foo(ctx context.Context) {
    // Complex call:
    storage.EnableReplication(ctx, storage.ReplicationOptions{
        Config:              config,
        PrimaryRegions:      []string{"us-east1", "us-central2", "us-west3"},
        ReadonlyRegions:     []string{"us-east5", "us-central6"},
        OverwritePolicies:   true,
        ReplicationInterval: 1 * time.Hour,
        CopyWorkers:         100,
        HealthWatcher:       watcher,
    })

    // Simple call:
    storage.EnableReplication(ctx, storage.ReplicationOptions{
        Config:         config,
        PrimaryRegions: []string{"us-east1", "us-central2", "us-west3"},
    })
}
```

**注意** [选项结构体中绝不能包含上下文](decisions#contexts)。

符合以下部分情况时，通常优先考虑这种方式。

*   所有调用者都需要指定一个或多个选项。
*   大量调用者需要提供许多选项。
*   用户会调用的多个函数共用这些选项。

<a id="variadic-options"></a>

### 可变参数选项

采用可变参数选项时，创建一些导出函数来返回闭包，将这些闭包传给目标函数的[可变参数（`...`）]。导出函数接受选项的值（如有）作为参数，返回的闭包接受可变引用（通常是结构体指针），并根据输入更新它所引用的内容。

[可变参数（`...`）]: https://golang.org/ref/spec#Passing_arguments_to_..._parameters

使用可变参数选项有多种好处。

*   无须配置时，选项在调用处不占任何空间。
*   选项仍然是值，因此调用者可以共用选项，为其编写辅助函数，或逐项收集。
*   选项可以接受多个参数（如 `cartesian.Translate(dx, dy int) TransformOption`）。
*   选项函数可以返回具名类型，让 godoc 把相关选项归在一起。
*   包可以允许或阻止第三方包定义自己的选项。

**注意** 使用可变参数选项需要添加相当多的代码（见下例），因此只有在收益超过开销时才应使用。

下面是一个可以改进的函数示例。

<div class='badcode'></div>

```go
func EnableReplication(ctx context.Context, config *placer.Config, primaryCells, readonlyCells []string, replicateExisting, overwritePolicies bool, replicationInterval time.Duration, copyWorkers int, healthWatcher health.Watcher) {
  ...
}
```

上例可以用可变参数选项改写如下。

<div class='goodcode'></div>

```go
type replicationOptions struct {
    readonlyCells       []string
    replicateExisting   bool
    overwritePolicies   bool
    replicationInterval time.Duration
    copyWorkers         int
    healthWatcher       health.Watcher
}

// A ReplicationOption configures EnableReplication.
type ReplicationOption func(*replicationOptions)

// ReadonlyCells adds additional cells that should additionally
// contain read-only replicas of the data.
//
// Passing this option multiple times will add additional
// read-only cells.
//
// Default: none
func ReadonlyCells(cells ...string) ReplicationOption {
    return func(opts *replicationOptions) {
        opts.readonlyCells = append(opts.readonlyCells, cells...)
    }
}

// ReplicateExisting controls whether files that already exist in the
// primary cells will be replicated.  Otherwise, only newly-added
// files will be candidates for replication.
//
// Passing this option again will overwrite earlier values.
//
// Default: false
func ReplicateExisting(enabled bool) ReplicationOption {
    return func(opts *replicationOptions) {
        opts.replicateExisting = enabled
    }
}

// ... other options ...

// DefaultReplicationOptions control the default values before
// applying options passed to EnableReplication.
var DefaultReplicationOptions = []ReplicationOption{
    OverwritePolicies(true),
    ReplicationInterval(12 * time.Hour),
    CopyWorkers(10),
}

func EnableReplication(ctx context.Context, config *placer.Config, primaryCells []string, opts ...ReplicationOption) {
    var options replicationOptions
    for _, opt := range DefaultReplicationOptions {
        opt(&options)
    }
    for _, opt := range opts {
        opt(&options)
    }
}
```

这样就可以在另一个包中按以下方式调用函数。

<div class='goodcode'></div>

```go
func foo(ctx context.Context) {
    // Complex call:
    storage.EnableReplication(ctx, config, []string{"po", "is", "ea"},
        storage.ReadonlyCells("ix", "gg"),
        storage.OverwritePolicies(true),
        storage.ReplicationInterval(1*time.Hour),
        storage.CopyWorkers(100),
        storage.HealthWatcher(watcher),
    )

    // Simple call:
    storage.EnableReplication(ctx, config, []string{"po", "is", "ea"})
}
```

符合以下多项情况时，优先考虑这种方式。

*   大多数调用者无须指定任何选项。
*   大多数选项很少使用。
*   选项数量很多。
*   选项需要参数。
*   选项可能失败或设置有误（此时选项函数返回 `error`）。
*   选项需要大量文档，很难放进结构体。
*   用户或其他包可以提供自定义选项。

这种风格的选项应接受参数，避免用选项是否出现来表示其值，否则动态组合参数会困难得多。例如，开关设置应接受布尔值（如 `rpc.FailFast(enable bool)` 优于 `rpc.EnableFailFast()`）。枚举选项应接受枚举常量（如 `log.Format(log.Capacitor)` 优于 `log.CapacitorFormat()`）。另一种写法会给需要通过程序选择传入哪些选项的用户增添很大困难。他们被迫改变参数的实际组合，无法只修改传给选项的实参。不要假设所有用户在编写代码时就知道完整的选项集合。

通常应按顺序处理选项。如果发生冲突，或某个不可累加的选项被多次传入，应以最后一个参数为准。

在这种模式中，选项函数的参数类型通常不导出，以限制选项只能在包内定义。这是很好的默认做法，不过有时也适合允许其他包定义选项。

如需深入了解这些选项的用法，请参阅 [Rob Pike 的原始博客文章][Rob Pike's original blog post]和 [Dave Cheney 的演讲][Dave Cheney's talk]。

[Rob Pike's original blog post]: http://commandcenter.blogspot.com/2014/01/self-referential-functions-and-design.html
[Dave Cheney's talk]: https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis

<a id="complex-clis"></a>

## 复杂命令行界面

一些程序希望为用户提供功能丰富、包含子命令的命令行界面。例如，`kubectl create`、`kubectl run` 等众多子命令都由 `kubectl` 程序提供。实现这类界面的常用库至少有以下几种。

如果没有特别偏好或其他方面条件相当，建议使用 [subcommands]，因为它最简单，也容易正确使用。不过，如果需要它没有提供的功能，请另选其他方案。

*   **[cobra]**

    *   标志约定为 getopt
    *   在 Google 代码库以外很常见。
    *   额外功能很多。
    *   使用时有一些陷阱（见下文）。

*   **[subcommands]**

    *   标志约定为 Go
    *   简单，容易正确使用。
    *   无须额外功能时推荐使用。

**警告** cobra 的命令函数应使用 `cmd.Context()` 获取上下文，不要用 `context.Background` 自行创建根上下文。使用 subcommands 包的代码已经通过函数参数收到正确的上下文。

并不要求把每个子命令放在单独的包里，而且往往没有必要。和其他 Go 代码库一样，考虑如何划分包的边界即可。如果代码既能用作库又能用作二进制程序，通常最好将 CLI 代码和库分开，让 CLI 成为库的一个普通客户端。（这一点并不限于包含子命令的 CLI，只是这类场景中经常遇到这个问题，所以在这里提及。）

[subcommands]: https://pkg.go.dev/github.com/google/subcommands
[cobra]: https://pkg.go.dev/github.com/spf13/cobra

<a id="tests"></a>

## 测试

<a id="test-functions"></a>

### 把测试交给 `Test` 函数

<!-- Note to maintainers: This section overlaps with decisions#assert and
decisions#mark-test-helpers. The point is not to repeat information, but
to have one place that summarizes the distinction that newcomers to the
language often wonder about. -->

Go 区分“测试辅助函数”和“断言辅助函数”。

*   **测试辅助函数**负责准备或清理工作。其中发生的所有失败都应源于环境，与被测代码无关。例如，机器上没有可用端口，导致测试数据库无法启动。对于这类函数，通常适合调用 `t.Helper` 来[将其标记为测试辅助函数][mark them as a test helper]。详情见[测试辅助函数中的错误处理][error handling in test helpers]。

*   **断言辅助函数**检查系统是否正确，如果某项预期未满足，就让测试失败。断言辅助函数[不被视为 Go 的惯用做法][not considered idiomatic]。

测试的目的是报告被测代码在什么条件下通过或失败。让测试失败的理想位置是 `Test` 函数本身，这能保证[失败消息][failure messages]和测试逻辑都清晰明了。

[mark them as a test helper]: decisions#mark-test-helpers
[error handling in test helpers]: #test-helper-error-handling
[not considered idiomatic]: decisions#assert
[failure messages]: decisions#useful-test-failures

随着测试代码增多，可能需要将部分功能提取到单独的函数中。常规软件工程原则仍然适用，因为*测试代码也是代码*。如果这些功能不与测试框架交互，所有常规规则都适用。但当公共代码与框架交互时，必须留意一些常见陷阱，以免失败消息缺乏信息、测试难以维护。

如果许多独立的测试用例需要相同的验证逻辑，请采用以下方式之一组织测试，避免使用断言辅助函数或复杂的验证函数。

*   直接在 `Test` 函数中写出逻辑（包括验证和报告失败），即便存在重复。简单情况下这种做法效果最好。
*   如果输入相似，考虑把它们合并成一个[表驱动测试][table-driven test]，逻辑仍然直接写在循环中。这样既有助于避免重复，又能把验证和失败处理保留在 `Test` 中。
*   如果多个调用者需要同一个验证函数，但不适合用表驱动测试（通常因为输入不够简单，或验证是某个操作序列中的一环），请让验证函数返回一个值（通常是 `error`），避免让它接受 `testing.T` 参数并用该参数令测试失败。通过 `Test` 内的逻辑决定测试是否失败，并提供[有用的测试失败信息][useful test failures]。也可以创建测试辅助函数，提取准备工作中重复的样板代码。

最后一点所述的设计保持了正交性。例如，[`cmp` 包]的设计目的是比较值（并生成差异），无须负责让测试失败。因此它无须知道比较发生的上下文，调用者可以提供这些信息。如果公共测试代码能为你的数据类型提供 `cmp.Transformer`，往往就是最简单的设计。对于其他验证，可以考虑返回 `error` 值。

<div class='goodcode'></div>

```go
// polygonCmp returns a cmp.Option that equates s2 geometry objects up to
// some small floating-point error.
func polygonCmp() cmp.Option {
    return cmp.Options{
        cmp.Transformer("polygon", func(p *s2.Polygon) []*s2.Loop { return p.Loops() }),
        cmp.Transformer("loop", func(l *s2.Loop) []s2.Point { return l.Vertices() }),
        cmpopts.EquateApprox(0.00000001, 0),
        cmpopts.EquateEmpty(),
    }
}

func TestFenceposts(t *testing.T) {
    // This is a test for a fictional function, Fenceposts, which draws a fence
    // around some Place object. The details are not important, except that
    // the result is some object that has s2 geometry (github.com/golang/geo/s2)
    got := Fencepost(tomsDiner, 1*meter)
    if diff := cmp.Diff(want, got, polygonCmp()); diff != "" {
        t.Errorf("Fencepost(tomsDiner, 1m) returned unexpected diff (-want+got):\n%v", diff)
    }
}

func FuzzFencepost(f *testing.F) {
    // Fuzz test (https://go.dev/doc/fuzz) for the same.

    f.Add(tomsDiner, 1*meter)
    f.Add(school, 3*meter)

    f.Fuzz(func(t *testing.T, geo Place, padding Length) {
        got := Fencepost(geo, padding)
        // Simple reference implementation: not used in prod, but easy to
        // reason about and therefore useful to check against in random tests.
        reference := slowFencepost(geo, padding)

        // In the fuzz test, inputs and outputs can be large so don't
        // bother with printing a diff. cmp.Equal is enough.
        if !cmp.Equal(got, reference, polygonCmp()) {
            t.Errorf("Fencepost returned wrong placement")
        }
    })
}
```

`polygonCmp` 函数不关心自己如何被调用，既不要求具体的输入类型，也不规定两个对象不匹配时该怎么做。因此，更多调用者可以使用它。

**注意** 测试辅助函数与普通库代码有相似之处。除极少数情况外，库代码通常[不应引发 panic][not panic]。由测试调用的代码也不应终止测试，除非[继续执行已无意义][no point in proceeding]。

[table-driven test]: decisions#table-driven-tests
[useful test failures]: decisions#useful-test-failures
[`cmp` 包]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[not panic]: decisions#dont-panic
[no point in proceeding]: #t-fatal

<a id="test-validation-apis"></a>

### 设计可扩展的验证 API

风格指南中关于测试的建议大多讨论如何测试你自己的代码。本节介绍如何提供工具，让其他人能测试他们编写的代码，确保符合你的库的要求。

<a id="test-validation-apis-what"></a>

#### 验收测试

这种测试称为[验收测试][acceptance testing]。它的前提是使用测试的人不了解测试内部的每个细节，只需将输入交给测试工具，由后者完成工作。可以将其视为[控制反转][inversion of control]的一种形式。

在典型的 Go 测试中，测试函数控制程序流程。[不使用断言](decisions#assert)和[测试函数](#test-functions)两节都鼓励保留这一做法。本节说明如何以符合 Go 风格的方式为这类测试提供支持。

在深入介绍具体做法之前，先看一个摘自 [`io/fs`] 的例子。

```go
type FS interface {
    Open(name string) (File, error)
}
```

虽然 `fs.FS` 已有一些广为人知的实现，Go 开发者有时仍需自行编写实现。为帮助验证用户实现的 `fs.FS` 是否正确，[`testing/fstest`] 提供了名为 [`fstest.TestFS`] 的通用测试工具。这个 API 把待测实现当作黑盒，确保它遵守 `io/fs` 契约中最基本的部分。

[acceptance testing]: https://en.wikipedia.org/wiki/Acceptance_testing
[inversion of control]: https://en.wikipedia.org/wiki/Inversion_of_control
[`io/fs`]: https://pkg.go.dev/io/fs
[`testing/fstest`]: https://pkg.go.dev/testing/fstest
[`fstest.TestFS`]: https://pkg.go.dev/testing/fstest#TestFS

<a id="test-validation-apis-writing"></a>

#### 编写验收测试

了解验收测试是什么、为什么要用它之后，来看看如何为模拟国际象棋对局的 `package chess` 编写验收测试。`chess` 的用户需要实现 `chess.Player` 接口，这些实现正是主要的验证对象。验收测试只关心棋手实现的走法是否合法，不评价棋走得是否高明。

1.  为验证行为创建新包，[按惯例命名](#naming-doubles-helper-package)时在包名后加上 `test`（如 `chesstest`）。

1.  创建执行验证的函数，将被测实现作为参数传入并实际调用它。

    ```go
    // ExercisePlayer tests a Player implementation in a single turn on a board.
    // The board itself is spot checked for sensibility and correctness.
    //
    // It returns a nil error if the player makes a correct move in the context
    // of the provided board. Otherwise ExercisePlayer returns one of this
    // package's errors to indicate how and why the player failed the
    // validation.
    func ExercisePlayer(b *chess.Board, p chess.Player) error
    ```

    测试应指出哪些不变量遭到了破坏，以及如何被破坏。设计时可以在两种失败报告方式中选择。

    *   **快速失败** 一旦实现违反某个不变量，立即返回错误。

        这是最简单的做法，适合预计能快速执行的验收测试。这里很容易使用简单的错误[哨兵值][sentinels]和[自定义类型][custom types]，从而也便于测试验收测试本身。

        ```go
        for color, army := range b.Armies {
            // The king should never leave the board, because the game ends at
            // checkmate.
            if army.King == nil {
                return &MissingPieceError{Color: color, Piece: chess.King}
            }
        }
        ```

    *   **汇总所有失败** 收集所有失败，并全部报告。

        这种方式与[继续执行](decisions#keep-going)准则的思路相似，如果预计验收测试执行较慢，可能更合适。

        如何汇总失败，应取决于是否希望用户或自己能逐个检查失败（例如为了测试验收测试本身）。下面演示如何使用能[汇总错误][aggregates errors]的[自定义错误类型][custom types]。

        ```go
        var badMoves []error

        move := p.Move()
        if putsOwnKingIntoCheck(b, move) {
            badMoves = append(badMoves, PutsSelfIntoCheckError{Move: move})
        }

        if len(badMoves) > 0 {
            return SimulationError{BadMoves: badMoves}
        }
        return nil
        ```

验收测试应遵守[继续执行](decisions#keep-going)准则，除非检测到被测系统违反了不变量，否则不要调用 `t.Fatal`。

例如，照常将 `t.Fatal` 留给[准备工作失败](#test-helper-error-handling)等异常情况。

```go
func ExerciseGame(t *testing.T, cfg *Config, p chess.Player) error {
    t.Helper()

    if cfg.Simulation == Modem {
        conn, err := modempool.Allocate()
        if err != nil {
            t.Fatalf("No modem for the opponent could be provisioned: %v", err)
        }
        t.Cleanup(func() { modempool.Return(conn) })
    }
    // Run acceptance test (a whole game).
}
```

这种技巧可以帮助你创建简洁、标准的验证方式。但不要试图用它来绕过[关于断言的准则](decisions#assert)。

最终用户看到的成品应具有类似以下的形式。

<div class='goodcode'></div>

```go
package deepblue_test

import (
    "chesstest"
    "deepblue"
)

func TestAcceptance(t *testing.T) {
    player := deepblue.New()
    err := chesstest.ExerciseGame(t, chesstest.SimpleGame, player)
    if err != nil {
        t.Errorf("Deep Blue player failed acceptance test: %v", err)
    }
}
```

[sentinels]: https://google.github.io/styleguide/go/index.html#gotip
[custom types]: https://google.github.io/styleguide/go/index.html#gotip
[aggregates errors]: https://google.github.io/styleguide/go/index.html#gotip

<a id="use-real-transports"></a>

### 使用真实的传输层

测试组件集成时，尤其是组件间以 HTTP 或 RPC 作为底层传输机制时，优先使用真实的底层传输机制连接测试版后端。

例如，假设待测代码（有时称为“被测系统”，简称 SUT）与实现[长时间运行的操作][long running operations] API 的后端交互。测试 SUT 时，使用真实的 [OperationsClient]，连接到 [OperationsServer] 的[测试替身](https://abseil.io/resources/swe-book/html/ch13.html#basic_concepts)（如模拟对象、桩或假实现）。

[test double]: https://abseil.io/resources/swe-book/html/ch13.html#basic_concepts
[long running operations]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning
[OperationsClient]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning#OperationsClient
[OperationsServer]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning#OperationsServer

推荐这种做法，原因是手工实现客户端并准确模拟其行为十分复杂。将生产客户端与测试专用服务器搭配使用，可以确保测试尽可能多地运行真实代码。

**提示** 尽可能使用被测服务的作者提供的测试库。

<a id="t-fatal"></a>

### `t.Error` 与 `t.Fatal`

如[风格决策](decisions#keep-going)所述，测试通常不应在遇到第一个问题时就中止。

不过，有些情况要求测试停止。如果某项准备工作失败，以致无法运行其余测试，适合调用 `t.Fatal`，尤其是在[测试准备辅助函数][test setup helpers]中。对于表驱动测试，如果在进入测试循环前为整个测试函数做准备时发生失败，适合用 `t.Fatal`。如果失败只影响测试表中的某一项，并且该项无法继续执行，应按以下方式报告。

*   如果没有使用 `t.Run` 子测试，调用 `t.Error`，再用 `continue` 语句进入表中的下一项。
*   如果使用了子测试且处于 `t.Run` 调用内部，使用 `t.Fatal` 结束当前子测试，让测试用例可以继续下一个子测试。

**警告** 调用 `t.Fatal` 等函数并非总是安全的。[详见下文](#t-fatal-goroutine)。

[test setup helpers]: #test-helper-error-handling

<a id="test-helper-error-handling"></a>

### 测试辅助函数中的错误处理

**注意** 本节所说的[测试辅助函数][test helpers]采用 Go 中的含义，指执行测试准备和清理工作的函数，不包括通用断言工具。更多讨论见[测试函数](#test-functions)一节。

[test helpers]: decisions#mark-test-helpers

测试辅助函数执行的操作有时会失败。例如，创建含有文件的目录涉及 I/O，可能失败。辅助函数失败往往意味着准备工作的某个前提未满足，测试无法继续。此时，优先在辅助函数中调用某个 `Fatal` 函数。

<div class='goodcode'></div>

```go
func mustAddGameAssets(t *testing.T, dir string) {
    t.Helper()
    if err := os.WriteFile(path.Join(dir, "pak0.pak"), pak0, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak0 asset: %v", err)
    }
    if err := os.WriteFile(path.Join(dir, "pak1.pak"), pak1, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak1 asset: %v", err)
    }
}
```

相比辅助函数把错误返回给测试本身的写法，这样能让调用方更简洁。

<div class='badcode'></div>

```go
func addGameAssets(t *testing.T, dir string) error {
    t.Helper()
    if err := os.WriteFile(path.Join(d, "pak0.pak"), pak0, 0644); err != nil {
        return err
    }
    if err := os.WriteFile(path.Join(d, "pak1.pak"), pak1, 0644); err != nil {
        return err
    }
    return nil
}
```

**警告** 调用 `t.Fatal` 等函数并非总是安全的。参阅[详细说明](#t-fatal-goroutine)。

失败消息应描述发生了什么。由于你可能在给许多用户提供测试 API，这一点非常重要，尤其是当辅助函数中可能出错的步骤越来越多时。测试失败后，用户应当知道哪里出了问题以及原因。

**提示** Go 1.14 引入了 [`t.Cleanup`] 函数，可以用它注册在测试完成时运行的清理函数。它也适用于测试辅助函数。关于简化测试辅助函数的建议，见 [Go 技巧第 4 期《测试清理》](https://google.github.io/styleguide/go/index.html#gotip)。

下面这段代码来自一个虚构的 `paint_test.go` 文件，演示了 `(*testing.T).Helper` 如何影响 Go 测试中的失败报告。

```go
package paint_test

import (
    "fmt"
    "testing"
)

func paint(color string) error {
    return fmt.Errorf("no %q paint today", color)
}

func badSetup(t *testing.T) {
    // This should call t.Helper, but doesn't.
    if err := paint("taupe"); err != nil {
        t.Fatalf("Could not paint the house under test: %v", err) // line 15
    }
}

func goodSetup(t *testing.T) {
    t.Helper()
    if err := paint("lilac"); err != nil {
        t.Fatalf("Could not paint the house under test: %v", err)
    }
}

func TestBad(t *testing.T) {
    badSetup(t)
    // ...
}

func TestGood(t *testing.T) {
    goodSetup(t) // line 32
    // ...
}
```

以下是运行输出示例。注意突出显示的文本及其区别。

```text
=== RUN   TestBad
    paint_test.go:15: Could not paint the house under test: no "taupe" paint today
--- FAIL: TestBad (0.00s)
=== RUN   TestGood
    paint_test.go:32: Could not paint the house under test: no "lilac" paint today
--- FAIL: TestGood (0.00s)
FAIL
```

带有 `paint_test.go:15` 的错误指向准备函数 `badSetup` 中发生失败的行。

`t.Fatalf("Could not paint the house under test: %v", err)`

而 `paint_test.go:32` 指向测试 `TestGood` 中发生失败的行。

`goodSetup(t)`

在以下情况下，正确使用 `(*testing.T).Helper` 能更准确地标明失败位置。

*   辅助函数越来越长
*   辅助函数调用其他辅助函数
*   测试函数中越来越频繁地使用辅助函数

**提示** 如果辅助函数调用 `(*testing.T).Error` 或 `(*testing.T).Fatal`，请在格式字符串中提供上下文，帮助判断出了什么问题以及原因。

**提示** 如果辅助函数的所有操作都不可能导致测试失败，就无须调用 `t.Helper`。从函数参数列表中移除 `t`，简化签名。

[`t.Cleanup`]: https://pkg.go.dev/testing#T.Cleanup

<a id="t-fatal-goroutine"></a>

### 不要在其他 goroutine 中调用 `t.Fatal`

如 [testing 包文档](https://pkg.go.dev/testing#T)所述，在运行 Test 函数（或子测试）的 goroutine 以外的任何 goroutine 中调用 `t.FailNow`、`t.Fatal` 等函数都是错误的。如果测试启动了新的 goroutine，就不得在这些 goroutine 内调用这些函数。

[测试辅助函数](#test-functions)通常不会在新的 goroutine 中报告失败，因此使用 `t.Fatal` 没有问题。拿不准时，改为调用 `t.Error` 后返回。

<div class='goodcode'></div>

```go
func TestRevEngine(t *testing.T) {
    engine, err := Start()
    if err != nil {
        t.Fatalf("Engine failed to start: %v", err)
    }

    num := 11
    var wg sync.WaitGroup
    wg.Add(num)
    for i := 0; i < num; i++ {
        go func() {
            defer wg.Done()
            if err := engine.Vroom(); err != nil {
                // This cannot be t.Fatalf.
                t.Errorf("No vroom left on engine: %v", err)
                return
            }
            if rpm := engine.Tachometer(); rpm > 1e6 {
                t.Errorf("Inconceivable engine rate: %d", rpm)
            }
        }()
    }
    wg.Wait()

    if seen := engine.NumVrooms(); seen != num {
        t.Errorf("engine.NumVrooms() = %d, want %d", seen, num)
    }
}
```

给测试或子测试添加 `t.Parallel` 不会影响调用 `t.Fatal` 的安全性。

如果所有 `testing` API 调用都在[测试函数](#test-functions)内，通常很容易发现错误用法，因为 `go` 关键字一目了然。到处传递 `testing.T` 参数会让这类用法更难追踪。传递这些参数通常是为了引入测试辅助函数，而辅助函数不应依赖被测系统。因此，如果测试辅助函数[报告致命测试失败](#test-helper-error-handling)，它可以且应该在测试所在的 goroutine 中报告。

<a id="t-field-names"></a>

### 在结构体字面量中使用字段名

<a id="t-field-labels"></a>

在表驱动测试中，初始化测试用例的结构体字面量时优先写出字段名。当测试用例占据很多行（如超过 20 至 30 行）、相邻字段类型相同，或希望省去取零值的字段时，这样做很有帮助。例如下文所示。

<div class='goodcode'></div>

```go
func TestStrJoin(t *testing.T) {
    tests := []struct {
        slice     []string
        separator string
        skipEmpty bool
        want      string
    }{
        {
            slice:     []string{"a", "b", ""},
            separator: ",",
            want:      "a,b,",
        },
        {
            slice:     []string{"a", "b", ""},
            separator: ",",
            skipEmpty: true,
            want:      "a,b",
        },
        // ...
    }
    // ...
}
```

<a id="t-common-setup-scope"></a>

### 将准备代码的作用范围限制在具体测试内

应尽可能让资源和依赖项的准备工作仅作用于需要它们的测试用例。例如，假设有以下准备函数。

```go
// mustLoadDataSet loads a data set for the tests.
//
// This example is very simple and easy to read. Often realistic setup is more
// complex, error-prone, and potentially slow.
func mustLoadDataset(t *testing.T) []byte {
    t.Helper()
    data, err := os.ReadFile("path/to/your/project/testdata/dataset")

    if err != nil {
        t.Fatalf("Could not load dataset: %v", err)
    }
    return data
}
```

在需要的测试函数中显式调用 `mustLoadDataset`。

<div class='goodcode'></div>

```go
func TestParseData(t *testing.T) {
    data := mustLoadDataset(t)
    parsed, err := ParseData(data)
    if err != nil {
        t.Fatalf("Unexpected error parsing data: %v", err)
    }
    want := &DataTable{ /* ... */ }
    if got := parsed; !cmp.Equal(got, want) {
        t.Errorf("ParseData(data) = %v, want %v", got, want)
    }
}

func TestListContents(t *testing.T) {
    data := mustLoadDataset(t)
    contents, err := ListContents(data)
    if err != nil {
        t.Fatalf("Unexpected error listing contents: %v", err)
    }
    want := []string{ /* ... */ }
    if got := contents; !cmp.Equal(got, want) {
        t.Errorf("ListContents(data) = %v, want %v", got, want)
    }
}

func TestRegression682831(t *testing.T) {
    if got, want := guessOS("zpc79.example.com"), "grhat"; got != want {
        t.Errorf(`guessOS("zpc79.example.com") = %q, want %q`, got, want)
    }
}
```

测试函数 `TestRegression682831` 用不到该数据集，因此不会调用可能很慢且容易失败的 `mustLoadDataset`。

<div class='badcode'></div>

```go
var dataset []byte

func TestParseData(t *testing.T) {
    // As documented above without calling mustLoadDataset directly.
}

func TestListContents(t *testing.T) {
    // As documented above without calling mustLoadDataset directly.
}

func TestRegression682831(t *testing.T) {
    if got, want := guessOS("zpc79.example.com"), "grhat"; got != want {
        t.Errorf(`guessOS("zpc79.example.com") = %q, want %q`, got, want)
    }
}

func init() {
    dataset = mustLoadDataset()
}
```

用户可能想单独运行某个函数，不应因此受到上述因素的影响。

```shell
# No reason for this to perform the expensive initialization.
$ go test -run TestRegression682831
```

<a id="t-custom-main"></a>

#### 何时使用自定义 `TestMain` 入口

如果**包中的所有测试**都需要公共准备工作，且**准备后需要清理**，可以使用[自定义 testmain 入口][custom testmain entrypoint]。当测试用例所需资源的准备开销特别大，需要均摊成本时，就可能出现这种情况。通常，此时你已从测试套件中分离出所有无关测试。这种方法一般只用于[功能测试][functional tests]。

由于正确使用自定义 `TestMain` 需要格外小心，**不应将它作为首选**。请先考虑[*均摊公共测试准备成本*][*amortizing common test setup*]一节中的方案或普通的[测试辅助函数][test helper]是否足以满足需求。

[custom testmain entrypoint]: https://golang.org/pkg/testing/#hdr-Main
[functional tests]: https://en.wikipedia.org/wiki/Functional_testing
[*amortizing common test setup*]: #t-setup-amortization
[test helper]: #t-common-setup-scope

<div class='goodcode'></div>

```go
var db *sql.DB

func TestInsert(t *testing.T) { /* omitted */ }

func TestSelect(t *testing.T) { /* omitted */ }

func TestUpdate(t *testing.T) { /* omitted */ }

func TestDelete(t *testing.T) { /* omitted */ }

// runMain sets up the test dependencies and eventually executes the tests.
// It is defined as a separate function to enable the setup stages to clearly
// defer their teardown steps.
func runMain(ctx context.Context, m *testing.M) (code int, err error) {
    ctx, cancel := context.WithCancel(ctx)
    defer cancel()

    d, err := setupDatabase(ctx)
    if err != nil {
        return 0, err
    }
    defer d.Close() // Expressly clean up database.
    db = d          // db is defined as a package-level variable.

    // m.Run() executes the regular, user-defined test functions.
    // Any defer statements that have been made will be run after m.Run()
    // completes.
    return m.Run(), nil
}

func TestMain(m *testing.M) {
    code, err := runMain(context.Background(), m)
    if err != nil {
        // Failure messages should be written to STDERR, which log.Fatal uses.
        log.Fatal(err)
    }
    // NOTE: defer statements do not run past here due to os.Exit
    //       terminating the process.
    os.Exit(code)
}
```

理想情况下，一个测试用例的各次运行之间，以及它和其他测试用例之间，都应相互隔离。

至少要确保每个测试用例都重置自己改动过的所有全局状态（如测试要使用外部数据库时）。

<a id="t-setup-amortization"></a>

#### 均摊公共测试准备成本

如果公共准备工作符合以下全部条件，使用 `sync.Once` 可能很合适，但并非必须。

*   开销高。
*   只适用于部分测试。
*   无须清理。

<div class='goodcode'></div>

```go
var dataset struct {
    once sync.Once
    data []byte
    err  error
}

func mustLoadDataset(t *testing.T) []byte {
    t.Helper()
    dataset.once.Do(func() {
        data, err := os.ReadFile("path/to/your/project/testdata/dataset")
        // dataset is defined as a package-level variable.
        dataset.data = data
        dataset.err = err
    })
    if err := dataset.err; err != nil {
        t.Fatalf("Could not load dataset: %v", err)
    }
    return dataset.data
}
```

多个测试函数使用 `mustLoadDataset` 时，成本得到均摊。

<div class='goodcode'></div>

```go
func TestParseData(t *testing.T) {
    data := mustLoadDataset(t)

    // As documented above.
}

func TestListContents(t *testing.T) {
    data := mustLoadDataset(t)

    // As documented above.
}

func TestRegression682831(t *testing.T) {
    if got, want := guessOS("zpc79.example.com"), "grhat"; got != want {
        t.Errorf(`guessOS("zpc79.example.com") = %q, want %q`, got, want)
    }
}
```

公共清理工作之所以棘手，是因为没有统一的位置可以注册清理例程。如果准备函数（这里是 `mustLoadDataset`）依赖上下文，`sync.Once` 可能会有问题。两个调用竞争执行准备函数时，后一个调用必须等待前一个调用完成才能返回。要让这段等待响应上下文取消并不容易。

<a id="string-concat"></a>

## 字符串拼接

Go 中有多种拼接字符串的方式，包括以下几种。

*   “+”运算符
*   `fmt.Sprintf`
*   `strings.Builder`
*   `text/template`
*   `safehtml/template`

如何选择没有统一规则，以下建议概述了各种方法适合优先使用的场合。

<a id="string-concat-simple"></a>

### 简单情况优先使用“+”

拼接少量字符串时优先使用“+”。这种方法语法最简单，无须导入任何包。

<div class='goodcode'></div>

```go
key := "projectid: " + p
```

<a id="string-concat-fmt"></a>

### 需要格式化时优先使用 `fmt.Sprintf`

构造格式复杂的字符串时，优先使用 `fmt.Sprintf`。大量使用“+”运算符可能让人难以看出最终结果。

<div class='goodcode'></div>

```go
str := fmt.Sprintf("%s [%s:%d]-> %s", src, qos, mtu, dst)
```

<div class='badcode'></div>

```go
bad := src.String() + " [" + qos.String() + ":" + strconv.Itoa(mtu) + "]-> " + dst.String()
```

**最佳实践** 如果构造的字符串将输出到 `io.Writer`，不要仅仅为了把字符串写入 Writer 就用 `fmt.Sprintf` 构造临时字符串。应使用 `fmt.Fprintf` 直接输出到 Writer。

格式更复杂时，视情况优先使用 [`text/template`] 或 [`safehtml/template`]。

[`text/template`]: https://pkg.go.dev/text/template
[`safehtml/template`]: https://pkg.go.dev/github.com/google/safehtml/template

<a id="string-concat-piecemeal"></a>

### 逐段构造字符串时优先使用 `strings.Builder`

逐段构造字符串时优先使用 `strings.Builder`。`strings.Builder` 的均摊时间复杂度为线性，而连续使用“+”或 `fmt.Sprintf` 生成更大的字符串时，时间复杂度为平方级。

<div class='goodcode'></div>

```go
b := new(strings.Builder)
for i, d := range digitsOfPi {
    fmt.Fprintf(b, "the %d digit of pi is: %d\n", i, d)
}
str := b.String()
```

**注意** 更多讨论见 [Go 技巧第 29 期《高效构造字符串》](https://google.github.io/styleguide/go/index.html#gotip)。

<a id="string-constants"></a>

### 常量字符串

构造多行常量字符串字面量时优先使用反引号（\`）。

<div class='goodcode'></div>

```go
usage := `Usage:

custom_tool [args]`
```

<div class='badcode'></div>

```go
usage := "" +
  "Usage:\n" +
  "\n" +
  "custom_tool [args]"
```

<!--

-->

{% endraw %}

<a id="globals"></a>

## 全局状态

库不应强迫客户端使用依赖[全局状态](https://en.wikipedia.org/wiki/Global_variable)的 API。建议不要在 API 中暴露控制所有客户端行为的接口，也不要导出起这种作用的[包级](https://go.dev/ref/spec#TopLevelDecl)变量。本节下文将“全局状态”和“包级状态”视为同义词。

如果功能需要维护状态，请允许客户端创建并使用实例值。

**重要** 此建议适用于所有开发者，对向其他团队提供库、集成和服务的基础设施提供方尤为重要。

<div class='goodcode'></div>

```go
// Package sidecar manages subprocesses that provide features for applications.
package sidecar

type Registry struct { plugins map[string]*Plugin }

func New() *Registry { return &Registry{plugins: make(map[string]*Plugin)} }

func (r *Registry) Register(name string, p *Plugin) error { ... }
```

用户会实例化所需数据（一个 `*sidecar.Registry`），再将其作为显式依赖传入。

<div class='goodcode'></div>

```go
package main

func main() {
  sidecars := sidecar.New()
  if err := sidecars.Register("Cloud Logger", cloudlogger.New()); err != nil {
    log.Exitf("Could not setup cloud logger: %v", err)
  }
  cfg := &myapp.Config{Sidecars: sidecars}
  myapp.Run(context.Background(), cfg)
}
```

迁移现有代码以支持传递依赖有多种方式。最常用的做法是沿调用链通过构造函数、函数或方法的参数，或通过结构体字段传递依赖。

另请参阅以下资料。

*   [Go 技巧第 5 期《精简客户端库》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 24 期《使用适合具体场景的构造方式》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 40 期《用函数参数提高时间相关代码的可测试性》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 41 期《指明函数调用参数》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 44 期《用结构体字段提高时间相关代码的可测试性》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 80 期《依赖注入原则》](https://google.github.io/styleguide/go/index.html#gotip)

不支持显式传递依赖的 API 会随着客户端增多而变得脆弱。

<div class='badcode'></div>

```go
package sidecar

var registry = make(map[string]*Plugin)

func Register(name string, p *Plugin) error { /* registers plugin in registry */ }
```

考虑一下测试某段间接依赖边车进程（sidecar）记录云端日志的代码时会发生什么。

<div class='badcode'></div>

```go
package app

import (
  "cloudlogger"
  "sidecar"
  "testing"
)

func TestEndToEnd(t *testing.T) {
  // The system under test (SUT) relies on a sidecar for a production cloud
  // logger already being registered.
  ... // Exercise SUT and check invariants.
}

func TestRegression_NetworkUnavailability(t *testing.T) {
  // We had an outage because of a network partition that rendered the cloud
  // logger inoperative, so we added a regression test to exercise the SUT with
  // a test double that simulates network unavailability with the logger.
  sidecar.Register("cloudlogger", cloudloggertest.UnavailableLogger)
  ... // Exercise SUT and check invariants.
}

func TestRegression_InvalidUser(t *testing.T) {
  // The system under test (SUT) relies on a sidecar for a production cloud
  // logger already being registered.
  //
  // Oops. cloudloggertest.UnavailableLogger is still registered from the
  // previous test.
  ... // Exercise SUT and check invariants.
}
```

Go 测试默认顺序执行，因此上面的测试按以下顺序运行。

1.  `TestEndToEnd`
2.  `TestRegression_NetworkUnavailability`，它会覆盖 cloudlogger 的默认值
3.  `TestRegression_InvalidUser`，它需要在 `package sidecar` 中注册的 cloudlogger 默认值

这就产生了依赖执行顺序的测试用例，导致使用测试筛选器时出错，也无法并行运行测试或对测试进行分片。

使用全局状态会给你和 API 的客户端带来许多难以简单回答的问题。

*   如果客户端需要在同一个进程空间使用多组独立运行的 `Plugin`（如为了支持多台服务器），会怎样？

*   如果客户端希望在测试中用其他实现（如[测试替身][test double]）替换已注册的 `Plugin`，会怎样？

    如果客户端的测试要求同一个 `Plugin` 的不同实例之间，或者所有注册的插件之间相互隔离，会怎样？

*   如果多个客户端用同一个名称 `Register` 一个 `Plugin`，会怎样？如果有一个能生效，会是哪一个？

    应该如何[处理](decisions#handle-errors)错误？如果代码引发 panic 或调用 `log.Fatal`，这样做对[所有可能调用该 API 的位置都合适](decisions#dont-panic)吗？客户端能否事先确认操作不会造成不良后果？

*   在程序启动阶段或整个生命周期中，是否只有特定阶段能调用 `Register`，其他阶段不能调用？

    如果调用 `Register` 的时机不对，会发生什么？客户端可能在 [`func init`](https://go.dev/ref/spec#Package_initialization) 中、标志解析之前或 `main` 之后调用 `Register`。函数的调用阶段会影响错误处理。如果 API 作者在没有相应要求的情况下，假定 API *只会*在程序初始化期间调用，这种假设可能会让作者将 API 设计成类似 `Must` 的函数，出错时[终止程序](best-practices#program-init)。对于可在任何阶段调用的通用库函数，终止程序并不合适。

*   如果客户端和设计者的并发需求不一致，该怎么办？

另请参阅以下资料。

*   [Go 技巧第 36 期《封装包级状态》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 71 期《减少并行测试的不稳定性》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 80 期《依赖注入原则》](https://google.github.io/styleguide/go/index.html#gotip)
*   错误处理中的[三思而后行](https://docs.python.org/3/glossary.html#term-LBYL)与[请求原谅比获得许可更容易](https://docs.python.org/3/glossary.html#term-EAFP)
*   [公共 API 的单元测试实践][Unit Testing Practices on Public APIs]

全局状态对 [Google 代码库的健康状况](guide.md#maintainability)具有连锁影响。使用全局状态时应**极其审慎**。

[全局状态有多种形式](#globals-forms)，可以通过几项[判断标准来确定何时可以安全使用](#globals-litmus-tests)。

[Unit Testing Practices on Public APIs]: index.md#unit-testing-practices

<a id="globals-forms"></a>

### 包级状态 API 的主要形式

以下列出了最常见的几种容易出问题的 API 形式。

*   顶层变量，无论是否导出。

    <div class='badcode'></div>

    ```go
    package logger

    // Sinks manages the default output sources for this package's logging API.  This
    // variable should be set at package initialization time and never thereafter.
    var Sinks []Sink
    ```

    何时可以安全使用，参见[判断标准](#globals-litmus-tests)。

*   [服务定位器模式](https://en.wikipedia.org/wiki/Service_locator_pattern)。参见[第一个例子](#globals)。问题出在将定位器定义为全局变量，服务定位器模式本身并无问题。

*   [回调](https://en.wikipedia.org/wiki/Callback_(computer_programming))及类似行为的注册表。

    <div class='badcode'></div>

    ```go
    package health

    var unhealthyFuncs []func

    func OnUnhealthy(f func()) {
      unhealthyFuncs = append(unhealthyFuncs, f)
    }
    ```

*   用于后端、存储、数据访问层和其他系统资源的厚客户端单例。这些单例往往还会带来服务可靠性问题。

    <div class='badcode'></div>

    ```go
    package useradmin

    var client pb.UserAdminServiceClientInterface

    func Client() *pb.UserAdminServiceClient {
        if client == nil {
            client = ...  // Set up client.
        }
        return client
    }
    ```

> **注意** Google 代码库中的许多旧 API 都没有遵循此建议，甚至 Go 标准库中的一些包也允许通过全局值进行配置。不过，**[不应以这些旧 API 为先例，继续沿用这种模式](guide#local-consistency)**。
>
> 与其日后付出重新设计的代价，不如现在就投入精力把 API 设计好。

<a id="globals-litmus-tests"></a>

### 判断标准

符合以下情况时，[采用上述模式的 API](#globals-forms) 并不安全。

*   多个本来相互独立的函数（例如由不同作者编写、位于相隔很远的目录中）在同一程序中执行时通过全局状态交互。
*   独立的测试用例通过全局状态相互影响。
*   API 用户为了测试而想交换或替换全局状态，尤其是想用桩、假实现、间谍对象或模拟对象等[测试替身][test double]替换部分状态。
*   与全局状态交互时，用户必须考虑特殊的顺序要求，例如 `func init`、标志是否已解析等。

在避开上述情况的前提下，**这些 API 只有在少数情况下才是安全的**，即满足以下任一条件时。

*   全局状态在逻辑上是常量（[示例](https://github.com/klauspost/compress/blob/290f4cfacb3eff892555a491e3eeb569a48665e7/zstd/snappy.go#L413)）。
*   包的可观察行为是无状态的。例如，公共函数可以把私有全局变量用作缓存，只要调用者无法分辨缓存是否命中，函数就是无状态的。
*   全局状态不会影响程序之外的事物，例如边车进程或共享文件系统上的文件。
*   并不要求行为可预测（[示例](https://pkg.go.dev/math/rand)）。

> **注意** [边车进程](https://www.oreilly.com/library/view/designing-distributed-systems/9781491983638/ch02.html)**未必**严格局限于单个进程。多个应用进程可以共享边车进程，而且经常这样做。此外，边车进程往往还会与外部分布式系统交互。
>
> 而且，除了上述基本考虑因素以外，无状态、幂等和局部性等相同规则也适用于边车进程本身的代码！

安全使用的一个例子是 [`package image`](https://pkg.go.dev/image) 及其 [`image.RegisterFormat`](https://pkg.go.dev/image#RegisterFormat) 函数。以处理 [PNG](https://pkg.go.dev/image/png) 格式的解码器为例，看看如何将上述判断标准应用于典型的解码器。

*   多次调用 `package image` 中使用已注册解码器的 API（如 `image.Decode`），各次调用不会相互干扰，测试也一样。唯一的例外是 `image.RegisterFormat`，不过下述几点缓解了这一问题。
*   用户极少会想用[测试替身][test double]替换解码器，因为 PNG 解码器正是适用本代码库优先使用真实对象这一原则的典型例子。不过，如果解码器以有状态的方式与操作系统资源（如网络）交互，用户就更有可能希望用测试替身代替解码器。
*   注册冲突并非不可能，不过实践中应该很少发生。
*   解码器无状态、幂等且没有副作用。

<a id="globals-default-instance"></a>

### 提供默认实例

虽然不推荐，但在需要尽可能方便用户时，也可以提供使用包级状态的简化 API。

这种情况下，除了[判断标准](#globals-litmus-tests)，还应遵循以下准则。

1.  包必须允许客户端为包内类型创建相互隔离的实例，如[上文所述](#globals-forms)。
2.  使用全局状态的公共 API 必须只对前述 API 做简单转发。一个好例子是 [`http.Handle`](https://pkg.go.dev/net/http#Handle) 在内部调用包变量 [`http.DefaultServeMux`](https://pkg.go.dev/net/http#DefaultServeMux) 上的 [`(*http.ServeMux).Handle`](https://pkg.go.dev/net/http#ServeMux.Handle)。
3.  该包级 API 只能由[二进制构建目标][binary build targets]使用，[库][libraries]不得使用，除非库正在重构以支持传递依赖。可供其他包导入的基础设施库不得依赖它们所导入的包的包级状态。

    例如，基础设施提供方使用本节开头的 API 实现要与其他团队共享的边车进程时，应提供支持这种用法的 API。

    <div class='goodcode'></div>

    ```go
    package cloudlogger

    func New() *Logger { ... }

    func Register(r *sidecar.Registry, l *Logger) {
      r.Register("Cloud Logging", l)
    }
    ```

4.  这个包级 API 必须[在文档中说明](#documentation-conventions)并强制执行其不变量（如在程序生命周期的哪个阶段可以调用、能否并发使用）。此外，必须提供 API，将全局状态重置为已知正确的默认值（例如为了便于测试）。

[binary build targets]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_binary
[libraries]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_library

另请参阅以下资料。

*   [Go 技巧第 36 期《封装包级状态》](https://google.github.io/styleguide/go/index.html#gotip)
*   [Go 技巧第 80 期《依赖注入原则》](https://google.github.io/styleguide/go/index.html#gotip)

<a id="interfaces"></a>

## 接口

Go 接口功能强大，但也容易被滥用或误解。由于 Go 中的接口是隐式满足的，它们是一种结构性工具，无须显式声明实现关系。以下建议介绍在 Go 中设计和返回接口的最佳实践，避免代码库过度设计。

概要见[《风格决策》中的接口一节](decisions#interfaces)。

<a id="avoid-unnecessary-interfaces"></a>

### 避免不必要的接口

最常见的错误是在有[实际需要](guide#simplicity)之前就创建接口。

1.  **不要混淆概念和关键字** 设计“服务”“仓库”等模式，并不意味着需要具名接口类型（如 `type Service interface`）。先关注行为及其具体实现。

2.  **复用现有接口** 如果已有接口，尤其是 RPC 客户端或服务器等生成代码中的接口，就直接使用（参阅 [RPC 测试][testing RPC]）。不要仅为抽象或测试而用手写的新接口包装生成的 RPC 代码。请[使用真实的传输层](#use-real-transports)。

3.  **不要专为测试定义后门** 不要从使用接口的 API 中导出该接口的[测试替身][test double]实现。设计 API 时，优先让测试能使用真实实现的[公共 API][public API]。

    每个导出类型都会增加读者的认知负担。如果除了真实实现还导出测试替身，读者本来只需理解一个实体，现在却必须理解三个（接口、真实实现和测试替身）。

    有[切实需要](guide#least-mechanism)支持替换时，才为测试替身导出接口。

4.  如果使用真实实现测试不切实际，也可以提供测试专用配置或测试替身。这些测试设施应隔离在专用包中（如 [spannertest]）。

以下情况适合创建接口。

1.  **多种实现** 当同一套逻辑必须处理两种或更多具体类型时（例如需要同时支持 [json.Encoder](https://pkg.go.dev/encoding/json#Encoder) 和 [gob.GobEncoder](https://pkg.go.dev/encoding/gob#GobEncoder)），API 使用方可以定义接口。

2.  **解除包间耦合** 为打破两个包之间的循环依赖（见[示例](#avoiding-circular-dependencies)），API 提供方可以定义接口。

    **注意** 请仔细遵循[包的大小](#package-size)一节中的建议。需要引入接口来打破循环依赖，往往说明包的组织结构不合理。

3.  **隐藏复杂性** 当具体类型提供的 API 非常庞大，而特定函数只需要其中一两个方法时，API 使用方可以定义接口。

<a id="interface-ownership-and-visibility"></a>

### 接口的归属与可见性

1.  **避免无谓地导出接口类型** 如果接口仅在包内用于满足特定逻辑流程的需求，就让它保持未导出。导出接口意味着承诺为外部调用者维护该 API。

2.  **由使用方定义接口** 在 Go 中，接口通常应放在使用它的包里，而非实现它的包里。使用方只应定义实际用到的方法（[Go 技巧第 78 期《最小可用接口》][GoTip #78: Minimal Viable Interfaces]），遵循[接口越大，抽象越弱](https://go-proverbs.github.io/)的理念。

    在以下常见场景中，由提供方（提供逻辑的包）导出接口往往很合理。

    *   **接口本身就是产品** 当包的主要目的是提供许多不同实现都必须遵守的通用协议时，由提供方定义接口。例如 [io.Writer](https://pkg.go.dev/io#Writer) 和 [hash.Hash](https://pkg.go.dev/hash#Hash)。“协议”的概念包括对关键行为（如预期用法、边界情况和并发性）的[文档说明](#documentation)等，这些内容需要集中给出权威解释。另一个突出的例子是由 protobuf 生成的接口。它定义的是边界，并不抽象某个具体行为。其目的是确保服务器实现与 `.proto` 文件中定义的模式完全匹配。此时，接口在服务和客户端之间起着严格法律契约般的作用。

        在大型系统中，如果接口位于庞大的实现包内，每个客户端仅仅为了引用接口就不得不导入一大堆内容。可以把接口定义在独立且不含实现的包中，避免不必要的符号和潜在的循环依赖。protobuf 生成代码也遵循同样的理念。

    *   **防止接口膨胀** 在大型代码库中，如果许多包使用同一个 `AuthService`，却各自定义完全相同的 `type Authorizer interface`，维护就会很困难。虽然 Go 通常认为[少量复制胜过少量依赖](https://go-proverbs.github.io/)，仍要记住，在许多包中维护完全相同的接口（见上一点）可能带来不必要的负担。

    *   **解决循环依赖** 见下文[示例](#avoiding-circular-dependencies)。

<a id="designing-effective-interfaces"></a>

### 设计有效的接口

1.  **保持接口小巧** 接口越大，[实现它、编写利用它的代码就越困难](https://go-proverbs.github.io/)。需要时，小接口更容易组合成大接口。

2.  **文档** 将每个接口视为其抽象的“用户手册”。文档的详细程度应与理解接口所需的认知负担成正比，不能只看方法数量。无论接口有十个方法，还是像 [io.Writer](https://pkg.go.dev/io#Writer) 那样只有一个 `Write`，只要预期程序员会使用这个类型，就必须详尽记录其 API。

    *   **单方法接口** 通常只需在类型本身附上文档（如 io.Writer）。说明其契约、边界情况和预期错误。
    *   **多方法接口** 每个方法都需要单独的文档。
    *   **未导出的接口** 也应考虑为其编写文档。它们往往把复杂的内部逻辑连接在一起。由于外部用户看不到它们，很容易让日后的维护者（包括未来的你）摸不着头脑。

3.  **接受接口，返回具体类型** 返回具体类型能让调用者使用值的全部功能，不受某个特定接口抽象的限制（[Go 技巧第 49 期《接受接口，返回具体类型》][GoTip #49: Accept Interfaces, Return Concrete Types]）。

在以下几种常见场景中，返回接口才是惯用做法。

1.  **封装** 虽然接口无法严格隐藏导出的方法（仍可通过类型断言访问），但返回接口能有效限制默认的 API 范围，并引导调用者的行为。最常见的例子是 `error` 接口，[几乎从不返回具体错误类型](decisions#errors)，如 `*MyCustomError`。

    假设 `ThrottledReader` 实现了 `io.Reader`，但还有一个用于管理内部令牌桶的 `Refill` 方法。返回具体的 `*ThrottledReader` 容易诱使调用者手动管理令牌桶，可能引发竞态条件或破坏限流逻辑。通过返回接口，你是在告诉调用者，只管从这个读取器读取即可。如果试图将其转回 `ThrottledReader` 并调用 `Refill` 补充内部令牌桶，就违反了契约。

    <div class='goodcode'></div>

    ```go
    type ThrottledReader struct {
        source     io.Reader
        limit      int  // bytes per second
        balance    int  // current allowance of bytes
        lastRefill time.Time
    }

    // Read implements the io.Reader interface with rate-limiting logic.
    func (t *ThrottledReader) Read(p []byte) (int, error) { ... }

    // Refill manually adds tokens to the bucket.
    // INTERNAL USE ONLY: Calling this from outside breaks the rate limit logic.
    func (t *ThrottledReader) Refill(amount int) {
        t.balance = min(t.balance + amount, t.limit)
    }

    // New returns the io.Reader with rate-limiting.
    func New(r io.Reader, bytesPerSec int) io.Reader {
        return &ThrottledReader{
            source:     r,
            limit:      bytesPerSec,
            balance:    bytesPerSec, // start with a full bucket
            lastRefill: time.Now(),
        }
    }
    ```

    这自然引出一个问题，既然 `Refill` 有危险，为什么还要导出它？复杂系统中经常需要内部协调。例如，一个 `AggregateReader` 管理多个 `ThrottledReader` 值，以保证所有流的总带宽不超过全局限制。这个协调器需要调用 Refill 来分发令牌，但只负责处理数据的普通用户根本不该看到这项能力。

    **注意** 返回接口来隐藏实现前，先问自己“用户调用这些额外方法，真的会破坏系统完整性或显著影响可维护性吗？”如果额外细节允许用户绕过安全检查，或者暴露具体类型会使将来更换底层提供方时必然破坏兼容性，就可以返回接口。不要无缘无故机械地封装。

2.  **某些模式** 如果函数设计为在运行时根据决策返回多种具体类型之一，就必须返回接口。命令、链式调用、工厂和[策略](https://en.wikipedia.org/wiki/Strategy_pattern)模式中经常如此。以下代码根据请求的格式选择要使用的编码器。

    <div class='goodcode'></div>

    ```go
    func NewWriter(format string) io.Writer {
        switch format {
        case "json":
            return &jsonWriter{}
        case "xml":
            return &xmlWriter{}
        default:
            return &textWriter{}
        }
    }
    ```

    下面的链式 API 示例展示了如何通过返回接口实现多态。允许调用者使用 `client.Do(req)` 或 `client.WithAuth("token").Do(req)` 两种方式，就可以在不破坏调用代码的情况下替换实现。

    <div class='goodcode'></div>

    ```go
    type Client interface {
        WithAuth(token string) Client
        Do(req *Request) error
    }
    ```

    这些模式仅作指导，不是硬性规则。如果单个健壮的具体类型能在内部处理抽象，就不要强行引入接口。例如，标准库 [database/sql](https://pkg.go.dev/database/sql#DB) 只导出一个具体的 `DB` 类型，无须强制通过接口来处理 `MySQLDB` 和 `OracleDB` 之类的类型。

3.  <span id="avoiding-circular-dependencies">**避免循环依赖**</span> 如果返回具体类型就必须导入一个已经导入当前包的包，则必须返回接口来打破循环依赖。

    例如下文所示。

    <div class='badcode'></div>

    ```go
    package app

    import "myproject/plugin"

    type Config struct {
        APIKey string
    }

    func Start() {
        p := plugin.New()
    }
    ```

    <div class='badcode'></div>

    ```go
    package plugin

    import "myproject/app"  // ERROR: Import cycle!

    func New() *app.Config {
        return &app.Config{APIKey: "secret"}
    }
    ```

    在此例中，`plugin` 的 `New` 不能返回 `*app.Config`，否则会产生循环导入。为打破循环，我们利用 Go 隐式满足接口这一特性，将“契约”移到中立位置，或让提供方返回使用方已经理解的接口。

    如果 `plugin` 的 `New` 返回接口，代替具体的 `*app.Config` 结构体，就无须再导入 `app` 包。

    ```go
    package plugin

    type Configurer interface {
        APIKey() string
    }

    type localConfig struct {
        key string
    }

    func (c localConfig) APIKey() string { return c.key }

    // New returns the interface Configurer instead of the concrete app.Config
    func New() Configurer {
        return &localConfig{key: "secret"}
    }
    ```

    ```go
    package app

    import "myproject/plugin"

    func Start() {
        conf := plugin.New()  // 'conf' is now a Configurer interface
        fmt.Println(conf.APIKey())
    }
    ```

    **注意** 请仔细遵循[包的大小](#package-size)一节中的建议。需要引入接口来打破循环依赖，往往说明包的组织结构不合理。相比把代码分成太多过小且无法独立存在的包，通常更适合将它们合并。

[GoTip #78: Minimal Viable Interfaces]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #49: Accept Interfaces, Return Concrete Types]: https://google.github.io/styleguide/go/index.html#gotip
[testing RPC]: https://codelabs.developers.google.com/grpc/getting-started-grpc-go#3
[test double]: https://abseil.io/resources/swe-book/html/ch13.html
[spannertest]: https://pkg.go.dev/cloud.google.com/go/spanner/spannertest
[public API]: https://abseil.io/resources/swe-book/html/ch12.html#test_via_public_apis
