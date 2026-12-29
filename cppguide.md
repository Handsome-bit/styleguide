# Google C++ 风格指南

<style>
h5 > a.anchorjs-link,
h6 > a.anchorjs-link {
  display: none;
}
</style>

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<!-- GitHub pages run markdown through Liquid templating which uses two open
     braces which also shows up in our code examples. Disable parsing for the
     whole document as we don't use Liquid templating anywhere -- the HTML
     conversion is via Kramdown.

     NB: Must come after the [TOC].
     {% raw %} -->

<a id="Background"></a>

## 背景

C++ 是 Google 许多开源项目的主要开发语言之一。每位 C++ 程序员都知道，这门语言功能强大，但也因此变得复杂，让代码更容易出错，更难阅读和维护。

本指南详细说明编写 C++ 代码时应当遵循和避免的做法，帮助大家控制这种复杂性。这些规则既要让代码库易于管理，也要让程序员能有效利用 C++ 的语言特性。

我们把编写 C++ 代码时遵循的约定统称为*风格*，也称为可读性。用“风格”一词其实不够贴切，因为这些约定涉及的内容远远超出了源文件的排版。

Google 开发的大部分开源项目都遵循本指南的要求。

本指南假定读者已经熟悉 C++，不讲解语言基础。

请注意，本指南中的许多代码片段本身并不符合良好的编程风格！即使是用来展示良好风格和格式的示例，也常常不适合直接提交。许多示例省略了实际代码中必不可少的注释或技术细节。已有的注释也常常放在不寻常的位置，用来说明规则或示例本身。请勿照搬这些片段作为实际代码的模板。

<a id="Goals"></a>

### 风格指南的目标

为什么要编写这份文档？

本指南有几个核心目标，它们解释了制定每条规则的**根本原因**。先讲清这些目标，大家讨论时就有了共同的依据，更多人也能了解我们为什么制定这些规则，又为什么做出某些取舍。了解每条规则的目的后，就更容易判断什么时候可以破例（有些规则确实允许例外），以及要修改某条规则，需要提出怎样的理由或替代方案。

目前，我们认为风格指南应当实现以下目标。

**每条规则都应当值得记住**
:   风格规则带来的收益必须足够大，才值得要求所有工程师记住它。衡量收益时，要看没有这条规则，代码库会怎样。因此，即使某种做法危害很大，如果本来就几乎没人会这么做，禁止它的收益也可能很小。这条原则主要解释了为什么我们没有制定某些规则。例如，`goto` 违反了下文的许多原则，但它本就极少出现，所以风格指南没有讨论它。

**优先考虑阅读代码的人**
:   我们的代码库及其中的大多数组件预计都会长期使用。对大多数代码来说，阅读花费的时间会超过编写花费的时间。因此，我们优先考虑普通工程师阅读、维护和调试代码时的体验，必要时可以牺牲一些编写时的便利。这条原则的一个常见应用是“给读者留下线索”。如果一段代码有出人意料或不同寻常的行为（例如转移指针的所有权），在使用处给出文字提示就很有价值。例如，`std::unique_ptr` 能在调用处清楚地表明所有权发生了转移。

**与现有代码保持一致**
:   整个代码库采用统一的风格，让我们能专注于其他更重要的问题。一致性也有助于自动化。只有代码符合工具的预期，格式化代码或调整 `#include` 的工具才能正常工作。许多以“保持一致”为由制定的规则，归根结底就是“选定一种做法，别再纠结”。在这些问题上，允许灵活选择的潜在收益抵不上大家为此争论的成本。不过，一致性也有其适用范围。缺乏明确的技术依据和长远方向时，可以靠它来作取舍。局部的一致性更重要，例如一个文件或一组紧密相关的接口内部的一致性。通常不应以保持一致为由沿袭旧风格，却忽略新风格的好处，或忽略代码库会随时间推移逐渐向新风格靠拢的趋势。

**适当遵循 C++ 社区的通行做法**
:   与其他组织使用 C++ 的方式保持一致，和在自己的代码库里保持一致同样有价值。如果 C++ 标准中的某个特性能解决问题，或者某种惯用法广为人知且普遍受到认可，就有理由采用它。不过，标准特性和惯用法有时存在缺陷，或在设计时没有考虑我们代码库的需求。这时可以酌情限制或禁止使用标准特性，详见下文。有时我们更愿意选用自研库或第三方库，可能因为我们认为它们优于 C++ 标准库，也可能因为把代码库迁移到标准接口不够划算。

**避免出人意料或有危险的语言结构**
:   C++ 的一些特性看似简单，却可能产生意料之外的效果，甚至带来危险。本指南中的一些限制旨在避免这些陷阱。此类限制很难获得豁免，因为破例往往会直接危及程序的正确性。

**避免使用普通 C++ 程序员难以掌握或维护的语言结构**
:   某些 C++ 特性会使代码变得复杂，可能不适合普遍使用。在用途广泛的代码中，较难掌握的语言结构可能更容易被接受，因为复杂实现带来的收益会随着广泛使用而放大，而在接触代码库的新部分时，也无须再次付出理解这些复杂性的成本。如有疑问，可以向项目负责人申请豁免这类规则。这对我们的代码库尤为重要，因为代码负责人和团队成员都会变化。即使现在所有接触某段代码的人都理解它，也不能保证几年后仍是如此。

**考虑代码库和团队的规模**
:   代码库超过一亿行，工程师数以千计，一个人的某些失误或图省事的做法可能让许多人付出高昂代价。例如，避免污染全局命名空间就尤为重要。在数亿行的代码库中，名称冲突很难处理，而如果人人都把东西放进全局命名空间，冲突就很难避免。

**必要时为优化让步**
:   有时性能优化既必要又合理，即使它与本文档的其他原则相冲突。

本文档力求在合理限制的范围内提供尽可能多的指导。一如既往，判断应以常识和良好的品味为准。这里特指整个 Google C++ 社区确立的惯例，个人或团队的偏好并不足以作为依据。对巧妙或不寻常的结构要持怀疑态度，谨慎使用。没有明令禁止并不意味着可以随意使用。请自行判断，拿不准时尽管向项目负责人征求意见。

<a id="C++_Version"></a>

## C++ 版本

目前，代码应以 C++20 为目标标准，即不应使用 C++23 的特性。本指南会随时间推移积极跟进新版 C++ 标准。

