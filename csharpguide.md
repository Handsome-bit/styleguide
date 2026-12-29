# Google C# 风格指南

本指南适用于 Google 内部开发的 C# 代码，也是 Google 默认的 C# 风格。其风格选择与 Google 的其他语言规范（如 C++ 和 Java 风格指南）一致。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 格式指南

### 命名规则

命名遵循 [Microsoft 的 C# 命名指南](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)。Microsoft 没有明确规定的地方（如私有变量和局部变量），采用 [CoreFX 的 C# 编码指南](https://github.com/dotnet/runtime/blob/HEAD/docs/coding-guidelines/coding-style.md)。

规则概述

#### 代码

*   类、方法、枚举、公共字段、公共属性和命名空间使用 `PascalCase`。
*   局部变量和参数使用 `camelCase`。
*   private、protected、internal 和 protected internal 字段及属性使用 `_camelCase`。
*   const、static、readonly 等修饰符不影响命名约定。
*   确定大小写时，凡是内部不含空格的整体都算一个“单词”，包括首字母缩略词。例如用 `MyRpc`，不用 ~~`MyRPC`~~。
*   接口名以 `I` 开头，例如 `IInterface`。

#### 文件

*   文件名和目录名使用 `PascalCase`，例如 `MyFile.cs`。
*   文件名应尽可能与文件中主要类的名称一致，例如 `MyClass.cs`。
*   一般每个文件只放一个核心类。

### 组织结构

*   修饰符按以下顺序排列。
    `public protected internal private
    new abstract virtual override sealed static readonly extern unsafe volatile
    async`。
*   命名空间的 `using` 声明放在最上方，位于所有命名空间之前。`using` 导入项按字母顺序排列，但 `System` 导入项始终放在最前面。
*   类成员的排列顺序
    *   按以下顺序对类成员分组。
        *   嵌套类、枚举、委托和事件。
        *   static、const 和 readonly 字段。
        *   字段和属性。
        *   构造函数和终结器。
        *   方法。
    *   每组内部按以下顺序排列。
        *   public
        *   internal
        *   protected internal
        *   protected
        *   private
    *   尽可能将接口实现放在一起。

### 空白规则

本节源自 [Google Java 风格指南](javaguide.md)。

*   每行最多一条语句。
*   每条语句最多赋值一次。
*   缩进 2 个空格，不使用制表符。
*   每行最多 100 列。
*   左花括号前不换行。
*   右花括号与 `else` 之间不换行。
*   即使花括号可以省略，也要写上。
*   在 `if`、`for`、`while` 等关键字和逗号后加空格。
*   左圆括号后和右圆括号前不加空格。
*   一元运算符与操作数之间不加空格。其余运算符与各操作数之间留一个空格。
*   折行规则源自 [Google C++ 风格指南](cppguide.md)，为兼容 Microsoft 的 C# 格式化工具而略作调整。
    *   通常续行缩进 4 个空格。
    *   花括号处的换行（如列表初始化器、lambda 表达式、对象初始化器等）不算续行。
    *   定义或调用函数时，如果一行放不下所有参数，应分成多行，后续各行与第一个参数对齐。如果空间不足，可以把参数放到后续行并缩进四个空格。示例见下文。

### 示例

```c#
using System;                                       // `using` goes at the top, outside the
                                                    // namespace.

namespace MyNamespace {                             // Namespaces are PascalCase.
                                                    // Indent after namespace.
  public interface IMyInterface {                   // Interfaces start with 'I'
    public int Calculate(float value, float exp);   // Methods are PascalCase
                                                    // ...and space after comma.
  }

  public enum MyEnum {                              // Enumerations are PascalCase.
    Yes,                                            // Enumerators are PascalCase.
    No,
  }

  public class MyClass {                            // Classes are PascalCase.
    public int Foo = 0;                             // Public member variables are
                                                    // PascalCase.
    public bool NoCounting = false;                 // Field initializers are encouraged.
    private class Results {
      public int NumNegativeResults = 0;
      public int NumPositiveResults = 0;
    }
    private Results _results;                       // Private member variables are
                                                    // _camelCase.
    public static int NumTimesCalled = 0;
    private const int _bar = 100;                   // const does not affect naming
                                                    // convention.
    private int[] _someTable = {                    // Container initializers use a 2
      2, 3, 4,                                      // space indent.
    }

    public MyClass() {
      _results = new Results {
        NumNegativeResults = 1,                     // Object initializers use a 2 space
        NumPositiveResults = 1,                     // indent.
      };
    }

    public int CalculateValue(int mulNumber) {      // No line break before opening brace.
      var resultValue = Foo * mulNumber;            // Local variables are camelCase.
      NumTimesCalled++;
      Foo += _bar;

      if (!NoCounting) {                            // No space after unary operator and
                                                    // space after 'if'.
        if (resultValue < 0) {                      // Braces used even when optional and
                                                    // spaces around comparison operator.
          _results.NumNegativeResults++;
        } else if (resultValue > 0) {               // No newline between brace and else.
          _results.NumPositiveResults++;
        }
      }

      return resultValue;
    }

    public void ExpressionBodies() {
      // For simple lambdas, fit on one line if possible, no brackets or braces required.
      Func<int, int> increment = x => x + 1;

      // Closing brace aligns with first character on line that includes the opening brace.
      Func<int, int, long> difference1 = (x, y) => {
        long diff = (long)x - y;
        return diff >= 0 ? diff : -diff;
      };

      // If defining after a continuation line break, indent the whole body.
      Func<int, int, long> difference2 =
          (x, y) => {
            long diff = (long)x - y;
            return diff >= 0 ? diff : -diff;
          };

      // Inline lambda arguments also follow these rules. Prefer a leading newline before
      // groups of arguments if they include lambdas.
      CallWithDelegate(
          (x, y) => {
            long diff = (long)x - y;
            return diff >= 0 ? diff : -diff;
          });
    }

    void DoNothing() {}                             // Empty blocks may be concise.

    // If possible, wrap arguments by aligning newlines with the first argument.
    void AVeryLongFunctionNameThatCausesLineWrappingProblems(int longArgumentName,
                                                             int p1, int p2) {}

    // If aligning argument lines with the first argument doesn't fit, or is difficult to
    // read, wrap all arguments on new lines with a 4 space indent.
    void AnotherLongFunctionNameThatCausesLineWrappingProblems(
        int longArgumentName, int longArgumentName2, int longArgumentName3) {}

    void CallingLongFunctionName() {
      int veryLongArgumentName = 1234;
      int shortArg = 1;
      // If possible, wrap arguments by aligning newlines with the first argument.
      AnotherLongFunctionNameThatCausesLineWrappingProblems(shortArg, shortArg,
                                                            veryLongArgumentName);
      // If aligning argument lines with the first argument doesn't fit, or is difficult to
      // read, wrap all arguments on new lines with a 4 space indent.
      AnotherLongFunctionNameThatCausesLineWrappingProblems(
          veryLongArgumentName, veryLongArgumentName, veryLongArgumentName);
    }
  }
}
```

## C# 编码指南

### 常量

*   凡是可以声明为 `const` 的变量和字段，都应声明为 `const`。
*   无法使用 `const` 时，可以考虑用 `readonly` 代替。
*   优先使用具名常量，避免魔法数字。

### 容器的选择（IEnumerable、IList 与 IReadOnlyList）

*   声明输入参数时，选择恰好满足实现需要、所提供能力最少的类型（如 `IReadOnlyCollection`）。
    *   只有在实现中最多遍历集合一次时才用 `IEnumerable`。这表示调用者可以安全地传入生成器。
*   对于输出，如果将返回容器的所有权移交给调用者，就用不暴露具体类型且能提供最多功能的接口类型。优先选择 `IList`，其次是 `List`。如果不移交所有权，则与输入一样，优先选择限制最多的类型。

### 生成器与容器

*   请结合以下因素自行判断。
    *   与直接填充容器相比，生成器代码往往更难阅读。
    *   如果按需处理结果（例如只用到部分结果），生成器可能性能更好。
    *   生成器的结果如果马上通过 `ToList()` 转换成容器，性能会低于直接填充容器。
    *   反复调用生成器会比反复遍历容器慢得多。

### 属性写法

*   对于单行只读属性，尽量使用表达式体属性（`=>`）。
*   其他情况使用传统的 `{ get; set; }` 语法。

### 表达式体语法

示例如下。

<div class='goodcode'></div>

```c#
int SomeProperty => _someProperty
```

<div class='goodcode'></div>

```c#
void SomeMethod() => throw new NotImplementedException();
```

*   在 lambda 表达式和属性中酌情使用表达式体语法。
*   定义方法时，建议只在单条语句的方法中使用表达式体，例如转发给委托或抛出异常的方法。
*   与方法和其他有作用域的代码块一样，右花括号要与左花括号所在行的第一个字符对齐。参见示例代码。

### 结构体与类

*   结构体与类有很大区别。

    *   结构体始终按值传递和返回。
    *   给返回的结构体的成员赋值不会修改原对象。例如，`transform.position.x = 10` 并不会将 transform 的 position.x 设为 10。这里的 `position` 是按值返回 `Vector3` 的属性，所以修改的只是原对象副本中的 x。

*   绝大多数情况下使用类。

*   如果某类型适合像其他值类型一样处理，可考虑使用结构体。例如，实例很小、通常寿命很短，或经常嵌入其他对象。Vector3、Quaternion 和 Bounds 都是很好的例子。

*   各团队的建议可能有所不同，例如性能要求有时会迫使团队使用结构体。

### lambda 表达式与具名方法

*   如果 lambda 表达式比较复杂（例如除声明外超过两条语句），或者在多处重复使用，通常应该改为具名方法。

### 字段初始化器

*   通常鼓励使用字段初始化器。

### 扩展方法

*   只有拿不到原类的源代码，或无法切实修改源代码时，才使用扩展方法。
*   只有当新增功能是通用的核心功能、适合直接加入原类时，才使用扩展方法。
    *   如果能拿到类的源代码，但原类的维护者不愿意加入这个方法，建议也不要用扩展方法。
*   扩展方法只应放在各处均可使用的核心库中。只能在部分代码中使用的扩展会影响可读性。
*   扩展方法总会让代码更难看懂，因此拿不准时就不要添加。

### ref 与 out

*   对只用于返回额外结果、不作为输入的参数使用 `out`。
*   在方法定义中，将 `out` 参数放在其余参数之后。
*   `ref` 应少用，仅在必须修改输入时才用。
*   不要用 `ref` 来优化结构体传参。
*   向方法传入可修改的容器时不要用 `ref`。只有需要用另一个容器实例整体替换传入的容器时，才需要 `ref`。

### LINQ

*   通常建议使用单行 LINQ 调用和命令式代码，避免过长的 LINQ 调用链。将命令式代码与复杂的 LINQ 调用链混用往往难以阅读。
*   优先使用成员扩展方法，少用 SQL 风格的 LINQ 关键字。例如优先使用 `myList.Where(x)`，其次是 `myList where x`。
*   超过一条语句时避免使用 `Container.ForEach(...)`。

### 数组与 List

*   对于公共变量、属性和返回类型，一般优先使用 `List<>`，其次才是数组（请牢记上文关于 `IList`、`IEnumerable` 和 `IReadOnlyList` 的建议）。
*   容器大小会变化时优先使用 `List<>`。
*   容器大小固定且在构造时已知时优先使用数组。
*   多维数组优先用数组类型。
*   注意以下几点。
    *   数组和 `List<>` 都是线性连续容器。
    *   类似于 C++ 中的数组与 `std::vector`，数组容量固定，而 `List<>` 可以追加元素。
    *   某些情况下数组性能更好，但通常 `List<>` 更灵活。

### 文件夹与文件位置

*   与项目保持一致。
*   尽量采用扁平结构。

### 用元组作为返回类型

*   通常优先使用具名类，少用 `Tuple<>`，尤其是返回复杂类型时。

### 字符串插值与 `String.Format()`、`String.Concat`、`operator+`

*   一般选择最易读的方式，尤其是编写日志和断言消息时。
*   连续使用 `operator+` 拼接字符串速度较慢，还会频繁分配和释放内存。
*   如果在意性能，多次拼接字符串时使用 `StringBuilder` 会更快。

### `using`

*   通常不要用 `using` 给过长的类型名起别名。遇到这种情况，往往意味着应该把 `Tuple<>` 改成类。
    *   例如，`using RecordList = List<Tuple<int, float>>` 可能更适合改成具名类。
*   注意，`using` 语句的作用域仅限当前文件，用途有限。外部用户无法使用这些类型别名。

### 对象初始化器语法

示例如下。

<div class='goodcode'></div>

```c#
var x = new SomeClass {
  Property1 = value1,
  Property2 = value2,
};
```

*   普通数据类型可以使用对象初始化器语法。
*   对于带构造函数的类或结构体，避免使用这种语法。
*   分多行书写时，缩进一级。

### 命名空间的命名

*   命名空间通常不超过两层。
*   不要强制文件和文件夹布局与命名空间一致。
*   共享库或模块代码应使用命名空间。位于依赖关系末端的应用代码（如 `unity_app`）无须使用命名空间。
*   新的顶层命名空间必须全局唯一且易于识别。

### 结构体的默认值与空返回值

*   建议返回一个表示成功与否的布尔值，并通过 `out` 参数返回结构体值。
*   如果性能无关紧要，且能显著提升代码可读性（如用一串空条件运算符代替深层嵌套的 if 语句），可以使用可空结构体。
*   注意事项

    *   可空结构体虽然方便，却会强化 Google 希望避免的“null 表示失败”的惯例。如果需求足够多，我们将研究与 `StatusOr` 等效的方案。

### 遍历时从容器中删除元素

与许多其他语言一样，C# 没有提供直观的边遍历边删除容器元素的机制。可以考虑以下做法。

*   如果只需删除满足某个条件的元素，建议使用 `someList.RemoveAll(somePredicate)`。
*   如果遍历时还要执行其他操作，`RemoveAll` 可能不够用。常见做法是在循环外创建新容器，把要保留的元素插入其中，遍历结束后再与原容器交换。

### 调用委托

*   调用委托时，配合空条件运算符使用 `Invoke()`，例如 `SomeDelegate?.Invoke()`。这样在调用点就能清楚看出所调用的是委托。空值检查简洁，而且能应对线程间的竞态条件。

### `var` 关键字

*   如果类型名冗长碍眼、显而易见或无关紧要，省略它有助于阅读，就鼓励使用 `var`。
*   鼓励使用的情形

    *   类型一目了然，如 `var apple = new Apple();` 或 `var request = Factory.Create<HttpRequest>();`。
    *   只用于直接传给其他方法的临时变量，如 `var item = GetItem(); ProcessItem(item);`。

*   不鼓励使用的情形

    *   处理基本类型，如 `var success = true;`。
    *   处理由编译器推断的内置数值类型，如 `var number = 12 * ReturnsFloat();`。
    *   知道类型对读者明显有益，如 `var listOfItems = GetList();`。

### 特性

*   特性放在对应字段、属性或方法的上一行，与成员分行书写。
*   多个特性各占一行。这样方便增删，也便于单独搜索每个特性。

### 实参命名

本节源自 [C++ 风格指南](cppguide.md#Function_Argument_Comments)。

方法实参的含义不明显时，可考虑以下做法。

*   如果实参是字面常量，且多次方法调用隐含地要求使用相同的常量，就改用具名常量来明确并保证这一约束。
*   考虑修改方法签名，将 `bool` 参数换成 `enum` 参数，让参数值本身说明其含义。
*   用具名变量替换冗长或复杂的嵌套表达式。
*   考虑在调用处使用[命名实参](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments)，让实参的含义更清楚。
*   如果方法有多个配置选项，可以考虑用一个类或结构体保存所有选项，传入其实例。这样做有几个优点。调用处按名称引用选项，含义更明确。方法参数减少后，调用代码也更易读写。此外，增加选项时无须修改调用处。

请看下面的示例。

<div class='badcode'></div>

```c#
// What are these arguments?
DecimalNumber product = CalculateProduct(values, 7, false, null);
```

再比较下面的写法。

<div class='goodcode'></div>

```c#
var options = new ProductOptions();
options.PrecisionDecimals = 7;
options.UseCache = CacheUsage.DontUseCache;
DecimalNumber product = CalculateProduct(values, options, completionDelegate: null);
```

### 注释

（本节源自 [Google C++ 风格指南][Google C++ style guide]。）

注释对于保持代码可读性至关重要。以下规则说明哪些地方应写注释以及写在哪里。不过请记住，尽管注释很重要，最好的代码本身就能说明意图。给类型和变量取个合理的名字，远胜于用晦涩的名称再靠注释解释。

写注释时请为下一位需要理解代码的人着想。别吝惜笔墨，下一个读者可能就是你自己！

#### 类注释

凡是用途不明显的类，都应附上注释，说明用途和用法。

类注释应提供充分的信息，让读者了解何时、如何使用这个类，以及正确使用时还有哪些注意事项。

#### 方法注释

几乎每个方法的定义正上方都应有注释，说明它做什么以及如何使用。只有简单直观的方法（如简单的访问器）才可省略。方法注释应以*本方法*为隐含主语，用动词短语开头。例如英文应写“Opens the file”，不用“Open the file”。

注释应涵盖以下内容。

*   输入和输出是什么。如果用 `backticks` 标出方法参数名，代码索引工具可能会更好地展示文档。

*   方法调用结束后，对象是否仍保留传入的参数。

*   哪些参数允许为 null。

*   方法的使用方式对性能有何影响。

避免不必要的赘述，也无须陈述显而易见的事实。

为重写方法编写文档时，重点说明重写后的特有行为，避免重复原方法的注释。很多情况下，重写无须补充文档，也就不必写注释。

给构造函数写注释时，记住读者知道构造函数的用途。“创建此对象”之类的注释没有帮助。

#### 类成员

每个类数据成员的用途都必须清楚。如果类型和名称未明确表达某些不变量（特殊值、成员间关系、生命周期要求等），必须加注释。类型和名称足以说明时，无须加注释。

#### 变量注释

变量名通常应有足够的描述性，让人看出变量的用途。某些情况下还需要补充注释。

#### 解释性注释

棘手或复杂的代码块之前应加注释。

[Google C++ style guide]: cppguide.md#Comments
