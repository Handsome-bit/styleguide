# Google Java 风格指南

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

<a id="s1-introduction"></a>

## 1 引言

本文**完整**定义了 Google 对 Java™ 编程语言源代码的编码标准。当且仅当 Java 源文件遵守本文的规则时，才称其*符合 Google 风格*。

与其他编程风格指南一样，本指南既涉及格式美观，也涵盖其他约定和编码标准。不过，本文主要关注我们普遍遵循的**硬性规则**，避免给出无论人工还是工具都难以明确执行的*建议*。

<a id="s1.1-terminology"></a>

### 1.1 术语说明

除非另有说明，本文对术语作如下约定。

1.  *类*泛指普通类、记录类、枚举类、接口或注解类型（`@interface`）。
2.  类的*成员*泛指嵌套类、字段、方法*或构造函数*，即类中除初始化块之外的所有顶层内容。
3.  *注释*一律指*实现*注释。本文采用常见的术语“Javadoc”，不使用“文档注释”这一说法。

下文还会适时补充其他术语说明。

<a id="s1.2-guide-notes"></a>

### 1.2 指南说明

本文的示例代码**不具规范效力**。示例符合 Google 风格，但示范的写法未必是*唯一*符合规范的写法。请勿把示例中可选的格式选择当作强制规则。

<a id="s2-source-file-basics"></a>

## 2 源文件基础

<a id="s2.1-file-name"></a>

### 2.1 文件名

