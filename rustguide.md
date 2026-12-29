# Rust 风格指南

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<style>
.google3 {
  background-color: #34A853;
  color: white;
  border-radius: 5px;
  padding: 2px 6px;
}

.android {
  background-color: #a4c639;
  color: white;
  border-radius: 5px;
  padding: 2px 6px;
}

.chrome {
  background-color: #4285F4;
  color: white;
  border-radius: 5px;
  padding: 2px 6px;
}

.fuchsia {
  background-color: #c154c1;
  color: white;
  border-radius: 5px;
  padding: 2px 6px;
}

:is(h1, h2, h3, h4, h5, h6) :is(.google3, .android, .chrome, .fuchsia) {
  font-size: large;
  border-radius: 5px;
  padding: 4px 8px;
  vertical-align: 10%;
}
</style>

本文是 Google 使用 Rust 编程语言的*风格指南*。这里的“风格”除了排版，还包括 API 和实现的设计指导。

许多项目都使用 Rust，包括 [google3](https://opensource.google/documentation/reference/glossary#google3)、Android、ChromeOS、Fuchsia 和 Chrome。我们希望 Google 在每个代码库内以及不同代码库之间都能一致地使用 Rust。风格指南也有助于确立代码质量标准。

## 背景

### 适用范围

本指南中各项规则目前的适用范围如下。

*   **Android、Chromium 和其他代码库**。本指南在制定过程中征询了其他代码库维护者的意见，他们计划开始采用本指南。不同代码库可能自行规定执行的严格程度。随着这些代码库采用指南，我们会在此补充更多信息。

### 风格指南的目标

总的来说，制定本指南与[制定 C++ 风格指南的原因相同](https://google.github.io/styleguide/cppguide.html#Goals)。

大部分风格规则都源于下列一个或多个目标。

<dl>

<dt>优先考虑代码的可读性与可维护性，写起来方便与否居其次</dt>
<dd>我们希望代码长期使用。
如果一条规则能改善可读性，从长远看，编写时多费一点工夫是值得的。
</dd>

<dt>风格规则应有利于自动化</dt>
<dd>
Google 经常进行大规模变更（LSC），一致的风格能让这类变更更容易实施。
</dd>


<dt>风格规则应尽量与整个 Rust 生态保持一致</dt>
<dd>Rust 生态中的风格已经相当统一。
我们应尽可能沿用这种风格，减少意外，也让大家更容易学会 Google 的 Rust 风格。
</dd>

<dt>风格规则应当值得遵守</dt>
<dd>Google 的每位 Rust 开发者和审查者都得记住这些规则。
因此我们应谨慎筛选，只纳入有实际益处的规则。
</dd>


<dt>风格规则有助于避免细枝末节上的争执</dt>
<dd>许多风格问题即使各方都有道理，意见也可能不同。
我们预计审查变更列表（CL）时经常会出现这些分歧。有了规则就不必反复讨论同一个问题。如果某条规则除此之外没有其他益处，就应尽量少设。
</dd>

</dl>

<a id="public-rules"></a>

## 遵循公开的 Rust 风格规则

在不与本指南冲突的前提下，遵循 Rust 官方公开的风格规则。

*   [Rust 风格指南](https://doc.rust-lang.org/nightly/style-guide/)

    *   大部分代码格式约定由 rustfmt 自动执行。

*   [Rust API 指南](https://rust-lang.github.io/api-guidelines/)

如果本指南建议的模式在 Rust 官方风格指南中不受鼓励，或与其主要推荐的模式相悖，就算“冲突”。

为什么本指南的建议与常规 Rust 风格规则有所不同？

大多数风格指南有三个目标，即保持一致、提升可读性和鼓励良好的 API 设计。无论具体选哪种做法，事先定下来都有助于减少琐碎的争论。

除了这些共同目标，本指南还有一个不那么常见的目标，即方便开展大规模变更（LSC）。Google 的许多大型代码库都偶尔需要借助工具进行全库重构。要顺利完成，代码就得便于工具处理。保持一致有帮助，有意识地采用便于重构的模式也很重要。

<a id="api-design-context"></a>

## 结合使用场景应用 API 设计规则

应用涉及 API 设计的规则时，要区分两类代码。

*   库代码

    *   供其他项目（应用或其他库）使用。
    *   解决相对通用的问题。

*   应用代码

    *   仅供特定应用使用。
    *   解决更具体的问题。

对于*库代码*，必须遵守本指南中有关 API 设计的规则。

对于*应用代码*，我们强烈建议遵守 API 设计规则。应用代码用于解决特定问题，一般应优先考虑简单直接的做法，无须追求广泛复用。避免过早泛化和抽象，专注于当前需求。

<a id="code-organization"></a>

## 代码组织

*术语*

*   *crate* 是一个编译单元。每个 crate 都包含一个匿名的 Rust 模块，称为“根模块”。

*   Rust *模块*是 crate 内组织代码的单元，用来控制名称的可见性。模块可以嵌套，也可将代码分散到多个文件和目录中。

以下各节说明，在 Chromium 中，最好**不要**用尽所有跨文件拆分模块的方式。

<a id="small-crates"></a>

### 优先使用小型 crate <span class="chrome">[chrome]</span>

Chromium 中优先使用小型 crate，最好只含一个文件，专注于一个抽象，但不强制。如果能将代码拆分成多个小型 crate，就这样做。

一个 crate 对应一条 `rust_static_library`（Chrome）规则，其中可以包含一个或多个 `.rs` 文件。

其他注意事项

*   根模块可以通过 `re-export` 从 `leaf submodules` 重新导出公共 API，使子模块成为 crate 的实现细节，用户无须知道这些子模块的存在。

*   不论有无子模块，都应优先使用小型 crate。先判断这些 API 是否必须在同一个 crate 中，再考虑子模块是否有助于组织 API。

*   如果决定使用子模块，请遵循[预期的文件结构](#structure)。

当 [trait 实现的一致性规则](https://smallcultfollowing.com/babysteps/blog/2015/01/14/little-orphan-impls/)要求把多个类型和 trait 放在一个库中时，或在构建大型基础库时，可以使用较大的 crate。

理由

Chromium 推荐细粒度的库构建目标。这是因为代码库规模庞大，在构建图中添加依赖会波及其他部分，而且细粒度目标能提升并行编译和构建缓存的效率。

<a id="structure"></a>

### `rust_library` 源文件使用扁平布局 <span class="chrome">[chrome]</span>

在 Chromium 中，归属同一构建目标的所有 `.rs` 源文件都必须放在同一目录中。这里的构建目标是一个 `rust_library`，即一个 Rust crate。

不要用子目录组织同一 crate 中的文件。如果感觉有必要划分子目录，很可能说明该 crate [过大](#small-crates)，应该拆分。

这样的 crate 布局有意区别于开源仓库常用的 Cargo 目录结构。

例外情况是 `//third_party` 中同时使用 [Cargo](https://doc.rust-lang.org/cargo/) 构建的 Rust 代码，应遵循常规 Cargo 目录结构。

理由

Chromium 采取上述做法出于以下考虑。

*   由于优先选用[小型 crate](#small-crates)，多数 `rust_library` 目标只有一个源文件。
*   因此，如果为每个 `rust_library` 目标创建单独的目录，大多数目录就只有一个源文件。
*   含多个文件的 `rust_library` 目标也不应为子模块建立专用目录，以保持做法一致。

<a id="userdefined-item"></a>

### 按主要的用户自定义项为源文件和叶模块命名

当 `leaf module` 有一个主要的用户自定义项（如 `Foo`）时，应按该项为模块命名（如 `mod foo` 和 `foo.rs`）。

不以某个特定抽象为主的叶模块可以自行命名。

理由

这样一眼就能看出源文件或叶模块的内容与用途。

<a id="non-leaf-modules"></a>

### 不要在非叶模块中实现 API

非叶模块中只应有模块声明（不含定义）和 `re-exports`。

注意，`leaf modules` 的定义允许以下子模块，包括 `mod test` 以及 `#[cxx::bridge]` 这样的跨语言绑定模块。

例外

*   非叶模块中可以有少量将各部分串联起来的核心实现代码。目的是避免在这些模块中堆放大量代码。

理由

这样既方便查找，也能把结构与内容分开。

<a id="glob-imports"></a>

### 不要使用通配符导入

不要使用通配符导入。以下情况可以自行决定是否使用。

*   `use super::*` 可用于内联模块
*   `use enum::*` 可用于枚举的方法体及主要处理该枚举的函数
*   `pub use submodule::*` 可用于非叶模块
*   与 C++ 互操作时，同一个 C++ 命名空间可能分别对应不同 Rust crate 中的子模块，因此可以用通配符导入将这些命名空间合并为一份私有副本。例如下方所示。

    ```rust
    mod absl {
        pub use status::absl::*;
        pub use strings::absl::*;
    }
    ```

    在这个假想示例中，可以像在 C++ 中一样从 Rust 使用 `absl::Status` 和 `absl::StrCat`，无须写成 `status::absl::Status` 和 `strings::absl::StrCat`。

    这种做法只能用于合并 C++ 命名空间，合并后的模块不得公开。

如果第三方 crate 鼓励使用 prelude，是否允许可由审查者酌情决定。

这也意味着应避免自行定义 prelude。

理由

通配符导入会增加维护人员执行大规模变更的工作量，在没有交叉引用工具时也更难判断类型来自哪里。

<a id="use-statement"></a>

### 一条 `use` 语句只从一个模块导入项

此规则对应 rustfmt 设置 `imports_granularity = Module`。

基本原则是，`::` 不应出现在 `{..}` 块中（这里指 `use` 语句）。例如下方所示。

<div class='goodcode'></div>

```rust
use foo::Foo;
use foo::bar::Bar;
use foo::bar::Baz;
```

<div class='goodcode'></div>

```rust
use foo::Foo;
use foo::bar::{Bar, Baz};
```

<div class='badcode'></div>

```rust
use foo::{Foo, bar::Bar};
```

<a id="prefer-local-trait-imports"></a>

### 优先在局部作用域导入 trait

在函数体内导入 trait，除非整个文件中都大量使用了该 trait 的方法。

<div class='goodcode'></div>

```rust
fn foo(s: &str) -> Result<u8, std::num::ParseIntError> {
    // Import the trait within a function, not at the module scope.
    use std::str::FromStr;

    u8::from_str(s)
}
```

<a id="toplevel-functions"></a>

### 调用顶层函数时用模块名限定

使用其他模块或 crate 中定义的顶层函数时，导入其模块并用 `modulename::functionname()` 调用。例如下方所示。

<div class='goodcode'></div>

```rust
use std::mem;

let x = mem::transmute(y);
```

<div class='badcode'></div>

```rust
use std::mem::transmute;

let x = transmute(y);
```

例外

*   导入的函数名称足以消除歧义，例如来自 C++ 的函数（C++ 中通常直接调用顶层自由函数）。
*   在 Chromium 中，从[小型、单一用途的自有 crate](#small-crates) 导入函数时。

*   模块名本身容易冲突时。例如，模块名取自 C++ 命名空间，且多个 crate 定义了同名子模块。

理由

许多 Rust 代码库习惯将未限定的小写名称视为本地名称，读者因而会认为 `foo()` 来自当前模块。本规则主要用于减少审查分歧，收益在于保持一致，并让缺少交叉引用时的阅读稍微容易一些。

<a id="type-names"></a>

### 导入类型名后直接使用，无须限定

默认情况下，代码引用类型和 trait 时不应带模块路径。例如，应使用 `Regex`，避免使用 `regex::Regex`，在文件顶部或相关函数内加上 `use regex::Regex`。

例外

*   有歧义时，可以直接用完整路径引用名称常见的类型，如 `io::Error`。也可以重命名（`use std::io::Error as IoError`）。
*   涉及一大组类型时，例如包含许多 HIR 类型的 [`hir module in rustc`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_hir/hir/index.html)。
*   宏和生成代码中，强制使用 `use` 反而会适得其反。
*   依赖很多的代码中，全部导入会使导入块非常大，收益却很小。

理由

本规则主要用于减少审查分歧。

<a id="import-macro"></a>

### 使用合适的导入机制 <span class="chrome">[chrome]</span>

*   <span class="chrome">Chrome</span> 使用 `chromium::import!()`。

<a id="code-formatting"></a>

## 代码格式与外观

<a id="formatting-other"></a>

### 使用合适的格式化工具

使用合适的格式化工具（例如 Chromium 中的 `git cl format`）。

配置（供风格指南作者参考）

如果代码库需要用稳定版 Rust 构建，而该版本尚不支持某些 `rustfmt` 选项，可以选择不启用下列相应选项。

*   每行最多 100 列，见 [`max_width = 100`](https://rust-lang.github.io/rustfmt/?version=v1.6.0&search=#max_width)。

*   十六进制字面量使用小写字母（用 `0xab123cdef`，不用 `0xAB123CDEF`），见 [`hex_literal_case = Lower`](https://rust-lang.github.io/rustfmt/?version=v1.6.0&search=#hex_literal_case)。

*   宏匹配器的格式，见 [`format_macro_matchers = true`](https://rust-lang.github.io/rustfmt/?version=v1.6.0&search=#format_macro_matchers)。

*   字面量中的不可见字符使用转义。例如，需要在文本中包含零宽连接符时，使用 `\u{200D}`。

<a id="formatting-optout"></a>

### 跳过自动格式化

可以用 `#[rustfmt::skip]` 跳过自动格式化，但仅限以下情况。

*   **手动对齐**。具体场景有理由要求代码以特定方式对齐，例如为便于阅读而让多行相似代码保持对齐，或在构造矩阵的函数中对齐。
*   **生成的代码**（最好改用 genrule）。

重要提示，不应因为个人风格偏好而跳过格式化。

<a id="ownership-borrowing"></a>

## 所有权与借用

<a id="avoid-rc-arc"></a>

### 避免使用 `Rc` 和 `Arc`

优先使用独占所有权和借用管理内存，尽量少用 `Rc` 和 `Arc`。

例外

*   如果其他所有权和借用方案在编写、理解或维护时过于复杂，可以使用 `Rc` 和 `Arc`。这需要在代码审查时讨论判断。

理由

通常，Rust 无须依赖共享所有权的智能指针就能表示对象图。这些指针会引入运行时开销和特有的复杂性。从其他语言转来的工程师可能过早地使用 `Rc` 和 `Arc`。

<a id="prefer-borrows"></a>

### 优先借用，避免深拷贝

确实需要深拷贝对象时才用 `.clone()`。

避免用 `.clone()` 替代借用。设计代码时应自然地遵循 Rust 的所有权和借用规则。如果借用关系过于复杂，`.clone()` 也可以是务实的选择。

在克隆和借用之间选择时，考虑代码的性能需求。

注意，此建议不适用于克隆 `Rc` 或 `Arc` 指针。克隆引用计数指针不会产生深拷贝，本身就是它们的常规用法。

理由

深拷贝涉及内存分配和数据复制，代价可能很高。

<a id="inputs-and-outputs"></a>

## 函数的输入和输出

<a id="flexible-references"></a>

### 不可变数据采用灵活的引用类型

函数接受借用的不可变数据时，请选择最灵活的引用类型。直接传递对数据本身的引用，避免传递对智能指针、容器或包装类型的引用。

<!-- mdformat off(keep table rows on single lines for Kramdown compatibility in the public style guide) -->

| 推荐 | 避免 | 理由 |
| ------------ | ------------ | ------------------------------------------------------------ |
| `&T` | `&Box<T>` | 借用 Box 内部的数据 |
| `&[T]` | `&Vec<T>` | 接受任意切片，无须限定具体容器 |
| `&str` | `&String` | 接受字符串切片，无须限定为对自有字符串的引用 |
| `Option<&T>` | `&Option<T>` | 借用 Option 内部的数据 |

<!-- mdformat on -->

例外

*   需要 Rope、Cord 等非线性字符数据时。

相关背景见 Clippy 检查项 [`borrowed_box`](https://rust-lang.github.io/rust-clippy/master/index.html#borrowed_box) 和 [ptr_arg](https://rust-lang.github.io/rust-clippy/master/index.html#ptr_arg)。

理由

引用类型不指定具体智能指针、容器或包装类型，函数就更通用、性能也更好。调用者可以传入以不同方式保存的数据，无须先复制。

<a id="return-iterators"></a>

### 返回类型选迭代器还是拥有所有权的集合

尽量返回迭代器（具体类型或 `impl Iterator`），少返回 `Vec<T>`。

注意，在应用代码中，如果返回 `Vec<T>` 能简化代码，而且没有明确需求利用迭代器的灵活性和性能优势，就可以这样做。

例外

*   大多数调用者都需要构造拥有所有权的向量。
*   函数的实现本来就会构造向量。
*   返回值很可能需要按索引随机访问。
*   算法用 `for` 循环实现更好，必然发生的内存分配影响也不大。
*   函数的用途就是创建一个拥有所有权的新集合。
*   函数返回的是已有的向量。

理由

复用程度高的库代码通常应尽量提供更灵活、性能更好的 API。返回迭代器，调用者就能自行决定如何消费数据，可以收集到向量中，在循环中处理，或继续串接迭代器适配器。其中一些做法可以避免不必要的分配。

应用代码中函数的使用方式通常更容易预测。如果明确知道无须担心性能，或数据最终总会收集到向量中，直接返回向量能简化 API。

<a id="accept-iterators"></a>

### 函数参数选迭代器还是切片

复用程度高的库代码如果只需遍历输入，就应接受迭代器或 `impl IntoIterator`。

注意，在应用代码中，如果接受切片 `&[T]` 能简化代码，而且没有明确需求利用迭代器的灵活性和性能优势，就可以这样做。

理由

复用程度高的库代码通常应尽量提供更灵活、性能更好的 API。接受迭代器的函数能给调用者带来以下好处。

*   更灵活（数据可以来自任何集合）
*   效率更高（无须将数据复制到连续内存中）
*   更容易组合（函数更适合用在迭代器调用链中）

应用代码中函数的使用方式通常更容易预测。如果明确知道无须担心性能，或调用者总会持有向量，接受切片能简化 API。

<a id="accepting-into"></a>

### 接受 `Into`

设计库 API 时，如果需要接受 `T`，而用户手上的数据很可能有多种类型，且**调用处的易用性最为重要**，可考虑接受 `impl Into<T>` 来代替 `T`。

提示，要权衡这种做法与代码膨胀的风险。无须在代码中大量使用 `Into<T>`。

注意，应用代码几乎不应使用 `impl Into<T>` 参数。

理由

使用 `impl Into<T>` 能让函数直接接受多种兼容类型的实参。例如，可以直接向接受 `impl Into<String>` 的函数传入一个 `String` 值或一个 `&str` 字面量。

这里要权衡的是调用处省去 `.into()` 带来的便利和泛型的代价，包括 API 签名更复杂、代码体积增大，有时还会导致类型推断困难。

<a id="enum-vs-bool"></a>

### API 中优先使用 `enum`，少用 `bool`

参数用途不明显时，使用 `enum` 函数参数代替 `bool`。

如果确实使用 `bool`，考虑在实参列表中通过行内注释说明 `bool` 的用途。

<a id="reporting-errors"></a>

### 报告错误

根据 API 契约选择合适的错误报告机制，即 `Option`、`Result` 或 `panic!`。

**简单的失败用 `Option`**。原因显而易见，更多细节对调用者也无帮助时适用。最适合缺少值、解析不匹配等常规且可以预见的结果。

<div class='goodcode'></div>

```rust
// Good: The cause of the failure is obvious (integer overflow). No further
// details could be reasonably provided.
fn checked_add(a: u32, b: u32) -> Option<u32> { ... }
```

**可恢复的失败用 `Result`，以便为调用者提供处理错误所需的上下文**。这类错误通常由 I/O 或网络等外部因素引起，即使代码实现正确，也无法通过事先检查完全避免。不过，调用者可以合理预期错误的种类（例如文件相关函数可能发生 I/O 错误）。错误详情能帮助调用者区分失败原因并采取适当的恢复措施。

<div class='goodcode'></div>

```rust
// Good: The caller needs to know *why* it failed (NotFound vs PermissionDenied).
fn open_file(path: &Path) -> Result<File, io::Error> { ... }
```

**用 `panic!` 报告程序缺陷和不变量遭到破坏的情况。** 这类错误可以避免，程序缺少检查，在未满足前置条件时执行了操作。即便有时可通过 `catch_unwind` 进行粗粒度恢复，也必须在代码中修复缺陷，不能留到运行时处理。

<div class='goodcode'></div>

```rust
// Good: Panics if the invariant (index must be in bounds) is violated.
// This indicates a bug in the caller's logic.
impl<T> MyVec<T> {
    pub fn remove(&mut self, index: usize) -> T {
        if index >= self.len() {
            panic!("index out of bounds");
        }
        // ...
    }
}
```

注意，有些代码库可能选择彻底避免 panic，要求即使不变量遭到破坏也通过 `Result` 报告。

例外

*   面向开发者的可执行程序可用 panic 报告非致命错误。
*   测试中可以用 panic 做断言。

<a id="types"></a>

## 类型

<a id="newtypes-vs-type-aliases"></a>

### 新类型与类型别名

在以下情况下使用[新类型（newtype）](https://doc.rust-lang.org/rust-by-example/generics/new_types.html)代替类型别名。

*   新定义的类型在语义上有明显区别。
*   该类型值得拥有独立的 API。
*   希望保留以后更改底层类型的灵活性，尤其是无法控制该类型所有用法时。
*   类型容易混淆，需要确保类型安全。例如，`Date` 类型可以用新类型区分内部计算中的 `Day`、`Month` 和 `Year` 数字。

<a id="prefer-named-fields"></a>

### 优先使用具名字段，少用元组和非新类型的元组结构体

优先使用具名字段的类型，元组索引（`.0`、`.1` 等）很容易让人混淆。

例外

*   新类型元组结构体，即只有一个字段的元组结构体。
*   使用范围很小，不容易产生混淆的情况。

<a id="traits"></a>

## trait

<a id="traits-yagni"></a>

### 在需要时添加 trait 实现

一般来说，底层库代码应主动预判用户需求，应用代码则按需添加 trait 实现。

<a id="known-traits"></a>

### 实现已知的标准库 trait，避免自定义同等方法

如果某个方法的用途和行为与标准库 trait 一致，就实现该 trait。例如，与其在 `Foo` 上定义 `fn from_str(&str) -> Self`，不如实现 `impl FromStr for Foo`。

为了便于用户发现相应功能，可以同时提供方法和 trait 实现。

相关背景见 Clippy 检查项 [`should_implement_trait`](https://rust-lang.github.io/rust-clippy/master/index.html#should_implement_trait)（[trait 列表](https://github.com/rust-lang/rust-clippy/blob/928349795f9f28f54e69bd0f0ffeed33de5e272a/clippy_lints/src/methods/mod.rs#L3940-L3971)）。

<a id="derive"></a>

### 尽可能使用 `#[derive()]`

如果可以通过 `#[derive()]` 表达，就应避免手动实现。

<a id="generics-vs-dyn-trait"></a>

### 泛型与 `dyn Trait`

在库中，函数参数优先接受泛型（`T: Trait` 或 `impl Trait`），少用 `dyn Trait`。

例外

*   对代码体积有要求的情况。

理由

-   效率

    -   额外的间接访问。创建 `dyn Trait` 需要建立胖指针，每次调用 trait 的函数都需要查找虚表。
    -   如果函数接受 `dyn Trait`，编译器就无法执行泛型版本可用的某些优化，例如内联对 trait 函数的调用。

-   部分 trait 不[兼容 `dyn`](https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility)。例如，如果 trait 包含泛型函数、不带 `self` 参数的关联函数或返回 `Self` 的函数，它就不兼容 `dyn`。

<a id="trait-vs-inherent-impl"></a>

### 何时定义 trait，何时使用固有实现

只有出于以下目的才定义 trait。

*   支持泛型编程（在泛型函数和类型的约束中使用 `T: Trait`）。

*   接受或返回 `impl Trait` 或 `dyn Trait`。

*   定义[扩展 trait](#extension-traits)（同时请留意扩展 trait 一节中的注意事项）。

其他情况下，如果要为类型实现功能，请使用[固有实现](https://doc.rust-lang.org/std/keyword.impl.html#inherent-implementations)。

不要仅为了组织代码而使用 trait。

<a id="extension-traits"></a>

### 扩展 trait

[扩展 trait](https://rust-lang.github.io/rfcs/0445-extension-trait-conventions.html) 是为另一个 crate 中的类型添加方法的 trait。

扩展 trait 与其他 trait 的区别在于，它的唯一用途是为类型添加方法，无意用于泛型（`T: Trait`、`impl Trait`）或动态分派（`dyn Trait`）。为表明这一点，扩展 trait 的名称应带 `~Ext` 后缀（如 `ForeignTypeExt`）。

通常，扩展 trait 应由负责原始类型的团队维护。

例外

*   预期会被广泛熟知且能提供显著价值的扩展方法，例如基础库或框架中的扩展方法。

注意，这条规则专指扩展 trait。定义一个作为输入约束的 trait（如 `DateLike`）并为许多外部类型实现它，是很常见的做法。

示例

```rust
extern crate foreign_crate;
use foreign_crate::ForeignType;

trait ForeignTypeExt {
  fn additional_method(&self);
}

impl ForeignTypeExt for ForeignType {
  fn additional_method(&self) { ... }
}
```

也可以为实现了某个外部 trait 的所有类型定义扩展 trait，效果相当于给外部 trait 添加默认方法。

```rust
extern crate foreign_crate;
use foreign_crate::ForeignTrait;

trait ForeignTraitExt {
  fn additional_method(&self);
}

impl<T: ForeignTrait> ForeignTraitExt for T {
  fn additional_method(&self) { ... }
}
```

理由

扩展 trait 与被扩展类型由同一个团队维护，有助于避免原类型与扩展 trait 之间、或两个扩展 trait 之间发生方法名冲突。

<a id="important-traits"></a>

### 重要 trait 的具体建议

*   **含公开字段的类型**。考虑实现所有子字段都已实现的 trait。

*   **错误类型**。尽可能实现 `Copy` trait。`Copy` 类型可以按值传递而无须转移所有权，因此更易管理和传播。如果错误必须包含非 `Copy` 字段（如 `String`），就无法这样做。

*   **`Copy`**。只要有合理把握认为该类型将来仍会是 `Copy`，就实现它。

*   **`Clone`**。大多数类型都应实现 `Clone`，除非它们表示某种外部资源。

*   **`Default`**。若类型实现了 `new()` 或以其他方式具备默认状态，就实现它。相关背景见 Clippy 检查项 [`new_without_default`](https://rust-lang.github.io/rust-clippy/master/index.html#new_without_default)。

*   **`PartialEq`** / **`Eq`**。若希望用户使用 `==` 运算符，优先考虑实现 `PartialEq`，再考虑 `Eq`。实现 `Eq` 还需要满足自反性，详见 <https://doc.rust-lang.org/std/cmp/trait.Eq.html>。

*   **`PartialOrd`** / **`Ord`**。若希望用户使用 `<` 或 `>` 运算符，优先考虑实现 `PartialOrd`，再考虑 `Ord`。实现 `Ord` 还需要满足全序关系，详见 <https://doc.rust-lang.org/std/cmp/trait.Ord.html>。

*   **映射的键**

    *   如果认为某个类型很可能作为映射的键，或以其他方式用于缓存，请实现 `Hash` 和 `Eq`。
    *   如果该类型还有明确的全序关系，则实现 `Ord` 及其所需的其他 trait。

<a id="from-impls"></a>

### 为重要的 `From` 实现配备显式构造方法

如果类型有重要的 `From` 实现，预计它会是构造该类型的主要方式之一，请添加固有的 `::new()`、`::new_from_foo()` 或 `::from_foo()` 方法。

<a id="options-should-implement-default"></a>

### 选项结构体应实现 Default

所有字段均公开、主要用来为函数集中保存选项的结构体应实现 `Default`。

理由

这样能方便地使用结构体更新语法（`Struct { a: 0, ..Default::default()}`）。

<a id="concurrency"></a>

## 并发

<a id="poison"></a>

### 处理中毒状态

无论使用场景多么诱人，都不要绕过已中毒的互斥锁去获取其内部数据。

<a id="async-await-chrome"></a>

### 不要使用 `async` / `.await` <span class="chrome">[chrome]</span>

在 Chromium 中不要使用 `async` / `.await`。

<a id="std-thread"></a>

### 不要通过 Rust 标准库启动新线程 <span class="chrome">[chrome]</span>

在 Chromium 中优先使用序列，少用线程。

<a id="fuchsia-mutex"></a>

### 使用 `fuchsia_sync::Mutex` <span class="fuchsia">[Fuchsia]</span>

使用 Fuchsia 的互斥锁类型，避免使用 `std::sync` 或 `parking_lot` 中的类型。

<a id="macros"></a>

## 宏

考虑如何表达 API 时，按以下优先顺序选择。

-   常规 Rust 函数、类型、trait、对象和模块。（尽可能避免宏、代码生成和元编程。）

-   `macro_rules!` 风格的宏。

-   其他代码生成策略（如 `genrule`）。

-   `proc_macro` 宏。

决定使用宏或代码生成时，请权衡收益与以下成本。

-   IDE、Code Search 和其他开发工具对使用宏的代码支持较差。
-   宏可能衍生出语言的方言，让工程师更难跨代码库的不同部分开展工作。
-   大规模变更更难实施，成本也更高。

理由

**优先使用宏以外的机制**。宏可能衍生出语言的方言，让工程师难以在整个代码库中工作。看到宏调用时，读者对代码行为能作出的假设更少。与普通 Rust 代码相比，宏更难写对。

**简单的代码生成使用 `macro_rules!`**。Rust 宏操作抽象语法树（AST），因此比基于文本的代码生成更不容易出错。

<a id="naming"></a>

## 命名

<a id="naming-methods"></a>

### 方法命名

遵循 Rust 标准库的方法命名风格。另请参阅 Comprehensive Rust 课程的[命名约定](https://google.github.io/comprehensive-rust/idiomatic/foundations-api-design/predictable-api/naming-conventions.html)。

具体注意事项如下。

*   使用 `as_...()`、`to_...()` 或 `into_...()` 等前缀时，遵循相应的 `self` 约定。另见 Rust API 指南的[这一节](https://rust-lang.github.io/api-guidelines/naming.html#ad-hoc-conversions-follow-as_-to_-into_-conventions-c-conv)及 Clippy 检查项 [`wrong_self_convention`](https://rust-lang.github.io/rust-clippy/master/index.html#wrong_self_convention)。

<a id="lifetimes"></a>

### 生命周期命名

生命周期应使用描述性名称，尤其是类型的生命周期。

例外

*   用于极其通用的抽象（如 `Cow`）的类型生命周期。
*   适用时可以使用匿名生命周期（`'_`）。
*   如果只表达方法输入和输出之间的关系，或局部高阶生命周期约束（`for<'a>`）需要，可以用单字符生命周期名。这类局部生命周期最多用两个，更多时强烈建议使用描述性名称。

<a id="generic-parameters"></a>

### 泛型参数命名

泛型参数应使用与所表示事物相关的简短名称，可以是一个或多个字符。单字母也可以，但应对对象类型有所提示，最好取自最重要的 trait 约束。

在约束较少的上下文中可以用 `T` 或 `U`，例如 `Vec<T>` 这样面向大多数类型的 API。

<a id="naming-extension-traits"></a>

### 扩展 trait 命名

为[扩展 trait](#extension-traits) 命名时，名称应加 `~Ext` 后缀（如 `ForeignTypeExt`）。

<a id="naming-initialization-functions"></a>

### 初始化函数命名

为初始化函数命名时遵循以下准则。

*   构造函数使用 `new()`，有多个时使用 `new_with_foo()`。如果构造函数返回 `Result`，则使用 `try_new()`。

*   值到值的转换使用 `from_foo()`，同时提供相应的 `From` 实现。判断哪些操作属于值到值的转换，详见[此处](https://doc.rust-lang.org/std/convert/trait.From.html#when-to-implement-from)。

<a id="avoid-abbreviations"></a>

### 避免缩写

不要使用项目以外的人不太可能知道的缩写（尤其是首字母缩略词和首字母缩写）。不要通过删除单词中的字母来缩写。

另请参阅 [Google C++ 风格指南](https://google.github.io/styleguide/cppguide.html#General_Naming_Rules)。

例外

*   维基百科收录的常用缩写。
*   不太可能令项目外人员困惑的缩写，如 `IpAddr`。由你和审查者共同判断。总体上仍倾向于不缩写。

<a id="writing-doc"></a>

## 何时及如何编写文档

为公开 API 添加文档注释，可用 `missing_docs` 检查项辅助检查。

文档注释的最佳实践如下。

*   考虑加入示例。无须每个函数都有示例，但*总要有地方*用示例涵盖足够多的功能，让读者了解 crate 的用法。

*   对于可能因输入格式错误而 panic 的函数，务必说明触发 panic 的情况。

*   明确记录 unsafe 函数和 trait 必须满足的不变量。

*   生命周期参数通常无须专门写文档。有[表意清晰的名称](#lifetimes)和函数签名就够了，用文字重复签名只会增加阅读负担。只有当生命周期体现了单凭签名无法说明的契约时，才需要在文档中解释。例如，可以说明 `'scope` 和 `'env` 这两个生命周期在 [`std::thread::scope`](https://doc.rust-lang.org/std/thread/fn.scope.html#lifetimes) 中各自代表什么。遇到这种少见的情况，请在 `# Lifetimes` 标题下说明。

*   正确使用大小写和标点。

*   不要解释编程语言的基础知识。例如，避免以下写法。

    ```rust
    struct MockFileSystem { ... }

    /// A mock implementation of the FileSystem trait, intended to be used in unit tests.
    impl FileSystem for MockFileSystem
    ```

例外

*   注释应补充代码本身无法表达的信息。如果没有值得补充的内容，宁可省略注释，也不要简单重复函数名。例如，不要这样写（此时可以用 `allow` 放宽检查）。

    ```rust
    /// Removes an element.
    pub fn remove_element() -> Element {}
    ```

*   通常可以省略各枚举变体的文档，尤其是名称本身已经很清楚时。

**文档注释的格式**

编写文档注释时遵循以下准则。

*   用 `///` 注释为其后的项编写文档，例如函数、结构体、枚举、trait 和类型别名。
*   用 `//!` 注释为模块或库本身编写文档。这些注释放在文件顶部。
*   遵循 [Rust 官方风格指南关于文档注释的规则](https://doc.rust-lang.org/nightly/style-guide/#doc-comments)。
*   使用 Markdown 语法。
*   非文档类注释用普通注释语法（`//`），例如实现注释、用户不关心的 TODO、注释掉的源代码等。
*   优先用 `///` 和 `//!` 注释直接编写文档，尽量避免通过宏生成文档。这样在查看或修改源代码时就能直接阅读文档。

文档注释（`///` 和 `//!`）和普通注释（`//`）可以混用，甚至鼓励这样做。如果一件事要写进公开文档，另一件事要作为实现细节记录，就两种都用！例如下方所示。

<div class='goodcode'></div>

```rust
/// Finds the first `FooItem` with the given `name`, or `None` if not present.
// TODO: example.com/12345 - `name` should be &str, not String.
pub fn get_named(items: &[FooItem], name: String) -> Option<&FooItem> {...}
```

理由

许多语言（虽非全部）对文档注释和实现注释有不同的书写约定，例如多加几个 `*` 字符。Rust 和 Python 尤为突出，它们还为此提供了完全不同的语法。这给 Rust 生态带来了切实的好处。

*   工具可以读取文档注释，例如 `rustdoc` 等文档生成器、IDE 功能和 Kythe。
*   文档注释有标准结构和格式规则（Markdown），这些工具因此能展示富文本。
*   静态检查能发现文档注释语法使用不当的情况（如给表达式而非可编写文档的项加文档注释），从而及早发现文档错误。只要静态检查不报错，就能保证文档工具识别这些注释，减少编写文档过程中的不稳定性和不确定性。
*   文档注释是抽象语法树的一部分，因此宏可以生成和读取它们，包括 `macro_rules!` 宏和过程宏。

<a id="other-features"></a>

## 其他 Rust 特性

<a id="unsafe"></a>

### unsafe 代码

只有无法用安全代码实现相同功能时，才编写 unsafe 代码。

如果确实必须编写 unsafe 代码，请遵循以下规则。

*   用安全的抽象封装 unsafe 代码，尽量与业务逻辑隔离。理想情况下，应将 unsafe 代码放在独立的 crate 中，除标准库外尽量不引入依赖。
*   为不安全抽象编写 `# Safety` 文档注释，说明如何正确使用这些抽象以保证安全。
*   在 `unsafe` 块和实现的上方添加以 `SAFETY:` 开头的安全性注释，解释代码为何正确。
*   给出使用 unsafe 代码的技术理由。可根据情况为单个 unsafe 块说明理由，也可概括说明整个文件或构建目标的理由。说明应回答以下问题。
    *   为什么没有采用功能等价的安全写法？
    *   如果是出于性能考虑，有基准测试吗？

<a id="unstable-features"></a>

### 禁用不稳定特性

不要使用不稳定特性。

例外

*   <span class="android">Android</span> 嵌入式编程可能需要某些不稳定特性。启用前必须审查，以便寻找替代方案。如果某项特性确实是正确构建产物所必需的，通常会获批。
*   <span class="chrome">Chrome</span> 风格裁定者可以对整个代码库统一批准少量特性。通常只有明确有望稳定下来的特性才会获批。
*   <span class="fuchsia">Fuchsia</span> 参见[相关指南](https://fuchsia.dev/fuchsia-src/development/languages/rust/unstable)。

<a id="getters-and-setters"></a>

### 取值方法和设值方法

编写取值和设值方法并命名时，遵循以下准则。

*   `foo()` 用于返回 `&T` 的取值方法。也可以按值返回 `T`，前提是 `T: Copy`。
*   `foo_mut()` 用于返回 `&mut T` 的取值方法。
*   `take_foo()` 用于“清空”当前值（设为 `None` 或其他默认状态）并返回旧值的取值方法。
*   `set_foo()` 用于按值接受 `T` 的设值方法。
*   `with_foo()` / `with_mut_foo()` 用于通过闭包操作的访问器（详见[下文](#closure-accessors)）。调用形式为 `object.with_foo(|foo| frob(foo))`。
*   `replace_foo()` 用于返回旧值的设值方法。

示例

```rs
impl Stuff {
   fn foo(&self) -> &Foo { ...  }
   fn foo_mut(&mut self) -> &mut Foo { ... }

   /// Sets "baz" property to `None` and returns the old value.
   fn take_baz(&mut self) -> Option<Baz> { ... }

   fn set_foo(&mut self, foo: Foo) { ... }

   /// Calls `f` with a borrow of the "bar" property.
   /// Returns the return value of `f`.
   fn with_bar<R>(&self, f: impl FnOnce(&Bar) -> R) -> R { ... }

   /// Calls `f` with a mutable borrow of the "bar" property.
   /// Returns the return value of `f`.
   fn with_mut_bar<R>(&self, f: impl FnOnce(&mut Bar) -> R) -> R { ... }

   /// Sets "foo" property to `foo` and returns the old value.
   fn replace_foo(&mut self, foo: Foo) -> Foo  { ... }
}
```

<a id="closure-accessors"></a>

#### 接受闭包的访问器详解

接受闭包的访问器（`.with_foo()`）通常以 `object.with_foo(|foo| do_something_with(foo))` 的形式调用。以下情况适合采用这种做法。

*   属性位于内部可变性包装类型（如 `Mutex` 或 `RefCell`）中时。这些机制需要把对属性的访问限制在某个作用域内，闭包恰好提供了这个作用域。通常这比直接返回实现该作用域的 RAII 对象（如 `MutexGuard<T>`）更合适，因为后者会暴露实现细节。

*   属性修改后需要后续处理或验证，却无法使用 `set_foo()` 访问器时（例如克隆属性值代价过高，或者根本不能克隆）。

`with_foo()` 访问器通常允许闭包返回一个值，并将其作为 `with_foo()` 的返回值传递给调用者。

如果需要两个接受闭包的访问器，分别提供只读访问和可变访问，通常命名为 `with_foo()` 和 `with_mut_foo()`。否则，可变访问器也常用 `with_foo()`。

<a id="expected-api-sets"></a>

### 配套实现用户预期的 API

如果实现 `len()`，也请实现 `is_empty()`。相关背景见 Clippy 检查项 [`len_without_is_empty`](https://rust-lang.github.io/rust-clippy/master/index.html#len_without_is_empty)。

<a id="doc-hidden"></a>

### 不要访问不归自己维护且标记为 `#[doc(hidden)]` 的项

将标记为 `#[doc(hidden)]` 的项视为私有项。除非你负责维护相关代码，否则不要访问。

<a id="const-functions"></a>

### 慎用 `const` 函数

只有预计公开函数今后仍能保持 `const` 属性时，才将其标记为 `const`。如果能承诺在发生变化时帮助调用方迁移，也可以这样做。

理由

将 `const` 函数改成普通函数会破坏兼容性。

<a id="operator-overloads"></a>

### 避免出于非数学目的重载运算符

重载运算符应遵循其原有的数学或逻辑用途，不能仅仅为了让代码更简短而当作“语法糖”。

<a id="non-exhaustive-enums"></a>

### 公开枚举应添加 `#[non_exhaustive]`

如果枚举是其他团队使用的公共 API 的一部分，给它加上 `#[non_exhaustive]` 标记。

例外

*   枚举永远不会改变。例如以下两类。
    *   描述现有概念体系的枚举（如 `enum Color { Red, Green, Blue }`）。
    *   只有两种状态、可以用布尔值表示的枚举（如 `enum Visibility { Visible, Hidden }`）。
*   枚举将来*可能*改变，但你承诺通过大规模变更修复由此造成的兼容性问题。

相关背景见 Clippy 检查项 [`exhaustive_enums`](https://rust-lang.github.io/rust-clippy/master/index.html#exhaustive_enums)。

理由

给枚举添加 `#[non_exhaustive]` 标记会强制用户包含通配符分支（`_ => ...`），用于 `match` 语句中。这能确保将来添加枚举变体后，原有代码仍能编译。

这条规则对于跨团队使用的枚举尤为重要，因为兼容性破坏可能影响很大。只在少数地方使用的枚举影响有限，可以忽略此规则。

<a id="non-exhaustive-structs"></a>

### 含公开字段的公开结构体应添加 `#[non_exhaustive]`

如果带公开字段的结构体是其他团队使用的公共 API 的一部分，应标记为 `#[non_exhaustive]`。

例外

*   结构体字段不太可能改变，例如描述现有概念体系（如 Rectangle 类型），或审查者有其他充分理由确信这些字段不会改变。
*   结构体字段将来*可能*改变，但你承诺通过大规模变更修复由此造成的兼容性问题。
*   你希望用户可以使用函数式记录更新（FRU）语法（`Person { name: "foo", ..Default::default() }`）初始化结构体。

理由

给字段全部公开的结构体添加字段（即使是私有字段）会破坏兼容性，因为调用者再也无法在结构体字面量中列出所有字段。

对于 `#[non_exhaustive]` 结构体，只有同一 crate 中的代码才能用结构体字面量语法构造实例。这样添加新的私有字段就不会影响用户。

这条规则对于跨团队使用的结构体尤为重要，因为兼容性破坏可能影响很大。只在少数地方使用的结构体影响有限，可以忽略此规则。

<a id="must-use-on-functions"></a>

### 函数上的 `#[must_use]`

在以下情况下给函数加上 `#[must_use]` 标记。

*   调用者一旦忽略返回值就无法正确使用函数。例如 `HashMap::get()` 这样的纯函数（无副作用的函数）。

*   返回值表示错误或包含函数行为的其他关键信息的函数。如果返回类型已标记为 `#[must_use]`（如 `Result`），函数本身就无须再标记 `#[must_use]`。

<a id="must-use-on-types"></a>

### 类型上的 `#[must_use]`

如果某个类型专门用作函数的返回值，而这些函数按[上述规则](#must-use-on-functions) 本应标记为 `#[must_use]`，就将 `#[must_use]` 标记加在该类型上。

示例

*   该类型是错误类型（类似 `Result` 或 `StatusOr`）。

*   该类型表示惰性求值的计算。也就是说，单独调用函数并不执行操作，只有访问返回值才会产生期望的副作用。

<a id="global-initialization"></a>

### 不要在 `main()` 之前运行代码

不要让代码在 `main()` 之前运行，例如通过 [ctor crate](https://docs.rs/ctor/latest/ctor/) 等技术提前运行。

## 实现注意事项

<a id="type-inference"></a>

### 不要过度依赖类型推断

显式标注足够多的类型，让熟悉代码库的人能判断其余推断出来的类型。

优先在变量声明处标注类型，少用 [turbofish 语法](https://doc.rust-lang.org/reference/glossary.html#turbofish)。如果编译器要求使用 turbofish，通常可以加一个 `_` 推断标记。

以下情况通常应加上类型。

*   调用返回泛型的方法时，例如 `.into()` 或 `.parse()`。
*   复杂迭代器链的结果。

<a id="dont-check-then-unwrap"></a>

### 优先使用模式匹配，避免先检查再 unwrap

即使输入数据保证不会发生 panic，也要避免使用存在 panic 可能的操作。例如，对已知有效的值，用模式匹配向编译器证明其有效性，避免直接使用 `Option::unwrap`。

<div class='goodcode'></div>

```rust
// Good: The match arm proves to the compiler that `x` is `Some`.
// A panic is obviously not possible.
if let Some(value) = option {
    use_value(value);
}
```

<div class='badcode'></div>

```rust
// Bad: Correctness of `unwrap` relies on a runtime check that `option` is `Some`.
if option.is_some() {
    use_value(option.unwrap());
}
```

<a id="expect-over-unwrap"></a>

### 优先使用 `expect` 代替 `unwrap`

如果某个不变量无法用类型系统表达，因而必须允许 panic，优先用 `expect` 代替 `unwrap`，以便说明原因。

<a id="non-exhaustive-enum-matching"></a>

### 匹配 `non_exhaustive` 枚举时不要遗漏模式

在 `match` 语句中匹配 `non_exhaustive` 枚举时，尽量列出所有枚举变体。

如果不关心某些变体，把它们放在通配符分支里。如果*只*关心某些特定变体，使用 `if let` 或 `let … else {}`。

示例

```rust
#[non_exhaustive]
pub enum Shape {
    Circle,
    Square,
    Triangle,
}
```

<div class='goodcode'></div>

```rust
fn process_shape(shape: Shape) {
  match shape {
    Shape::Circle => println!("It's a circle"),
    Shape::Square => println!("It's a square"),
    // Triangle and any future variants don't require any actions.
    Shape::Triangle | _ => {}
  }
}
```

<div class='goodcode'></div>

```rust
fn process_shape(shape: Shape) {
  if let Shape::Circle = shape {
    println!("It's a circle");
  }
}
```

<div class='badcode'></div>

```rust
fn process_shape(shape: Shape) {
  match shape {
    Shape::Circle => println!("It's a circle"),
    _ => {}
  }
}
```

例外

*   只关心某些特定变体，*并且* `match` 比 `if let` 更清晰。

<a id="assertion-context"></a>

### 用上下文字符串说明断言

有些断言一目了然，但很多断言都适合补充上下文，说明断言为什么应该成立，或什么情况导致断言失败。使用 `assert!` 的可选格式字符串参数提供这些信息。

始终考虑是否要补充上下文，以下情况尤其如此。

*   如果你正打算给断言加注释，请改用格式字符串。这样说明文字也会出现在日志中。
*   如果预计用户会看到失败的断言，易读的文字说明比 Rust 表达式更有帮助。
*   如果记录某个值有助于理解断言失败的原因。
*   如果需要明确断言失败意味着以下哪种情况。
    *   调用方误用了 API（应修改 API 用法），或者
    *   实现存在缺陷（调用方应提交缺陷报告）。

示例

**解释断言为什么应该成立**

<div class='goodcode'></div>

```rust
    assert!(
        values.is_sorted(),
        "`values` is populated from a `PriorityQueue`, so we expect it to be sorted"
    );
```

**记录数值以说明断言失败的原因**

<div class='goodcode'></div>

```rust
assert!(refund > 0, "Refund must be positive, got {refund:?}");
```

**指出 API 使用不当**

<div class='goodcode'></div>

```rust
impl Database {
    ...

    fn execute_query(&self, query: &str) {
        assert!(self.stream.is_some(), "Call connect() before executing queries");
    }

    ...
}
```

**不要用上下文字符串简单重复断言条件**

<div class='badcode'></div>

```rust
assert!(values.is_sorted(), "values should always be sorted");
```

<a id="combinator-chains"></a>

### 直接迭代更清楚时，不要用迭代器组合子链

避免以损害可读性的方式使用组合子链。具体规则如下。

*   避免冗长复杂的组合子链。
*   不要在 `for` 循环头部构造组合子链。先把组合子链赋给变量，再在 `for` 循环中消费该变量。
*   除非有充分理由，否则避免使用 `Iterator::for_each`。通常 `for` 循环更容易阅读。

当链较短，或组合子本身封装了大量原本要在相应 `for` 循环中手写的逻辑时，*更适合*用组合子。

示例

**复杂的组合子链**

下面的组合子链包含条件判断，还修改外部状态，因此难以阅读。

<div class='badcode'></div>

```rust
let mut error_count = 0;
let _processed_items: Vec<_> = items
    .into_iter()
    .map(transformation_that_may_fail)
    .map(|result| {
        if result.is_err() {
            error_count += 1;
        }
        result
    })
    .filter_map(Result::ok)
    .collect();
```

对应的 `for` 循环更容易读。

<div class='goodcode'></div>

```rust
let mut error_count = 0;
let mut processed_items = Vec::with_capacity(items.len());

for item in items {
    match transformation_that_may_fail(item) {
        Ok(val) => processed_items.push(val),
        Err(_) => error_count += 1,
    }
}
```

**for 循环中的组合子链**

避免在 `for` 循环头部构造组合子链。

<div class='badcode'></div>

```rust
for bug in bug_descriptions
    .iter()
    .filter_map(|description| parse_bug_description(description).ok())
    .filter(|bug| bug.priority <= Priority::P1)
{
    assign_bug(bug);
}
```

先将组合子链赋给变量。这样既让代码更简洁，变量名也能说明组合子链的作用。

<div class='goodcode'></div>

```rust
let urgent_bugs = bug_descriptions
    .iter()
    .filter_map(|description| parse_bug_description(description).ok())
    .filter(|bug| bug.priority <= Priority::P1);

for bug in urgent_bugs {
    assign_bug(bug);
}
```

**何时优先使用组合子链**

以下示例更适合使用组合子链。

<div class='goodcode'></div>

```rust
let threshold_exceeded = values.iter().any(|&v| v > threshold);
```

对应的 for 循环更难阅读，还重新实现了 `any()` 已有的逻辑。

<div class='badcode'></div>

```rust
let mut threshold_exceeded = false;
for v in values {
  if v > threshold {
    threshold_exceeded = true;
    break;
  }
}
```

<a id="catch-unwind"></a>

### 不要调用 `panic::catch_unwind`

自有 Rust 代码中禁止使用 `panic::catch_unwind`。

理由

Rust 代码可能用于许多环境，而 `panic::catch_unwind` 只有在使用 `panic=unwind` 的环境中才能正常工作。虽然生产环境二进制程序最终如何处理 panic 尚未确定，但 Chrome、Android 和 Fuchsia 都要求使用 `panic=abort`。

<a id="prefer-format-or-write"></a>

### 拼接和替换优先使用 `format!` / `write!`

下列情况下优先使用 `format!()` 和 `write!()`。

*   拼接两个以上的字符串。例如，用 `format!("{a}{b}{c}")` 代替 `a + b + c`。
*   替换字符串字面量中的部分内容（避免使用 `str::replace`）。

理由

*   与使用 `format!` 和 `write!` 时相比，用 `+` 拼接字符串需要更多次分配内存。
*   优先使用标准格式字符串，不要自行发明模板语法。

<a id="test-framework"></a>

## 采用相应代码库的测试框架

大多数代码库使用自己的专用测试框架，通常不用 `#[test]`。

*   <span class="chrome">Chrome</span> 使用 [rust_gtest_interop](https://source.chromium.org/chromium/chromium/src/+/main:testing/rust_gtest_interop/)。它能把 Rust 测试集成到 C++ 测试二进制文件中。

*   <span class="fuchsia">Fuchsia</span> 使用 `#[fuchsia::test]`。详见[此处](https://fuchsia.dev/fuchsia-src/development/languages/rust/testing.md)。