不要使用[非标准扩展](#Nonstandard_Extensions)。

在项目中使用 C++17 和 C++20 的特性前，请考虑向其他环境移植的可行性。

<a id="Header_Files"></a>

## 头文件

一般来说，每个 `.cc` 文件都应有对应的 `.h` 文件。常见的例外包括单元测试，以及内容很少的 `.cc` 文件（只含一个 `main()` 函数）。

正确使用头文件能显著影响代码的可读性、体积和性能。

以下规则将帮助你避开使用头文件时的各种陷阱。

<a id="Self_contained_Headers"></a>

### 头文件应自包含 []() {#The_-inl.h_Files}

头文件应当自包含（能单独编译），并以 `.h` 结尾。供其他文件包含的非头文件应以 `.inc` 结尾，并且应尽量少用。

所有头文件都应自包含。使用者和重构工具在包含头文件时应无须满足特殊条件。具体来说，头文件应有[头文件保护宏](#The__define_Guard)，并包含自己所需的所有其他头文件。

如果头文件声明了 inline 函数或使用者将实例化的模板，那么这些函数和模板的定义也必须放在该头文件或它包含的文件中。不要把这些定义移到需要另行包含的头文件（`-inl.h`）中。过去常有这种做法，现在已不再允许。如果某模板的所有实例化都发生在同一个 `.cc` 文件中，无论是因为全部采用[显式实例化](https://en.cppreference.com/w/cpp/language/class_template#Explicit_instantiation)，还是因为只有这个 `.cc` 文件能访问定义，都可以将模板定义留在该文件内。

极少数供其他文件包含的文件并不自包含，通常是因为它们要在另一文件的中间等不寻常的位置被包含。这些文件可能没有[头文件保护宏](#The__define_Guard)，也可能不包含自身所依赖的头文件。请为这类文件使用 `.inc` 扩展名。尽量少用这类文件，能用自包含头文件时就优先用它。

<a id="The__define_Guard"></a>

### #define 保护宏

所有头文件都应使用 `#define` 保护宏来防止重复包含。宏名应采用 <code><i>&lt;PROJECT&gt;</i>&#95;<i>&lt;PATH&gt;</i>&#95;<i>&lt;FILE&gt;</i>&#95;H&#95;</code> 的格式。

为保证唯一性，宏名应以文件在项目源码树中的完整路径为基础。例如，文件 `foo/src/bar/baz.h` 在项目 `foo` 中应采用以下保护宏。

<div class='goodcode'></div>

```cpp
#ifndef FOO_BAR_BAZ_H_
#define FOO_BAR_BAZ_H_

...

#endif  // FOO_BAR_BAZ_H_
```

<a id="Include_What_You_Use"></a>

### 直接包含所用符号的头文件

如果源文件或头文件引用了在别处定义的符号，就应直接包含专门提供该符号声明或定义的头文件。除此以外，不应出于其他原因包含头文件。

不要依赖间接包含。这样人们就能从头文件里移除不再需要的 `#include` 语句，而不影响使用者。这也适用于关联头文件。`foo.cc` 如果使用了 `bar.h` 中的符号，就应直接包含它，即使 `foo.h` 已经包含了 `bar.h`。

<a id="Forward_Declarations"></a>

### 前置声明

尽可能避免前置声明，直接[包含所需的头文件](#Include_What_You_Use)。

##### 定义

“前置声明”是没有附带相应定义的实体声明。

<div class='neutralcode'></div>

```cpp
// In a C++ source file:
class B;
void FuncInB();
extern int variable_in_b;
ABSL_DECLARE_FLAG(flag_in_b);
```

##### 优点

*   前置声明能节省编译时间，因为 `#include` 会迫使编译器打开更多文件、处理更多输入。
*   前置声明可以减少不必要的重新编译。使用 `#include` 时，头文件中无关的改动也可能让你的代码更频繁地重新编译。

##### 缺点

*   前置声明可能隐藏依赖关系，导致头文件变更时使用方的代码跳过必要的重新编译。
*   使用前置声明代替 `#include` 语句，会使自动化工具难以找到定义符号的模块。
*   库后续的改动可能使前置声明失效。函数和模板的前置声明可能导致头文件维护者无法对 API 进行原本兼容的修改，例如放宽参数类型、添加带默认值的模板参数或迁移到新命名空间。
*   前置声明 `std::` 命名空间中的符号会导致未定义行为。
*   有时很难判断需要前置声明还是完整的 `#include`。用前置声明替代 `#include` 可能在不知不觉中改变代码的含义。

    <div class='neutralcode'></div>

    ```cpp
    // b.h:
    struct B {};
    struct D : B {};

    // good_user.cc:
    #include "b.h"
    void f(B*);
    void f(void*);
    void test(D* x) { f(x); }  // Calls f(B*)
    ```

    如果把 `#include` 替换为 `B` 和 `D` 的前置声明，`test()` 就会调用 `f(void*)`。

*   前置声明一个头文件中的多个符号，可能比直接用 `#include` 包含它更啰嗦。

*   为使用前置声明而调整代码结构（例如把对象成员改为指针成员），可能使代码变慢、变复杂。

##### 结论

对于不归本项目管理的实体，不要使用前置声明。

对于本项目管理的实体，请遵循以下原则。

*   尽量降低包含声明所在头文件的开销，方便直接包含它。
*   如果包含整个头文件的开销太高，请尝试提高该头文件的编译速度。
*   如果你根据工程经验仔细判断，认为前置声明是解决编译变慢问题的更好办法，就按自己的判断使用前置声明。

<a id="Defining_Functions_in_Header_Files"></a>

### 在头文件中定义函数 []() {#Inline_Functions}

只有函数定义很短时，才在头文件中的声明处直接定义函数。如果因其他原因需要在头文件中定义函数，请放到文件的内部实现部分。必要时用 `inline` 说明符标记，确保定义符合单一定义规则（ODR）。

##### 定义

在头文件中定义的函数有时称为“内联函数”（inline function）。这个说法有多重含义，涵盖以下几种不同但有所重叠的情形。

1.  *在文本中内联*的符号，其定义在声明处就对读者可见。
2.  在头文件中定义的函数或变量*可内联展开*，因为编译器能取得其定义，进行[内联展开](https://en.wikipedia.org/wiki/Inline_expansion)，从而有可能生成效率更高的目标代码。
3.  *符合 ODR* 的实体不会违反[“单一定义规则”](https://en.cppreference.com/w/cpp/language/definition)。在头文件中定义实体时，往往要使用 [inline](https://en.cppreference.com/w/cpp/language/inline) 关键字才能满足这一要求。

虽然函数更容易引起混淆，但这些定义和本节规则同样适用于变量。

##### 优点

*   对于读取和设置属性的简单函数，在声明处直接给出定义能减少重复的样板代码。
*   如上所述，在头文件中定义小函数，编译器通过内联展开*有可能*生成效率更高的目标代码。
*   函数模板和 `constexpr` 函数一般需要在声明它们的头文件中定义，但不一定要放在公开部分。

##### 缺点

*   把函数定义嵌入公开 API 中会使 API 更难浏览，增加读者的理解负担。函数越复杂，负担越重。
*   公开定义会暴露实现细节，这些细节往往是多余的，充其量也只是无害。

##### 结论

只有函数很短（比如不超过 10 行）时，才在公开声明处定义它。较长的函数体应放在 `.cc` 文件中，除非出于性能或技术原因必须放在头文件中。

即使定义必须放在头文件中，也没有充分理由把它放在公开部分。可以将定义放在头文件的内部实现部分，例如类的 [private](#Access_Control) 区域、名称包含 `internal` 的命名空间中，或 `// Implementation details only below here` 之类的注释下方。

一旦把定义放入头文件，就必须确保它符合 ODR。可以显式加上 `inline` 说明符，函数模板以及在首次声明时就在类体内定义的函数则隐式具有 inline 属性。

<div class='goodcode'></div>

```cpp
template <typename T>
class Foo {
 public:
  int bar() { return bar_; }

  void MethodWithHugeBody();

 private:
  int bar_;
};

// Implementation details only below here

template <typename T>
void Foo<T>::MethodWithHugeBody() {
  ...
}
```

<a id="Names_and_Order_of_Includes"></a>

### 包含头文件时的名称和顺序

依次包含关联头文件、C 系统头文件、C++ 标准库头文件、其他库的头文件、本项目的头文件。

项目中所有头文件的路径都应从项目源码目录下一级开始写，不使用 UNIX 目录别名 `.`（当前目录）或 `..`（父目录）。例如，`google-awesome-project/src/base/logging.h` 应按以下方式包含。

<div class='goodcode'></div>

```cpp
#include "base/logging.h"
```

只在库有此要求时，才用尖括号括起要包含的头文件路径。以下几类头文件尤其需要用尖括号。

*   C 和 C++ 标准库头文件（如 `<stdlib.h>` 和 `<string>`）。
*   POSIX、Linux 和 Windows 系统头文件（如 `<unistd.h>` 和 `<windows.h>`）。
*   极少数第三方库（third_party）的头文件（如 `<Python.h>`）。

如果 <code><var>dir/foo</var>.cc</code> 或 <code><var>dir/foo_test</var>.cc</code> 的主要用途是实现或测试 <code><var>dir2/foo2</var>.h</code> 中的内容，请按以下顺序包含头文件。

1.  <code><var>dir2/foo2</var>.h</code>。
2.  空行
3.  C 系统头文件和其他用尖括号括起、扩展名为 `.h` 的头文件，如 `<unistd.h>`、`<stdlib.h>`、`<Python.h>`。
4.  空行
5.  C++ 标准库头文件（无扩展名），如 `<algorithm>`、`<cstddef>`。
6.  空行
7.  其他库的 `.h` 文件。
8.  空行。
9.  本项目的 `.h` 文件。

各非空组之间用一个空行隔开。

采用推荐的顺序后，如果关联头文件 <code><var>dir2/foo2</var>.h</code> 漏掉了任何必需的头文件，<code><var>dir/foo</var>.cc</code> 或 <code><var>dir/foo</var>_test.cc</code> 的构建就会失败。这样，最先看到构建失败的就是负责这些文件的人，其他包的无辜开发者无须先受牵连。

<code><var>dir/foo</var>.cc</code> 和 <code><var>dir2/foo2</var>.h</code> 通常位于同一目录（如 `base/basictypes_test.cc` 和 `base/basictypes.h`），但有时也可能在不同目录。

注意，`stddef.h` 等 C 头文件与相应的 C++ 头文件（`cstddef`）基本可以互换。两种写法都可以，优先与已有代码保持一致。

每组内的头文件应按字母顺序排列。旧代码可能不符合这条规则，方便时应予以修正。

例如，`google-awesome-project/src/foo/internal/fooserver.cc` 可能按以下方式包含头文件。

<div class='goodcode'></div>

```cpp
#include "foo/server/fooserver.h"

#include <sys/types.h>
#include <unistd.h>

#include <string>
#include <vector>

#include "base/basictypes.h"
#include "foo/server/bar.h"
#include "third_party/absl/flags/flag.h"
```

**例外情况**

有时，特定系统的代码需要有条件地包含头文件，可以把这些条件包含语句放在其他包含语句之后。当然，应让系统专用代码尽量简短、集中。示例如下。

<div class='goodcode'></div>

```cpp
#include "foo/public/fooserver.h"

#ifdef _WIN32
#include <windows.h>
#endif  // _WIN32
```

<a id="Scoping"></a>

## 作用域

<a id="Namespaces"></a>

### 命名空间

除少数例外，代码都应放在命名空间中。命名空间应根据项目名称命名，必要时结合项目路径，确保名称唯一。不要使用 *using 指令*（如 `using namespace foo`）。不要使用 inline 命名空间。关于匿名命名空间，参见[内部链接](#Internal_Linkage)。

##### 定义

命名空间把全局作用域划分成独立的具名作用域，有助于避免全局作用域中的名称冲突。

##### 优点

命名空间使大型程序既能避免名称冲突，又能在大部分代码中使用较短的名称。

例如，如果两个项目都在全局作用域中定义了类 `Foo`，这些符号就可能在编译时或运行时冲突。如果各项目都把代码放进各自的命名空间，`project1::Foo` 和 `project2::Foo` 就是两个互不冲突的符号，而各项目命名空间内的代码仍可直接使用 `Foo`，无须加前缀。

inline 命名空间会自动把其中的名称引入外围作用域。请看下面的代码片段。

<div class='neutralcode'></div>

```cpp
namespace outer {
inline namespace inner {
  void foo();
}  // namespace inner
}  // namespace outer
```

表达式 `outer::inner::foo()` 和 `outer::foo()` 可以互换。inline 命名空间主要用于保持不同版本之间的 ABI 兼容性。

##### 缺点

命名空间使判断名称所指向的定义变得复杂，容易引起困惑。

inline 命名空间尤其容易令人困惑，因为名称实际上并不局限于声明它的命名空间。inline 命名空间只有作为更大范围版本管理策略的一部分才有用。

有时必须反复用完全限定名引用符号。如果命名空间嵌套很深，代码就会显得很凌乱。

##### 结论

请遵循以下命名空间使用规则。

*   遵守[命名空间命名](#Namespace_Names)规则。
*   跨多行的命名空间应如示例所示添加结束注释。
*   在包含头文件、定义或声明 [gflags](https://gflags.github.io/gflags/)、前置声明其他命名空间中的类之后，用命名空间包裹源文件其余所有内容。

    <div class='goodcode'></div>

    ```cpp
    // In the .h file
    namespace mynamespace {

    // All declarations are within the namespace scope.
    // Notice the lack of indentation.
    class MyClass {
     public:
      ...
      void Foo();
    };

    }  // namespace mynamespace
    ```

    <div class='goodcode'></div>

    ```cpp
    // In the .cc file
    namespace mynamespace {

    // Definition of functions is within scope of the namespace.
    void MyClass::Foo() {
      ...
    }

    }  // namespace mynamespace
    ```

    较复杂的 `.cc` 文件中可能还有一些细节，如标志或 using 声明。

    <div class='goodcode'></div>

    ```cpp
    #include "a.h"

    ABSL_FLAG(bool, someflag, false, "a flag");

    namespace mynamespace {

    using ::foo::Bar;

    ...code for mynamespace...    // Code goes against the left margin.

    }  // namespace mynamespace
    ```

*   要把生成的协议消息代码放在命名空间中，请使用 `package` 说明符，将它写在 `.proto` 文件中。详见 [Protocol Buffer 包](https://protobuf.dev/reference/cpp/cpp-generated/#package)。

*   不要在 `std` 命名空间中作任何声明，包括标准库类的前置声明。在 `std` 命名空间中声明实体属于未定义行为，不具备可移植性。要引入标准库实体的声明，请包含相应头文件。

*   不得用 *using 指令*引入某个命名空间中的全部名称。

    <div class='badcode'></div>

    ```cpp
    // Forbidden -- This pollutes the namespace.
    using namespace foo;
    ```

*   头文件的命名空间作用域中禁止使用*命名空间别名*，明确标为仅供内部使用的命名空间除外。因为在头文件中导入命名空间的任何内容都会成为该文件导出的公开 API 的一部分。其他场合可以使用命名空间别名，但必须[恰当命名](#Naming_Aliases)。

    <div class='goodcode'></div>

    ```cpp
    // In a .h file, an alias must not be a separate API, or must be hidden in
    // an implementation detail.
    namespace librarian {

    namespace internal {  // Internal, not part of the API.
    namespace sidetable = ::pipeline_diagnostics::sidetable;
    }

    inline void my_inline_function() {
      // Local to a function.
      namespace baz = ::foo::bar::baz;
      ...
    }

    }  // namespace librarian
    ```

    <div class='goodcode'></div>

    ```cpp
    // Remove uninteresting parts of some commonly used names in .cc files.
    namespace sidetable = ::pipeline_diagnostics::sidetable;
    ```

*   不要使用 inline 命名空间。

*   API 中有些部分不应由使用者直接引用，请把它们放入名称包含“internal”的命名空间来表明这一点。

    <div class='badcode'></div>

    ```cpp
    // We shouldn't use this internal name in non-absl code.
    using ::absl::container_internal::ImplementationDetail;
    ```

    注意，不同库在嵌套的 `internal` 命名空间中仍有可能发生冲突。因此应在名称中加入库的文件名，为同一命名空间中的每个库提供唯一的内部命名空间。例如，`gshoe/widget.h` 应使用 `gshoe::internal_widget`，不能只用 `gshoe::internal`。

*   新代码优先在一行内声明嵌套命名空间，但不作硬性要求。

    <div class='goodcode'></div>

    ```cpp
    namespace my_project::my_component {

      ...

    }  // namespace my_project::my_component
    ```

<a id="Internal_Linkage"></a>

### 内部链接 []() {#Unnamed_Namespaces_and_Static_Variables}

在 `.cc` 文件中，如果某个定义无须从文件外部引用，请通过将它放入匿名命名空间或声明为 `static` 来赋予它内部链接。不要在 `.h` 文件中使用这两种做法。

##### 定义

把声明放进匿名命名空间就能赋予它内部链接。函数和变量还可以通过声明为 `static` 获得内部链接。这样，其他文件就无法访问所声明的内容。如果其他文件声明了同名实体，两者也完全独立。

##### 结论

在 `.cc` 文件中，鼓励对无须在别处引用的所有代码使用内部链接。不要在 `.h` 文件中使用内部链接。

匿名命名空间的格式与具名命名空间相同，结束注释中的命名空间名称留空。

<div class='goodcode'></div>

```cpp
namespace {
...
}  // namespace
```

<a id="Nonmember,_Static_Member,_and_Global_Functions"></a>

### 非成员函数、静态成员函数和全局函数

非成员函数优先放在命名空间中，尽量少用全局作用域中的函数。

除非有充分理由，否则不要创建只有静态成员的类。在 C++ 中，定义不依赖实例的操作时，惯用做法是在命名空间中定义自由函数。用类把这些函数包起来往往是多余的 Java 式做法。合理的理由包括定义策略类或特征类、为独立的表示形式赋予类型语义，或禁止扩展接口。

##### 优点

非成员函数和静态成员函数在某些情况下很有用。把非成员函数放在命名空间中能避免污染全局命名空间。

##### 缺点

非成员函数和静态成员函数有时更适合作为新类的成员，尤其是需要访问外部资源或依赖关系较重的函数。

##### 结论

有时定义不绑定到类实例的函数很有用。这种函数可以是静态成员函数或非成员函数。非成员函数不应依赖外部变量，且几乎总应放在命名空间中。不要仅为把静态成员归为一组而创建类。这与给名称加上相同前缀并无区别，而且通常根本无须这样分组。

如果定义的非成员函数只在所在的 `.cc` 文件中使用，请用[内部链接](#Internal_Linkage)限制其作用域。

<a id="Local_Variables"></a>

### 局部变量

尽量缩小函数中变量的作用域，并在声明时初始化变量。

C++ 允许在函数中的任意位置声明变量。我们鼓励你尽可能缩小变量声明所在的作用域，并让声明尽量靠近第一次使用的位置。这样读者就能轻松找到声明，看出变量的类型和初始值。尤其应在声明时初始化，避免先声明再赋值。例如以下几种情况。

<div class='badcode'></div>

```cpp
int i;
i = f();      // Bad -- initialization separate from declaration.
```

<div class='goodcode'></div>

```cpp
int i = f();  // Good -- declaration has initialization.
```

<div class='badcode'></div>

```cpp
int jobs = NumJobs();
// More code...
f(jobs);      // Bad -- declaration separate from use.
```

<div class='goodcode'></div>

```cpp
int jobs = NumJobs();
f(jobs);      // Good -- declaration immediately (or closely) followed by use.
```

<div class='badcode'></div>

```cpp
std::vector<int> v;
v.push_back(1);  // Prefer initializing using brace initialization.
v.push_back(2);
```

<div class='goodcode'></div>

```cpp
std::vector<int> v = {1, 2};  // Good -- v starts initialized.
```

`if`、`while` 和 `for` 语句所需的变量通常应在相应语句内声明，以便将变量限制在对应的作用域中。例如下面的写法。

<div class='goodcode'></div>

```cpp
while (const char* p = strchr(str, '/')) str = p + 1;
```

但有一点要注意，如果变量是对象，那么每次进入作用域创建对象时都会调用其构造函数，每次离开作用域时都会调用其析构函数。

<div class='badcode'></div>

```cpp
// Inefficient implementation:
for (int i = 0; i < 1000000; ++i) {
  Foo f;  // My ctor and dtor get called 1000000 times each.
  f.DoSomething(i);
}
```

对于循环中使用的这类变量，在循环外声明可能更高效。

<div class='goodcode'></div>

```cpp
Foo f;  // My ctor and dtor get called once each.
for (int i = 0; i < 1000000; ++i) {
  f.DoSomething(i);
}
```

<a id="Static_and_Global_Variables"></a>

### 静态变量和全局变量

禁止使用具有[静态存储期](http://en.cppreference.com/w/cpp/language/storage_duration#Storage_duration)的对象，除非它们[可平凡析构](http://en.cppreference.com/w/cpp/types/is_destructible)。通俗地说，即使把成员和基类的析构函数也算进去，析构时也不做任何事。严格地说，该类型不能有用户定义的析构函数或虚析构函数，所有基类和非静态成员也都必须可平凡析构。函数内的局部静态变量可以使用动态初始化。不鼓励对类的静态成员变量或命名空间作用域的变量进行动态初始化，仅在少数情况下允许，详见下文。

一条经验法则是，单看全局变量的声明，如果能将它声明为 `constexpr`，就满足上述要求。

##### 定义

每个对象都有与其生命周期相关的*存储期*。具有静态存储期的对象从初始化起一直存活到程序结束。这类对象包括命名空间作用域的变量（“全局变量”）、类的静态数据成员以及用 `static` 说明符声明的函数局部变量。函数内的局部静态变量在控制流首次经过其声明时初始化，其他具有静态存储期的对象都在程序启动时初始化。所有静态存储期对象均在程序退出时销毁，此时尚未汇合的线程还未终止。

初始化可以是*动态*的，即初始化时会执行一些非平凡的操作（例如构造函数分配内存，或用当前进程 ID 初始化变量）。另一种是*静态*初始化。两者并非完全对立。具有静态存储期的对象*总会*进行静态初始化（将对象初始化为给定常量，或将其表示中的所有字节置零），如有需要，随后再进行动态初始化。

##### 优点

全局变量和静态变量在许多场景中非常有用，例如具名常量、某个翻译单元内部的辅助数据结构、命令行标志、日志记录、注册机制和后台基础设施等。

##### 缺点

使用动态初始化或具有非平凡析构函数的全局变量和静态变量会引入复杂性，很容易造成难以发现的错误。跨翻译单元的动态初始化没有确定的顺序，析构也一样（只保证析构与初始化顺序相反）。如果初始化时引用了另一个具有静态存储期的变量，就可能在对象的生命周期开始前或结束后访问它。此外，如果程序退出时没有等待某些线程汇合，这些线程可能在对象的析构函数已经运行、生命周期已经结束后仍尝试访问该对象。

##### 结论

###### 析构规则

平凡析构函数完全无须考虑执行顺序（实际上它们根本不会“运行”）。否则，就有可能在对象生命周期结束后访问它。因此，只有可平凡析构的对象才能有静态存储期。指针和 `int` 等基础类型都可平凡析构，由可平凡析构的类型组成的数组也是如此。注意，用 `constexpr` 标记的变量可平凡析构。

<div class='goodcode'></div>

```cpp
const int kNum = 10;  // Allowed

struct X { int n; };
const X kX[] = {{1}, {2}, {3}};  // Allowed

void foo() {
  static const char* const kMessages[] = {"hello", "world"};  // Allowed
}

// Allowed: constexpr guarantees trivial destructor.
constexpr std::array<int, 3> kArray = {1, 2, 3};
```

<div class='badcode'></div>

```cpp
// bad: non-trivial destructor
const std::string kFoo = "foo";

// Bad for the same reason, even though kBar is a reference (the
// rule also applies to lifetime-extended temporary objects).
const std::string& kBar = StrCat("a", "b", "c");

void bar() {
  // Bad: non-trivial destructor.
  static std::map<int, int> kData = {{1, 0}, {2, 0}, {3, 0}};
}
```

引用并非对象，因而不受可析构性要求的约束，但动态初始化的限制仍然适用。特别是，允许在函数中使用形如 `static T& t = *new T;` 的局部静态引用。

###### 初始化规则

初始化更复杂一些，因为我们既要考虑类的构造函数是否执行，还要考虑初始化器的求值过程。

<div class='neutralcode'></div>

```cpp
int n = 5;    // Fine
int m = f();  // ? (Depends on f)
Foo x;        // ? (Depends on Foo::Foo)
Bar y = g();  // ? (Depends on g and on Bar::Bar)
```

除第一条语句外，其余语句的初始化顺序都可能不确定。

我们需要的概念在 C++ 标准中正式称为*常量初始化*。这意味着初始化表达式是常量表达式，且如果对象通过调用构造函数来初始化，该构造函数也必须声明为 `constexpr`。

<div class='goodcode'></div>

```cpp
struct Foo { constexpr Foo(int) {} };

int n = 5;  // Fine, 5 is a constant expression.
Foo x(2);   // Fine, 2 is a constant expression and the chosen constructor is constexpr.
Foo a[] = { Foo(1), Foo(2), Foo(3) };  // Fine
```

常量初始化始终允许。采用常量初始化的静态存储期变量应标记为 `constexpr` 或 `constinit`。凡是没有这样标记的非局部静态存储期变量，都应假定它采用动态初始化，并仔细审查。

相比之下，以下初始化都有问题。

<div class='badcode'></div>

```cpp
// Some declarations used below.
time_t time(time_t*);      // Not constexpr!
int f();                   // Not constexpr!
struct Bar { Bar() {} };

// Problematic initializations.
time_t m = time(nullptr);  // Initializing expression not a constant expression.
Foo y(f());                // Ditto
Bar b;                     // Chosen constructor Bar::Bar() not constexpr.
```

不鼓励对非局部变量进行动态初始化，一般情况下禁止这样做。不过，如果程序的任何方面都不依赖此次初始化与其他所有初始化的先后顺序，则允许使用。在这样的限制下，初始化顺序不会造成可观察到的差异。示例如下。

<div class='goodcode'></div>

```cpp
int p = getpid();  // Allowed, as long as no other static variable
                   // uses p in its own initialization.
```

允许对局部静态变量进行动态初始化，这也很常见。

###### 常见做法

*   全局字符串。如果需要具名的全局或静态字符串常量，可考虑用 `constexpr` 变量，其类型为 `string_view`、字符数组或字符指针，指向字符串字面量。字符串字面量本身就有静态存储期，通常足以满足需求。参见 [TotW #140](https://abseil.io/tips/140)。
*   映射、集合及其他动态容器。如果需要内容固定的静态集合，例如供搜索的集合或查找表，就不能把标准库的动态容器用作静态变量，因为它们的析构函数并非平凡析构函数。可考虑用平凡类型组成的简单数组，例如 int 类型的二维数组（表示从 int 到 int 的映射）或二元组数组（如由 `int` 和 `const char*` 组成的二元组）。对于小集合，线性查找完全够用，而且由于内存访问具有局部性，效率也很高。可考虑使用 [absl/algorithm/container.h](https://github.com/abseil/abseil-cpp/blob/master/absl/algorithm/container.h) 提供的工具完成标准操作。如有必要，可让集合保持有序，使用二分查找算法。如果确实更想用标准库的动态容器，可以考虑下文的函数局部静态指针。
*   智能指针（`std::unique_ptr`、`std::shared_ptr`）。智能指针在析构时执行清理工作，因此禁止使用。请考虑你的场景是否适合本节介绍的其他做法。一种简单的办法是用普通指针指向动态分配的对象，永远不对该对象执行 delete（见最后一项）。
*   自定义类型的静态变量。如果需要自行定义一种类型来存放静态常量数据，请为该类型提供平凡析构函数和 `constexpr` 构造函数。
*   如果其他方法都行不通，可以用函数内的局部静态指针或引用动态创建对象，且永远不对它执行 delete（如 `static const auto& impl = *new T(args...);`）。

<a id="thread_local"></a>

### thread_local 变量

在函数外声明的 `thread_local` 变量必须用真正的编译期常量初始化，并且必须使用 [`constinit`](https://en.cppreference.com/w/cpp/language/constinit) 属性强制执行这一要求。定义线程局部数据时优先使用 `thread_local`。

##### 定义

可用 `thread_local` 说明符声明变量。

<div class='neutralcode'></div>

```cpp
thread_local Foo foo = ...;
```

这种变量实际上是一组对象，不同线程访问它时实际访问的是不同的对象。`thread_local` 变量在许多方面与[静态存储期变量](#Static_and_Global_Variables)很相似。例如，可以在命名空间作用域或函数内声明它们，也可将它们声明为类的静态成员，但不能声明为普通类成员。

`thread_local` 变量实例的初始化方式与静态变量很相似，只是必须为每个线程单独初始化，不能仅在程序启动时初始化一次。因此，函数内声明的 `thread_local` 变量是安全的，其他 `thread_local` 变量则面临与静态变量相同的初始化顺序问题，甚至还有其他问题。

`thread_local` 变量的析构顺序存在一个不易察觉的问题。线程结束时，`thread_local` 变量会按初始化的相反顺序销毁（C++ 通常如此）。如果某个 `thread_local` 变量的析构函数触发的代码引用了同一线程上已销毁的 `thread_local`，就会出现特别难以诊断的释放后使用错误。

##### 优点

*   线程局部数据天然不会发生数据竞争（因为通常只有一个线程能访问它），这使 `thread_local` 在并发编程中很有用。
*   `thread_local` 是标准支持的唯一一种创建线程局部数据的方法。

##### 缺点

*   在线程启动或某个线程首次使用 `thread_local` 变量时，访问该变量可能触发其他代码的执行，执行量无法预测或控制。
*   `thread_local` 变量实质上是全局变量，除了线程不安全以外，全局变量的缺点它都有。
*   最坏情况下，`thread_local` 变量消耗的内存随运行中的线程数成比例增长，而程序中可能有很多线程。
*   数据成员要声明为 `thread_local`，就必须同时是 `static` 成员。
*   如果 `thread_local` 变量有复杂的析构函数，可能会出现释放后使用错误。尤其难以保证的是，这些变量的析构函数无论直接还是间接调用的代码，都不会引用可能已销毁的 `thread_local` 变量。
*   在全局或静态变量上避免释放后使用的办法不适用于 `thread_local` 变量。具体来说，可以跳过全局变量和静态变量的析构，因为它们的生命周期在程序结束时终止，任何“泄漏”都会由操作系统立即回收内存和其他资源来处理。相反，跳过 `thread_local` 变量的析构会导致资源泄漏，泄漏量与程序运行期间终止的线程总数成正比。

##### 结论

类或命名空间作用域中的 `thread_local` 变量必须用真正的编译期常量初始化（即不得动态初始化）。为强制执行这一点，类或命名空间作用域中的 `thread_local` 变量必须标注 [`constinit`](https://en.cppreference.com/w/cpp/language/constinit)（或 `constexpr`，不过这种情况应该很少见）。

<div class='goodcode'></div>

```cpp
constinit thread_local Foo foo = ...;
```

函数中的 `thread_local` 变量没有初始化方面的顾虑，但线程退出时仍有释放后使用的风险。注意，可以用函数作用域的 `thread_local` 模拟类或命名空间作用域的 `thread_local`，只需定义一个函数或静态方法对外提供该变量。

<div class='goodcode'></div>

```cpp
Foo& MyThreadLocalFoo() {
  thread_local Foo result = ComplicatedInitialization();
  return result;
}
```

每当线程退出时，`thread_local` 变量都会被销毁。如果其中任何一个变量的析构函数引用了另一个可能已经销毁的 `thread_local`，就会出现难以诊断的释放后使用错误。优先选择平凡类型，或能证明析构时不会运行用户代码的类型，以尽量降低访问其他 `thread_local` 的可能性。

定义线程局部数据时，优先使用 `thread_local`。

<a id="Classes"></a>

## 类

类是 C++ 代码的基本单位，自然会被广泛使用。本节列出编写类时应遵循的主要规则。

<a id="Doing_Work_in_Constructors"></a>

### 在构造函数中执行操作

避免在构造函数中调用虚方法。如果无法报告错误，就避免执行可能失败的初始化操作。

##### 定义

构造函数体内可以执行任意初始化操作。

##### 优点

*   无须担心类是否已初始化。
*   通过构造函数调用完成全部初始化的对象可以是 `const` 的，也可能更容易与标准容器或算法配合使用。

##### 缺点

*   如果这些操作会调用虚函数，调用就不会分派到子类的实现上。即使类目前没有子类，将来的改动也可能悄悄引入这一问题，令人十分困惑。
*   构造函数很难报告错误，除非让程序崩溃（不一定合适）或使用异常（[禁止使用](#Exceptions)）。
*   如果操作失败，我们就有了一个初始化代码执行失败的对象。它可能处于异常状态，需要用 `bool IsValid()` 之类的机制检查状态，而这种检查很容易忘记调用。
*   无法取得构造函数的地址，因此很难把构造函数中的工作交给其他执行者，例如另一个线程。

##### 结论

构造函数绝不能调用虚函数。如果代码场景允许，终止程序也许是合适的错误处理方式。否则，可考虑使用工厂函数或 `Init()` 方法，详见 [TotW #42](https://abseil.io/tips/42)。如果对象没有其他状态会影响哪些公开方法可以调用，请避免使用 `Init()` 方法（这种构造到一半的对象尤其难以正确使用）。

<a id="Implicit_Conversions"></a>

### 隐式转换 []() {#Explicit_Constructors}

不要定义隐式转换。对转换运算符和单参数构造函数使用 `explicit` 关键字。

##### 定义

隐式转换允许把一种类型（称为<dfn>源类型</dfn>）的对象用在需要另一种类型（称为<dfn>目标类型</dfn>）的地方，例如把 `int` 类型的实参传给形参类型为 `double` 的函数。

除了语言定义的隐式转换，用户也可以在源类型或目标类型的类定义中添加合适的成员，自定义隐式转换。在源类型中，隐式转换通过以目标类型命名的类型转换运算符（如 `operator bool()`）定义。在目标类型中，则通过能以源类型作为唯一实参（或唯一没有默认值的参数）的构造函数定义。

给构造函数或转换运算符加上 `explicit` 关键字，可以确保只有在使用处明确指定目标类型时（例如显式类型转换）才能使用它。这既适用于隐式转换，也适用于列表初始化语法。

<div class='neutralcode'></div>

```cpp
class Foo {
  explicit Foo(int x, double y);
  ...
};

void Func(Foo f);
```

<div class='badcode'></div>

```cpp
Func({42, 3.14});  // Error
```

严格来说，这种代码不属于隐式转换，但就 `explicit` 而言，语言把它当作隐式转换处理。

##### 优点

*   当类型显而易见时，隐式转换省去了显式写出类型名的麻烦，能让类型更易用、更具表现力。
*   隐式转换有时能简化重载。例如，用一个接受 `string_view` 参数的函数代替分别接受 `std::string` 和 `const char*` 的两个重载。
*   列表初始化语法能简洁而清楚地初始化对象。

##### 缺点

*   隐式转换可能隐藏类型不匹配的错误，例如目标类型不符合用户预期，或用户根本不知道会发生转换。
*   隐式转换让人更难看出实际调用了哪些代码，从而降低可读性，存在重载时尤其如此。
*   接受单个实参的构造函数即使无此设计意图，也可能意外地用于隐式类型转换。
*   如果单参数构造函数没有标记为 `explicit`，就无法可靠判断作者是有意定义隐式转换，还是忘了加标记。
*   隐式转换可能使调用产生歧义，双向隐式转换尤其如此。可能是两个类型各自提供一种隐式转换，也可能是同一类型兼有隐式构造函数和隐式类型转换运算符。
*   目标类型隐含时，列表初始化也可能遇到相同的问题，列表只有一个元素时尤其如此。

##### 结论

在类定义中，类型转换运算符和能以单个实参调用的构造函数必须标记为 `explicit`。例外是拷贝构造函数和移动构造函数，它们不做类型转换，因此不应标记为 `explicit`。

如果两种类型设计为可以互换，例如两种类型的对象只是同一底层值的不同表示形式，那么隐式转换有时既必要又合理。此时请联系项目负责人，申请豁免这条规则。

无法用单个实参调用的构造函数可以省略 `explicit`。只接受一个 `std::initializer_list` 参数的构造函数也应省略 `explicit`，以支持拷贝初始化（如 `MyType m = {1, 2};`）。

<a id="Copyable_Movable_Types"></a>

### 可拷贝和可移动的类型 []() {#Copy_Constructors}

类的公开 API 必须明确表明这个类是可拷贝、只能移动，还是既不可拷贝也不可移动。如果拷贝或移动操作对你的类型有清晰且有意义的语义，就应支持相应的操作。

##### 定义

可移动类型是指能用临时对象初始化和赋值的类型。

可拷贝类型是指能用同类型的任意其他对象初始化或赋值，且源对象的值保持不变的类型（因此按定义也可移动）。`std::unique_ptr<int>` 可移动但不可拷贝（因为赋值给目标对象时，必须修改源 `std::unique_ptr<int>` 的值）。`int` 和 `std::string` 都是既可移动又可拷贝的类型。（对于 `int`，移动和拷贝是相同的操作。对于 `std::string`，则有开销比拷贝小的移动操作。）

对于用户定义的类型，拷贝行为由拷贝构造函数和拷贝赋值运算符定义。移动行为由移动构造函数和移动赋值运算符定义，若它们不存在，则由拷贝构造函数和拷贝赋值运算符定义。

某些情况下编译器会隐式调用拷贝或移动构造函数，例如按值传递对象时。

##### 优点

可拷贝和可移动类型的对象能按值传递和返回，让 API 更简单、安全、通用。与通过指针或引用传递对象相比，按值传递不会混淆所有权、生命周期、可变性等问题，也无须在契约中加以说明。它还避免了调用方和实现方之间的非局部交互，使两者更容易理解和维护，也更易于编译器优化。此外，这类对象能配合要求按值传递的泛型 API 使用（如大部分容器），在类型组合等方面也更加灵活。

与 `Clone()`、`CopyFrom()` 或 `Swap()` 等替代方案相比，拷贝和移动构造函数及赋值运算符通常更容易正确定义，因为编译器可以隐式生成它们，或通过 `= default` 生成。它们简洁，且能确保拷贝所有数据成员。拷贝和移动构造函数通常也更高效，因为它们无须在堆上分配内存或分步执行初始化和赋值，还可以利用[拷贝消除](http://en.cppreference.com/w/cpp/language/copy_elision)等优化。

移动操作可以隐式、高效地从右值对象中转移出资源，有时能让代码写得更直白。

##### 缺点

有些类型无须支持拷贝，为它们提供拷贝操作可能令人困惑、毫无意义，甚至完全错误。表示单例对象的类型（`Registerer`）、与特定作用域绑定的类型（`Cleanup`），或与对象身份紧密关联的类型（`Mutex`），都无法进行有意义的拷贝。对于用于多态的基类，拷贝操作很危险，因为可能导致[对象切片](https://en.wikipedia.org/wiki/Object_slicing)。采用默认实现或草率实现的拷贝操作可能不正确，导致的错误可能令人费解且难以诊断。

拷贝构造函数会被隐式调用，很容易被忽略。对于习惯使用默认或强制按引用传参的语言的程序员，这一点可能令人困惑。隐式调用也可能助长过度拷贝，导致性能问题。

##### 结论

每个类的公开接口都必须明确说明该类支持哪些拷贝和移动操作。通常应在类声明的 `public` 部分显式声明或删除相应的操作。

具体来说，可拷贝类应显式声明拷贝操作，只能移动的类应显式声明移动操作，既不可拷贝也不可移动的类应使用 delete 显式删除拷贝操作。可拷贝类也可以声明移动操作来支持高效移动。允许显式声明或删除全部四个拷贝和移动操作，但不作硬性要求。如果提供了拷贝或移动赋值运算符，就必须同时提供对应的构造函数。

<div class='goodcode'></div>

```cpp
class Copyable {
 public:
  Copyable(const Copyable& other) = default;
  Copyable& operator=(const Copyable& other) = default;

  // The implicit move operations are suppressed by the declarations above.
  // You may explicitly declare move operations to support efficient moves.
};

class MoveOnly {
 public:
  MoveOnly(MoveOnly&& other) = default;
  MoveOnly& operator=(MoveOnly&& other) = default;

  // The copy operations are implicitly deleted, but you can
  // spell that out explicitly if you want:
  MoveOnly(const MoveOnly&) = delete;
  MoveOnly& operator=(const MoveOnly&) = delete;
};

class NotCopyableOrMovable {
 public:
  // Not copyable or movable
  NotCopyableOrMovable(const NotCopyableOrMovable&) = delete;
  NotCopyableOrMovable& operator=(const NotCopyableOrMovable&)
      = delete;

  // The move operations are implicitly disabled, but you can
  // spell that out explicitly if you want:
  NotCopyableOrMovable(NotCopyableOrMovable&&) = delete;
  NotCopyableOrMovable& operator=(NotCopyableOrMovable&&)
      = delete;
};
```

只有在这些声明或删除操作显而易见时，才可以省略它们。

*   如果类没有 `private` 部分，例如[结构体](#Structs_vs._Classes)或只定义接口的基类，那么根据各公开数据成员能否拷贝和移动，即可判断类能否拷贝和移动。
*   如果基类显然不可拷贝或移动，派生类自然也不行。只定义接口的基类如果让这些操作保持隐式，就不足以让人看清具体子类的情况。
*   注意，如果显式声明或删除了拷贝构造函数或拷贝赋值操作，另一项拷贝操作就不再显而易见，必须显式声明或删除。移动操作同理。

如果普通使用者难以理解某类型的拷贝或移动语义，或这些操作会产生意料之外的开销，该类型就不应支持相应操作。对于可拷贝类型，移动操作纯粹是性能优化，还可能引入错误和复杂性，因此除非效率显著高于相应的拷贝操作，否则应避免定义移动操作。如果类型提供拷贝操作，建议在设计类时就确保这些操作的默认实现是正确的。记得像审查其他代码一样审查所有默认操作的正确性。

为消除对象切片的风险，最好将基类设计成抽象类。可以把构造函数或析构函数声明为 protected，或提供一个或多个纯虚成员函数。尽量避免从具体类派生。

<a id="Structs_vs._Classes"></a>

### 结构体与类

只有被动承载数据的对象才用 `struct`，其他情况都用 `class`。

在 C++ 中，`struct` 和 `class` 两个关键字的行为几乎完全相同。我们为它们分别赋予了特定语义，因此应根据所定义的数据类型选择合适的关键字。

`structs` 应用于被动承载数据的对象，可以有关联常量。所有字段都必须公开。结构体类型本身不得要求不同字段之间的关系始终满足某些不变量，因为用户直接访问字段可能破坏这些不变量。不过，使用者可以对结构体的特定用法提出要求并作出保证。结构体可以有构造函数、析构函数和辅助方法，但这些方法不得要求或强制维持任何不变量。

如果需要更多功能或不变量，或结构体的可见范围很广且预计还会演变，那么 `class` 更合适。拿不准时就用 `class`。

为与 STL 保持一致，定义无状态类型时可以用 `struct` 代替 `class`，例如特征类、[模板元函数](#Template_metaprogramming)和某些仿函数。

注意，结构体和类的成员变量采用[不同的命名规则](#Variable_Names)。

<a id="Structs_vs._Tuples"></a>

### 结构体、二元组与元组

只要能给元素取有意义的名称，就优先使用 `struct`，少用二元组或元组。

二元组和元组无须自定义类型，*编写*代码时可能省事，但*阅读*代码时，有意义的字段名几乎总比 `.first`、`.second` 或 `std::get<X>` 清晰。C++14 引入了 `std::get<Type>`，在元素类型唯一时可以按类型而非索引访问元组元素，有时能稍微缓解这一问题，但字段名通常比类型清楚得多，传达的信息也更多。

如果二元组或元组的元素没有具体含义，在泛型代码中使用它们可能很合适。为了与现有代码或 API 互操作，有时也必须使用它们。

<a id="Inheritance"></a>

### 继承 []() {#Multiple_Inheritance}

组合往往比继承更合适。如果使用继承，应采用 `public` 继承。

##### 定义

子类继承基类时，就包含了基类定义的全部数据和操作。从纯抽象基类（没有状态，也没有已定义的方法）继承称为“接口继承”，其他继承都称为“实现继承”。

##### 优点

实现继承能在特化现有类型的同时复用基类代码，从而减少代码量。继承在编译期声明，因此你和编译器都能理解这一操作并发现错误。接口继承可通过程序机制强制类提供特定 API。同样，如果类没有定义 API 所需的某个方法，编译器也能发现错误。

##### 缺点

使用实现继承时，子类的实现代码分散在基类和子类中，可能更难理解。子类无法重写非虚函数，因此无法改变这些函数的实现。

多重继承的问题尤其突出。它往往有更大的性能开销（实际上，从单继承改为多重继承的性能损失往往比从普通分派改为虚分派更大），还可能引入“菱形”继承结构，容易产生歧义、引起困惑，甚至直接导致错误。

##### 结论

所有继承都应为 `public` 继承。如果想用 private 继承，应改为将基类的一个实例作为成员。如果不打算支持某个类作为基类，可以给它加上 `final`。

不要滥用实现继承。组合往往更合适。尽量只在存在“是某种”关系时使用继承。让 `Bar` 成为 `Foo` 的子类，前提是可以合理地说“`Bar` 是一种 `Foo`”。

只对可能需要由子类访问的成员函数使用 `protected`。注意，[数据成员应为 `private`](#Access_Control)。

重写虚函数或虚析构函数时，必须显式标注 `override` 或较少使用的 `final`，且只能选其一。声明重写时不要使用 `virtual`。理由是，如果标记为 `override` 或 `final` 的函数或析构函数没有重写基类的虚函数，就无法通过编译，这有助于发现常见错误。这些说明符也起到了文档的作用。如果没有说明符，读者就要检查该类的所有祖先类，才能判断函数或析构函数是否为虚函数。

允许多重继承，但强烈不建议使用多重*实现*继承。

<a id="Operator_Overloading"></a>

### 运算符重载

谨慎重载运算符。不要使用用户定义字面量。

##### 定义

C++ 允许用户代码用 `operator` 关键字[声明内置运算符的重载版本](http://en.cppreference.com/w/cpp/language/operators)，条件是至少一个参数为用户定义类型。借助 `operator` 关键字，用户代码还可以用 `operator""` 定义新种类的字面量，或定义 `operator bool()` 这样的类型转换函数。

##### 优点

运算符重载让用户定义类型能像内置类型一样工作，使代码更简洁直观。某些操作按惯例以重载运算符命名（如 `==`、`<`、`=` 和 `<<`）。遵循这些惯例能提高用户定义类型的可读性，也让它们能与依赖这些名称的库互操作。

用户定义字面量提供了一种非常简洁的写法，可以用来创建用户定义类型的对象。

##### 缺点

*   要提供一组正确、一致且符合预期的重载运算符，需要多加小心，否则容易造成困惑和错误。

*   过度使用运算符可能使代码晦涩难懂，尤其是重载运算符的语义不符合惯例时。

*   函数重载的风险在运算符重载中同样存在，甚至可能更严重。

*   运算符重载可能误导直觉，让我们把开销很大的操作误认为是开销很小的内置操作。

*   要找到重载运算符的调用处，可能需要理解 C++ 语法的搜索工具，grep 之类的工具可能不够用。

*   如果用错重载运算符的参数类型，编译器可能选中另一个重载而不报错。例如，`foo < bar` 和 `&foo < &bar` 的行为可能完全不同。

*   某些运算符重载本身就有危险。重载一元 `&` 后，同样的代码可能因重载声明是否可见而有不同含义。`&&`、`||` 和 `,`（逗号）的重载无法保持对应内置运算符的求值顺序语义。

*   运算符往往定义在类外，因此不同文件可能为同一运算符引入不同定义。如果两个定义被链接到同一个二进制文件中，就会导致未定义行为，表现为难以察觉的运行时错误。

*   用户定义字面量（UDL）可以创造出连经验丰富的 C++ 程序员也不熟悉的新语法形式，例如用 `"Hello World"sv` 简写 `std::string_view("Hello World")`。已有的写法虽然稍长，但更清晰。

*   由于无法用命名空间限定 UDL，使用它们还需要使用 using 指令（[我们禁止使用](#Namespaces)）或 using 声明（[我们禁止在头文件中使用](#Aliases)，除非导入的名称属于该头文件公开的接口）。既然头文件必须避开 UDL 后缀，我们希望头文件和源文件采用一致的字面量写法。

##### 结论

只有在含义明显、符合预期且与相应的内置运算符一致时，才定义重载运算符。例如，用 `|` 表示按位或、逻辑或，不要用它表示 shell 风格的管道。

只为自己的类型定义运算符。具体来说，运算符应与其操作的类型定义在相同的头文件、`.cc` 文件及命名空间中。这样，有该类型的地方就有相应的运算符，能尽量降低多重定义的风险。尽可能避免把运算符定义成模板，因为对所有可能的模板实参都必须满足这条规则。定义某个运算符时，也应定义所有有意义的相关运算符，并确保定义彼此一致。

不修改操作数的二元运算符优先定义为非成员函数。如果把二元运算符定义为类成员，隐式转换就只适用于右侧实参，不适用于左侧实参。若 `a + b` 能编译，而 `b + a` 不能，使用者会很困惑。

如果类型 `T` 的值可以比较是否相等，请定义非成员 `operator==`，并在文档中说明两个 `T` 类型的值何时算相等。如果判断值 `t1`（类型为 `T`）何时小于同类型的另一个值 `t2` 有唯一且显而易见的标准，还可以定义 `operator<=>`，其语义应与 `operator==` 一致。尽量不要重载其他比较和排序运算符。

无须刻意回避运算符重载。例如，优先定义 `==`、`=` 和 `<<`，而非 `Equals()`、`CopyFrom()` 和 `PrintTo()`。反之，也不要仅因其他库有此要求就定义运算符重载。例如，类型没有自然顺序，但你想把它存入 `std::set`，这时请用自定义比较器，不要重载 `<`。

不要重载 `&&`、`||`、`,`（逗号）或一元 `&`。不要重载 `operator""`，即不要引入用户定义字面量。也不要使用其他人（包括标准库）提供的这类字面量。

类型转换运算符见[隐式转换](#Implicit_Conversions)一节。`=` 运算符见[拷贝构造函数](#Copy_Constructors)一节。为流重载 `<<` 的做法见[流](#Streams)一节。另请参阅[函数重载](#Function_Overloading)的规则，它们同样适用于运算符重载。

<a id="Access_Control"></a>

### 访问控制

类的数据成员应为 `private`，[常量](#Constant_Names)除外。这样更容易推断不变量，代价只是在必要时编写一些简单的访问器样板代码（通常为 `const`）。

出于技术原因，对于在 `.cc` 文件中定义的测试夹具类，我们允许将数据成员设为 `protected`，前提是使用 [Google Test](https://github.com/google/googletest)。如果测试夹具类定义在使用它的 `.cc` 文件之外（如 `.h` 文件中），数据成员应为 `private`。

<a id="Declaration_Order"></a>

### 声明顺序

将相似的声明放在一起，`public` 部分靠前。

类定义通常应以 `public:` 部分开头，随后是 `protected:`，最后是 `private:`。省略内容为空的部分。

每个部分内，建议将同类声明放在一起，并尽量采用以下顺序。

1.  类型和类型别名（`typedef`、`using`、`enum`、嵌套结构体和类，以及 `friend` 类型）
2.  （可选，仅限结构体）非 `static` 数据成员
3.  静态常量
4.  工厂函数
5.  构造函数和赋值运算符
6.  析构函数
7.  其他所有函数（`static` 和非 `static` 成员函数，以及 `friend` 函数）
8.  其他所有数据成员（静态和非静态）

不要在类定义中直接给出很长的方法定义。通常只有方法非常短，而且逻辑简单或对性能至关重要时，才可以在类中内联定义。详见[在头文件中定义函数](#Defining_Functions_in_Header_Files)。

<a id="Functions"></a>

## 函数

<a id="Inputs_and_Outputs"></a>

### 输入和输出 [](){#Function_Parameter_Ordering} []() {#Output_Parameters}

C++ 函数自然地通过返回值提供输出，有时也通过输出参数（或输入输出参数）提供输出。

优先使用返回值而非输出参数。返回值能提高可读性，性能通常相当或更好。参见 [TotW #176](https://abseil.io/tips/176)。

优先按值返回，其次按引用返回。除非返回值可能为空，否则避免返回裸指针。

参数可以是函数的输入、输出，或兼具两种用途。必选输入参数通常应按值或 `const` 引用传递，必选输出参数和输入输出参数通常应使用引用（引用不能为空）。一般用 `std::optional` 表示按值传递的可选输入。对于原本按引用传递的必选输入，改为可选时应使用指向 `const` 对象的指针。可选输出参数和可选输入输出参数则应使用指向非 `const` 对象的指针。

避免定义要求引用参数在调用结束后仍然有效的函数。有时引用参数可能绑定到临时对象，导致生命周期错误。请设法消除这一生命周期要求（例如拷贝参数），或者用指针传递要保留的参数，在文档中说明生命周期及非空要求。详见 [TotW 116](https://abseil.io/tips/116)。

排列函数参数时，把所有纯输入参数放在输出参数之前。尤其不要只因为参数是新增的，就把它加到函数参数列表末尾。新增的纯输入参数应放在输出参数之前。这条规则并非绝对。输入输出参数会让情况变得复杂，而且有时需要变通以便与相关函数保持一致。可变参数函数也可能需要特殊的参数顺序。

<a id="Write_Short_Functions"></a>

### 编写短函数

优先编写短小、职责单一的函数。

我们知道长函数有时也合适，所以不硬性限制函数长度。如果函数超过约 40 行，请考虑能否在不破坏程序结构的前提下拆分它。

即使长函数现在运行得毫无问题，几个月后也可能有人修改它，加入新的行为，进而引入难以发现的错误。保持函数简短明了，能让别人更容易阅读和修改代码。小函数也更容易测试。

处理代码时，你可能遇到又长又复杂的函数。不要害怕修改现有代码。如果处理这样的函数确实很困难，错误很难调试，或你希望在多个场景中复用其中的一段代码，请考虑把它拆分成更小、更易管理的部分。

<a id="Function_Overloading"></a>

### 函数重载

只有当读者看到调用处时，无须先弄清具体调用了哪个重载就能大致了解代码在做什么，才使用重载函数（包括构造函数）。

##### 定义

可以编写一个接受 `const std::string&` 的函数，再为它编写接受 `const char*` 的重载。不过，这种情况可以考虑改用 `std::string_view`。

<div class='neutralcode'></div>

```cpp
class MyClass {
 public:
  void Analyze(const std::string& text);
  void Analyze(const char* text, size_t textlen);
};
```

##### 优点

重载允许同名函数接受不同的实参，使代码更直观。模板代码可能离不开重载，访问者模式中使用重载也很方便。

基于 `const` 或引用限定符的重载能让工具代码更易用、更高效，或兼具两种好处。详见 [TotW #148](https://abseil.io/tips/148)。

##### 缺点

如果函数仅按实参类型重载，读者可能必须了解 C++ 复杂的匹配规则才能看懂代码。另外，如果派生类只重写了函数的部分重载，很多人都会对继承的语义感到困惑。

##### 结论

如果函数各版本之间没有语义差异，就可以重载函数。这些重载可以在类型、限定符或参数数量上有所不同。不过，读者只需知道调用了重载集中的**某个函数**，无须知道具体选中了哪一个。

为体现这种统一的设计，优先在第一条声明前用一条全面的总括性注释说明整个重载集。

如果读者可能难以将总括性注释与某个重载联系起来，可以单独为相应的重载写注释。

<a id="Default_Arguments"></a>

### 默认实参

如果能保证默认值始终相同，非虚函数可以使用默认实参。应遵守与[函数重载](#Function_Overloading)相同的限制。如果默认实参带来的可读性提升不足以抵消下述缺点，优先使用重载函数。

##### 优点

函数经常使用默认值，只偶尔需要覆盖它。默认参数能轻松做到这一点，无须为少数例外定义许多函数。与函数重载相比，默认实参的语法更简洁，样板代码更少，“必选”和“可选”实参的区别更清楚。

##### 缺点

默认实参是实现函数重载语义的另一种方式，因此所有[不宜重载函数的理由](#Function_Overloading)也适用。

调用虚函数时，实参的默认值由目标对象的静态类型决定，无法保证同一函数的所有重写都声明了相同的默认值。

默认参数在每个调用处都会重新求值，可能使生成的代码膨胀。读者还可能认为默认值在声明处就已确定，不会随每次调用而变化。

存在默认实参时，函数签名与调用签名往往不匹配，使用函数指针容易引起困惑。增加函数重载可以避免这些问题。

##### 结论

虚函数中禁止使用默认实参，因为它们无法正常发挥作用。如果指定的默认实参可能因求值时机不同而得到不同的值，也禁止使用。（例如，不要写 `void f(int n = counter++);`。）

在其他一些情况下，默认实参对函数声明可读性的提升足以抵消上述缺点，因此允许使用。拿不准时就用重载。

<a id="trailing_return"></a>

### 尾置返回类型语法

仅当常规语法（前置返回类型）不实用或可读性差得多时，才使用尾置返回类型。

##### 定义

C++ 允许用两种形式声明函数。传统写法把返回类型放在函数名之前，示例如下。

<div class='neutralcode'></div>

```cpp
int Foo(int x);
```

较新的写法在函数名前使用 `auto` 关键字，并在参数列表后给出尾置返回类型。例如，上述声明可以等价地写成下面的形式。

<div class='neutralcode'></div>

```cpp
auto Foo(int x) -> int;
```

尾置返回类型位于函数作用域内。对于 `int` 这类简单类型，这一点无关紧要。但在比较复杂的情况下，例如类型在类作用域内声明，或类型的写法涉及函数参数时，这一点就很重要。

##### 优点

尾置返回类型是显式指定 [lambda 表达式](#Lambda_expressions)返回类型的唯一方法。编译器有时能推导出 lambda 的返回类型，但并非总能做到。即使编译器能自动推导，有时显式指定也更方便读者理解。

有时在函数参数列表出现之后再指定返回类型更容易写，也更易读，尤其是返回类型依赖模板参数时。请比较以下两种写法。

<div class='neutralcode'></div>

```cpp
template <typename T, typename U>
auto Add(T t, U u) -> decltype(t + u);
```

另一种写法如下。

<div class='neutralcode'></div>

```cpp
template <typename T, typename U>
decltype(declval<T&>() + declval<U&>()) Add(T t, U u);
```

##### 缺点

C 和 Java 等与 C++ 相似的语言没有类似尾置返回类型的语法，因此一些读者可能不熟悉。

现有代码库中有大量函数声明不会改用新语法，因此现实的选择是只用旧语法，或新旧语法混用。只用一种语法更有利于统一风格。

##### 结论

大多数情况下，继续采用传统的函数声明方式，把返回类型放在函数名前。只在必须使用尾置返回类型时（如 lambda 表达式），或把类型放在函数参数列表之后能显著提高可读性时，才使用新写法。后一种情况应该很少见，主要出现在相当复杂的模板代码中，而[多数情况下不鼓励编写这种代码](#Template_metaprogramming)。

<a id="Google-Specific_Magic"></a>

## Google 特有的技巧

我们用各种技巧和工具让 C++ 代码更健壮，使用 C++ 的一些方式也可能与其他地方不同。

<a id="cpplint"></a>

### cpplint

用 <code>cpplint.py</code> 检查风格错误。

<code>cpplint.py</code> 会读取源文件，识别多种风格错误。它并不完美，既有误报也有漏报，但依然很有价值。

一些项目提供了通过项目工具运行 `cpplint.py` 的说明。如果你参与的项目没有这类说明，可以单独下载 [`cpplint.py`](https://raw.githubusercontent.com/cpplint/cpplint/HEAD/cpplint.py)。

<a id="Other_C++_Features"></a>

## 其他 C++ 特性

<a id="Ownership_and_Smart_Pointers"></a>

### 所有权和智能指针

动态分配的对象最好只有一个固定的所有者。转移所有权时优先使用智能指针。

##### 定义

“所有权”是一种用于管理动态分配的内存及其他资源的记账方法。动态分配对象的所有者是一个对象或函数，负责确保在不再需要该对象时将其删除。所有权有时可以共享，这时通常由最后一位所有者负责删除对象。即使所有权不共享，也可以在不同代码之间转移。

“智能”指针是行为类似指针的类，例如通过重载 `*` 和 `->` 运算符实现。有些智能指针类型能自动记录所有权，确保履行相应责任。[`std::unique_ptr`](http://en.cppreference.com/w/cpp/memory/unique_ptr) 表示独占动态分配对象的所有权，当 `std::unique_ptr` 离开作用域时，对象就会被删除。它不能拷贝，但可以通过*移动*表示所有权转移。[`std::shared_ptr`](http://en.cppreference.com/w/cpp/memory/shared_ptr) 表示共享动态分配对象的所有权。`std::shared_ptr` 可以拷贝，所有副本共享对象的所有权，最后一个 `std::shared_ptr` 销毁时对象会被删除。

##### 优点

*   不借助某种所有权逻辑，几乎不可能管理动态分配的内存。
*   转移对象所有权的开销可能低于拷贝对象（前提是对象能拷贝）。
*   转移所有权可能比“借用”指针或引用更简单，因为两位使用者无须过多协调对象的生命周期。
*   智能指针能清楚、明确地表达所有权逻辑，让代码本身就起到说明作用，提高可读性。
*   智能指针可以省去手动记录所有权的工作，简化代码，排除一大类错误。
*   对于 `const` 对象，共享所有权可以简单高效地替代深拷贝。

##### 缺点

*   所有权必须通过指针（智能指针或普通指针）表示和转移。指针语义比值语义复杂，在 API 中尤其如此。除了所有权，你还要考虑别名、生命周期、可变性等问题。
*   人们往往高估值语义的性能开销，因此转移所有权带来的性能收益可能抵不上可读性下降和复杂性增加的代价。
*   转移所有权的 API 迫使调用方采用单一的内存管理模式。
*   使用智能指针的代码不容易看出在何处释放资源。
*   `std::unique_ptr` 以移动语义表示所有权转移，可能比较复杂，让一些程序员感到困惑。
*   共享所有权很容易诱使人们放弃精心设计所有权，使系统设计变得难懂。
*   共享所有权需要在运行时显式记账，开销可能很大。
*   有些情况下（如循环引用），共享所有权的对象可能永远不会被删除。
*   智能指针无法完全替代普通指针。

##### 结论

如果必须动态分配，优先让分配对象的代码保留所有权。其他代码需要访问对象时，可以考虑传递副本，或传递指针或引用而不转移所有权。优先用 `std::unique_ptr` 明确表示所有权的转移。例如下面的写法。

<div class='goodcode'></div>

```cpp
std::unique_ptr<Foo> FooFactory();
void FooConsumer(std::unique_ptr<Foo> ptr);
```

没有非常充分的理由，不要把代码设计成共享所有权。避免昂贵的拷贝操作可以是理由之一，但只有在性能收益显著且底层对象不可变（即 `std::shared_ptr<const Foo>`）时才应这样做。如果确实要共享所有权，优先使用 `std::shared_ptr`。

永远不要使用 `std::auto_ptr`。请改用 `std::unique_ptr`。

<a id="Rvalue_references"></a>

### 右值引用

只在下列特定情形下使用右值引用。

##### 定义

右值引用是一种只能绑定到临时对象的引用，语法类似传统引用。例如，`void f(std::string&& s);` 声明了一个函数，其参数为指向 `std::string` 的右值引用。

<a id="Forwarding_references"></a>当 `&&` 记号用于函数形参中未加限定的模板实参时，适用特殊的模板实参推导规则。这种引用称为转发引用。

##### 优点

*   定义移动构造函数（接受该类类型的右值引用的构造函数）后，就可以移动值而无须拷贝。例如，如果 `v1` 是 `std::vector<std::string>`，那么 `auto v2(std::move(v1))` 很可能只会执行一些简单的指针操作，无须拷贝大量数据。许多情况下，这能显著提升性能。
*   右值引用让我们能实现可移动但不可拷贝的类型。对于无法合理定义拷贝操作、但仍希望能作为函数实参传递或放入容器等的类型，这很有用。
*   使用 `std::move` 才能有效利用某些标准库类型，例如 `std::unique_ptr`。
*   使用右值引用记号的[转发引用](#Forwarding_references)让我们能编写通用的函数包装器，将实参转发给另一个函数，不论实参是否为临时对象或是否为 const。这称为“完美转发”。

##### 缺点

*   熟悉右值引用的人还不多。引用折叠和转发引用的特殊推导规则等都比较晦涩。
*   右值引用常被误用。如果调用后实参应当处于明确定义的有效状态，或根本不会发生移动操作，在函数签名中使用右值引用就有违直觉。

##### 结论

除以下情况外，不要使用右值引用，也不要给方法加 `&&` 限定符。

*   可以用它们定义移动构造函数和移动赋值运算符，见[可拷贝和可移动的类型](#Copyable_Movable_Types)。
*   可以定义带 `&&` 限定符的方法，在逻辑上“消耗” `*this`，使它变为不可用或空的状态。注意，这只适用于方法限定符（位于函数签名的右圆括号之后）。若想“消耗”普通函数参数，请优先按值传递。
*   可以结合使用转发引用和 [`std::forward`](http://en.cppreference.com/w/cpp/utility/forward) 来实现完美转发。
*   可以用它们定义成对的重载，例如一个接受 `Foo&&`，另一个接受 `const Foo&`。通常优先直接按值传递，但成对的重载有时性能更好，例如函数有时并不消耗输入。和往常一样，如果为了性能编写更复杂的代码，请确保有证据表明确有帮助。

<a id="Friends"></a>

### 友元

允许在合理范围内使用 `friend` 类和函数。

通常应在同一文件中定义友元，这样读者就不用去其他文件中查找类的私有成员的使用情况。`friend` 的一种常见用法是让 `FooBuilder` 类成为 `Foo` 的友元，从而能正确构建 `Foo` 的内部状态，又无须将这一状态公之于众。有时让单元测试类成为被测类的友元也有帮助。

友元扩展了类的封装边界，但没有破坏封装。如果只想让另一个类访问某个成员，这种做法有时比将成员设为 `public` 更好。不过，大多数类都应仅通过公开成员与其他类交互。

<a id="Exceptions"></a>

### 异常

我们不使用 C++ 异常。

##### 优点

*   借助异常，应用程序的上层可以决定如何处理深层嵌套函数中那些“不可能发生”的故障，无须跟踪错误码，避免代码变得难懂且容易出错。
*   其他大多数现代语言都使用异常。在 C++ 中使用异常能使它与 Python、Java 以及其他人熟悉的 C++ 更为一致。
*   一些第三方 C++ 库使用异常，内部禁用异常会使集成这些库更加困难。
*   异常是构造函数表示失败的唯一方式。可以用工厂函数或 `Init()` 方法模拟，但前者需要堆分配，后者需要引入一种新的“无效”状态。
*   异常在测试框架中非常方便。

##### 缺点

*   向现有函数添加 `throw` 语句时，必须检查它的所有直接和间接调用方。它们要么至少提供基本的异常安全保证，要么永不捕获该异常，并且能接受程序因此终止。例如，若 `f()` 调用 `g()`，后者再调用 `h()`，而 `h` 抛出的异常由 `f` 捕获，那么 `g` 就必须小心，否则可能无法正确清理。
*   更普遍地说，异常使人难以通过阅读代码判断程序的控制流，函数可能在意想不到的位置返回，给维护和调试带来困难。可以规定在何处、以何种方式使用异常来减少这类问题，但代价是开发者需要了解和理解更多规则。
*   异常安全既需要 RAII，也需要改变编码习惯。要轻松写出正确且异常安全的代码，需要大量配套机制。此外，为了让读者不必理解整个调用图，异常安全的代码必须将写入持久状态的逻辑隔离到“提交”阶段。这样做有利有弊（例如为了隔离提交操作，可能不得不让代码变得晦涩）。允许使用异常会迫使我们始终付出这些代价，即使并不值得。
*   启用异常会在每个生成的二进制文件中增加数据，延长编译时间（可能只是略有增加），还可能加重地址空间的压力。
*   如果能使用异常，开发者可能会在不合适的场合抛出异常，或在无法安全恢复时尝试恢复。例如，不应因用户输入无效而抛出异常。要记录这些限制，风格指南就得写得更长了！

##### 结论

乍看之下，使用异常的收益大于成本，新项目尤其如此。然而，对现有代码引入异常会影响所有依赖它的代码。如果异常能传播到新项目之外，要把该项目集成进不使用异常的现有代码也会遇到问题。Google 现有的大部分 C++ 代码都没准备好处理异常，因此很难采用会产生异常的新代码。

鉴于 Google 现有代码无法容忍异常，使用异常的成本比在新项目中更高。迁移过程会很缓慢，也容易出错。我们认为错误码和断言等现有替代方案并不会带来很大负担。

我们不建议使用异常，出于实际考虑，无关哲学或道德立场。我们希望在 Google 内部使用自己的开源项目，而这些项目一旦使用异常就很难做到这一点，因此我们同样建议 Google 的开源项目避免异常。如果能从头再来，情况或许会有所不同。

这一禁令也适用于 `std::exception_ptr` 和 `std::nested_exception` 等与异常处理有关的特性。

Windows 代码有一项[例外](#Windows_Code)（无意双关）。

<a id="noexcept"></a>

### `noexcept`

在有用且正确时指定 `noexcept`。

##### 定义

`noexcept` 说明符用于指定函数是否会抛出异常。如果异常从标有 `noexcept` 的函数中逸出，程序就会调用 `std::terminate` 异常终止。

`noexcept` 运算符在编译期检查表达式是否声明为不抛出任何异常，若是则返回 true。

##### 优点

*   将移动构造函数指定为 `noexcept` 有时能提高性能。例如，`std::vector<T>::resize()` 在 T 的移动构造函数为 `noexcept` 时会移动对象，避免拷贝。
*   在启用异常的环境中，为函数指定 `noexcept` 可以触发编译器优化。例如，如果编译器从 `noexcept` 说明符得知不可能有异常抛出，就无须为栈展开生成额外代码。

##### 缺点

*   在遵守本指南并禁用异常的项目中，很难确保 `noexcept` 说明符正确，甚至很难定义什么是正确。
*   撤销 `noexcept` 非常困难，有时甚至不可能，因为这样会取消调用方可能依赖的保证，而这种依赖很难发现。

##### 结论

如果 `noexcept` 有助于提高性能，且准确反映函数的预期语义（即函数体内若因某种原因抛出异常，就意味着发生了致命错误），便可使用。可以认为给移动构造函数加上 `noexcept` 会有明显的性能收益。如果你认为为其他函数指定 `noexcept` 有显著的性能收益，请与项目负责人讨论。

如果完全禁用异常（Google 大多数 C++ 环境都是如此），优先使用无条件的 `noexcept`。其他情况下，使用条件简单的 `noexcept` 说明符，让条件仅在函数可能抛出异常的少数情况下求值为 false。可以通过类型特征检查所涉及的操作是否可能抛出异常（例如移动构造对象时用 `std::is_nothrow_move_constructible`），或检查分配内存是否可能抛出异常（例如标准默认分配用 `absl::default_allocator_is_nothrow`）。注意，很多情况下唯一可能导致异常的是分配失败（我们认为移动构造函数除分配失败外不应抛出异常）。很多应用适合将内存耗尽视为致命错误，无须尝试从中恢复。即使对于其他可能的故障，也应优先保持接口简单，不必支持所有可能抛出异常的场景。例如，与其根据哈希函数是否可能抛出异常编写复杂的 `noexcept` 子句，不如直接在文档中说明组件不支持抛出异常的哈希函数，并无条件声明为 `noexcept`。

<a id="Run-Time_Type_Information__RTTI_"></a>

### 运行时类型信息（RTTI）

避免使用运行时类型信息（RTTI）。

##### 定义

RTTI 允许程序员在运行时通过 `typeid` 或 `dynamic_cast` 查询对象所属的 C++ 类。

##### 优点

替代 RTTI 的常规做法（见下文）需要修改或重新设计相关的类层次结构。有时这不可行或不合适，尤其是在广泛使用或已经成熟的代码中。

RTTI 在某些单元测试中很有用。例如，测试工厂类时，需要验证新建对象的动态类型是否符合预期。管理对象与其模拟对象之间的关系时，RTTI 也很有帮助。

同时处理多个抽象对象时，RTTI 很有用。请看下例。

<div class='neutralcode'></div>

```cpp
bool Base::Equal(Base* other) = 0;
bool Derived::Equal(Base* other) {
  Derived* that = dynamic_cast<Derived*>(other);
  if (that == nullptr)
    return false;
  ...
}
```

##### 缺点

在运行时查询对象类型往往意味着设计有问题。需要在运行时知道对象类型，常常表明类层次结构的设计存在缺陷。

滥用 RTTI 会使代码难以维护，可能导致基于类型的决策树或 switch 语句散布在各处，后续修改时必须逐一检查。

##### 结论

RTTI 有合理用途，但很容易被滥用，因此必须谨慎。单元测试可以自由使用，其他代码中则尽可能避免。尤其是在新代码中使用 RTTI 前，务必三思。如果需要根据对象所属的类执行不同的操作，请考虑用以下方案替代类型查询。

*   根据具体子类类型执行不同的代码路径时，首选虚方法。这样相应的工作就由对象自身完成。
*   如果工作应当由对象外部的处理代码完成，可以考虑访问者设计模式等双分派方案。这使对象外部的机制可以通过内置类型系统确定类的类型。

如果程序逻辑保证某个基类实例其实是某一特定派生类的实例，就可以放心地对该对象使用 `dynamic_cast`。通常 [`absl::down_cast`](https://github.com/abseil/abseil-cpp/blob/master/absl/base/casts.h) 是更好的选择。

基于类型的决策树强烈暗示你的代码走错了方向。

<div class='badcode'></div>

```cpp
if (typeid(*data) == typeid(D1)) {
  ...
} else if (typeid(*data) == typeid(D2)) {
  ...
} else if (typeid(*data) == typeid(D3)) {
...
```

在类层次结构中增加子类时，这类代码通常会出错。而且，当子类的属性改变时，很难找到并修改所有受影响的代码段。

不要自行实现类似 RTTI 的变通方案。反对 RTTI 的理由也同样适用于带类型标签的类层次结构等变通方案。况且，变通方案还会掩盖你的真实意图。

<a id="Casting"></a>

### 类型转换

使用 `static_cast<float>(double_value)` 这样的 C++ 风格类型转换，或用花括号初始化来转换算术类型，例如 `int64_t y = int64_t{1} << 42`。不要使用 `(int)x` 这样的转换格式，转换为 `void` 时除外。使用 `T(x)` 这样的转换写法时，`T` 必须是类类型。

##### 定义

C++ 引入了与 C 不同的类型转换体系，可以区分各种转换操作。

##### 优点

C 风格类型转换的问题是操作含义不明。有时进行的是*值转换*（如 `(int)3.5`），有时进行的是*强制转型*（如 `(int)"hello"`）。花括号初始化和 C++ 风格类型转换通常能避免这种歧义。此外，C++ 风格类型转换在搜索时更醒目。

##### 缺点

C++ 风格类型转换的语法冗长繁琐。

##### 结论

一般不要使用 C 风格类型转换。需要显式转换类型时，请使用以下 C++ 风格的转换方式。有些属于标准 C++ 语言，有些则定义在 [`absl/base/casts.h`](https://github.com/abseil/abseil-cpp/blob/master/absl/base/casts.h) 中。按顺序选择第一种**确实适用**的方式。

*   转换算术类型时使用花括号初始化（如 `int64_t{x}`）。这种做法最安全，因为只要转换可能造成信息丢失，代码就无法编译。语法也很简洁。
*   显式转换为类类型时，使用函数式类型转换。例如，优先使用 `std::string(some_cord)`，而非 `static_cast<std::string>(some_cord)`。
*   用 `absl::implicit_cast` 在类型层次结构中安全地向上转换，例如将 `Foo*` 转为 `SuperclassOfFoo*`，或将 `Foo*` 转为 `const Foo*`。C++ 通常会自动完成这些转换，但有时需要显式向上转换，例如使用 `?:` 运算符时。
*   用 `static_cast` 替代执行值转换的 C 风格类型转换。需要显式地将类指针向上转换为基类指针，或显式地将基类指针转换为子类指针时，也可使用它。后一种情况必须确保对象确实是该子类的实例。
*   用 `absl::down_cast` 将基类指针转换为子类指针。必须确保对象确实是该子类的实例。
*   用 `const_cast` 移除 `const` 限定符（见 [const](#Use_of_const)）。
*   用 `reinterpret_cast` 在指针类型与整数类型或其他指针类型（包括 `void*`）之间进行不安全的转换。只有在清楚自己在做什么且理解别名问题时才使用它。也可以考虑直接解引用指针（不进行转换），再用 `std::bit_cast` 转换得到的值。
*   用 `std::bit_cast` 以大小相同的另一种类型来解释某个值的原始位模式（即类型双关），例如将 `double` 的位模式解释为 `int64_t`。

参见 [RTTI 一节](#Run-Time_Type_Information__RTTI_)中关于 `dynamic_cast` 的用法说明。

<a id="Streams"></a>

### 流

在合适的场合使用流，限于“简单”的用法。只为表示值的类型重载流输出运算符 `<<`，而且只写出用户可见的值，不要写出任何实现细节。

##### 定义

流是 C++ 的标准 I/O 抽象，以标准头文件 `<iostream>` 为代表。Google 代码广泛使用流，主要用于调试日志和测试诊断。

##### 优点

流运算符 `<<` 和 `>>` 提供了易学、可移植、可复用且可扩展的格式化 I/O API。相比之下，`printf` 连 `std::string` 都不支持，更不用说用户定义类型，而且很难以可移植的方式使用。使用 `printf` 还得在许多略有差异的函数版本中作出选择，弄清几十种转换说明符。

流通过 `std::cin`、`std::cout`、`std::cerr` 和 `std::clog` 为控制台 I/O 提供了一流的支持。C API 也能做到这一点，但需要手动缓冲输入，使用起来不太方便。

##### 缺点

*   通过修改流的状态可以配置流的格式。这些修改会一直保留，因此除非每当其他代码可能接触过该流时，你都特意把它恢复到已知状态，否则流的全部历史都可能影响你的代码行为。用户代码既能修改内置状态，也能通过注册系统添加新的状态变量和行为。

*   由于上述问题，加上流操作代码混合了代码与数据，还使用了运算符重载（可能选中预期之外的重载），因此很难精确控制流的输出。

*   串联多个 `<<` 运算符来组合输出，会把词序固定在代码中，妨碍国际化，而且流对本地化的支持[存在缺陷](http://www.boost.org/doc/libs/1_48_0/libs/locale/doc/html/rationale.html#rationale_why)。

*   流 API 复杂且有许多微妙之处，程序员必须积累经验才能有效使用。

*   为 `<<` 的众多重载进行重载决议，编译器要付出极高的代价。在大型代码库中广泛使用时，这项工作可能占解析和语义分析时间的 20%。

##### 结论

仅在流最适合当前任务时才使用。通常适合的是临时、局部、便于人阅读，且面向其他开发者而非最终用户的 I/O 操作。与周围代码和整个代码库保持一致。如果已有解决问题的惯用工具，就用它。特别是输出诊断信息时，日志库通常比 `std::cerr` 或 `std::clog` 更合适，`absl/strings` 中的库或同类库通常比 `std::stringstream` 更合适。

面向外部用户或处理不可信数据的 I/O 操作应避免使用流。请选择合适的模板库处理国际化、本地化和安全加固等问题。

如果确实要用流，请避开流 API 中有状态的部分（错误状态除外），例如 `imbue()`、`xalloc()` 和 `register_callback()`。用显式格式化函数（如 `absl::StreamFormat()`）来控制进制、精度或填充等格式细节，避免使用流操纵符或格式化标志。

只有类型表示一个值，且 `<<` 输出的是该值便于人阅读的字符串形式时，才为这种类型重载流运算符 `<<`。避免在 `<<` 的输出中暴露实现细节。如果调试时需要打印对象内部信息，请改用具名函数（最常见的惯例是将方法命名为 `DebugString()`）。

<a id="Preincrement_and_Predecrement"></a>

### 前置自增和前置自减

除非需要后置语义，否则自增和自减运算符应采用前置形式（`++i`）。

##### 定义

对变量自增（`++i` 或 `i++`）或自减（`--i` 或 `i--`）且不使用表达式的值时，需要决定采用前置自增（自减）还是后置自增（自减）。

##### 优点

后置自增或自减表达式的结果是*修改前的值*。这可能使代码更紧凑，但也更难读。前置形式通常可读性更好，效率也绝不会更低。由于无须复制操作前的值，效率还可能更高。

##### 缺点

C 语言中形成了使用后置自增的传统，即使不使用表达式的值也是如此，在 `for` 循环中尤其常见。

##### 结论

使用前置自增或自减，除非代码明确需要后置自增或自减表达式的结果。

<a id="Use_of_const"></a>

### const 的用法

在 API 中，只要合理就使用 `const`。在某些场合，`constexpr` 比 `const` 更合适。

##### 定义

可以在变量和参数声明前加上关键字 `const`，表示变量不会被修改（如 `const int foo`）。类的成员函数也可以带有 `const` 限定符，表示函数不改变类的成员变量的状态（如 `class Foo { int Bar(char c) const; };`）。

##### 优点

这让人更容易理解变量的用途，让编译器能更好地检查类型，甚至可能生成更好的代码。知道所调用的函数在修改变量方面受到限制，有助于确认程序的正确性。也有助于判断多线程程序中哪些函数可以安全地在不加锁的情况下调用。

##### 缺点

`const` 具有传染性。如果向函数传递 `const` 变量，函数原型中必须包含 `const`（否则就需要对该变量使用 `const_cast`）。调用库函数时，这一点可能尤其麻烦。

##### 结论

只要含义明确且准确，我们就强烈建议在 API（即函数参数、方法和非局部变量）中使用 `const`。这能以统一且大多可由编译器验证的方式说明某项操作能修改哪些对象。一致、可靠地区分读写操作，对编写线程安全的代码至关重要，在很多其他场景下也很有用。具体规则如下。

*   如果函数保证不修改通过引用或指针传入的实参，对应的形参就应分别使用对 const 对象的引用（`const T&`）或指向 const 对象的指针（`const T*`）。
*   对于按值传递的函数参数，`const` 对调用方没有影响，因此不建议在函数声明中使用。参见 [TotW #109](https://abseil.io/tips/109)。
*   应将方法声明为 `const`，除非它会改变对象的逻辑状态，或让用户能修改这一状态（如返回非 `const` 引用，不过这种情况很少见），或无法安全地并发调用。

对局部变量使用 `const`，我们既不鼓励也不反对。

类的所有 `const` 操作都应能彼此安全地并发调用。若无法做到，必须在文档中明确注明该类“线程不安全”。

#### const 的位置

有些人偏爱 `int const* foo` 而非 `const int* foo`。他们认为，前者遵循了 `const` 总是跟在所限定对象之后的规则，因而更一致、更易读。然而，如果代码库中很少出现深层嵌套的指针表达式，这个理由就不成立。大部分 `const` 表达式中只有一个 `const`，限定的是底层值，这种情况下无所谓保持一致。也可以说把 `const` 放在前面更易读，因为这符合英语中把“形容词”（`const`）放在“名词”（`int`）之前的习惯。

虽然我们鼓励把 `const` 放在前面，但不作硬性要求。不过，务必与周围代码保持一致！

<a id="Use_of_constexpr"></a>

### constexpr、constinit 和 consteval 的用法

用 `constexpr` 定义真正的常量或确保常量初始化。对非常量变量，用 `constinit` 确保常量初始化。

##### 定义

某些变量可声明为 `constexpr`，表示它们是真正的常量，即在编译或链接时就已确定。某些函数和构造函数可声明为 `constexpr`，以便在定义 `constexpr` 变量时使用。函数可声明为 `consteval`，将使用时机限制在编译期。

##### 优点

借助 `constexpr`，除了用字面量，还可以用浮点表达式定义常量，定义用户类型的常量，或通过函数调用定义常量。

##### 缺点

过早标记为 `constexpr`，以后如果不得不取消这一标记，就可能遇到迁移问题。目前对 `constexpr` 函数和构造函数的限制，可能诱使人们在定义中采用晦涩的变通办法。

##### 结论

`constexpr` 定义能更可靠地规定接口中的常量部分。用 `constexpr` 指定真正的常量以及支持定义这些常量的函数。对于绝不能在运行时调用的代码，可以使用 `consteval`。不要为了能使用 `constexpr` 而让函数定义变得复杂。不要用 `constexpr` 或 `consteval` 强制内联。

<a id="Integer_Types"></a>

### 整数类型

C++ 内置整数类型中只使用 `int`。如果程序需要其他大小的整数，请使用 `<stdint.h>` 中精确指定位宽的整数类型，如 `int16_t`。如果某个值有可能大于或等于 2<sup>31</sup>，请使用 `int64_t` 等 64 位类型。即使某个值本身绝不会超出 `int` 的范围，涉及它的中间计算也可能需要更大的类型。拿不准时，选择更大的类型。

##### 定义

C++ 没有规定 `int` 等整数类型的确切大小。现代架构中常见的大小是 `short` 为 16 位、`int` 为 32 位、`long` 为 32 或 64 位、`long long` 为 64 位。不过平台不同，选择也会不同，尤其是 `long`。

##### 优点

声明方式统一。

##### 缺点

C++ 中整数类型的大小可能随编译器和架构而异。

##### 结论

标准库头文件 `<stdint.h>` 定义了 `int16_t`、`uint32_t`、`int64_t` 等类型。需要保证整数大小时，始终优先使用这些类型，避免使用 `short`、`unsigned long long` 等。内置整数类型中只应使用 `int`。合适时，也欢迎使用 `size_t` 和 `ptrdiff_t` 等标准类型别名。

对于已知不会太大的整数，例如循环计数器，我们经常使用 `int`。这种情况用普通的 `int` 就好。应假设 `int` 至少有 32 位，但不要假设它超过 32 位。需要 64 位整数类型时，使用 `int64_t` 或 `uint64_t`。

对于已知可能很大的整数，请用 `int64_t`。

除非有正当理由，例如要表示位模式而非数值，或需要定义明确的模 2<sup>N</sup> 溢出行为，否则不应使用 `uint32_t` 等无符号整数类型。尤其不要用无符号类型表示某个数绝不会为负。请用断言表达这一点。

标准库整数类型最好省略 `std::` 前缀，多出的这 5 个字符只会让代码显得杂乱，得不偿失。

如果你编写的容器需要返回大小，务必选用能涵盖容器一切可能用法的类型。拿不准时，宁大勿小。

转换整数类型时要小心。整数转换和提升可能导致未定义行为，引发安全漏洞和其他问题。

#### 关于无符号整数

无符号整数适合表示位域和进行模运算。由于历史上的偶然因素，C++ 标准也用无符号整数表示容器大小。许多标准委员会成员认为这是个错误，但如今实际上已经无法修正。标准规定无符号算术采用模运算语义（上溢或下溢时回绕），与普通整数的行为不同，这意味着编译器无法诊断一大类错误。在其他一些情况下，这种明确规定的行为又会妨碍优化。

尽管如此，混用有符号和无符号整数类型也会导致同样多的问题。我们能给出的最好建议是尽量使用迭代器和容器代替指针和大小，尽量不混用符号性不同的类型，并尽量避免无符号类型（表示位域或进行模运算时除外）。不要仅为断言变量非负而使用无符号类型。

<a id="Floating-Point_Types"></a>

### 浮点类型

C++ 内置浮点类型中只使用 `float` 和 `double`。可以假设它们分别表示 IEEE-754 的 binary32 和 binary64。

不要使用 `long double`，因为其结果不具备可移植性。

<a id="Architecture_Portability"></a>

### 跨架构可移植性 []() {#64-bit_Portability}

编写能在不同架构间移植的代码。不要依赖某一种处理器独有的 CPU 特性。

*   打印数值时，请使用 [`absl::StrCat`](https://github.com/abseil/abseil-cpp/blob/master/absl/strings/str_cat.h)、[`absl::Substitute`](https://github.com/abseil/abseil-cpp/blob/master/absl/strings/substitute.h)、[`absl::StrFormat`](https://github.com/abseil/abseil-cpp/blob/master/absl/strings/str_format.h) 或 [`std::ostream`](#Streams) 等类型安全的数值格式化库，避免使用 `printf` 系列函数。
*   将结构化数据传入或传出进程时，使用 [Protocol Buffers](https://protobuf.dev/) 等序列化库编码，不要直接复制内存中的表示形式。
*   如果需要把内存地址作为整数处理，用 `uintptr_t` 存储，避免使用 `uint32_t` 或 `uint64_t`。
*   根据需要用[花括号初始化](#Casting)创建 64 位常量。示例如下。

    <div class='goodcode'></div>

    ```cpp
    int64_t my_value{0x123456789};
    uint64_t my_mask{uint64_t{3} << 48};
    ```

*   使用可移植的[浮点类型](#Floating-Point_Types)，避免使用 `long double`。

*   使用可移植的[整数类型](#Integer_Types)，避免使用 `short`、`long` 和 `long long`。

<a id="Preprocessor_Macros"></a>

### 预处理器宏

避免定义宏，尤其是在头文件中。优先使用 inline 函数、枚举和 `const` 变量。宏名应以项目的命名空间为前缀。不要用宏声明 C++ API 的组成部分。

使用宏意味着你看到的代码与编译器看到的不同。这可能引入意外行为，尤其是因为宏具有全局作用域。

用宏声明 C++ API 的组成部分时，宏引起的问题尤为严重，公开 API 更是如此。开发者用错接口时，编译器的每条错误信息都必须解释宏是怎样构造出该接口的。重构和分析工具更新接口的难度也会大幅上升。因此我们明确禁止这种宏用法。例如，避免以下模式。

<div class='badcode'></div>

```cpp
class WOMBAT_TYPE(Foo) {
  // ...

 public:
  EXPAND_PUBLIC_WOMBAT_API(Foo)

  EXPAND_WOMBAT_COMPARISONS(Foo, ==, <)
};
```

好在 C++ 对宏的需求远没有 C 那么大。要内联对性能至关重要的代码，用 inline 函数。要保存常量，用 `const` 变量。要“缩写”很长的变量名，用引用。要用宏进行条件编译……嗯，最好完全别这么做（当然，防止重复包含头文件的 `#define` 保护宏除外）。这会大大增加测试难度。

宏能做一些上述其他技术做不到的事，代码库中确实有宏，尤其是在底层库中。有些特殊功能（如字符串化、拼接等）也无法通过语言本身实现。但在使用宏之前，要仔细考虑能否不用宏就达到相同效果。如果需要添加用于声明 API 的宏，请联系项目负责人，申请豁免这条规则。

下列用法可以避开宏带来的许多问题。如果使用宏，请尽可能遵循。

*   不要在 `.h` 文件中定义宏。
*   在即将使用宏前用 `#define` 定义它，用完后立即用 `#undef` 取消定义。
*   不要直接用 `#undef` 取消已有宏的定义再换成自己的宏，请另选一个尽可能唯一的名字。
*   尽量不要使用展开后会产生不配对的 C++ 结构的宏，至少也要在文档中清楚说明这种行为。
*   尽量不要用 `##` 生成函数名、类名或变量名。

我们极力反对从头文件中导出宏（即在头文件中定义宏，却不在文件结束前用 `#undef` 取消定义）。如果确实要导出，宏名必须全局唯一。为此，必须用项目命名空间名称的大写形式作为前缀。

<a id="0_and_nullptr/NULL"></a>

### 0 与 nullptr/NULL

指针用 `nullptr`，字符用 `'\0'`，不要使用字面量 `0`。

对于指针（地址值），使用 `nullptr` 能确保类型安全。

用 `'\0'` 表示空字符。使用正确的类型让代码更易读。

<a id="sizeof"></a>

### sizeof

优先使用 `sizeof(varname)`，而非 `sizeof(type)`。

求某个变量的大小时，使用 `sizeof(varname)`。无论现在还是将来，有人修改变量类型时，`sizeof(varname)` 的结果都会随之更新。对于与特定变量无关的代码，例如管理外部或内部数据格式时不方便使用相应 C++ 类型的变量，可以使用 `sizeof(type)`。

<div class='goodcode'></div>

```cpp
MyStruct data;
memset(&data, 0, sizeof(data));
```

<div class='badcode'></div>

```cpp
memset(&data, 0, sizeof(MyStruct));
```

<div class='goodcode'></div>

```cpp
if (raw_size < sizeof(int)) {
  LOG(ERROR) << "compressed record not big enough for count: " << raw_size;
  return false;
}
```

<a id="Type_deduction"></a>

### 类型推导（包括 auto） []() {#auto}

只有当类型推导能让不熟悉项目的读者更容易看懂代码，或让代码更安全时，才使用它。不要仅为省去显式写出类型的麻烦而使用类型推导。

##### 定义

在以下几种场景中，C++ 允许（甚至要求）编译器推导类型，无须在代码中显式写出。

[函数模板实参推导](https://en.cppreference.com/w/cpp/language/template_argument_deduction)
:   调用函数模板时，可以不显式指定模板实参。编译器会根据函数实参的类型推导模板实参。

    <div class='neutralcode'></div>

    ```cpp
    template <typename T>
    void f(T t);

    f(0);  // Invokes f<int>(0)
    ```

    lambda 表达式也可以有模板形参，推导方式相同。

    <div class='neutralcode'></div>

    ```cpp
    // Sort `vec` in decreasing order
    std::sort(vec.begin(), vec.end(), []<typename T>(T lhs, T rhs) { return lhs > rhs; });
    ```

[`auto` 变量声明](https://en.cppreference.com/w/cpp/language/auto)
:   声明变量时可以用 `auto` 关键字代替类型。编译器根据变量的初始化器推导类型。只要不把圆括号换成花括号，推导规则就与使用同一初始化器进行函数模板实参推导的规则相同。

    <div class='neutralcode'></div>

    ```cpp
    auto a = 42;  // a is an int
    auto& b = a;  // b is an int&
    auto c = b;   // c is an int
    auto d{42};   // d is an int, not a std::initializer_list<int>
    ```

    `auto` 可以用 `const` 限定，也可以作为指针或引用类型的一部分，从 C++17 起还可用于非类型模板实参。一种少见的变体是用 `decltype(auto)` 代替 `auto`，此时推导出的类型是对初始化器应用 [`decltype`](https://en.cppreference.com/w/cpp/language/decltype) 的结果。

[函数返回类型推导](https://en.cppreference.com/w/cpp/language/function#Return_type_deduction)
:   `auto`（以及 `decltype(auto)`）也可以代替函数的返回类型。编译器根据函数体中的 `return` 语句推导返回类型，规则与变量声明相同。

    <div class='neutralcode'></div>

    ```cpp
    auto f() { return 0; }  // The return type of f is int
    ```

    [lambda 表达式](#Lambda_expressions)的返回类型也可以用同样的方式推导，但要通过省略返回类型来触发，无须显式写出 `auto`。容易混淆的是，函数的[尾置返回类型](#trailing_return)语法也在返回类型的位置使用 `auto`，但它不依赖类型推导，只是显式指定返回类型的另一种语法。

[`auto` 参数](https://en.cppreference.com/w/cpp/language/auto.html)
:   函数或 lambda 表达式可以用 `auto` 关键字代替一个或多个参数类型。这会使它成为函数模板而非普通函数，每个 `auto` 函数参数都对应一个独立的模板参数。

    <div class='neutralcode'></div>

    ```cpp
    // Sort `vec` in decreasing order
    std::sort(vec.begin(), vec.end(), [](auto lhs, auto rhs) { return lhs > rhs; });
    ```

[lambda 初始化捕获](https://isocpp.org/wiki/faq/cpp14-language#lambda-captures)
:   lambda 捕获可以有显式初始化器，从而可以声明全新的变量，突破只能捕获现有变量的限制。

    <div class='neutralcode'></div>

    ```cpp
    [x = 42, y = "foo"] { ... }  // x is an int, and y is a const char*
    ```

    这种语法不允许指定类型，类型按 `auto` 变量的规则推导。

[类模板实参推导](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction)
:   见[下文](#CTAD)。

[结构化绑定](https://en.cppreference.com/w/cpp/language/structured_binding)
:   用 `auto` 声明元组、结构体或数组时，可以给各个元素分别命名，无须为整个对象命名。这些名称称为“结构化绑定”，整个声明称为“结构化绑定声明”。这种语法既不能指定整个对象的类型，也不能指定各个名称的类型。

    <div class='neutralcode'></div>

    ```cpp
    auto [iter, success] = my_map.insert({key, value});
    if (!success) {
      iter->second = value;
    }
    ```

    可以用 `auto` 搭配 `const`、`&` 和 `&&` 限定符，但严格来说，这些限定符作用于匿名元组、结构体或数组，并不作用于各个绑定。确定绑定类型的规则相当复杂，结果一般符合预期，只有一点例外。即使声明的是引用，绑定的类型通常也不是引用（不过其行为通常与引用相似）。

（以上概述略去了许多细节和注意事项，详见各链接。）

##### 优点

*   C++ 类型名可能很长、很繁琐，尤其在涉及模板或命名空间时。
*   在同一条声明或一小段代码中反复出现同一 C++ 类型名，未必有助于阅读。
*   有时让编译器推导类型更安全，因为能避免意外的拷贝或类型转换。

##### 缺点

显式写出类型的 C++ 代码通常更清晰，尤其是在推导类型需要依赖相距很远的代码中的信息时。请看以下表达式。

<div class='badcode'></div>

```cpp
auto foo = x.add_foo();
auto i = y.Find(key);
```

如果读者对 `y` 的类型不够熟悉，或 `y` 声明于很多行之前，结果的类型就可能不够明显。

程序员必须了解类型推导何时会得到引用类型，何时不会，否则可能出现意外的拷贝。

如果推导出的类型是接口的一部分，程序员本想只改它的值，却可能连类型也一起改了，造成比预期更大的 API 变更。

##### 结论

基本原则是，只为使代码更清楚或更安全而使用类型推导，不要仅为省去显式写出类型的麻烦而使用它。判断代码是否更清楚时，请记住，读者未必是你的团队成员，也未必熟悉你的项目。你和审查者眼中的冗余类型信息，往往对其他人很有用。例如，你可以认为 `make_unique<Foo>()` 的返回类型显而易见，但 `MyWidgetFactory()` 的返回类型就未必如此。

这些原则适用于所有形式的类型推导，具体细节各有不同，分述如下。

###### 函数模板实参推导

函数模板实参推导几乎总是可以使用。类型推导是使用函数模板时大家预期的默认方式，因为它使函数模板的行为像无穷多个普通函数重载的集合。因此，函数模板在设计时几乎总能保证，模板实参推导要么清晰安全，要么无法通过编译。

###### 局部变量类型推导

对于局部变量，可用类型推导省去显而易见或无关的类型信息，使代码更清晰，让读者专注于有意义的部分。

<div class='neutralcode'></div>

```cpp
std::unique_ptr<WidgetWithBellsAndWhistles> widget =
    std::make_unique<WidgetWithBellsAndWhistles>(arg1, arg2);
absl::flat_hash_map<std::string,
                    std::unique_ptr<WidgetWithBellsAndWhistles>>::const_iterator
    it = my_map_.find(key);
std::array<int, 6> numbers = {4, 8, 15, 16, 23, 42};
```

<div class='goodcode'></div>

```cpp
auto widget = std::make_unique<WidgetWithBellsAndWhistles>(arg1, arg2);
auto it = my_map_.find(key);
std::array numbers = {4, 8, 15, 16, 23, 42};
```

类型有时既包含有用的信息，也包含样板代码，如上例中的 `it`。它显然是迭代器，许多场合下容器类型乃至键类型都无关紧要，但值类型很可能有用。此时通常可以定义具有显式类型的局部变量来传达相关信息。

<div class='goodcode'></div>

```cpp
if (auto it = my_map_.find(key); it != my_map_.end()) {
  WidgetWithBellsAndWhistles& widget = *it->second;
  // Do stuff with `widget`
}
```

如果类型是模板实例，参数只是样板代码，但模板本身传递了有用信息，可以用类模板实参推导省略这些样板代码。不过，这样做真正能带来明显好处的情况很少。注意，类模板实参推导还受[单独的风格规则](#CTAD)约束。

显式写出 `map` 之类容器的元素类型很容易出错。此时对键和值使用[结构化绑定](#Structured_Bindings)，几乎总比用一个变量表示整个二元组更清楚。

如果有更简单的办法，就不要用 `decltype(auto)`。这项特性相当晦涩，会严重影响代码的清晰度。

关于何时在变量声明中使用 `auto`，详见 [TotW #232](https://abseil.io/tips/232)。

###### 返回类型推导

无论是函数还是 lambda 表达式，都只在函数体中的 `return` 语句很少且其他代码也极少时才使用返回类型推导，否则读者可能无法一眼看出返回类型。此外，仅在函数或 lambda 的作用域很小时使用，因为推导返回类型的函数没有划定抽象边界，其实现*就是*接口。尤其是头文件中的公开函数，几乎都不应使用返回类型推导。

###### 函数参数类型推导

如果能给参数指定具体类型，就避免用 `auto` 或模板参数推导参数类型。如果调用时只会用一种类型，显式写出该类型几乎总是更清楚。例外是调用处离定义处很近（读者能轻松同时看到两者），或将 lambda 传给非常知名的接口，最终会用什么类型调用它显而易见（如上面的 `std::sort` 示例）。

非 lambda 函数不要使用 `auto` 参数。请使用具名模板参数，这样能更明确地表明函数是模板。

<div class='badcode'></div>

```cpp
void F(auto arg) { ... }
```

<div class='goodcode'></div>

```cpp
template <typename T>
void F(T arg) { ... }
```

如果需要在 lambda 表达式中引用某个参数的类型，优先将该类型设为模板参数。

<div class='badcode'></div>

```cpp
[](auto x) { decltype(x) y; ... }
```

<div class='goodcode'></div>

```cpp
[]<typename T>(T x) { T y; ... }
```

###### lambda 初始化捕获

初始化捕获有[更具体的风格规则](#Lambda_expressions)，在很大程度上取代了类型推导的一般规则。

<a id="Structured_Bindings"></a>

###### 结构化绑定

与其他类型推导形式不同，结构化绑定能给较大对象中的各个元素起有意义的名字，从而为读者提供额外信息。因此，即使单用 `auto` 无助于阅读，结构化绑定声明的整体可读性也可能优于显式类型。当对象是二元组或元组时（如上面的 `insert` 示例），结构化绑定尤为有用，因为它们本来就没有有意义的字段名。不过请注意，通常[不应使用二元组或元组](#Structs_vs._Tuples)，除非 `insert` 等现有 API 要求你使用。

`std::map<K, V>` 等容器中的元素尤其适合采用结构化绑定。除了能给二元组的两部分取更具体的名称，还可以借助类型推导避免一种常见错误，即忘记给元素的键类型加 `const` 限定符。这种错误往往会引入意外的拷贝，从而出乎意料地通过编译。

如果绑定的是结构体，使用更贴合当前用途的名称有时很有帮助，但要记住，读者可能更熟悉原来的字段名。如果绑定名与底层字段名不同，建议用注释注明字段名，语法与函数参数注释相同。

<div class='goodcode'></div>

```cpp
auto [/*field_name1=*/bound_name1, /*field_name2=*/bound_name2] = ...
```

和函数参数注释一样，这能帮助工具检测字段顺序是否有误。

<a id="CTAD"></a>

### 类模板实参推导

只对明确选择支持类模板实参推导的模板使用这一特性。

##### 定义

声明变量时，如果类型名指向某个模板，却没有给出模板实参列表（连空尖括号也没有），就会发生[类模板实参推导](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction)（常缩写为 CTAD）。

<div class='neutralcode'></div>

```cpp
std::array a = {1, 2, 3};  // `a` is a std::array<int, 3>
```

编译器使用模板的“推导指引”从初始化器推导实参。推导指引可以是显式的，也可以是隐式的。

显式推导指引看起来像带尾置返回类型的函数声明，只是开头没有 `auto`，且函数名就是模板名。例如，上例依赖 `std::array` 的以下推导指引。

<div class='neutralcode'></div>

```cpp
namespace std {
template <class T, class... U>
array(T, U...) -> std::array<T, 1 + sizeof...(U)>;
}
```

主模板中的构造函数也会隐式定义推导指引，模板特化中的构造函数则不会。

声明依赖 CTAD 的变量时，编译器根据构造函数重载决议的规则选择推导指引，该指引的返回类型就是变量的类型。

##### 优点

CTAD 有时可以省去代码中的样板部分。

##### 缺点

从构造函数生成的隐式推导指引可能有不合意的行为，甚至完全错误。对于 C++17 引入 CTAD 之前编写的构造函数，这个问题尤其严重，因为当时的作者根本不可能知道自己的构造函数会给 CTAD 带来什么问题，更无从修复。而且，添加显式推导指引来解决这些问题，可能会破坏已有的依赖隐式推导指引的代码。

CTAD 与 `auto` 有很多相同的缺点，因为它们都根据初始化器推导变量的全部或部分类型。CTAD 确实比 `auto` 给读者提供了更多信息，但也没有明显提示读者有信息被省略了。

##### 结论

除非模板维护者至少提供了一条显式推导指引，表明选择支持 CTAD，否则不要对该模板使用 CTAD（`std` 命名空间中的所有模板也都视为已选择支持）。如果编译器能给出相关警告，应启用警告来强制执行此规则。

使用 CTAD 还必须遵守[类型推导](#Type_deduction)的一般规则。

<a id="Designated_initializers"></a>

### 指定初始化器

只使用符合 C++20 标准的指定初始化器。

##### 定义

[指定初始化器](https://en.cppreference.com/w/cpp/language/aggregate_initialization#Designated_initializers)是一种在初始化聚合体（“普通的老式结构体”）时显式写出字段名的语法。

<div class='neutralcode'></div>

```cpp
struct Point {
  float x = 0.0;
  float y = 0.0;
  float z = 0.0;
};

Point p = {
  .x = 1.0,
  .y = 2.0,
  // z will be 0.0
};
```

显式列出的字段按指定方式初始化，其余字段的初始化方式与 `Point{1.0, 2.0}` 这样的传统聚合初始化表达式相同。

##### 优点

指定初始化器让聚合表达式既方便又易读，尤其是当结构体字段的顺序不像上面 `Point` 示例那样直观时。

##### 缺点

指定初始化器早已纳入 C 标准，C++ 编译器也一直将其作为扩展支持，但直到 C++20，C++ 标准才支持它。

C++ 标准的规则比 C 和编译器扩展更严格，要求指定初始化器的顺序与结构体定义中字段的顺序一致。所以上例中，按 C++20 标准可以先初始化 `x` 再初始化 `z`，却不能先初始化 `y` 再初始化 `x`。

##### 结论

只使用符合 C++20 标准的指定初始化器，即初始化器的顺序必须与相应字段在结构体定义中的顺序一致。

<a id="Lambda_expressions"></a>

### lambda 表达式

适当使用 lambda 表达式。如果 lambda 会逸出当前作用域，优先显式捕获。

##### 定义

lambda 表达式是创建匿名函数对象的一种简洁方式，常用于把函数作为实参传递。例如下面的写法。

<div class='neutralcode'></div>

```cpp
std::sort(v.begin(), v.end(), [](int x, int y) {
  return Weight(x) < Weight(y);
});
```

lambda 还可以按名称显式捕获外围作用域的变量，或用默认捕获方式隐式捕获。显式捕获时必须逐个列出变量，指定按值或按引用捕获。

<div class='neutralcode'></div>

```cpp
int weight = 3;
int sum = 0;
// Captures `weight` by value and `sum` by reference.
std::for_each(v.begin(), v.end(), [weight, &sum](int x) {
  sum += weight * x;
});
```

默认捕获会隐式捕获 lambda 体内引用的任何变量。如果用到成员，还会捕获 `this`。

<div class='neutralcode'></div>

```cpp
const std::vector<int> lookup_table = ...;
std::vector<int> indices = ...;
// Captures `lookup_table` by reference, sorts `indices` by the value
// of the associated element in `lookup_table`.
std::sort(indices.begin(), indices.end(), [&](int a, int b) {
  return lookup_table[a] < lookup_table[b];
});
```

捕获变量时也可以使用显式初始化器，用于按值捕获只能移动的变量，或处理普通按引用或按值捕获无法应对的其他情况。

<div class='neutralcode'></div>

```cpp
std::unique_ptr<Foo> foo = ...;
[foo = std::move(foo)] () {
  ...
}
```

这种捕获通常称作“初始化捕获”或“广义 lambda 捕获”，实际上无须从外围作用域“捕获”任何东西，甚至无须使用外围作用域中的名称。这是一种通用的 lambda 对象成员定义语法。

<div class='neutralcode'></div>

```cpp
[foo = std::vector<int>({1, 2, 3})] () {
  ...
}
```

带初始化器的捕获按与 `auto` 相同的规则推导类型。

##### 优点

*   定义传给 STL 算法的函数对象时，lambda 比其他方式简洁得多，有助于提高可读性。
*   恰当地使用默认捕获可以消除冗余，突出偏离默认方式的重要例外。
*   将 lambda、`std::function` 和 `std::bind` 结合使用，可构成通用的回调机制，方便编写接受已绑定函数作为实参的函数。

##### 缺点

*   lambda 中的变量捕获可能导致悬空指针错误，尤其是在 lambda 逸出当前作用域时。
*   默认按值捕获可能产生误导，因为它无法防止悬空指针错误。按值捕获指针不会进行深拷贝，因此往往与按引用捕获有相同的生命周期问题。按值捕获 `this` 时尤其令人困惑，因为 `this` 经常是隐式使用的。
*   捕获实际上会声明新变量（无论是否有初始化器），但写法与 C++ 中其他变量声明语法截然不同。尤其是没有位置可写变量类型，甚至连 `auto` 占位符都没有（不过初始化捕获能通过类型转换等方式间接表明类型）。这让人甚至很难看出它是声明。
*   初始化捕获天然依赖[类型推导](#Type_deduction)，具有 `auto` 的许多缺点，还有一个额外的问题，即语法上甚至没有线索提示读者正在推导类型。
*   lambda 的使用也可能失控，过长的嵌套匿名函数会使代码更难理解。

##### 结论

*   适当使用 lambda 表达式，遵循[下文](#Formatting_Lambda_Expressions)的格式要求。
*   如果 lambda 可能逸出当前作用域，优先显式捕获。例如，不建议写成下面这样。

    <div class='badcode'></div>

    ```cpp
    {
      Foo foo;
      ...
      executor->Schedule([&] { Frobnicate(foo); })
      ...
    }
    // BAD! The fact that the lambda makes use of a reference to `foo` and
    // possibly `this` (if `Frobnicate` is a member function) may not be
    // apparent on a cursory inspection. If the lambda is invoked after
    // the function returns, that would be bad, because both `foo`
    // and the enclosing object could have been destroyed.
    ```

    推荐以下写法。

    <div class='goodcode'></div>

    ```cpp
    {
      Foo foo;
      ...
      executor->Schedule([&foo] { Frobnicate(foo); })
      ...
    }
    // BETTER - The compile will fail if `Frobnicate` is a member
    // function, and it's clearer that `foo` is dangerously captured by
    // reference.
    ```

*   只有 lambda 的生命周期显然短于所有可能捕获的变量时，才使用默认按引用捕获（`[&]`）。

*   默认按值捕获（`[=]`）只应用于为简短的 lambda 绑定少数几个变量，并且必须一眼就能看出捕获了哪些变量，也不能隐式捕获 `this`。（也就是说，在类的非静态成员函数中，如果 lambda 体内引用了非静态类成员，就必须显式捕获 `this` 或通过 `[&]` 捕获。）尽量不要为长或复杂的 lambda 使用默认按值捕获。

*   只用捕获来实际捕获外围作用域中的变量。不要用带初始化器的捕获引入新名称或大幅改变已有名称的含义。请按常规方式声明新变量，再捕获它，或放弃 lambda 简写，显式定义函数对象。

*   如何指定参数类型和返回类型，参见[类型推导](#Type_deduction)一节。

<a id="Template_metaprogramming"></a>

### 模板元编程

避免复杂的模板编程。

##### 定义

C++ 模板实例化机制是图灵完备的，可以在类型域中执行任意编译期计算。模板元编程是利用这一点的一系列技术的统称。

##### 优点

模板元编程能实现极其灵活、类型安全且性能很高的接口。没有它，就不可能实现 [GoogleTest](https://github.com/google/googletest)、`std::tuple`、`std::function` 和 Boost.Spirit 等工具。

##### 缺点

除了语言专家，其他人往往觉得模板元编程所用的技术晦涩难懂。以复杂方式使用模板的代码往往难以阅读，也难以调试和维护。

模板元编程往往导致编译期错误信息极难看懂。即使接口简单，一旦使用者出错，复杂的实现细节就会暴露出来。

模板元编程使重构工具的工作更困难，妨碍大规模重构。首先，模板代码会在多种上下文中展开，很难验证变换在所有上下文中是否合理。其次，有些重构工具使用的抽象语法树（AST）只表示模板展开后的代码结构，可能很难自动反推需要重写的原始源码结构。

##### 结论

模板元编程有时能让接口比不用它时更简洁易用，但也容易诱使人卖弄技巧。最好只在少量底层组件中使用，让大量使用场景分摊额外的维护负担。

在使用模板元编程或其他复杂模板技术之前，请三思。考虑你转到另一个项目后，团队里的一般成员能否充分理解并维护你的代码，以及不写 C++ 的程序员或随手浏览代码库的人能否读懂错误信息、跟踪想调用的函数的执行流程。如果使用递归模板实例化、类型列表、元函数或表达式模板，或者依赖 SFINAE 或借助 `sizeof` 技巧来检测函数重载决议，那么很可能已经做得过头了。

如果使用模板元编程，就要准备投入相当大的精力来降低并隔离复杂性。尽量把元编程隐藏为实现细节，让面向使用者的头文件易读，对难懂的代码尤其要写好注释。请仔细说明如何使用代码，并介绍“生成”的代码是什么样子。要格外注意使用者犯错时编译器给出的错误信息。错误信息也是用户界面的一部分，必要时应调整代码，使用户能看懂错误信息并知道如何处理。

<a id="Concepts"></a>

### 概念与约束

少用概念。一般来说，只有在 C++20 之前需要用模板的场合，才应使用概念与约束。除非头文件标记为库内部专用，否则避免在其中引入新概念。不要定义编译器不会强制检查的概念。优先使用约束而非模板元编程，避免 `template<Concept T>` 语法，改用 `requires(Concept<T>)` 语法。

##### 定义

`concept` 关键字提供了一种新机制，用于定义模板参数应满足的要求（如类型特征或接口规范）。`requires` 关键字提供了对模板施加匿名约束以及在编译期验证约束是否满足的机制。概念和约束经常一起使用，也可以单独使用。

##### 优点

*   涉及模板时，概念能让编译器生成好得多的错误信息，从而减少困惑，显著改善开发体验。
*   概念能减少定义和使用编译期约束所需的样板代码，往往能使代码更清晰。
*   约束提供的某些能力很难通过模板和 SFINAE 技术实现。

##### 缺点

*   与模板一样，概念也可能使代码复杂得多、更难理解。
*   在使用处，概念看起来很像类类型，因此概念的语法可能让读者感到困惑。
*   概念会增加代码耦合度，使代码变得僵化、难以演进，在 API 边界上尤其如此。
*   概念和约束可能重复函数体中的逻辑，导致代码重复、维护成本增加。
*   概念会让人难以确定其底层契约究竟以何处为准，因为概念是独立的具名实体，可在多个位置使用，而各处又会独立演变。这可能导致明示要求和隐含要求逐渐偏离。
*   概念和约束会以新颖而不明显的方式影响重载决议。
*   与 SFINAE 一样，约束会加大大规模代码重构的难度。

##### 结论

如果标准库有等价的预定义概念，就应优先使用它来代替类型特征。（例如，C++20 之前会用 `std::is_integral_v` 的地方，在 C++20 代码中应使用 `std::integral`。）同样，优先使用现代约束语法（通过 `requires(Condition)`）。避免旧式模板元编程结构（如 `std::enable_if<Condition>`）以及 `template<Concept T>` 语法。

不要手动重新实现任何已有概念或特征。例如，使用 `requires(std::default_initializable<T>)`，避免 `requires(requires { T v; })` 之类的写法。

尽量少添加新的 `concept` 声明，且只能在库内部定义，避免暴露在 API 边界上。更一般地说，如果在 C++17 中不会使用相应的旧式模板写法，就不要在这些场合使用概念或约束。

不要定义重复函数体的概念，也不要用概念施加无关紧要的要求，或是阅读代码主体或错误信息就能看出的要求。例如，避免以下写法。

<div class='badcode'></div>

```cpp
template <typename T>     // Bad - redundant with negligible benefit
concept Addable = std::copyable<T> && requires(T a, T b) { a + b; };
template <Addable T>
T Add(T x, T y, T z) { return x + y + z; }
```

优先保留普通模板写法，除非能证明概念或约束能在该场景中带来显著改善，例如让深层嵌套或不明显的要求产生的错误信息更清楚。

概念应能由编译器静态验证。如果某个概念的主要收益来自语义约束或其他无法强制检查的约束，就不要使用它。编译期无法强制执行的要求应通过注释、断言或测试等其他机制来落实。

<a id="modules"></a>

### C++20 模块

不要使用 C++20 模块。

C++20 引入了称为“模块”的新语言特性，用于替代以文本形式包含头文件的方式。为此增加了三个关键字，即 `module`、`export` 和 `import`。

模块大幅改变了 C++ 的编写和编译方式。我们仍在评估未来如何将模块融入 Google 的 C++ 生态系统。此外，我们的构建系统、编译器和其他工具目前对模块的支持还不够好，编写和使用模块的最佳实践也有待进一步探索。

<a id="coroutines"></a>

### 协程

只能通过项目负责人批准的库使用 C++20 协程。

##### 定义

C++20 引入了[协程](https://en.cppreference.com/w/cpp/language/coroutines.html)，即能够暂停并于稍后恢复执行的函数。它们对于异步编程尤其方便，与基于回调的传统框架相比可以带来显著改善。

与大多数其他编程语言（如 Kotlin、Rust、TypeScript 等）不同，C++ 没有提供协程的具体实现。它要求用户自行实现可等待类型（使用 [promise 类型](https://en.cppreference.com/w/cpp/language/coroutines#Promise)），由此确定协程的参数类型和执行方式，并允许运行到不同阶段时执行用户定义的代码。

##### 优点

*   协程可以用来实现安全、高效且适合异步编程等特定任务的库。
*   协程的语法与非协程函数几乎完全相同，可读性可能明显优于其他方案。
*   协程的定制程度很高，与其他方案相比，可以插入更详细的调试信息。

##### 缺点

*   协程没有标准的 promise 类型，每种用户定义的实现都可能有其独特之处。
*   返回类型、promise 类型中各种可定制的钩子与编译器生成的代码之间存在至关重要的相互作用，因此仅凭阅读用户代码极难推断协程语义。
*   协程的许多方面都可以定制，由此带来了大量陷阱，尤其涉及悬空引用和竞态条件。

总之，设计高质量且能互操作的协程库需要完成大量艰难的工作，周密思考并编写详尽的文档。

##### 结论

只使用经项目负责人批准在整个项目中使用的协程库。不要自行实现 promise 类型或可等待类型。

<a id="ranges"></a>

### 范围工厂、适配器与视图

不要使用或自行定义范围工厂或范围适配器（统称为“视图”）。不要对范围使用 `|`（按位或）运算符来实现“管道”操作。

##### 定义

C++20 引入了范围“工厂”和“适配器”（统称为“视图”），例如 `std::views::filter` 和 `std::views::transform`。它们构造的序列变换按需“拉取”元素，采用惰性求值。通常可以用 `|` 像写 shell 管道一样组合多个变换。

##### 优点

*   视图提供简洁的声明式语法来组合序列变换，免去了冗长的嵌套循环和反复声明临时变量的麻烦。
*   惰性求值无须为中间容器分配内存。当只用到部分元素时（例如处理一定数量的元素后就停止），还能省去不必要的计算。
*   借助范围工厂（如 `std::views::iota` 或 `std::views::istream`），可以表示和处理无法全部存入内存的无限序列或动态生成的序列。

##### 缺点

*   迭代视图时，视图本身可能发生意料之外的变化。为了满足迭代器类别的要求，许多视图会缓存状态，因此迭代操作可能修改视图对象。这使得某些视图在 const 限定下无法迭代，多次迭代同一视图或跨线程迭代时还可能引发隐蔽的错误。（具体来说，如果无法通过其他方式保证 `begin()` 函数的时间复杂度为常数，该函数就可能在内部缓存结果。）
*   视图的生命周期语义复杂，很容易引发生命周期方面的错误或产生悬空引用。在临时容器上串联多个视图，或在视图管道中捕获引用，都很容易导致未定义行为。
*   组合多个视图会产生深度嵌套的模板类型，大幅增加编译开销。出错时，编译器还会输出冗长难懂的诊断信息。
*   编译器往往难以透过层层封装的惰性迭代器进行优化。与简单循环或立即求值的变换相比，这种写法的运行效率往往更低，生成的代码体积也更大。
*   用 `operator|` 串联范围适配器或函数可能会让读者感到意外，也违反了[运算符重载](#Operator_Overloading)一节中沿用已久的规则。该规则禁止为运算符赋予出人意料的语义，还明确指出，把按位或运算符用作“类似 shell 的管道”就是一个反例。

##### 结论

具体规则如下。

*   不要使用 `std::ranges::views` 或 `std::views` 命名空间中的任何内容（如 `std::views::filter`、`std::views::iota` 等）。
*   不要使用 `std::ranges` 命名空间中名称含有 `view` 的任何符号（如 `std::ranges::filter_view`、`std::ranges::view`、`std::ranges::view_interface` 等）。
*   不要用 `operator|` 把范围通过管道传给函数，也不要用它组合适配器（例如，不要写 `range | func` 或 `func1 | func2`）。请用标准的函数调用语法调用函数。

可以使用 `<ranges>` 或 `std::ranges` 中定义的其他 API。其中，虽然用于构造范围的 `std::ranges::subrange` 是 `view_interface` 的子类型，但仍允许使用它。

如需筛选、变换或处理数据序列，请使用标准的基于范围的 for 循环或立即求值的算法（如 `std::ranges::transform`）。

<div class='badcode'></div>

```cpp
// Do not use range views or adaptors:
auto evens = std::views::filter(my_vector, IsEven);

// Do not use operator| to pipe ranges:
auto results = my_vector | std::views::filter(IsEven);

// Do not use view types directly:
std::ranges::filter_view evens(my_vector, IsEven);

// Do not define custom view types:
class MyView : public std::ranges::view_interface<MyView> { ... };
```

<div class='goodcode'></div>

```cpp
// Pass a container directly to an eager algorithm, with projections if needed:
std::ranges::sort(users, {}, GetUsername);

// Adapt an iterator pair into a range using subrange:
auto sub = std::ranges::subrange(it, my_vector.end());
std::ranges::for_each(sub, ProcessItem);

// Filter and process using a normal for-loop:
for (const auto& item : my_vector) {
  if (IsEven(item)) {
    ProcessItem(item);
  }
}
```

<a id="Disallowed_Stdlib"></a>

### 禁用的标准库特性

现代 C++ 的一些库功能会助长妨碍阅读的编程习惯，例如省去能由编译器检查且可能有助于读者理解的冗余信息（如类型名），或鼓励模板元编程。另一些扩展与现有机制的功能重复，可能引起困惑并带来转换成本。

##### 结论

不得使用以下 C++ 标准库特性。

*   编译期有理数（`<ratio>`），因为担心它与重度依赖模板的接口风格绑定。
*   `<cfenv>` 和 `<fenv.h>` 头文件，因为许多编译器无法可靠地支持其中的特性。
*   `<filesystem>` 头文件，因为它对测试的支持不足，且存在固有的安全漏洞。

<a id="Third_party_Libraries"></a>

### 第三方库

选择第三方库时，请与周围代码保持一致。

##### 定义

第三方库是指主要开发工作在你的代码仓库之外进行的库。

##### 优点

*   复用高质量的第三方库可以省去重复实现相应功能的大量工作。
*   某些第三方库在其领域中已被普遍采用，刻意回避它们反而会让代码更难读。

##### 缺点

*   第三方库的编程习惯可能与我们不同。有时这种习惯还会“传染”，使使用该库的代码更难遵守我们的风格和编程惯例。
*   第三方库可能带来很多隐性维护负担，例如遵守许可证要求、跟踪和修补漏洞，以及应对上游不兼容的变更。

##### 结论

为特定问题选择库时，先检查代码库中处理这类问题是否已有惯用的库。如果有，就用它。否则，请大致按以下优先顺序选择。

*   [Abseil](https://abseil.io/)。
*   C++ 标准库（[此处](#Disallowed_Stdlib)讨论的例外除外）
*   代码库中现有的自研库。
*   第三方库

如果选择第三方库，务必遵守代码库关于第三方代码的规定。

<a id="Nonstandard_Extensions"></a>

### 非标准扩展

除非另有规定，否则不得使用 C++ 的非标准扩展。

##### 定义

编译器支持各种标准 C++ 之外的扩展，包括 GCC 的 `__attribute__`、`__builtin_prefetch` 或 SIMD 等内建函数、`#pragma`、内联汇编、`__COUNTER__`、`__PRETTY_FUNCTION__`、复合语句表达式（如 `foo = ({ int x; Bar(&x); x })`）、变长数组和 `alloca()`，以及“[Elvis 运算符](https://en.wikipedia.org/wiki/Elvis_operator)”`a?:b`。

##### 优点

*   非标准扩展可能提供标准 C++ 中没有的实用功能。
*   只有通过扩展，才能向编译器提供某些重要的性能优化提示。

##### 缺点

*   并非所有编译器都支持非标准扩展。使用它们会降低代码的可移植性。
*   即使所有目标编译器都支持，扩展往往也缺乏明确的规范，不同编译器的行为可能有细微差异。
*   非标准扩展为语言增加了新特性，读者必须了解这些特性才能理解代码。
*   非标准扩展会增加跨架构移植的工作量。

##### 结论

不要使用非标准扩展。可以使用以非标准扩展实现的可移植性封装，但这些封装必须由项目统一指定的可移植性头文件提供。

<a id="Aliases"></a>

### 别名

公开别名应为 API 使用者提供便利，并有清楚的文档说明。

##### 定义

有多种方式可以为其他实体创建别名。

<div class='neutralcode'></div>

```cpp
using Bar = Foo;
typedef Foo Bar;  // But prefer `using` in C++ code.
using ::other_namespace::Foo;
using enum MyEnumType;  // Creates aliases for all enumerators in MyEnumType.
```

新代码中优先用 `using` 代替 `typedef`，因为前者的语法与 C++ 的其他部分更一致，而且支持模板。

与其他声明一样，头文件中声明的别名属于该头文件的公开 API，除非声明位于函数定义、类的 private 部分或明确标记为内部使用的命名空间中。位于这些地方或 `.cc` 文件中的别名属于实现细节（因为调用方无法引用它们），不受本条规则限制。

##### 优点

*   别名可以简化冗长或复杂的名称，提高可读性。
*   在一处为 API 中反复使用的类型命名，可以通过别名减少重复，日后更改类型时*可能*也会更方便。

##### 缺点

*   如果别名位于调用方可以引用它的头文件中，就会增加该头文件的 API 中的实体数量，使 API 更复杂。
*   调用方很容易依赖公开别名中原本无意保证的细节，导致修改困难。
*   人们很容易为仅供内部实现使用的名称创建公开别名，却不考虑对 API 或可维护性的影响。
*   别名可能造成名称冲突。
*   给熟悉的结构起一个陌生的名字，可能降低可读性。
*   类型别名可能让 API 契约变得含糊。使用者不清楚该别名是否保证始终等同于原类型，是否保证提供相同的 API，还是只能按指定的少数方式使用。

##### 结论

不要只为在实现中少敲几个字符就把别名放进公开 API。只有打算让调用方使用时才这样做。

定义公开别名时，应在文档中说明新名称的用意，包括是否保证始终与当前指代的类型相同，还是只打算提供更有限的兼容性。这样，使用者就能知道是否可以互换这两种类型，还是需要遵循更具体的规则，也有助于为实现方保留一定的别名变更空间。

不要在公开 API 中引入命名空间别名。（另见[命名空间](#Namespaces)。）

例如，以下别名说明了调用方代码应该如何使用它们。

<div class='goodcode'></div>

```cpp
namespace mynamespace {
// Used to store field measurements. DataPoint may change from Bar* to some internal type.
// Client code should treat it as an opaque pointer.
using DataPoint = ::foo::Bar*;

// A set of measurements. Just an alias for user convenience.
using TimeSeries = std::unordered_set<DataPoint, std::hash<DataPoint>, DataPointComparator>;
}  // namespace mynamespace
```

以下别名没有说明预期用途，而且其中一半并不打算给调用方使用。

<div class='badcode'></div>

```cpp
namespace mynamespace {
// Bad: none of these say how they should be used.
using DataPoint = ::foo::Bar*;
using ::std::unordered_set;  // Bad: just for local convenience
using ::std::hash;           // Bad: just for local convenience
typedef unordered_set<DataPoint, hash<DataPoint>, DataPointComparator> TimeSeries;
}  // namespace mynamespace
```

不过，在函数定义、类的 `private` 部分、明确标记为内部使用的命名空间和 `.cc` 文件中，为方便起见使用局部别名是可以的。

<div class='goodcode'></div>

```cpp
// In a .cc file
using ::foo::Bar;
```

<a id="Switch_Statements"></a>

### switch 语句

除非条件是枚举值，否则 switch 语句总应包含 `default` 分支（如果是枚举值，编译器会对未处理的值发出警告）。如果默认分支本来绝不应执行，则一旦执行就应视为错误。示例如下。

<div class='goodcode'></div>

```cpp
switch (var) {
  case 0: {
    ...
    break;
  }
  case 1: {
    ...
    break;
  }
  default: {
    LOG(FATAL) << "Invalid value in switch statement: " << var;
  }
}
```

从一个 case 标签贯穿到另一个标签时，必须使用 `[[fallthrough]];` 属性标注。`[[fallthrough]];` 应放在控制流贯穿到下一个 case 标签的执行位置。常见的例外是连续多个 case 标签之间没有代码，这时无须标注。

<div class='goodcode'></div>

```cpp
switch (x) {
  case 41:  // No annotation needed here.
  case 43:
    if (dont_be_picky) {
      // Use this instead of or along with annotations in comments.
      [[fallthrough]];
    } else {
      CloseButNoCigar();
      break;
    }
  case 42:
    DoSomethingSpecial();
    [[fallthrough]];
  default:
    DoSomethingGeneric();
    break;
}
```

<a id="Inclusive_Language"></a>

## 包容性用语

在所有代码中，包括命名和注释，都要使用包容性语言，避免使用可能让其他程序员觉得不受尊重或受到冒犯的词语（如“master”和“slave”、“blacklist”和“whitelist”，或“redline”），即使这些词也有看似中性的含义。同样，除非指代某个具体的人并使用其本人的代词，否则请使用性别中立的语言。例如，用“they”“them”“their”指代性别未明确的人（[即使是单数](https://apastyle.apa.org/style-grammar-guidelines/grammar/singular-they)），用“it”“its”指代软件、计算机等非人的事物。

<a id="Naming"></a>

## 命名

关于一致性的规则中，最重要的是命名规则。名称的风格让我们一眼就能知道所指的实体是类型、变量、函数、常量、宏还是别的什么，无须查找声明。大脑识别模式的能力很大程度上依赖这些命名规则。

命名风格规则在很大程度上是人为选定的，但我们认为在这一点上一致性比个人偏好更重要。因此，无论你是否觉得合理，都要遵守规则。

在下列命名规则中，英语里书写时内部不带空格的内容算作一个“单词”。可以将单词全部小写，词间用下划线连接（“[snake_case](https://en.wikipedia.org/wiki/Snake_case)”），也可混合使用大小写，将各单词首字母大写（“[camelCase](https://en.wikipedia.org/wiki/Camel_case)”或“[PascalCase](https://en.wiktionary.org/wiki/Pascal_case)”）。

<a id="General_Naming_Rules"></a>

### 选择名称

取名时，要让初次阅读代码的人，即使来自其他团队，也能理解其用途或意图。不必担心横向占用空间，因为让新读者立即看懂代码重要得多。

考虑名称的使用场景。即使使用处远离引入该名称的代码，名称也应能说明用途。但也不要重复眼前上下文已有的信息，分散读者的注意力。一般来说，名称的可见范围越广，就越要有描述性。头文件中声明的自由函数名可能应提及头文件所属的库，局部变量名通常无须说明它位于哪个函数内。

尽量少用项目外的人可能不熟悉的缩写，尤其是首字母缩略词。不要通过删去单词中间的字母来缩写。使用缩写时，优先把整个缩写当成一个“单词”处理大小写，例如写 `StartRpc()`，而非 `StartRPC()`。凭经验看，维基百科收录的缩写一般可以接受。某些众所周知的缩写当然也可以用，例如用 `i` 表示循环索引，用 `T` 表示模板参数。

你最常见到的名称与大多数名称不同。少量“基础词汇”般的名称使用极其广泛，以至于总能从上下文理解。它们往往很短，甚至是缩写，完整含义来自专门的详细文档，仅靠定义处的注释和名称中的单词并不足以说明。例如，`absl::Status` 在[开发指南中有专门的页面](https://abseil.io/docs/cpp/guides/status)介绍正确用法。你大概很少需要定义这样的新名称，但如果确有需要，请安排额外的设计审查，确保所选名称适合广泛使用。

<div class='goodcode'></div>

```cpp
class MyClass {
 public:
  int CountFooErrors(const std::vector<Foo>& foos) {
    int n = 0;  // Clear meaning given limited scope and context
    for (const auto& foo : foos) {
      ...
      ++n;
    }
    return n;
  }
  // Function comment doesn't need to explain that this returns non-OK on
  // failure as that is implied by the `absl::Status` return type, but it
  // might document behavior for some specific codes.
  absl::Status DoSomethingImportant() {
    std::string fqdn = ...;  // Well-known abbreviation for Fully Qualified Domain Name
    return absl::OkStatus();
  }
 private:
  const int kMaxAllowedConnections = ...;  // Clear meaning within context
};
```

<div class='badcode'></div>

```cpp
class MyClass {
 public:
  int CountFooErrors(const std::vector<Foo>& foos) {
    int total_number_of_foo_errors = 0;  // Overly verbose given limited scope and context
    for (int foo_index = 0; foo_index < foos.size(); ++foo_index) {  // Use idiomatic `i`
      ...
      ++total_number_of_foo_errors;
    }
    return total_number_of_foo_errors;
  }
  // A return type with a generic name is unclear without widespread education.
  Result DoSomethingImportant() {
    int cstmr_id = ...;  // Deletes internal letters
  }
 private:
  const int kNum = ...;  // Unclear meaning within broad scope
};
```

<a id="File_Names"></a>

### 文件名

文件名应全部小写，可以包含下划线（`_`）或连字符（`-`）。遵循所在项目的惯例。如果没有统一的局部惯例，优先使用“`_`”。

以下都是可以接受的文件名。

*   `my_useful_class.cc`
*   `my-useful-class.cc`
*   `myusefulclass.cc`
*   `myusefulclass_test.cc // _unittest and _regtest are deprecated.`

C++ 源文件应使用 `.cc` 扩展名，头文件应使用 `.h` 扩展名。需要以文本形式在特定位置被包含的文件应以 `.inc` 结尾（另见[头文件应自包含](#Self_contained_Headers)一节）。

不要使用 `/usr/include` 中已有的文件名，例如 `db.h`。

一般来说，文件名要尽量具体。例如用 `http_server_logs.h` 代替 `logs.h`。一种很常见的做法是使用一对文件，如 `foo_bar.h` 和 `foo_bar.cc`，定义名为 `FooBar` 的类。

<a id="Type_Names"></a>

### 类型名

类型名以大写字母开头，每个单词首字母大写，不用下划线，例如 `MyExcitingClass`、`MyExcitingEnum`。

所有类型都遵循相同的命名约定，包括类、结构体、类型别名、枚举和类型模板参数。类型名应以大写字母开头，每个单词首字母大写，不用下划线。示例如下。

<div class='goodcode'></div>

```cpp
// classes and structs
class UrlTable { ...
class UrlTableTester { ...
struct UrlTableProperties { ...

// typedefs
typedef hash_map<UrlTableProperties*, std::string> PropertiesMap;

// using aliases
using PropertiesMap = hash_map<UrlTableProperties*, std::string>;

// enums
enum class UrlTableError { ...
```

<a id="Concept_Names"></a>

### 概念名

概念名遵循与[类型名](#Type_Names)相同的规则。

<a id="Variable_Names"></a>

### 变量名

变量（包括函数参数）和数据成员采用 `snake_case` 命名（全部小写，单词间用下划线分隔）。类的数据成员还要加一个尾随下划线，结构体成员则不用。例如 `a_local_variable`、`a_struct_data_member`、`a_class_data_member_`。

#### 普通变量名

示例如下。

<div class='goodcode'></div>

```cpp
std::string table_name;  // OK - snake_case.
```

<div class='badcode'></div>

```cpp
std::string tableName;   // Bad - mixed case.
```

#### 类的数据成员

类的数据成员无论是否为静态，都采用普通非成员变量的命名方式，但末尾要加下划线。例外是类的静态常量成员，它们应遵守[常量命名](#Constant_Names)规则。

<div class='goodcode'></div>

```cpp
class TableInfo {
 public:
  ...
  static const int kTableVersion = 3;  // OK - constant naming.
  ...

 private:
  std::string table_name_;             // OK - underscore at end.
  static Pool<TableInfo>* absl_nullable pool_;       // OK.
};
```

#### 结构体的数据成员

结构体的数据成员无论是否为静态，都按普通非成员变量的方式命名，无须像类的数据成员那样在末尾加下划线。

<div class='goodcode'></div>

```cpp
struct UrlTableProperties {
  std::string name;
  int num_entries;
  static Pool<UrlTableProperties>* absl_nullable pool;
};
```

关于何时使用结构体或类，参见[结构体与类](#Structs_vs._Classes)。

<a id="Constant_Names"></a>

### 常量名

声明为 `constexpr` 或 `const`，且在程序运行期间值始终不变的变量，名称以“k”开头，后接大小写混合的单词。极少数无法用大写字母区分单词的情况可以用下划线分隔。示例如下。

<div class='goodcode'></div>

```cpp
const int kDaysInAWeek = 7;
const int kAndroid8_0_0 = 24;  // Android 8.0.0
```

所有具有[静态存储期](http://en.cppreference.com/w/cpp/language/storage_duration#Storage_duration)的这类变量都应这样命名，包括类的静态常量数据成员，以及在不同模板实例中可能取不同值的模板内变量。示例如下。

<div class='goodcode'></div>

```cpp
template <int kMaxAttempts>
class ExponentialBackoff final {
  static constexpr std::string_view kLogTag = "exponential backoff";
  ...
};
```

对于其他存储类别的变量（如自动变量），这项约定是可选的。不采用时遵循普通变量命名规则。

示例如下。

<div class='goodcode'></div>

```cpp
void ComputeFoo(std::string_view suffix) {
  // Either of these is acceptable.
  const std::string_view kPrefix = "prefix";
  const std::string_view prefix = "prefix";
  ...
}
```

<div class='badcode'></div>

```cpp
void ComputeFoo(std::string_view suffix) {
  // Bad - different invocations of ComputeFoo give kCombined different values.
  const std::string kCombined = absl::StrCat(kPrefix, suffix);
  ...
}
```

<a id="Function_Names"></a>

### 函数名

函数通常采用 [PascalCase](https://en.wiktionary.org/wiki/Pascal_case) 命名，即以大写字母开头，每个单词的首字母都大写。

<div class='goodcode'></div>

```cpp
AddTableEntry()
DeleteUrl()
OpenFileOrDie()
```

类和命名空间作用域中作为 API 的一部分公开、且设计成看起来像函数的常量也遵循此规则。它们实际是对象而非函数，这只是无关紧要的实现细节。

访问器和修改器（get 和 set 函数）可以像变量一样采用 `snake_case` 命名。它们往往对应实际的成员变量，但这并非必需。例如 `int count()` 和 `void set_count(int count)`。

<a id="Namespace_Names"></a>

### 命名空间名

命名空间采用 `snake_case` 命名（全部小写，单词间用下划线分隔）。

为命名空间[选择名称](#General_Naming_Rules)时，请注意在头文件中从该命名空间外使用名称时，必须写出完全限定名，因为[通常禁止使用不带限定的别名](#Aliases)。

顶层命名空间必须全局唯一且易于辨认，因此每个顶层命名空间应归单个项目或团队所有，并根据项目或团队的名称命名。通常，命名空间中的所有代码都应放在一个或多个与命名空间同名的目录下。

嵌套命名空间应避开知名顶层命名空间的名称，尤其是 `std` 和 `absl`。在 C++ 中，嵌套命名空间无法避免与其他命名空间中的名称发生冲突（见 [TotW #130](https://abseil.io/tips/130)）。

<a id="Enumerator_Names"></a>

### 枚举项名

无论是有作用域还是无作用域的枚举，枚举项都应按[常量](#Constant_Names)而非[宏](#Macro_Names)的规则命名。也就是说，使用 `kEnumName`，不用 `ENUM_NAME`。

<div class='goodcode'></div>

```cpp
enum class UrlTableError {
  kOk = 0,
  kOutOfMemory,
  kMalformedInput,
};
```

<div class='badcode'></div>

```cpp
enum class AlternateUrlTableError {
  OK = 0,
  OUT_OF_MEMORY = 1,
  MALFORMED_INPUT = 2,
};
```

2009 年 1 月之前，枚举值按[宏](#Macro_Names)的风格命名，导致枚举值与宏发生名称冲突。因此我们改为推荐常量风格的命名。新代码应使用常量风格命名。

<a id="Template_Parameter_Names"></a>

### 模板参数名

模板参数应遵循所属类别的命名风格。类型模板参数按[类型](#Type_Names)命名，非类型模板参数按[变量](#Variable_Names)或[常量](#Constant_Names)命名。

<a id="Macro_Names"></a>

### 宏名

你不会真打算[定义宏](#Preprocessor_Macros)吧？如果非用不可，宏名就该像 `MY_MACRO_THAT_SCARES_SMALL_CHILDREN_AND_ADULTS_ALIKE` 这样。

请参阅[关于宏的说明](#Preprocessor_Macros)。一般来说，*不应*使用宏。如果确实不可或缺，宏名应全部使用大写字母和下划线，并加上项目专有的前缀。

<div class='neutralcode'></div>

```cpp
#define MYPROJECT_ROUND(x) ...
```

<a id="Naming_Aliases"></a>

### 别名

[别名](#Aliases)遵循与其他新名称相同的命名原则，依据的是定义别名处的上下文，无须遵循原名所在位置的命名方式。

<a id="Exceptions_to_Naming_Rules"></a>

### 命名规则的例外

如果要命名的对象与现有的 C 或 C++ 实体（或通过互操作机制使用的 Rust 实体）类似，可以沿用已有的命名约定。

`bigopen()`
:   函数名，沿用 `open()` 的形式

`uint`
:   `typedef`

`bigpos`
:   `struct` 或 `class`，沿用 `pos` 的形式

`sparse_hash_map`
:   类似 STL 的实体，遵循 STL 命名约定

`LONGLONG_MAX`
:   常量，如 `INT_MAX`

<a id="Comments"></a>

## 注释

注释对于保持代码可读性至关重要。以下规则说明应该为哪些内容写注释，以及写在哪里。不过请记住，虽然注释非常重要，最好的代码本身就能说明其含义。为类型和变量取合理的名称，远胜过使用晦涩的名称再用注释解释。

写注释时，请为下一位需要理解代码的贡献者着想。多为对方考虑一些，下一位很可能就是你自己！

<a id="Comment_Style"></a>

### 注释风格

可以用 `//` 或 `/* */` 语法，只要保持一致即可。

两种语法都可以，但 `//` *远为*常见。注释的写法以及在什么地方使用哪种风格，都要保持一致。

<a id="File_Comments"></a>

### 文件注释

每个文件都以标准许可证声明开头。

如果源文件（如 `.h` 文件）声明了多个面向使用者的抽象（常用函数、相关的类等），请用注释整体说明这些抽象。细节要足以让今后的作者知道哪些内容不适合放在这里。不过，各抽象的详细文档应随相应的抽象放置，不要写在文件级注释中。

例如，如果已为 `frobber.h` 编写文件注释，`frobber.cc` 和 `frobber_test.cc` 就无须再写。反过来，如果在 `registered_objects.cc` 中编写了一组类，却没有对应的头文件，就必须在 `registered_objects.cc` 中编写文件注释。

#### 法律声明和作者署名

每个文件都应包含标准许可证声明。根据项目使用的许可证（如 Apache 2.0、BSD、LGPL、GPL）选择相应的标准文本。

对带有作者署名的文件作出重大修改时，可以考虑删除署名行。新文件通常不应包含版权声明或作者署名。

<a id="Class_Comments"></a>

### 结构体和类的注释

每个用途并非一目了然的类或结构体声明，都应附有注释说明它的用途和用法。

<div class='goodcode'></div>

```cpp
// Iterates over the contents of a GargantuanTable.
// Example:
//    std::unique_ptr<GargantuanTableIterator> iter = table->NewIterator();
//    for (iter->Seek("foo"); !iter->done(); iter->Next()) {
//      process(iter->key(), iter->value());
//    }
class GargantuanTableIterator {
  ...
};
```

<a id="Class_Comments_Details"></a>

#### 类注释

类注释应提供足够的信息，让读者知道如何使用这个类、何时使用，以及正确使用时需要留意的其他事项。如果类对同步机制有任何假设，请在文档中说明。如果多个线程可以访问同一个实例，尤其要仔细说明多线程使用时的规则和不变量。

类注释往往适合放一小段示例代码，集中展示类的一种简单用法。

如果接口与实现充分分离（例如分在 `.h` 和 `.cc` 文件中），介绍类用法的注释应与接口定义放在一起，说明类如何运作和实现的注释应与类的方法实现放在一起。

<a id="Function_Comments"></a>

### 函数注释

声明处的注释说明函数的用法（用法并非显而易见时），定义处的注释说明函数如何运作。

#### 函数声明

几乎每个函数声明的正上方都应有注释，说明函数做什么和怎样使用。只有当函数简单明了时才可省略（例如读取类中含义明显的属性的简单访问器）。私有方法和在 `.cc` 文件中声明的函数也不例外。英文函数注释应以 *This function* 为省略的主语，以动词短语开头，例如写“Opens the file”，而非“Open the file”。通常这些注释不描述函数如何完成任务，这应留给函数定义处的注释。

函数声明处的注释应提及以下内容。

*   输入和输出是什么。如果用反引号（如 \`backticks\`）括起函数参数名，代码索引工具可能会更好地展示文档。
*   对于类成员函数，说明调用结束后对象是否仍保留引用或指针实参。构造函数的指针或引用实参经常会被保留。
*   对每个指针参数，说明是否允许为空。
*   对每个可空指针参数，说明如何处理空指针输入。
*   对每个输出参数或输入输出参数，说明如何处理参数原有的状态（例如追加还是覆盖）。
*   函数的使用方式是否会影响性能。

示例如下。

<div class='goodcode'></div>

```cpp
// Returns an iterator for this table, positioned at the first entry
// lexically greater than or equal to `start_word`. If there is no
// such entry, returns a null pointer. The client must not use the
// iterator after the underlying GargantuanTable has been destroyed.
//
// This method is equivalent to:
//    std::unique_ptr<Iterator> iter = table->NewIterator();
//    iter->Seek(start_word);
//    return iter;
std::unique_ptr<Iterator> GetIterator(std::string_view start_word) const;
```

不过，不要无谓地啰嗦，也不要陈述显而易见的事实。

为重写函数写文档时，重点说明本次重写的特有行为，避免重复被重写函数的注释。很多时候，重写并不需要额外说明，因此无须写注释。

为构造函数和析构函数写注释时，请记住读者知道它们的用途，因此只写“销毁此对象”之类的注释没有帮助。要说明构造函数如何处理参数（例如是否取得指针所有权），以及析构函数执行哪些清理工作。如果这些行为很简单，就省略注释。析构函数前没有注释是很常见的。

#### 函数定义

如果函数完成任务的方式有难懂之处，就应在定义处加注释解释。例如，可以介绍所用的编程技巧、概述执行步骤，或解释为何选择这种实现方式而没有采用另一种可行方案。比如，可以说明为什么函数的前半段必须获取锁，而后半段不需要。

注意，*不要*简单重复 `.h` 文件或其他位置的函数声明处已有的注释。可以简要重述函数做什么，但注释的重点应放在它如何实现。

<a id="Variable_Comments"></a>

### 变量注释

一般来说，变量名本身应有足够的描述性，让人能大致了解其用途。某些情况下还需要补充注释。

#### 类的数据成员

每个类数据成员（也称实例变量或成员变量）的用途都必须清楚。如果类型和名称没有清楚表达某些不变量（特殊值、成员间的关系、生命周期要求），就必须用注释说明。如果类型和名称已经足够清楚（如 `int num_events_;`），就无须注释。

特别是当 nullptr 或 -1 等哨兵值的存在及含义并不明显时，请添加注释说明。示例如下。

<div class='goodcode'></div>

```cpp
private:
 // Used to bounds-check table accesses. -1 means
 // that we don't yet know how many entries the table has.
 int num_total_entries_;
```

#### 全局变量

所有全局变量都应有注释，说明它是什么、用来做什么，以及为什么必须是全局变量（如果原因不明显）。示例如下。

<div class='goodcode'></div>

```cpp
// The total number of test cases that we run through in this regression test.
const int kNumTestCases = 6;
```

<a id="Implementation_Comments"></a>

### 实现注释

在实现中，应为棘手、不明显、值得关注或重要的代码添加注释。

#### 解释性注释

在棘手或复杂的代码块之前应加注释。

<a id="Function_Argument_Comments"></a>

#### 函数实参注释

如果某个函数实参的含义不明显，可以考虑以下补救办法。

*   如果实参是字面常量，并且多处函数调用使用了同一个常量，暗含这些值必须相同的假设，就应使用具名常量来明确表达并确保满足这一约束。
*   考虑修改函数签名，将 `bool` 参数替换为 `enum` 参数，让实参值本身就能说明含义。
*   对于有多个配置选项的函数，考虑定义一个类或结构体来容纳所有选项，再传入它的实例。这样有几个好处。调用处按名称引用选项，含义清晰。函数参数数量也会减少，调用更易读写。额外的好处是，新增选项时无须修改调用处。
*   用具名变量替换庞大或复杂的嵌套表达式。
*   最后才考虑在调用处用注释说明实参含义。

请看以下示例。

<div class='badcode'></div>

```cpp
// What are these arguments?
const DecimalNumber product = CalculateProduct(values, 7, false, nullptr);
```

再对比以下写法。

<div class='goodcode'></div>

```cpp
ProductOptions options;
options.set_precision_decimals(7);
options.set_use_cache(ProductOptions::kDontUseCache);
const DecimalNumber product =
    CalculateProduct(values, options, /*completion_callback=*/nullptr);
```

<a id="Implementation_Comment_Donts"></a>

#### 应避免的做法

不要陈述显而易见的事实。尤其不要逐字描述代码做了什么，除非连精通 C++ 的读者也很难看出其行为。应当从更高层面解释代码*为什么*这样做，或让代码自身就能说明意图。

比较以下写法。

<div class='badcode'></div>

```cpp
// Find the element in the vector.  <-- Bad: obvious!
if (std::find(v.begin(), v.end(), element) != v.end()) {
  Process(element);
}
```

再看这一种。

<div class='goodcode'></div>

```cpp
// Process "element" unless it was already processed.
if (std::find(v.begin(), v.end(), element) != v.end()) {
  Process(element);
}
```

能自我说明的代码无须注释。上例中的注释用在这里就显得多余了。

<div class='goodcode'></div>

```cpp
if (!IsAlreadyProcessed(element)) {
  Process(element);
}
```

<a id="Punctuation_Spelling_and_Grammar"></a>

### 标点、拼写和语法 []() {#Punctuation,_Spelling_and_Grammar}

注意标点、拼写和语法。写得好的注释读起来更轻松。

注释应像叙述性文字一样易读，大小写和标点都要恰当。很多时候，完整的句子比句子片段更易读。较短的注释，例如代码行末的注释，有时可以不那么正式，但风格要一致。

审查者指出你在该用分号的地方用了逗号，可能会令人沮丧，但让源码保持高度清晰易读非常重要。正确的标点、拼写和语法有助于实现这一目标。

<a id="TODO_Comments"></a>

### TODO 注释

对于临时代码、短期解决方案或够用但不完善的代码，使用 `TODO` 注释。

`TODO` 注释应包含全大写的字符串 `TODO`，后接缺陷编号、姓名、电子邮件地址或其他标识，用来指出最了解该 `TODO` 所述问题的人或最相关的问题记录。主要目的是统一 `TODO` 的格式，便于搜索，让人知道需要更多细节时可以去哪里了解。`TODO` 并不代表被提及的人承诺会修复问题。因此，如果你创建的 `TODO` 带有姓名，几乎总应写自己的名字。

<div class='goodcode'></div>

```cpp
// TODO(bug 12345): remove the "Last visitors" feature.
// TODO(example.com/my-design-doc): Manually fix up this code the next time it's touched.
// TODO(user@example.com): Use a "*" here for concatenation operator.
// TODO(username): change this to use relations.
```

如果 `TODO` 的内容是“将来某时做某事”，务必写明具体日期（“在 2005 年 11 月前修复”）或具体事件（“当所有客户端都能处理 XML 响应时，移除这段代码。”）。

<a id="Formatting"></a>

## 格式

编码风格和排版大多是人为约定，但如果大家使用同一种风格，项目就容易理解得多。每个人未必认同格式规则的每个细节，有些规则也可能需要时间适应。不过，项目的所有贡献者都遵守风格规则很重要，这样大家才能轻松阅读并理解彼此的代码。

使用 `clang-format` 按 Google 风格排版的代码即使与这些规则略有出入，也可以接受。

为帮助你正确设置代码格式，我们提供了 [Emacs 配置文件](https://raw.githubusercontent.com/google/styleguide/gh-pages/google-c-style.el)。

<a id="Line_Length"></a>

### 行长

代码中每行文本最多 80 个字符。

我们知道这条规则有争议，但已有大量代码遵守它，而且我们认为保持一致很重要。

##### 优点

支持这条规则的人认为，强迫他们调整窗口大小很不礼貌，而且根本无须更长的行。有些人习惯并排打开多个代码窗口，无论如何都没有空间加宽窗口。人们在布置工作环境时会预先假设窗口的最大宽度，而 80 列一直是传统标准。为什么要改？

##### 缺点

主张改变的人认为，较宽的行可以让代码更易读。坚持 80 列的限制是沿袭 20 世纪 60 年代大型机时代的旧习，现代设备的宽屏可以轻松显示更长的行。

##### 结论

上限为 80 个字符。

以下情况允许一行超过 80 个字符。

*   注释行若拆分就会影响可读性、剪切粘贴的便利性或自动链接。例如，行中含有超过 80 个字符的命令示例或完整 URL。
*   难以在 80 列处折行的字符串字面量。原因可能是其中包含 URI 等对语义至关重要的片段，嵌入了其他语言，或是像帮助信息那样换行符有意义的多行字面量。此时拆分字面量会影响阅读、搜索、点击链接等。除测试代码外，这类字面量应放在文件靠近顶部的命名空间作用域中。如果 Clang-Format 等工具无法识别不可拆分的内容，必要时请在该段内容前后加上[禁用工具的指令](https://clang.llvm.org/docs/ClangFormatStyleOptions.html#disabling-formatting-on-a-piece-of-code)。

    （需要在这些字面量的易用性和可搜索性与周围代码的可读性之间取得平衡。）

*   include 语句。

*   [头文件保护宏。](#The__define_Guard)

*   using 声明。

*   使用 `clang-format` 按 Google 风格排版后超过 80 个字符的行。

<a id="Non-ASCII_Characters"></a>

### 非 ASCII 字符

应尽量少用非 ASCII 字符，使用时必须采用 UTF-8 编码。

不应把面向用户的文字硬编码在源码中，英文也不例外，因此很少需要使用非 ASCII 字符。不过，有些情况下可以在代码中包含这类文字。例如，如果代码要解析国外来源的数据文件，可以把这些文件中用作分隔符的非 ASCII 字符串硬编码进去。更常见的是，单元测试代码无须本地化，可能包含非 ASCII 字符串。这些情况下应使用 UTF-8，因为大多数能处理 ASCII 之外字符的工具都能识别这种编码。

也可以使用十六进制编码，如果能提高可读性还鼓励这样做。例如，`"\xEF\xBB\xBF"` 或更简洁的 `"\uFEFF"` 表示 Unicode 零宽不换行空格。直接以 UTF-8 写入源码时，这个字符是看不见的。

尽可能避免使用 `u8` 前缀。从 C++20 起，其语义与 C++17 有显著差异，产生的是 `char8_t` 数组而非 `char` 数组，到 C++23 还会再次变化。

不应使用 `char16_t` 和 `char32_t` 字符类型，因为它们用于非 UTF-8 文本。出于类似的原因，也不应使用 `wchar_t`（除非编写与 Windows API 交互的代码，该 API 大量使用 `wchar_t`）。

<a id="Spaces_vs._Tabs"></a>

### 空格与制表符

只使用空格，每次缩进 2 个空格。

我们用空格缩进。不要在代码中使用制表符。请将编辑器设为按下 Tab 键时插入空格。

<a id="Function_Declarations_and_Definitions"></a>

### 函数声明和定义

返回类型与函数名放在同一行，放得下时参数也放在这一行。如果一行放不下参数列表，请按[函数调用](#Function_Calls)中实参的折行方式处理。

函数写法如下。

<div class='goodcode'></div>

```cpp
ReturnType ClassName::FunctionName(Type par_name1, Type par_name2) {
  DoSomething();
  ...
}
```

如果一行放不下全部内容，可以这样写。

<div class='goodcode'></div>

```cpp
ReturnType ClassName::ReallyLongFunctionName(Type par_name1, Type par_name2,
                                             Type par_name3) {
  DoSomething();
  ...
}
```

如果连第一个参数也放不下，可以这样写。

<div class='goodcode'></div>

```cpp
ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
    Type par_name1,  // 4 space indent
    Type par_name2,
    Type par_name3) {
  DoSomething();  // 2 space indent
  ...
}
```

有几点需要注意。

*   选择恰当的参数名。
*   只有在函数定义中未使用某个参数时，才可省略该参数的名称。
*   如果返回类型和函数名无法放在同一行，就在两者之间换行。
*   如果在函数声明或定义的返回类型后换行，下一行不要缩进。
*   左圆括号总是与函数名放在同一行。
*   函数名与左圆括号之间绝不加空格。
*   圆括号与参数之间绝不加空格。
*   左花括号总是放在函数声明最后一行的行末，不要放到下一行开头。
*   右花括号要么在最后一行单独占一行，要么与左花括号放在同一行。
*   右圆括号和左花括号之间应有一个空格。
*   尽量对齐所有参数。
*   默认缩进 2 个空格。
*   折行后的参数缩进 4 个空格。

如果从上下文中很容易看出未使用的参数是什么，可以省略参数名。

<div class='goodcode'></div>

```cpp
class Foo {
 public:
  Foo(const Foo&) = delete;
  Foo& operator=(const Foo&) = delete;
};
```

对于含义可能不明显的未使用参数，应在函数定义中把变量名注释掉。

<div class='goodcode'></div>

```cpp
class Shape {
 public:
  virtual void Rotate(double radians) = 0;
};

class Circle : public Shape {
 public:
  void Rotate(double radians) override;
};

void Circle::Rotate(double /*radians*/) {}
```

<div class='badcode'></div>

```cpp
// Bad - if someone wants to implement later, it's not clear what the
// variable means.
void Circle::Rotate(double) {}
```

属性以及展开成属性的宏放在函数声明或定义的最开头，位于返回类型之前。

<div class='goodcode'></div>

```cpp
  ABSL_ATTRIBUTE_NOINLINE void ExpensiveFunction();
  [[nodiscard]] bool IsOk();
```

<a id="Formatting_Lambda_Expressions"></a>

### lambda 表达式

参数和函数体的格式与其他函数相同，捕获列表的格式与其他逗号分隔的列表相同。

按引用捕获时，取地址符号（`&`）与变量名之间不要留空格。

<div class='goodcode'></div>

```cpp
int x = 0;
auto x_plus_n = [&x](int n) -> int { return x + n; };
```

短小的 lambda 可以直接作为实参写在函数调用中。

<div class='goodcode'></div>

```cpp
absl::flat_hash_set<int> to_remove = {7, 8, 9};
std::vector<int> digits = {3, 9, 1, 8, 4, 7, 1};
digits.erase(std::remove_if(digits.begin(), digits.end(), [&to_remove](int i) {
               return to_remove.contains(i);
             }),
             digits.end());
```

<a id="Floating_Literals"></a>

### 浮点字面量

浮点字面量应始终带有小数点，并在小数点两侧都写上数字，即使采用指数表示法也如此。所有浮点字面量都采用这种熟悉的形式，有助于避免把它们误认成整数字面量，或把指数表示法中的 `E`/`e` 误认成十六进制数字，从而提高可读性。可以用整数字面量初始化浮点变量（前提是变量类型能精确表示该整数），但要注意，以指数形式表示的数字绝不属于整数字面量。

<div class='badcode'></div>

```cpp
float f = 1.f;
long double ld = -.5L;
double d = 1248e6;
```

<div class='goodcode'></div>

```cpp
float f = 1.0f;
float f2 = 1.0;  // Also OK
float f3 = 1;    // Also OK
long double ld = -0.5L;
double d = 1248.0e6;
```

<a id="Function_Calls"></a>

### 函数调用

可以把整个调用写在一行，把折行的实参对齐到左圆括号之后，或另起一行、缩进 4 个空格开始写实参，并在后续行保持 4 个空格的缩进。没有其他考虑时，使用尽量少的行，合适时一行放多个实参。

函数调用格式如下。

<div class='goodcode'></div>

```cpp
bool result = DoSomething(argument1, argument2, argument3);
```

如果一行放不下所有实参，就分成多行，后续各行与第一个实参对齐。不要在左圆括号之后或右圆括号之前加空格。

<div class='goodcode'></div>

```cpp
bool result = DoSomething(averyveryveryverylongargument1,
                          argument2, argument3);
```

也可以把所有实参都放到后续行，缩进 4 个空格。

<div class='goodcode'></div>

```cpp
if (...) {
  ...
  ...
  if (...) {
    bool result = DoSomething(
        argument1, argument2,  // 4 space indent
        argument3, argument4);
    ...
  }
```

除非有具体的可读性问题，否则一行放多个实参，减少调用函数所需的行数。有些人觉得严格地一行写一个实参更易读，也方便编辑。不过我们优先考虑读者的体验，其次才是编辑实参是否方便，而且下面的方法能更好地解决大多数可读性问题。

如果某些实参的表达式复杂或难懂，一行放多个实参会降低可读性，可以尝试创建名称具有描述性的变量来保存这些实参。

<div class='goodcode'></div>

```cpp
int my_heuristic = scores[x] * y + bases[x];
bool result = DoSomething(my_heuristic, x, y, z);
```

或者让难懂的实参单独占一行，并加上解释性注释。

<div class='goodcode'></div>

```cpp
bool result = DoSomething(scores[x] * y + bases[x],  // Score heuristic.
                          x, y, z);
```

如果仍有某个实参单独占一行时明显更易读，那就让它单独占一行。应针对能够改善可读性的具体实参作决定，不要一概而论。

有时，实参之间形成的结构对可读性很重要。这种情况下，尽管按该结构排列实参。

<div class='goodcode'></div>

```cpp
// Transform the widget by a 3x3 matrix.
my_widget.Transform(x1, x2, x3,
                    y1, y2, y3,
                    z1, z2, z3);
```

<a id="Braced_Initializer_List_Format"></a>

### 花括号初始化列表的格式

花括号初始化列表的格式与同一位置上的函数调用完全相同。

如果花括号列表紧跟在名称（如类型名或变量名）之后，就把 `{}` 当作以该名称调用函数时的圆括号来排版。如果没有名称，就假定名称长度为零。

<div class='goodcode'></div>

```cpp
// Examples of braced init list on a single line.
return {foo, bar};
functioncall({foo, bar});
std::pair<int, int> p{foo, bar};

// When you have to wrap.
SomeFunction(
    {"assume a zero-length name before {"},
    some_other_function_parameter);
SomeType variable{
    some, other, values,
    {"assume a zero-length name before {"},
    SomeOtherType{
        "Very long string requiring the surrounding breaks.",
        some, other, values},
    SomeOtherType{"Slightly shorter string",
                  some, other, values}};
SomeType variable{
    "This is too long to fit all in one line"};
MyType m = {  // Here, you could also break before {.
    superlongvariablename1,
    superlongvariablename2,
    {short, interior, list},
    {interiorwrappinglist,
     interiorwrappinglist2}};
```

<a id="Formatting_Looping_Branching"></a>

### 循环和分支语句 []() {#Conditionals}

从整体上看，循环或分支语句有以下几个**组成部分**。

*   一个或多个**语句关键字**（如 `if`、`else`、`switch`、`while`、`do` 或 `for`）。
*   一个位于圆括号内的**条件或迭代说明符**。
*   一条或多条**受控语句**，或受控语句块。

编写这些语句时遵循以下规则。

*   语句的各组成部分用一个空格隔开，不要换行。
*   在条件或迭代说明符内部，每个分号与下一个记号之间留一个空格（或换行），除非下一个记号是右圆括号或另一个分号。
*   在条件或迭代说明符内部，不要在左圆括号之后或右圆括号之前加空格。
*   所有受控语句都放在块中（即使用花括号）。
*   在受控块中，左花括号后和右花括号前都要立即换行。

<div class='goodcode'></div>

```cpp
if (condition) {                   // Good - no spaces inside parentheses, space before brace.
  DoOneThing();                    // Good - two-space indent.
  DoAnotherThing();
} else if (int a = f(); a != 3) {  // Good - closing brace on new line, else on same line.
  DoAThirdThing(a);
} else {
  DoNothing();
}

// Good - the same rules apply to loops.
while (condition) {
  RepeatAThing();
}

// Good - the same rules apply to loops.
do {
  RepeatAThing();
} while (condition);

// Good - the same rules apply to loops.
for (int i = 0; i < 10; ++i) {
  RepeatAThing();
}
```

<div class='badcode'></div>

```cpp
if(condition) {}                   // Bad - space missing after `if`.
else if ( condition ) {}           // Bad - space between the parentheses and the condition.
else if (condition){}              // Bad - space missing before `{`.
else if(condition){}               // Bad - multiple spaces missing.

for (int a = f();a == 10) {}       // Bad - space missing after the semicolon.

// Bad - `if ... else` statement does not have braces everywhere.
if (condition)
  foo;
else {
  bar;
}

// Bad - `if` statement too long to omit braces.
if (condition)
  // Comment
  DoSomething();

// Bad - `if` statement too long to omit braces.
if (condition1 &&
    condition2)
  DoSomething();
```

由于历史原因，我们允许但不鼓励下面这种例外。如果省略受控语句的花括号或花括号内的换行后，整条语句能放在一行（此时右圆括号与受控语句之间有一个空格）或两行（此时在右圆括号后换行且没有花括号），就可以这样省略。

<div class='neutralcode'></div>

```cpp
// OK - each case fits on one line.
if (x == kFoo) { return new Foo(); }
while (TrySomething()) {}

// OK - braces are optional in this case.
if (x == kFoo) return new Foo();

// OK - condition fits on one line, body fits on another.
if (x == kBar)
  Bar(arg1, arg2, arg3);
```

这个例外不适用于 `if ... else` 或 `do ... while` 等含多个关键字的语句。

<div class='badcode'></div>

```cpp
// Bad - `if ... else` statement is missing braces.
if (x) DoThis();
else DoThat();

// Bad - `do ... while` statement is missing braces.
do DoThis();
while (x);
```

只在语句简短时使用这种风格。要考虑到，如果条件或受控语句比较复杂，加上花括号可能使循环和分支语句更易读。有些项目要求始终使用花括号。

`case` 块位于 `switch` 语句中时，可以根据个人偏好决定是否加花括号。若使用花括号，请按下例放置。

<div class='goodcode'></div>

```cpp
switch (var) {
  case 0: {  // 2 space indent
    Foo();   // 4 space indent
    break;
  }
  default: {
    Bar();
  }
}
```

空循环体应使用一对空花括号，或使用不带花括号的 `continue`，不要只写一个分号。空花括号仍须遵守一般换行规则，也适用上述历史例外。

<div class='goodcode'></div>

```cpp
while (condition) {  // Good - `{}` indicates no logic.
}                    // A linebreak is usually required.

while (condition) {}  // But OK if it fits on one line.

while (condition) {
  // Comments are okay, too
}

while (condition) continue;  // Good - `continue` indicates no logic.
```

<div class='badcode'></div>

```cpp
while (condition);  // Bad - looks like part of `do-while` loop.
```

<a id="Pointer_and_Reference_Expressions"></a>

### 指针与引用的表达式和类型

点号和箭头两侧不留空格。指针运算符后不留空格。

以下是指针和引用表达式的正确排版示例。

<div class='goodcode'></div>

```cpp
x = *p;
p = &x;
x = r.y;
x = r->y;
```

注意以下几点。

*   访问成员时，点号或箭头两侧都没有空格。
*   指针运算符 `*` 和 `&` 之后不加空格。

写出指针或引用类型时（如变量声明或定义、实参、返回类型、模板参数等），星号或与号前不得加空格。用一个空格分隔类型和所声明的名称（若有）。

<div class='goodcode'></div>

```cpp
// These are fine.
char* c;
const std::string& str;
int* GetPointer();
std::vector<char*>  // Note no space between '*' and '>'
```

允许在一条声明中声明多个变量，虽然这不常见。但只要有一个变量带指针或引用修饰符，就禁止这样做，因为这类声明很容易读错。

<div class='neutralcode'></div>

```cpp
// Fine if helpful for readability.
int x, y;
```

<div class='badcode'></div>

```cpp
int x, *y;  // Disallowed - no & or * in multiple declaration
int *x, *y;  // Disallowed - no & or * in multiple declaration
int *x;  // Disallowed - & or * must be left of the space
char * c;  // Bad - spaces on both sides of *
const std::string & str;  // Bad - spaces on both sides of &
```

<a id="Boolean_Expressions"></a>

### 布尔表达式

如果布尔表达式超过[标准行长](#Line_Length)，请保持折行方式一致。

在这个示例中，逻辑与运算符一律放在行末。

<div class='goodcode'></div>

```cpp
if (this_one_thing > this_other_thing &&
    a_third_thing == a_fourth_thing &&
    yet_another && last_one) {
  ...
}
```

注意，上例折行时，两个逻辑与运算符 `&&` 都在行末。这在 Google 代码中更为常见，不过也允许把所有运算符都放在下一行的开头。可以酌情添加圆括号，使用得当时能大大提高可读性，但不要滥用。还要注意，始终使用 `&&` 和 `~` 这样的符号运算符，不用 `and` 和 `compl` 这样的单词运算符。

<a id="Return_Values"></a>

### 返回值

无须给 `return` 表达式加多余的圆括号。

只有在 `return expr;` 中的表达式换到 `x = expr;` 中也会加圆括号时，才加圆括号。

<div class='goodcode'></div>

```cpp
return result;                  // No parentheses in the simple case.
// Parentheses OK to make a complex expression more readable.
return (some_long_condition &&
        another_condition);
```

<div class='badcode'></div>

```cpp
return (value);                // You wouldn't write var = (value);
return(result);                // return is not a function!
```

<a id="Variable_and_Array_Initialization"></a>

### 变量和数组的初始化

可以选择使用 `=`、`()` 或 `{}`，以下写法都正确。

<div class='goodcode'></div>

```cpp
int x = 3;
int x(3);
int x{3};
std::string name = "Some Name";
std::string name("Some Name");
std::string name{"Some Name"};
```

使用花括号初始化列表 `{...}` 时，如果目标类型有 `std::initializer_list` 构造函数，就要小心。非空的*花括号初始化列表*会尽可能优先选择 `std::initializer_list` 构造函数。注意，空花括号 `{}` 是特例，有默认构造函数时会调用它。要强制调用不接受 `std::initializer_list` 的构造函数，请用圆括号代替花括号。

<div class='goodcode'></div>

```cpp
std::vector<int> v(100, 1);  // A vector containing 100 items: All 1s.
std::vector<int> v{100, 1};  // A vector containing 2 items: 100 and 1.
```

此外，花括号形式会阻止整数类型发生窄化转换，从而避免某些编程错误。

<div class='goodcode'></div>

```cpp
int pi(3.14);  // OK -- pi == 3.
int pi{3.14};  // Compile error: narrowing conversion.
```

<a id="Preprocessor_Directives"></a>

### 预处理指令

预处理指令开头的井号应始终放在行首。

即使预处理指令位于有缩进的代码中，也应从行首开始写。

<div class='goodcode'></div>

```cpp
// Good - directives at beginning of line
  if (lopsided_score) {
#if DISASTER_PENDING      // Correct -- Starts at beginning of line
    DropEverything();
# if NOTIFY               // OK but not required -- Spaces after #
    NotifyClient();
# endif
#endif
    BackToNormal();
  }
```

<div class='badcode'></div>

```cpp
// Bad - indented directives
  if (lopsided_score) {
    #if DISASTER_PENDING  // Wrong!  The "#if" should be at beginning of line
    DropEverything();
    #endif                // Wrong!  Do not indent "#endif"
    BackToNormal();
  }
```

<a id="Class_Format"></a>

### 类的格式

各部分按 `public`、`protected`、`private` 排列，各缩进一个空格。

类定义的基本格式如下（已省略注释，关于需要哪些注释，见[类注释](#Class_Comments)）。

<div class='goodcode'></div>

```cpp
class MyClass : public OtherClass {
 public:      // Note the 1 space indent!
  MyClass();  // Regular 2 space indent.
  explicit MyClass(int var);
  MyClass(const MyClass& other);
  MyClass& operator=(const MyClass& other);
  ~MyClass() {}

  void SomeFunction();
  void SomeFunctionThatDoesNothing() {}

  void set_some_var(int var) { some_var_ = var; }
  int some_var() const { return some_var_; }

 private:
  bool SomeInternalFunction();

  int some_var_;
  int some_other_var_;
};
```

注意以下几点。

*   在不超过 80 列的情况下，基类名称应与子类名称写在同一行。
*   `public:`、`protected:` 和 `private:` 关键字应缩进一个空格。
*   除首次出现外，这些关键字之前应有一个空行。小型类可以不遵守这条规则。
*   这些关键字之后不要留空行。
*   `public` 部分应放在最前面，接着是 `protected`，最后是 `private`。
*   各部分内部的声明排列规则见[声明顺序](#Declaration_Order)。

<a id="Constructor_Initializer_Lists"></a>

### 构造函数初始化列表

构造函数初始化列表可以写在一行，也可以分行写，后续行缩进 4 个空格。

以下都是可以接受的初始化列表格式。

<div class='goodcode'></div>

```cpp
// When everything fits on one line:
MyClass::MyClass(int var) : some_var_(var) {
  DoSomething();
}

// If the signature and initializer list are not all on one line,
// you must wrap before the colon and indent 4 spaces:
MyClass::MyClass(int var)
    : some_var_(var), some_other_var_(var + 1) {
  DoSomething();
}

// When the list spans multiple lines, put each member on its own line
// and align them:
MyClass::MyClass(int var)
    : some_var_(var),             // 4 space indent
      some_other_var_(var + 1) {  // lined up
  DoSomething();
}

// As with any other code block, the close curly can be on the same
// line as the open curly, if it fits.
MyClass::MyClass(int var)
    : some_var_(var) {}
```

<a id="Namespace_Formatting"></a>

### 命名空间的格式

命名空间中的内容不缩进。

[命名空间](#Namespaces)不会增加缩进层级。例如，请使用以下写法。

<div class='goodcode'></div>

```cpp
namespace {

void foo() {  // Correct.  No extra indentation within namespace.
  ...
}

}  // namespace
```

不要在命名空间内缩进。

<div class='badcode'></div>

```cpp
namespace {

  // Wrong!  Indented when it should not be.
  void foo() {
    ...
  }

}  // namespace
```

<a id="Horizontal_Whitespace"></a>

### 水平留白

水平留白的用法取决于位置。绝不要在行末留下多余的空白字符。

#### 一般规则

<div class='goodcode'></div>

```cpp
int i = 0;  // Two spaces before end-of-line comments.

void f(bool b) {  // Open braces should always have a space before them.
  ...
int i = 0;  // Semicolons usually have no space before them.
// Spaces inside braces for braced-init-list are optional.  If you use them,
// put them on both sides!
int x[] = { 0 };
int x[] = {0};

// Spaces around the colon in inheritance and initializer lists.
class Foo : public Bar {
 public:
  // For inline function implementations, put spaces between the braces
  // and the implementation itself.
  Foo(int b) : Bar(), baz_(b) {}  // No spaces inside empty braces.
  void Reset() { baz_ = 0; }  // Spaces separating braces from implementation.
  ...
```

添加行尾空白可能会让编辑同一文件的其他人在合并时多费工夫，删除已有的行尾空白也一样。因此，不要引入行尾空白。如果本来就要修改某一行，可以顺手删除该行的行尾空白，或另做一次专门的清理（最好在没有其他人修改该文件时）。

#### 循环和条件语句

<div class='goodcode'></div>

```cpp
if (b) {          // Space after the keyword in conditions and loops.
} else {          // Spaces around else.
}
while (test) {}   // There is usually no space inside parentheses.
switch (i) {
for (int i = 0; i < 5; ++i) {
// Loops and conditions may have spaces inside parentheses, but this
// is rare.  Be consistent.
switch ( i ) {
if ( test ) {
for ( int i = 0; i < 5; ++i ) {
// For loops always have a space after the semicolon.  They may have a space
// before the semicolon, but this is rare.
for ( ; i < 5 ; ++i) {
  ...

// Range-based for loops always have a space before and after the colon.
for (auto x : counts) {
  ...
}
switch (i) {
  case 1:         // No space before colon in a switch case.
    ...
  case 2: break;  // Use a space after a colon if there's code after it.
```

#### 运算符

<div class='goodcode'></div>

```cpp
// Assignment operators always have spaces around them.
x = 0;

// Other binary operators usually have spaces around them, but it's
// OK to remove spaces around factors.  Parentheses should have no
// internal padding.
v = w * x + y / z;
v = w*x + y/z;
v = w * (x + z);

// No spaces separating unary operators and their arguments.
x = -5;
++x;
if (x && !y)
  ...
```

#### 模板和类型转换

<div class='goodcode'></div>

```cpp
// No spaces inside the angle brackets (< and >), before
// <, or between >( in a cast
std::vector<std::string> x;
y = static_cast<char*>(x);

// No spaces between type and pointer.
std::vector<char*> x;
```

<a id="Vertical_Whitespace"></a>

### 垂直留白

少用垂直留白。不必要的空行会让人更难看清代码的整体结构。仅在有助于读者理解结构的地方使用空行。

如果缩进已经清楚地划分了代码，例如在代码块的开头和结尾，就不要再加空行。应使用空行将代码分成若干内部紧密相关的片段，就像文章分段一样。在一条语句或声明内部，通常只有为了遵守[行长限制](#Line_Length)或仅给部分内容加注释时才换行。

<a id="Exceptions_to_the_Rules"></a>

## 规则的例外

上述编码约定必须遵守。不过，和所有好的规则一样，它们有时也有例外，本节将讨论这些情况。

<a id="Existing_Non-conformant_Code"></a>

### 已有的不合规代码

处理不符合本风格指南的代码时，可以偏离这些规则。

如果要修改的代码原先按其他规范编写，为与代码中的局部惯例保持一致，可能需要偏离本指南的规则。如果不确定如何处理，请询问原作者或目前负责该代码的人。记住，*一致性*也包括局部一致性。

<a id="Windows_Code"></a>

### Windows 代码

Windows 程序员形成了自己的一套编码约定，主要源自 Windows 头文件及其他 Microsoft 代码中的惯例。我们希望任何人都能轻松理解你的代码，因此对所有平台上的 C++ 程序员都采用同一套准则。

如果你习惯了流行的 Windows 风格，可能会忘记以下几条准则，这里值得重申。

*   不要使用匈牙利命名法（例如把整型变量命名为 `iNum`）。使用 Google 的命名约定，包括为源文件使用 `.cc` 扩展名。
*   Windows 为基本类型定义了许多自己的别名，如 `DWORD`、`HANDLE` 等。调用 Windows API 函数时，完全可以而且鼓励使用这些类型。即便如此，仍应尽可能接近底层 C++ 类型。例如用 `const TCHAR*` 代替 `LPCTSTR`。
*   使用 Microsoft Visual C++ 编译时，请将编译器的警告级别设为 3 或更高，并将所有警告视为错误。
*   不要使用 `#pragma once`，请使用 Google 标准的头文件保护宏。保护宏中的路径应相对于项目树的根目录。
*   实际上，除非绝对必要，否则不要使用 `#pragma` 和 `__declspec` 等任何非标准扩展。允许使用 `__declspec(dllimport)` 和 `__declspec(dllexport)`，但必须通过 `DLLIMPORT` 和 `DLLEXPORT` 等宏来使用，以便其他人共享代码时能轻松禁用这些扩展。

不过，在 Windows 上偶尔确有几条规则需要破例。

*   通常我们[强烈不建议使用多重实现继承](#Multiple_Inheritance)，但使用 COM 和某些 ATL/WTL 类时必须这样做。可以用多重实现继承来实现 COM 或 ATL/WTL 的类和接口。
*   虽然自己的代码不应使用异常，但 ATL 和一些 STL（包括 Visual C++ 自带的 STL）广泛使用异常。使用 ATL 时，应定义 `_ATL_NO_EXCEPTIONS` 禁用异常。还应调查能否在所用的 STL 中禁用异常。如果不能，可以在编译器中启用异常。（注意，这只是为了让 STL 通过编译。仍然不应自行编写异常处理代码。）
*   预编译头文件的常见用法是在每个源文件顶部包含一个头文件，通常命名为 `StdAfx.h` 或 `precompile.h`。为便于与其他项目共享代码，避免显式包含这个文件（`precompile.cc` 中除外），改用编译器选项 `/FI` 自动包含。
*   资源头文件通常命名为 `resource.h`，只包含宏，无须遵守这些风格准则。

<!-- NB: Keep this at the end of the file. See comment at top for details.
     {% endraw %} -->