对于包含类的源文件，文件名由顶层类的名称（区分大小写，且[有且仅有一个顶层类](#s3.4.1-one-top-level-class)）加上 `.java` 扩展名组成。

<a id="s2.2-file-encoding"></a>

### 2.2 文件编码为 UTF-8

源文件采用 **UTF-8** 编码。

<a id="s2.3-special-characters"></a>

### 2.3 特殊字符

<a id="s2.3.1-whitespace-characters"></a>

#### 2.3.1 空白字符

除行终止符序列外，源文件中唯一允许出现的空白字符是 **ASCII 水平空格**（**0x20**）。这意味着以下两点。

1.  在 `char` 和字符串字面量以及文本块中，其他空白字符都要转义。
2.  缩进**不得**使用制表符。

<a id="s2.3.2-special-escape-sequences"></a>

#### 2.3.2 特殊转义序列

凡是有[特殊转义序列](http://docs.oracle.com/javase/tutorial/java/data/characters.html)的字符（`\b`、`\t`、`\n`、`\f`、`\r`、`\s`、`\"`、`\'` 和 `\\ `），都使用对应的特殊转义序列，不用相应的八进制转义（如 `\012`）或 Unicode 转义（如 `\u000a`）。

<a id="s2.3.3-non-ascii-characters"></a>

#### 2.3.3 非 ASCII 字符

其他非 ASCII 字符可以直接使用 Unicode 字符（如 `∞`），也可以使用等效的 Unicode 转义（如 `\u221e`）。唯一的选择标准是哪种写法**更容易阅读和理解**。不过，强烈不建议在字符串字面量和注释之外使用 Unicode 转义。

**提示**　使用 Unicode 转义时，补充解释性注释会很有帮助。即使用实际的 Unicode 字符，有时也值得这样做。

示例

<!-- mdformat off -->

| 示例 | 说明 |
| :------------------------------------------------------- | :------------------------------------------------------------------------ |
| `String unitAbbrev = "μs";` | 最佳写法，即使不加注释也一清二楚。 |
| `String unitAbbrev = "\u03bcs"; // "μs"` | 允许，但没有必要。 |
| `String unitAbbrev = "\u03bcs"; // Greek letter mu, "s"` | 允许，但笨拙且容易出错。 |
| `String unitAbbrev = "\u03bcs";` | 写法不佳，读者难以理解含义。 |
| `return '\ufeff' + content; // byte order mark` | 推荐。对不可打印字符使用转义，必要时加上注释。 |

<!-- mdformat on -->

**提示**　绝不要因为担心某些程序无法正确处理非 ASCII 字符而降低代码的可读性。如果确实如此，说明这些程序**有缺陷**，必须**修复**。

<a id="filestructure"></a>

<a id="s3-source-file-structure"></a>

## 3 源文件结构

普通源文件**按顺序**包含以下部分。

1.  许可证或版权信息（如有）
2.  包声明
3.  导入
4.  有且仅有一个顶层类声明

实际存在的各部分之间**恰好空一行**。

`package-info.java` 文件结构相同，只是没有类声明。

`module-info.java` 文件没有包声明，并用模块声明代替类声明，其他结构相同。

<a id="s3.1-copyright-statement"></a>

### 3.1 许可证或版权信息（如有）

如果文件中需要包含许可证或版权信息，就放在这里。

<a id="s3.2-package-statement"></a> <!-- historical link -->

<a id="s3.2-package-declaration"></a>

### 3.2 包声明

每个源文件都必须有包声明。不要使用[紧凑源文件](https://openjdk.org/jeps/512)。（显然，这条规则不适用于 `module-info.java` 文件，它的语法不同，不含包声明。）

包声明**不折行**。行长限制（第 4.4 节[每行最多 100 列](#s4.4-column-limit)）不适用于包声明。

<a id="imports"></a>

<a id="s3.3-import-statements"></a>

### 3.3 导入

<a id="s3.3.1-wildcard-imports"></a>

#### 3.3.1 禁止通配符导入

无论是否为静态导入，**都禁止**使用**通配符（按需）导入**。

<a id="s3.3.1.1-module-imports"></a>

#### 3.3.1.1 禁止模块导入

**禁止使用**[模块导入](https://docs.oracle.com/en/java/javase/25/language/module-import-declarations.html)。

示例

```java
import module java.base;
```

<a id="s3.3.2-import-line-wrapping"></a>

#### 3.3.2 不折行

导入语句**不折行**。行长限制（第 4.4 节[每行最多 100 列](#s4.4-column-limit)）不适用于导入语句。

<a id="s3.3.3-import-ordering-and-spacing"></a>

#### 3.3.3 顺序与间距

按以下顺序排列导入项。

1.  所有静态导入归为一组。
2.  所有非静态导入归为一组。

静态和非静态导入同时存在时，两组之间空一行。导入项之间不留其他空行。

每组内部按导入名称的 ASCII 顺序排列。（**注意**，这不同于按整个导入*行*的 ASCII 顺序排序，因为句点排在分号之前。）

<a id="s3.3.4-import-class-not-static"></a>

#### 3.3.4 类不用静态导入

静态嵌套类采用普通导入，不用静态导入。

<a id="s3.4-class-declaration"></a>

### 3.4 类声明

<a id="oneclassperfile"></a>

<a id="s3.4.1-one-top-level-class"></a>

#### 3.4.1 有且仅有一个顶层类声明

每个顶层类独占一个源文件。

<a id="s3.4.2-class-member-ordering"></a> <!-- historical link -->

<a id="s3.4.2-ordering-class-contents"></a>

#### 3.4.2 类内容的排列顺序

类成员和初始化块的顺序很大程度上影响人们熟悉类的难易程度。不过，没有唯一正确的排列方法，不同的类可以有不同的顺序。

重要的是每个类都采用**某种*合乎逻辑*的顺序**，维护者在被问及时能解释这种顺序。例如，不要习惯性地把新方法加在类的末尾，否则就成了“按添加时间排序”，这不属于逻辑顺序。

<a id="overloads"></a>

<a id="s3.4.2.1-overloads-never-split"></a>

##### 3.4.2.1 重载成员不可分开

类中的同名方法必须连续排列，中间不能插入其他成员。多个构造函数也一样。即便方法或构造函数的 `static` 或 `private` 等修饰符不同，也适用这条规则。

<a id="s3.5-module-declaration"></a>

### 3.5 模块声明

<a id="s3.5.1-ordering-module-directives"></a>

#### 3.5.1 模块指令的顺序和间距

模块指令按以下顺序排列。

1.  所有 `requires` 指令集中在一块。
2.  所有 `exports` 指令集中在一块。
3.  所有 `opens` 指令集中在一块。
4.  所有 `uses` 指令集中在一块。
5.  所有 `provides` 指令集中在一块。

实际存在的各块之间空一行。

<a id="s4-formatting"></a>

## 4 格式

**术语说明**　*类块结构*指类、方法、构造函数或 switch 的主体。根据第 4.8.3.1 节[数组初始化器](#s4.8.3.1-array-initializers)的规定，任何数组初始化器都*可以*按类块结构处理。

<a id="braces"></a>

<a id="s4.1-braces"></a>

### 4.1 花括号

<a id="s4.1.1-braces-always-used"></a>

#### 4.1.1 可选花括号的用法

`if`、`else`、`for`、`do` 和 `while` 语句都要用花括号，即使主体为空或只有一条语句。

其他可选花括号（如 lambda 表达式中的花括号）仍可省略。

<a id="s4.1.2-blocks-k-r-style"></a>

#### 4.1.2 非空块采用 K&R 风格

*非空*块和类块结构的花括号遵循 Kernighan 和 Ritchie 风格。

*   除下文详述的情况外，左花括号前不换行。
*   左花括号后换行。
*   右花括号前换行。
*   *只有当*右花括号结束一条语句，或结束方法、构造函数或*具名*类的主体时，才在其后换行。例如，如果后面紧跟 `else` 或逗号，就*不*换行。

例外情况是，在这些规则允许出现一条以分号（`;`）结束的语句的位置，也可以放一个语句块，此时左花括号前要换行。这样的块通常用于限制局部变量的作用域。

示例

```java
return () -> {
  while (condition()) {
    method();
  }
};

return new MyClass() {
  @Override public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
      }
    } else if (otherCondition()) {
      somethingElse();
    } else {
      lastThing();
    }
    {
      int x = foo();
      frob(x);
    }
  }
};
```

第 4.8.1 节[枚举类](#s4.8.1-enum-classes)列出了适用于枚举类的少数例外。

<a id="emptyblocks"></a>

<a id="s4.1.3-braces-empty-blocks"></a>

#### 4.1.3 空块可以简写

空块或空的类块结构可以采用 K&R 风格（见[第 4.1.2 节](#s4.1.2-blocks-k-r-style)），也可以在左花括号后紧接右花括号，中间不留任何字符或换行（`{}`）。**例外**是当它属于*多块语句*（直接包含多个块的语句，如 `if/else` 或 `try/catch/finally`）时，不可这样简写。

示例

<div class='goodcode'></div>

```java
  // This is acceptable
  void doNothing() {}

  // This is equally acceptable
  void doNothingElse() {
  }
```

<div class='badcode'></div>

```java
  // This is not acceptable: No concise empty blocks in a multi-block statement
  try {
    doSomething();
  } catch (Exception e) {}
```

<a id="s4.2-block-indentation"></a>

### 4.2 块缩进增加 2 个空格

每进入一个新的块或类块结构，缩进就增加两个空格。块结束时，恢复到前一级缩进。块内所有代码和注释都遵循这个缩进级别。（参见第 4.1.2 节[非空块采用 K&R 风格](#s4.1.2-blocks-k-r-style)中的示例。）

<a id="s4.3-one-statement-per-line"></a>

### 4.3 每行一条语句

每条语句后都要换行。

<a id="columnlimit"></a>

<a id="s4.4-column-limit"></a>

### 4.4 每行最多 100 列

Java 代码每行最多 100 个字符。这里的“字符”指任意 Unicode 码点。除下文列出的例外，凡是超过限制的行都必须按第 4.5 节[折行](#s4.5-line-wrapping)的规定折行。

**提示**　每个 Unicode 码点都算一个字符，无论其实际显示宽度大于还是小于一个字符。例如，使用[全角字符](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms)时，可以在达到规定的列数上限前就折行。

**例外**

1.  无法遵守列数限制的行，例如 Javadoc 中的长网址或很长的 JSNI 方法引用。
2.  `package` 声明和导入语句（见第 3.2 节[包声明](#s3.2-package-statement)和第 3.3 节[导入](#s3.3-import-statements)）。
3.  [文本块](#s4.8.9-text-blocks)的内容。
4.  注释中供人复制粘贴到 Shell 的命令行。
5.  极少数情况下确实需要很长的标识符时，允许超出列数限制。周围代码的折行以 [google-java-format](https://github.com/google/google-java-format) 的输出为准。

<a id="s4.5-line-wrapping"></a>

### 4.5 折行

**术语说明**　把原本可以写在一行的代码拆成多行，称为*折行*。

没有一套完备且确定的公式能规定所有情况下*具体*该怎样折行。同一段代码往往有多种合规的折行方式。

**注意**　折行通常是为了避免超过列数上限，但即使一行放得下，作者也*可以*自行决定折行。

**提示**　提取方法或局部变量也许就能解决问题，无须折行。

<a id="s4.5.1-line-wrapping-where-to-break"></a>

#### 4.5.1 在哪里折行

折行的首要原则是优先在**较高的语法层次**断开。还应遵循以下规则。

1.  在*非赋值*运算符处折行时，在符号*之前*断开。（注意，这与 Google 对 C++、JavaScript 等其他语言的风格规定不同。）

    *   以下类似运算符的符号也遵循该规则。

        *   点分隔符（`.`）
        *   方法引用的双冒号（`::`）
        *   类型边界中的与号（`<T extends Foo & Bar>`）
        *   catch 块中的竖线（`catch (FooException | BarException e)`）。

2.  在*赋值*运算符处折行时，通常在符号*之后*断开，不过两种方式都允许。

    *   增强型 `for`（即 foreach）语句中的冒号也遵循这条规则。

3.  方法名、构造函数名或记录类名与其后的左圆括号（`(`）保持在同一行。

4.  逗号（`,`）紧跟在前一个词法单元之后。

5.  不要紧挨着 lambda 或 switch 规则的箭头折行。唯一的例外是当箭头后只有一个不带花括号的表达式时，可以紧跟箭头折行。示例如下。

    ```java
    MyLambda<String, Long, Object> lambda =
        (String label, Long value, Object obj) -> {
          ...
        };

    Predicate<String> predicate = str ->
        longExpressionInvolving(str);

    switch (x) {
      case ColorPoint(Color color, Point(int x, int y)) ->
          handleColorPoint(color, x, y);
      ...
    }
    ```

**注意**　折行的首要目标是让代码清晰，*无须*一味追求最少的行数。

<a id="indentation"></a>

<a id="s4.5.2-line-wrapping-indent"></a>

#### 4.5.2 续行至少多缩进 4 个空格

折行时，第一行之后的每一行（即*续行*）相对原行至少多缩进 4 个空格。

有多个续行时，可以根据需要增加超过 4 个空格的缩进。通常当且仅当两个续行以语法上并列的元素开头时，才采用相同的缩进级别。

第 4.6.3 节[水平对齐](#s4.6.3-horizontal-alignment)讨论了用数量不等的空格将某些词法单元与前面各行对齐的做法。我们不鼓励这样做。

<a id="s4.6-whitespace"></a>

### 4.6 空白

<a id="s4.6.1-vertical-whitespace"></a>

#### 4.6.1 垂直空白（空行）

以下位置始终空一行。

1.  类中相邻的成员或初始化块*之间*，包括字段、构造函数、方法、嵌套类、静态初始化块和实例初始化块。

    *   **例外**　两个连续字段之间若没有其他代码，可以不留空行。需要给字段做*逻辑分组*时才留空行。
    *   **例外**　枚举常量之间的空行见[第 4.8.1 节](#s4.8.1-enum-classes)。

2.  本文其他章节要求留空行的地方，如第 3 节[源文件结构](#s3-source-file-structure)和第 3.3 节[导入](#s3.3-import-statements)。

凡是有助于提高可读性的地方也可以空一行，例如在语句之间留空行，把代码划分为逻辑小节。对于在类的第一个成员或初始化块之前、最后一个成员或初始化块之后留空行，本指南不作倾向性建议。

允许连续留*多个*空行，但从不要求或鼓励这样做。

<a id="s4.6.2-horizontal-whitespace"></a>

#### 4.6.2 水平空白

除语言或其他风格规则的要求外，字面量、注释和 Javadoc 以外的代码**仅在**下列位置另加一个 ASCII 空格。

1.  关键字（如 `if`、`for` 或 `catch`）与同一行中紧跟的左圆括号（`(`）之间

2.  关键字（如 `else` 或 `catch`）与同一行中紧邻其前的右花括号（`}`）之间

3.  任何左花括号（`{`）之前，但以下两种情况除外。

    *   `@SomeAnnotation({a, b})`（不加空格）
    *   `String[][] x = {{"foo"}};`（根据下文第 10 项，`{{` 之间无须加空格）

4.  任何二元或三元运算符的两侧。以下类似运算符的符号同样适用。

    *   分隔多个类型边界的与号，如 `<T extends Foo & Bar>`
    *   处理多种异常的 catch 块中的竖线，如 `catch (FooException | BarException e)`
    *   冒号（`:`），用于增强型 `for`（即 foreach）语句中
    *   lambda 表达式的箭头，如 `(String str) -> str.length()` \
        或 switch 规则的箭头，如 `case "FOO" -> bar();`

    但不包括以下符号。

    *   方法引用的双冒号（`::`），写作 `Object::toString`
    *   点分隔符（`.`），写作 `object.toString()`

5.  `,:;` 或强制类型转换的右圆括号（`)`）之后

6.  任意内容与标记注释开头的双斜杠（`//`）之间。允许多个空格。

7.  标记注释开头的双斜杠（`//`）与注释正文之间。允许多个空格。

8.  声明的类型与标识符之间，如 `List<String> list`

9.  数组初始化器的两侧花括号内侧（*可选*）

    *   `new int[] {5, 6}` 和 `new int[] { 5, 6 }` 都有效

10. 类型注解与 `[]` 或 `...` 之间。

本规则只涉及行*内部*的空格，绝不能据此要求或禁止在行首或行尾增加空格。

<a id="s4.6.3-horizontal-alignment"></a>

#### 4.6.3 水平对齐不作强制要求

**术语说明**　*水平对齐*指在代码中额外加入数量不等的空格，使某些词法单元正好位于前几行特定词法单元的下方。

Google 风格允许这种做法，但**从不强制要求**。即使某处原来已水平对齐，也无须*维持*对齐。

下例先展示未对齐的写法，再展示对齐后的写法。

```java
private int x; // this is fine
private Color color; // this too

private int   x;      // permitted, but future edits
private Color color;  // may leave it unaligned
```

**提示**　对齐有助于阅读，但刻意维持对齐会给以后带来麻烦。假设一次变更只涉及一行，即使它破坏了原来的对齐，也**不要**为了重新对齐而修改相邻行。改动原本不受影响的行的格式会扰乱版本历史、拖慢审查速度、加剧合并冲突。这些实际问题比对齐更重要。

<a id="parentheses"></a>

<a id="s4.7-grouping-parentheses"></a>

### 4.7 建议使用分组圆括号

只有当作者和审查者都认为省略可选的分组圆括号后，代码不太可能被误解，加上也无助于阅读时，才能省略。假定所有读者都记住了整张 Java 运算符优先级表是*不*合理的。

<a id="s4.8-specific-constructs"></a>

### 4.8 特定语法结构

<a id="s4.8.1-enum-classes"></a>

#### 4.8.1 枚举类

枚举常量后的逗号后面可以换行，也可以不换行。还可以额外留空行（通常只留一行）。以下是一种写法。

```java
private enum Answer {
  YES {
    @Override public String toString() {
      return "yes";
    }
  },

  NO,
  MAYBE
}
```

如果枚举类没有方法，常量也没有文档，可以按数组初始化器的方式排版（见第 4.8.3.1 节[数组初始化器](#s4.8.3.1-array-initializers)）。

```java
private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }
```

枚举类*也是类*，因此其他类格式规则都适用。

<a id="localvariables"></a>

<a id="s4.8.2-variable-declarations"></a>

#### 4.8.2 变量声明

<a id="s4.8.2.1-variables-per-declaration"></a>

##### 4.8.2.1 每条声明只声明一个变量

无论是字段还是局部变量，每条声明只声明一个变量。不要使用 `int a, b;` 这样的声明。

**例外**　`for` 循环头可以同时声明多个变量。

<a id="s4.8.2.2-variables-limited-scope"></a>

##### 4.8.2.2 需要时再声明

**不要**习惯性地在所在块或类块结构开头声明局部变量。在合理范围内，局部变量的声明应尽量靠近首次使用的位置，以缩小作用域。局部变量通常在声明时提供初始化器，或在声明后立即初始化。

<a id="s4.8.3-arrays"></a>

#### 4.8.3 数组

<a id="s4.8.3.1-array-initializers"></a>

##### 4.8.3.1 数组初始化器可以按块排版

任何数组初始化器都*可以选择*按类块结构排版。例如，以下写法全部有效（**并非**完整列表）。

```java
new int[] {           new int[] {
  0, 1, 2, 3            0,
}                       1,
                        2,
new int[] {             3,
  0, 1,               }
  2, 3
}                     new int[]
                          {0, 1, 2, 3}
```

<a id="s4.8.3.2-array-declarations"></a>

##### 4.8.3.2 禁止 C 风格的数组声明

方括号是*类型*的一部分，不属于变量。写 `String[] args`，不要写 `String args[]`。

<a id="s4.8.4-switch"></a>

#### 4.8.4 switch 语句和表达式

出于历史原因，Java 的 `switch` 有两种不同的语法，可称为*旧式*和*新式*。新式 switch 在标签后使用箭头（`->`），旧式则使用冒号（`:`）。

**术语说明**　*switch 块*的花括号内包含一条或多条 *switch 规则*（新式），或一个或多个*语句组*（旧式）。一条 *switch 规则*包含一个 *switch 标签*（`case ...` 或 `default`），后接 `->` 和一个表达式、块或 `throw`。语句组包含一个或多个各自以冒号结尾的 switch 标签，后接一条或多条语句，*最后*一组则允许有*零*条或多条语句。（这些定义与《Java 语言规范》[第 14.11 节](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.11)一致。）

<a id="s4.8.4.1-switch-indentation"></a>

##### 4.8.4.1 缩进

同其他块一样，switch 块的内容多缩进 2 个空格。每个 switch 标签都从这一缩进位置开始。

新式 switch 中，只要满足 Google 风格的其他规定，一条 switch 规则就可以写在一行内。（不能超出列数上限，如果包含非空块，则必须在 `{` 后换行。）[第 4.5 节](#s4.5-line-wrapping)的折行规则仍然适用，包括续行多缩进 4 个空格。如果箭头后是非空块，规则与其他地方的块相同。`{` 和 `}` 之间的行相对 switch 标签所在行再缩进 2 个空格。

```java
switch (number) {
  case 0, 1 -> handleZeroOrOne();
  case 2 ->
      handleTwoWithAnExtremelyLongMethodCallThatWouldNotFitOnTheSameLine();
  default -> {
    logger.atInfo().log("Surprising number %s", number);
    handleSurprisingNumber(number);
  }
}
```

旧式 switch 中，每个 switch 标签的冒号后都要换行。语句组内的语句再多缩进 2 个空格。

<a id="fallthrough"></a>

<a id="s4.8.4.2-switch-fall-through"></a>

##### 4.8.4.2 贯穿执行要加注释

在旧式 switch 块中，每个语句组要么中途结束执行（通过 `break`、`continue`、`return` 或抛出异常），要么用注释说明执行将会或*可能*继续进入下一个语句组。能表达贯穿意图的注释即可（通常用 `// fall through`）。最后一个语句组无须这种特殊注释。示例如下。

```java
switch (input) {
  case 1:
  case 2:
    prepareOneOrTwo();
  // fall through
  case 3:
    handleOneTwoOrThree();
    break;
  default:
    handleLargeNumber(input);
}
```

注意，`case 1:` 后面无须加注释，只需在语句组末尾加。

新式 switch 不会贯穿执行。

<a id="s4.8.4.3-switch-default"></a>

##### 4.8.4.3 穷尽性与 `default` 标签

Java 语言要求 switch 表达式和许多种 switch 语句具备*穷尽性*。也就是说，每种可能的输入值都有相应的 switch 标签匹配。带 `default` 标签的 switch 具备穷尽性。其他写法也能满足要求，例如对枚举值进行分支判断时，每个枚举值都有对应的标签。Google 风格要求*每个* switch 都具备穷尽性，即便语言本身不作要求。因此有时需要添加 `default` 标签，即使其中没有代码。

<a id="s4.8.4.4-switch-expressions"></a>

##### 4.8.4.4 switch 表达式

switch 表达式必须采用新式 switch 语法。

```java
  return switch (list.size()) {
    case 0 -> "";
    case 1 -> list.getFirst();
    default -> String.join(", ", list);
  };
```

<a id="annotations"></a>

<a id="s4.8.5-annotations"></a>

#### 4.8.5 注解

<a id="s4.8.5.1-type-use-annotation-style"></a>

##### 4.8.5.1 类型使用注解

类型使用注解紧挨在所注解的类型前面。带有 `@Target(ElementType.TYPE_USE)` 元注解的注解属于类型使用注解。示例如下。

```java
final @Nullable String name;

public @Nullable Person getPersonByName(String name);
```

<a id="s4.8.5.2-class-annotation-style"></a>

##### 4.8.5.2 类、包和模块注解

类、包或模块声明的注解紧跟在文档块之后，每个注解独占一行。这些换行不属于折行（第 4.5 节[折行](#s4.5-line-wrapping)），因此不增加缩进。示例如下。

```java
/// This is a class.
@Deprecated
@CheckReturnValue
public final class Frozzler { ... }
```

```java
/// This is a package.
@Deprecated
@CheckReturnValue
package com.example.frozzler;
```

```java
/// This is a module.
@Deprecated
@SuppressWarnings("CheckReturnValue") // TODO(b/12345): Fix existing CRV violations.
module com.example.frozzler { ... }
```

<a id="s4.8.5.3-method-annotation-style"></a>

##### 4.8.5.3 方法和构造函数注解

方法和构造函数声明的注解遵循[上一节](#s4.8.5.2-class-annotation-style)的规则。示例如下。

```java
@Deprecated
@Override
public String getNameIfPresent() { ... }
```

**例外**　如果方法或构造函数*只有一个*注解且*不带参数*，它*可以*和签名的第一行写在一起。例如下方所示。

```java
@Override public int hashCode() { ... }
```

<a id="s4.8.5.4-field-annotation-style"></a>

##### 4.8.5.4 字段注解

字段的注解也紧跟在文档块之后，但此时*多个*注解可以写在同一行，即使带参数也可以。例如下方所示。

```java
@Partial @Mock DataLoader loader;
```

<a id="s4.8.5.5-local-parameter-annotation-style"></a>

##### 4.8.5.5 参数和局部变量注解

参数和局部变量的注解没有特定的格式规则（类型使用注解除外）。

<a id="comments"></a>

<a id="s4.8.6-comments"></a>

#### 4.8.6 注释

本节讨论*实现注释*。Javadoc 单独在第 7 节 [Javadoc](#s7-javadoc) 中说明。

在任何换行符前，都可以先加任意空白再写实现注释。含有这种注释的行不算空行。

<a id="s4.8.6.1-block-comment-style"></a>

##### 4.8.6.1 块注释风格

块注释的缩进级别与周围代码相同。可以采用 `/* ... */` 或 `// ...` 风格。多行 `/* ... */` 注释的后续各行必须以 `*` 开头，与前一行的 `*` 对齐。

```java
/*
 * This is          // And so           /* Or you can
 * okay.            // is this.          * even do this. */
 */
```

不要用星号或其他字符画框包住注释。

**提示**　编写多行注释时，如果希望自动格式化工具能按需重新折行（按段落排版），请采用 `/* ... */` 风格。大多数格式化工具不会对 `// ...` 风格的注释块重新折行。

<a id="todo"></a>

<a id="s4.8.6.2-todo-comments"></a>

##### 4.8.6.2 TODO 注释

对于临时代码、短期解决方案或够用但不够完善的代码，使用 `TODO` 注释。

`TODO` 注释以全大写的 `TODO` 开头，后接冒号和指向背景资料的链接，最好是缺陷报告的引用。缺陷报告更可取，因为它有跟踪记录和后续评论。接着用连字符 `-` 引出解释文字。

这样可以统一 `TODO` 格式，便于搜索和了解详情。

<div class='goodcode'></div>

```java
// TODO: example.com/12345678 - Remove this after the 2047q4 compatibility window expires.
```

不要用个人或团队代替 TODO 的背景资料。

<div class='badcode'></div>

```java
// TODO: username - File an issue and use a '*' for repetition.
```

如果 `TODO` 的意思是“将来某个时候做某件事”，请注明明确的日期（如“2005 年 11 月前修复”）或事件（如“所有客户端都能处理 XML 响应后删除这段代码”）。

<a id="modifiers"></a>

<a id="s4.8.7-modifiers"></a>

#### 4.8.7 修饰符

类和成员的修饰符（如有）按照《Java 语言规范》建议的顺序排列。

```java
public protected private abstract default static final sealed non-sealed
  transient volatile synchronized native strictfp
```

`requires` 模块指令的修饰符（如有）按以下顺序排列。

```java
transitive static
```

<a id="s4.8.8-numeric-literals"></a>

#### 4.8.8 数值字面量

`long` 类型的整数字面量使用大写 `L` 后缀，绝不用小写，以免与数字 `1` 混淆。例如用 `3000000000L`，不用 `3000000000l`。

<a id="s4.8.9-text-blocks"></a>

#### 4.8.9 文本块

文本块开头的 `"""` 始终另起一行。该行可以遵循其他结构的缩进规则，也可以完全不缩进（从最左边开始）。结尾的 `"""` 也另起一行，缩进与开头的 `"""` 相同，同行后面可以接其他代码。文本块中每行文字的缩进至少要与首尾的 `"""` 一样多。（如果某行缩进更多，文本块定义的字符串字面量中该行开头就会包含空格。）

文本块内容可以超出[列数限制](#columnlimit)。

<a id="naming"></a>

<a id="s5-naming"></a>

## 5 命名

<a id="s5.1-identifier-names"></a>

### 5.1 所有标识符的通用规则

标识符只使用 ASCII 字母和数字，以及下文少数情况下允许的下划线。因此，所有合规标识符都匹配正则表达式 `\w+`。

Google 风格**不**使用特殊前缀或后缀。例如，`name_`、`mName`、`s_name` 和 `kName` 均不符合 Google 风格。

<a id="s5.2-specific-identifier-names"></a>

### 5.2 各类标识符的命名规则

<a id="s5.2.1-package-names"></a>

#### 5.2.1 包名和模块名

包名和模块名只使用小写字母和数字，不含下划线。相邻单词直接拼接。例如用 `com.example.deepspace`，不用 `com.example.deepSpace` 或 `com.example.deep_space`。

<a id="s5.2.2-class-names"></a>

#### 5.2.2 类名

类名采用[大驼峰命名法（UpperCamelCase）](#s5.3-camel-case)。

类名通常是名词或名词短语，如 `Character` 或 `ImmutableList`。接口名也可以是名词或名词短语（如 `List`），有时也可以用形容词或形容词短语（如 `Readable`）。

注解类型没有专门的命名规则，也没有公认的命名惯例。

*测试*类名以 `Test` 结尾，如 `HashIntegrationTest`。如果只测试一个类，就在该类名后加 `Test`，如 `HashImplTest`。

<a id="s5.2.3-method-names"></a>

#### 5.2.3 方法名

方法名采用[小驼峰命名法（lowerCamelCase）](#s5.3-camel-case)。

方法名通常是动词或动词短语，如 `sendMessage` 或 `stop`。

JUnit *测试*方法名可用下划线分隔逻辑组成部分，*每一部分*都用[小驼峰命名法](#s5.3-camel-case)，如 `transferMoney_deductsFromSource`。测试方法并没有唯一正确的命名方式。

<a id="constants"></a>

<a id="s5.2.4-constant-names"></a>

#### 5.2.4 常量名

常量名使用 `UPPER_SNAKE_CASE`，即全部字母大写，单词之间用一个下划线分隔。但究竟什么*才算*常量？

常量是内容深度不可变且方法没有可观察副作用的 static final 字段。例如基本类型、字符串、不可变值类以及值为 `null` 的字段。只要实例的任何可观察状态可能改变，就不算常量。仅仅*打算*永远不修改对象还不够。示例如下。

```java
// Constants
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
static final Map<String, Integer> AGES = ImmutableMap.of("Ed", 35, "Ann", 32);
static final Joiner COMMA_JOINER = Joiner.on(','); // because Joiner is immutable
static final SomeMutableType[] EMPTY_ARRAY = {};

// Not constants
static String nonFinal = "non-final";
final String nonStatic = "non-static";
static final Set<String> mutableCollection = new HashSet<String>();
static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
static final ImmutableMap<String, SomeMutableType> mutableValues =
    ImmutableMap.of("Ed", mutableInstance, "Ann", mutableInstance2);
static final Logger logger = Logger.getLogger(MyClass.getName());
static final String[] nonEmptyArray = {"these", "can", "change"};
```

这类名称通常是名词或名词短语。

<a id="s5.2.5-non-constant-field-names"></a>

#### 5.2.5 非常量字段名

无论是否静态，非常量字段名均采用[小驼峰命名法](#s5.3-camel-case)。

这类名称通常是名词或名词短语，如 `computedValues` 或 `index`。

<a id="s5.2.6-parameter-names"></a>

#### 5.2.6 参数名

参数名采用[小驼峰命名法](#s5.3-camel-case)。

公共方法应避免使用单字符参数名。

<a id="s5.2.7-local-variable-names"></a>

#### 5.2.7 局部变量名

局部变量名采用[小驼峰命名法](#s5.3-camel-case)。

即使局部变量是 final 且不可变，也不视为常量，不应按常量命名。

<a id="s5.2.8-type-variable-names"></a>

#### 5.2.8 类型变量名

类型变量使用以下两种命名方式之一。

*   单个大写字母，后面可加一位数字（如 `E`、`T`、`X`、`T2`）。
*   按类名规则命名（见第 5.2.2 节[类名](#s5.2.2-class-names)），再加上大写字母 `T`（如 `RequestT`、`FooBarT`）。

<a id="s5.2.9-unnamed-variables"></a>

#### 5.2.9 未命名变量

凡是适用的地方，都允许使用 `_` 语法表示未命名的变量和参数。例如下方所示。

```java
Predicate<String> alwaysTrue = _ -> true;
```

<a id="acronyms"></a>

<a id="camelcase"></a>

<a id="s5.3-camel-case"></a>

### 5.3 驼峰命名法的定义

将英文短语转换为驼峰形式时，有时存在多种合理写法，例如短语含有缩略词或“IPv6”“iOS”等特殊写法时。为使结果更可预测，Google 风格规定了以下近乎确定的转换方法。

从名称的自然语言写法开始。

1.  把短语转为纯 ASCII，删除所有撇号。例如，“Müller's algorithm”可以变成“Muellers algorithm”。

2.  按空格和剩余的标点（通常是连字符）将结果拆成单词。

    *   *建议*　如果某个单词在常见用法中已有约定俗成的驼峰写法，就拆成各组成部分（如将“AdWords”拆成“ad words”）。注意，“iOS”这样的词*本身*并非真正的驼峰形式，它不遵循*任何*约定，所以这条建议不适用。

3.  把*所有内容*（包括缩略词）转为小写，再按以下方式仅将相应的首字符大写。

    *   每个单词的首字符大写，得到*大驼峰形式*，或
    *   除第一个单词外，其余单词的首字符大写，得到*小驼峰形式*。

4.  最后，将所有单词拼成一个标识符。注意，原来单词的大小写几乎完全不予考虑。

极少数情况下（如多段版本号），可能需要用下划线分隔相邻数字，因为数字不分大小写。

示例

<!-- mdformat off -->

| 英文原文 | 正确写法 | 错误写法 |
| :---------------------- | :--------------------------------------- | :------------------ |
| "XML HTTP request"      | `XmlHttpRequest`                         | `XMLHTTPRequest`    |
| "new customer ID"       | `newCustomerId`                          | `newCustomerID`     |
| "inner stopwatch"       | `innerStopwatch`                         | `innerStopWatch`    |
| "supports IPv6 on iOS?" | `supportsIpv6OnIos`                      | `supportsIPv6OnIOS` |
| "YouTube importer"      | `YouTubeImporter`<br>`YoutubeImporter`\* |                     |
| "Turn on 2SV"           | `turnOn2sv`                              | `turnOn2Sv`         |
| "Guava 33.4.6"          | `guava33_4_6`                            | `guava3346`         |

<!-- mdformat on -->

\*可以接受，但不推荐。

**注意**　英语中某些单词是否用连字符并不固定。例如“nonempty”和“non-empty”都正确，所以方法名 `checkNonempty` 和 `checkNonEmpty` 也都正确。

<a id="s6-programming-practices"></a>

## 6 编程实践

<a id="s6.1-override-annotation"></a>

### 6.1 始终使用 `@Override`

只要语法允许，方法就要标注 `@Override`。这包括类的方法重写父类方法、类的方法实现接口方法、接口方法重新声明父接口方法，以及显式声明的记录组件访问器方法。

**例外**　如果父类或父接口中的方法标有 `@Deprecated`，就可以省略 `@Override`。

<a id="caughtexceptions"></a>

<a id="s6.2-caught-exceptions"></a>

### 6.2 不要忽略捕获的异常

捕获异常后什么也不做，几乎从来都不合适。（通常要记录日志。如果认为该异常“不可能发生”，则将其作为 `AssertionError` 重新抛出。）

如果确实适合让 catch 块不做任何处理，要用注释解释理由。

```java
try {
  int i = Integer.parseInt(response);
  return handleNumericResponse(i);
} catch (NumberFormatException _) {
  // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```

<a id="s6.3-static-members"></a>

### 6.3 用类名限定静态成员

引用类的静态成员需要限定时，使用该类的类名，不要用该类类型的引用或表达式。

```java
Foo aFoo = ...;
Foo.aStaticMethod(); // good
aFoo.aStaticMethod(); // bad
somethingThatYieldsAFoo().aStaticMethod(); // very bad
```

<a id="finalizers"></a>

<a id="s6.4-finalizers"></a>

### 6.4 不要使用终结器

不要重写 `Object.finalize`。终结机制已[*计划移除*](https://openjdk.org/jeps/421)。

<a id="javadoc"></a>

<a id="s7-javadoc"></a>

## 7 Javadoc

<a id="s7.1-javadoc-formatting"></a>

### 7.1 格式

<a id="s7.1.1-javadoc-multi-line"></a>

#### 7.1.1 一般形式

新写的 Javadoc 注释首选 Markdown Javadoc，也可以使用传统 Javadoc。避免在同一个文件中混用两种风格。编辑现有文件时，沿用文件中已有的风格。

以下是 Markdown Javadoc 的示例。

```java
/// Javadoc text is written here,
/// wrapped normally...
public int method(String p1) { ... }
```

传统 Javadoc 块的*基本*格式如下。

```java
/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
public int method(String p1) { ... }
```

也可以按下例写在一行内。

```java
/** An especially short bit of Javadoc. */
```

基本形式始终适用。如果整个 Javadoc 块（包括注释标记）可以放在一行，也可以采用单行形式。注意，只有不含 `@param` 等块标签时才能这样做。

<a id="s7.1.2-javadoc-paragraphs"></a>

#### 7.1.2 段落

Markdown Javadoc 按普通 Markdown 的方式分段，段落之间留一行，行内只有开头的 `///`。无须使用 `<p>`。

传统 Javadoc 的段落之间以及块标签组之前（如有）要空一行，即该行只包含对齐的行首星号（`*`）。除第一段外，每段首词前紧接 `<p>`，中间不留空格。其他块级元素的 HTML 标签（如 `<ul>` 或 `<table>`）前面*不*加 `<p>`。

<a id="s7.1.3-javadoc-at-clauses"></a> <!-- historical link -->

<a id="s7.1.3-javadoc-block-tags"></a>

#### 7.1.3 块标签

标准块标签按 `@param`、`@return`、`@throws`、`@deprecated` 的顺序排列，这四种标签的说明都不得为空。块标签一行放不下时，Markdown Javadoc 的续行相对 `@` 的位置恰好缩进两个空格，传统 Javadoc 则缩进至少四个空格。（某些情况下，Markdown 会把四个空格的缩进解析为缩进式代码块。）

<a id="s7.2-summary-fragment"></a>

### 7.2 摘要短语

每个 Javadoc 块都以简短的**摘要短语**开头。这部分非常重要，在类索引和方法索引等场景中，只会显示这部分文字。

摘要是名词短语或动词短语，无须写成完整句子。它**不能**以 ``A `Foo` is a...`` 或 `This method returns...` 开头，也不能写成 `Save the record.` 这样的完整祈使句。不过，首字母大小写和标点仍按完整句子处理。

**提示**　一个常见错误是把简单的 Javadoc 写成 `/// @return the customer ID`。应改成 `/// Returns the customer ID.` 或 `/// {@return the customer ID}`。

<a id="s7.3.3-javadoc-optional"></a> <!-- historical link -->

<a id="s7.3-javadoc-where-required"></a>

### 7.3 在哪里使用 Javadoc

除下列少数例外，*至少*要为每个*可见*的类、成员和记录组件编写 Javadoc。顶层类为 `public` 时可见。成员为 `public` 或 `protected` 且所在类可见时可见。记录组件在所属记录可见时可见。

也可以提供额外的 Javadoc，详见第 7.3.4 节[非必需的 Javadoc](#s7.3.4-javadoc-non-required)。

<a id="s7.3.1-javadoc-exception-self-explanatory"></a>

#### 7.3.1 例外一，含义一目了然的成员

对于简单明了的成员和记录组件，例如 `getFoo()` 方法，*如果*除了“这个 foo”以外*确实*没什么值得说的，Javadoc 可以省略。

**重要**　不要以这条例外为由，省略一般读者可能需要知道的信息。例如，对于名为 `canonicalName` 的记录组件，如果普通读者可能根本不知道“规范名称”是什么意思，就不要以文档只会写 `@param canonicalName the canonical name` 为由省略它！

<a id="s7.3.2-javadoc-exception-overrides"></a>

#### 7.3.2 例外二，重写的方法

重写超类型方法时不一定要写 Javadoc。

<a id="s7.3.4-javadoc-non-required"></a>

#### 7.3.4 非必需的 Javadoc

其他类、成员和记录组件可*按需或按意愿*编写 Javadoc。

如果需要用实现注释说明某个类或成员的整体用途或行为，应将该注释写成 Javadoc（使用 `///` 或 `/**`）。

非必需的 Javadoc 无须严格遵循第 7.1.1、7.1.2、7.1.3 和 7.2 节的格式规则，但仍然建议遵循。

<!-- NB: Keep this at the end of the file. See comment at top for details.
     {% endraw %} -->
