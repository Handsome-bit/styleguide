<!--
AUTHORS:
Prefer only GitHub-flavored Markdown in external text.
See README.md for details.
-->

# Google Python 风格指南

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<a id="s1-background"></a>
<a id="1-background"></a>

<a id="background"></a>

## 1 背景

Python 是 Google 使用的主要动态语言。本风格指南列出了编写 Python 程序时的*推荐做法和注意事项*。

为帮助你正确排版代码，我们准备了一份 [Vim 配置文件](google_python_style.vim)。使用 Emacs 时，默认设置应该就够了。

很多团队使用 [Black](https://github.com/psf/black) 或 [Pyink](https://github.com/google/pyink) 自动格式化工具，以免为排版争论。

<a id="s2-python-language-rules"></a>
<a id="2-python-language-rules"></a>

<a id="python-language-rules"></a>

## 2 Python 语言规则

<a id="s2.1-lint"></a>
<a id="21-lint"></a>

<a id="lint"></a>

### 2.1 静态代码检查

使用这份 [pylintrc](https://google.github.io/styleguide/pylintrc) 配置对代码运行 `pylint`。

<a id="s2.1.1-definition"></a>
<a id="211-definition"></a>

<a id="lint-definition"></a>

#### 2.1.1 定义

`pylint` 是查找 Python 源代码中缺陷和风格问题的工具。它能发现一些在 C 和 C++ 等动态性较弱的语言中通常由编译器发现的问题。由于 Python 的动态特性，某些警告可能有误，但误报应该很少。

<a id="s2.1.2-pros"></a>
<a id="212-pros"></a>

<a id="lint-pros"></a>

#### 2.1.2 优点

能发现容易忽略的错误，如拼写错误、赋值前使用变量等。

<a id="s2.1.3-cons"></a>
<a id="213-cons"></a>

<a id="lint-cons"></a>

#### 2.1.3 缺点

`pylint` 并不完美。为了发挥其作用，有时需要调整写法来避开它的局限，抑制它的警告或修复它。

<a id="s2.1.4-decision"></a>
<a id="214-decision"></a>

<a id="lint-decision"></a>

#### 2.1.4 结论

务必对代码运行 `pylint`。

抑制不恰当的警告，免得它们掩盖其他问题。可以用行级注释抑制警告。

<div class='goodcode'></div>

```python
def do_PUT(self):  # WSGI name, so pylint: disable=invalid-name
  ...
```

`pylint` 的每条警告都有一个符号名称（`empty-docstring`）。Google 专有的警告名以 `g-` 开头。

如果从符号名称看不出抑制警告的原因，请加以解释。

这种方式的好处是便于搜索被抑制的警告，并重新审视它们。

用以下命令获取 `pylint` 的警告列表。

```shell
pylint --list-msgs
```

用以下命令查看某条消息的详细信息。

```shell
pylint --help-msg=invalid-name
```

优先使用 `pylint: disable`，旧形式 `pylint: disable-msg` 已弃用。

在函数开头删除变量可以抑制参数未使用的警告。务必用注释解释删除原因，写一句“Unused.”即可。例如：

<div class='goodcode'></div>

```python
def viking_cafe_order(spam: str, beans: str, eggs: str | None = None) -> str:
    del beans, eggs  # Unused by vikings.
    return spam + spam + spam
```

其他常见做法包括用“`_`”作为未使用参数的标识符，给参数名加“`unused_`”前缀，或将这些参数赋给“`_`”。这些做法仍然允许，但不再鼓励。它们会破坏按名称传参的调用，也无法保证参数确实未使用。

<a id="s2.2-imports"></a>
<a id="22-imports"></a>

<a id="imports"></a>

### 2.2 导入

只用 `import` 语句导入包和模块，不要导入单个类型、类或函数。

<a id="s2.2.1-definition"></a>
<a id="221-definition"></a>

<a id="imports-definition"></a>

#### 2.2.1 定义

让模块之间共享代码的复用机制。

<a id="s2.2.2-pros"></a>
<a id="222-pros"></a>

<a id="imports-pros"></a>

#### 2.2.2 优点

命名空间的管理约定简单。所有标识符的来源都有统一表示方式，例如 `x.Obj` 表明对象 `Obj` 定义在模块 `x` 中。

<a id="s2.2.3-cons"></a>
<a id="223-cons"></a>

<a id="imports-cons"></a>

#### 2.2.3 缺点

模块名仍可能冲突。有些模块名太长，使用不便。

<a id="s2.2.4-decision"></a>
<a id="224-decision"></a>

<a id="imports-decision"></a>

#### 2.2.4 结论

*   用 `import x` 导入包和模块。
*   使用 `from x import y`，其中 `x` 为包前缀，`y` 为不带前缀的模块名。
*   以下任一情况使用 `from x import y as z`。
    -   需要导入两个都名为 `y` 的模块。
    -   `y` 与当前模块定义的顶层名称冲突。
    -   `y` 与公开 API 中常用的参数名冲突（如 `features`）。
    -   `y` 太长，使用不便。
    -   `y` 在当前代码中太过笼统（如 `from storage.file_system import options as fs_options`）。
*   只有当 `z` 是标准缩写时，才使用 `import y as z`（如 `import numpy as np`）。

例如，模块 `sound.effects.echo` 可以这样导入：

<div class='goodcode'></div>

```python
from sound.effects import echo
...
echo.EchoFilter(input, output, delay=0.7, atten=4)
```

不要在导入语句中使用相对名称。即使模块位于同一个包中，也要使用完整包名。这有助于防止意外重复导入同一个包。

<a id="imports-exemptions"></a>

##### 2.2.4.1 例外

以下用于支持静态分析和类型检查的模块中的符号不受本规则限制。

*   [`typing` 模块](#typing-imports)
*   [`collections.abc` 模块](#typing-imports)
*   [`typing_extensions` 模块](https://github.com/python/typing_extensions/blob/main/README.md)

<a id="s2.3-packages"></a>
<a id="23-packages"></a>

<a id="packages"></a>

### 2.3 包

导入每个模块时，使用该模块的完整路径名。

<a id="s2.3.1-pros"></a>
<a id="231-pros"></a>

<a id="packages-pros"></a>

#### 2.3.1 优点

避免因模块搜索路径与作者预期不符而引发模块名冲突或导入错误。也更容易找到模块。

<a id="s2.3.2-cons"></a>
<a id="232-cons"></a>

<a id="packages-cons"></a>

#### 2.3.2 缺点

由于需要复制包的层次结构，部署代码会更麻烦。使用现代部署机制时，这基本不成问题。

<a id="s2.3.3-decision"></a>
<a id="233-decision"></a>

<a id="packages-decision"></a>

#### 2.3.3 结论

所有新代码都应使用完整包名导入每个模块。

导入应采用以下形式。

<div class='goodcode'></div>

```python
Yes:
  # Reference absl.flags in code with the complete name (verbose).
  import absl.flags
  from doctor.who import jodie

  _FOO = absl.flags.DEFINE_string(...)
```

<div class='goodcode'></div>

```python
Yes:
  # Reference flags in code with just the module name (common).
  from absl import flags
  from doctor.who import jodie

  _FOO = flags.DEFINE_string(...)
```

*（假设此文件位于 `doctor/who/`，该目录中还存在 `jodie.py`。）*

<div class='badcode'></div>

```python
No:
  # Unclear what module the author wanted and what will be imported.  The actual
  # import behavior depends on external factors controlling sys.path.
  # Which possible jodie module did the author intend to import?
  import jodie
```

虽然某些环境确实如此，但不应假定主程序所在的目录包含在 `sys.path` 中。因此代码应假定 `import jodie` 指向名为 `jodie` 的第三方包或顶层包，而非本地的 `jodie.py`。

<a id="s2.4-exceptions"></a>
<a id="24-exceptions"></a>

<a id="exceptions"></a>

### 2.4 异常

允许使用异常，但必须谨慎。

<a id="s2.4.1-definition"></a>
<a id="241-definition"></a>

<a id="exceptions-definition"></a>

#### 2.4.1 定义

异常提供了一种跳出正常控制流来处理错误或其他异常情况的机制。

<a id="s2.4.2-pros"></a>
<a id="242-pros"></a>

<a id="exceptions-pros"></a>

#### 2.4.2 优点

正常操作的控制流不会被错误处理代码打乱。在特定情况下，控制流还能一次跳过多个栈帧，例如一次从 N 层嵌套函数中返回，无须逐层传递错误码。

<a id="s2.4.3-cons"></a>
<a id="243-cons"></a>

<a id="exceptions-cons"></a>

#### 2.4.3 缺点

可能使控制流难以理解。调用库函数时容易遗漏错误情况。

<a id="s2.4.4-decision"></a>
<a id="244-decision"></a>

<a id="exceptions-decision"></a>

#### 2.4.4 结论

使用异常必须满足以下条件。

-   在适当的情况下使用内置异常类。例如，抛出 `ValueError` 表明程序设计有误，如验证函数参数时发现违反前置条件。

-   不要用 `assert` 语句替代条件判断或前置条件验证。应用逻辑不得依赖它们。检验标准是即使去掉 `assert`，代码也应能正常工作。`assert` 条件[不保证](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)会被求值。对于基于 [pytest](https://pytest.org) 的测试，可以且应该用 `assert` 验证预期结果。例如：

    <div class='goodcode'></div>

    ```python
    Yes:
      def connect_to_next_port(self, minimum: int) -> int:
        """Connects to the next available port.

        Args:
          minimum: A port value greater or equal to 1024.

        Returns:
          The new minimum port.

        Raises:
          ConnectionError: If no available port is found.
        """
        if minimum < 1024:
          # Note that this raising of ValueError is not mentioned in the doc
          # string's "Raises:" section because it is not appropriate to
          # guarantee this specific behavioral reaction to API misuse.
          raise ValueError(f'Min. port must be at least 1024, not {minimum}.')
        port = self._find_next_open_port(minimum)
        if port is None:
          raise ConnectionError(
              f'Could not connect to service on port {minimum} or higher.')
        # The code does not depend on the result of this assert.
        assert port >= minimum, (
            f'Unexpected port {port} when minimum was {minimum}.')
        return port
    ```

    <div class='badcode'></div>

    ```python
    No:
      def connect_to_next_port(self, minimum: int) -> int:
        """Connects to the next available port.

        Args:
          minimum: A port value greater or equal to 1024.

        Returns:
          The new minimum port.
        """
        assert minimum >= 1024, 'Minimum port must be at least 1024.'
        # The following code depends on the previous assert.
        port = self._find_next_open_port(minimum)
        assert port is not None
        # The type checking of the return statement relies on the assert.
        return port
    ```

-   库或包可以自行定义异常，但必须继承已有的异常类。异常名称应以 `Error` 结尾，并避免重复（`foo.FooError`）。

-   除以下情况外，切勿用 `except:` 语句兜底捕获所有异常，也不要捕获 `Exception` 或 `StandardError`。

    -   重新抛出异常；或
    -   在程序中设置隔离点，记录并抑制异常，阻止其继续传播。例如，保护线程最外层代码块，避免线程崩溃。

    Python 对此非常宽容，`except:` 确实会捕获一切，包括名称拼写错误、sys.exit() 调用、Ctrl+C 中断、unittest 失败，以及各种你根本不想捕获的其他异常。

-   尽量减少 `try`/`except` 块中的代码。`try` 的主体越大，就越可能有某行代码意外抛出异常。在这种情况下，`try`/`except` 块就会掩盖真正的错误。

-   无论 `try` 块是否抛出异常都要执行的代码，放在 `finally` 子句中。这通常适用于清理工作，例如关闭文件。

<a id="s2.5-global-variables"></a>
<a id="25-global-variables"></a>
<a id="s2.5-global-state"></a>
<a id="25-global-state"></a>

<a id="global-variables"></a>

### 2.5 可变全局状态

避免可变全局状态。

<a id="s2.5.1-definition"></a>
<a id="251-definition"></a>

<a id="global-variables-definition"></a>

#### 2.5.1 定义

程序执行期间可能被修改的模块级值或类属性。

<a id="s2.5.2-pros"></a>
<a id="252-pros"></a>

<a id="global-variables-pros"></a>

#### 2.5.2 优点

偶尔有用。

<a id="s2.5.3-cons"></a>
<a id="253-cons"></a>

<a id="global-variables-cons"></a>

#### 2.5.3 缺点

*   破坏封装。这样的设计会使一些合理目标难以实现。例如，如果使用全局状态管理数据库连接，就很难同时连接两个不同的数据库（比如迁移时计算差异）。使用全局注册表也很容易遇到类似问题。

*   由于首次导入模块时会给全局变量赋值，因此可能在导入过程中改变模块行为。

<a id="s2.5.4-decision"></a>
<a id="254-decision"></a>

<a id="global-variables-decision"></a>

#### 2.5.4 结论

避免可变全局状态。

在少数确有理由使用全局状态的情况下，应将可变全局实体声明在模块级别或作为类属性，并在名称前加 `_` 标为内部使用。若确需从外部访问可变全局状态，必须通过公开函数或类方法。参见下文[命名](#s3.16-naming)。请在注释或注释链接的文档中解释采用可变全局状态的设计理由。

允许并鼓励使用模块级常量。例如，`_MAX_HOLY_HANDGRENADE_COUNT = 3` 表示内部常量，`SIR_LANCELOTS_FAVORITE_COLOR = "blue"` 表示公开 API 常量。常量名必须全大写，单词间用下划线分隔。参见下文[命名](#s3.16-naming)。

<a id="s2.6-nested"></a>
<a id="26-nested"></a>

<a id="nested-classes-functions"></a>

### 2.6 嵌套、局部和内部类与函数

为捕获局部变量而嵌套定义局部函数或类是可以的。也允许使用内部类。

<a id="s2.6.1-definition"></a>
<a id="261-definition"></a>

<a id="nested-classes-functions-definition"></a>

#### 2.6.1 定义

类可以定义在方法、函数或类中。函数可以定义在方法或函数中。嵌套函数能以只读方式访问外围作用域中定义的变量。

<a id="s2.6.2-pros"></a>
<a id="262-pros"></a>

<a id="nested-classes-functions-pros"></a>

#### 2.6.2 优点

可以定义仅限极小作用域使用的工具类和函数。这很符合[抽象数据类型（ADT）](https://en.wikipedia.org/wiki/Abstract_data_type)的思路，常用于实现装饰器。

<a id="s2.6.3-cons"></a>
<a id="263-cons"></a>

<a id="nested-classes-functions-cons"></a>

#### 2.6.3 缺点

无法直接测试嵌套函数和类。嵌套可能使外层函数更长、更难读。

<a id="s2.6.4-decision"></a>
<a id="264-decision"></a>

<a id="nested-classes-functions-decision"></a>

#### 2.6.4 结论

允许使用，但有几点要注意。除非需要捕获 `self` 或 `cls` 以外的局部值，否则避免嵌套函数或类。不要只为了向模块使用者隐藏函数而将其嵌套。请将函数定义在模块级别，并给名称加上 \_ 前缀，以便测试仍能访问它。

<a id="s2.7-comprehensions"></a>
<a id="s2.7-list_comprehensions"></a>
<a id="27-list_comprehensions"></a>
<a id="list_comprehensions"></a>
<a id="list-comprehensions"></a>

<a id="comprehensions"></a>

### 2.7 推导式和生成器表达式

简单情况下可以使用。

<a id="s2.7.1-definition"></a>
<a id="271-definition"></a>

<a id="comprehensions-definition"></a>

#### 2.7.1 定义

列表、字典、集合推导式和生成器表达式提供了简洁高效的方式，用于创建容器类型和迭代器，无须使用传统循环、`map()`、`filter()` 或 `lambda`。

<a id="s2.7.2-pros"></a>
<a id="272-pros"></a>

<a id="comprehensions-pros"></a>

#### 2.7.2 优点

简单的推导式可能比创建字典、列表或集合的其他方式更清晰简洁。生成器表达式完全省去了创建列表的过程，因此可以非常高效。

<a id="s2.7.3-cons"></a>
<a id="273-cons"></a>

<a id="comprehensions-cons"></a>

#### 2.7.3 缺点

复杂的推导式或生成器表达式可能难以阅读。

<a id="s2.7.4-decision"></a>
<a id="274-decision"></a>

<a id="comprehensions-decision"></a>

#### 2.7.4 结论

允许使用推导式，但不允许多个 `for` 子句或多个筛选表达式。优先考虑可读性，不要一味追求简短。

<div class='goodcode'></div>

```python
Yes:
  result = [mapping_expr for value in iterable if filter_expr]

  result = [
      is_valid(metric={'key': value})
      for value in interesting_iterable
      if a_longer_filter_expression(value)
  ]

  descriptive_name = [
      transform({'key': key, 'value': value}, color='black')
      for key, value in generate_iterable(some_input)
      if complicated_condition_is_met(key, value)
  ]

  result = []
  for x in range(10):
    for y in range(5):
      if x * y > 10:
        result.append((x, y))

  return {
      x: complicated_transform(x)
      for x in long_generator_function(parameter)
      if x is not None
  }

  return (x**2 for x in range(10))

  unique_names = {user.name for user in users if user is not None}
```

<div class='badcode'></div>

```python
No:
  result = [(x, y) for x in range(10) for y in range(5) if x * y > 10]

  return (
      (x, y, z)
      for x in range(5)
      for y in range(5)
      if x != y
      for z in range(5)
      if y != z
  )
```

<a id="s2.8-default-iterators-and-operators"></a>

<a id="default-iterators-operators"></a>

### 2.8 默认迭代器和运算符

列表、字典和文件等支持默认迭代器和运算符的类型，应使用这些默认机制。

<a id="s2.8.1-definition"></a>
<a id="281-definition"></a>

<a id="default-iterators-operators-definition"></a>

#### 2.8.1 定义

字典、列表等容器类型定义了默认迭代器和成员测试运算符（“in”和“not in”）。

<a id="s2.8.2-pros"></a>
<a id="282-pros"></a>

<a id="default-iterators-operators-pros"></a>

#### 2.8.2 优点

默认迭代器和运算符简单高效，直接表达操作，无须额外的方法调用。使用默认运算符的函数具有通用性，可用于任何支持相应操作的类型。

<a id="s2.8.3-cons"></a>
<a id="283-cons"></a>

<a id="default-iterators-operators-cons"></a>

#### 2.8.3 缺点

无法从方法名看出对象类型（除非变量带有类型注解）。这也是一个优点。

<a id="s2.8.4-decision"></a>
<a id="284-decision"></a>

<a id="default-iterators-operators-decision"></a>

#### 2.8.4 结论

列表、字典和文件等支持默认迭代器和运算符的类型，应使用这些默认机制。内置类型也定义了迭代器方法。优先使用这些方法，少用返回列表的方法，但注意不要在迭代容器时修改它。

<div class='goodcode'></div>

```python
Yes:  for key in adict: ...
      if obj in alist: ...
      for line in afile: ...
      for k, v in adict.items(): ...
```

<div class='badcode'></div>

```python
No:   for key in adict.keys(): ...
      for line in afile.readlines(): ...
```

<a id="s2.9-generators"></a>
<a id="29-generators"></a>

<a id="generators"></a>

### 2.9 生成器

按需使用生成器。

<a id="s2.9.1-definition"></a>
<a id="291-definition"></a>

<a id="generators-definition"></a>

#### 2.9.1 定义

生成器函数返回一个迭代器，每执行一次 yield 语句就产出一个值。产出值后，生成器函数的运行状态会挂起，直到需要下一个值。

<a id="s2.9.2-pros"></a>
<a id="292-pros"></a>

<a id="generators-pros"></a>

#### 2.9.2 优点

每次调用都能保留局部变量和控制流的状态，代码更简单。与一次性创建完整值列表的函数相比，生成器占用的内存更少。

<a id="s2.9.3-cons"></a>
<a id="293-cons"></a>

<a id="generators-cons"></a>

#### 2.9.3 缺点

在生成器耗尽或其自身被垃圾回收之前，其中的局部变量不会被垃圾回收。

<a id="s2.9.4-decision"></a>
<a id="294-decision"></a>

<a id="generators-decision"></a>

#### 2.9.4 结论

可以使用。生成器函数的文档字符串用“Yields:”代替“Returns:”。

如果生成器管理开销较大的资源，请务必强制执行清理。

用上下文管理器包装生成器是一种很好的清理方式，参见 [PEP-0533](https://peps.python.org/pep-0533/)。

<a id="s2.10-lambda-functions"></a>
<a id="210-lambda-functions"></a>

<a id="lambdas"></a>

### 2.10 Lambda 函数

适用于单行代码。优先使用生成器表达式，少将 `map()` 或 `filter()` 与 `lambda` 搭配使用。

<a id="s2.10.1-definition"></a>
<a id="2101-definition"></a>

<a id="lambdas-definition"></a>

#### 2.10.1 定义

Lambda 用表达式定义匿名函数，无须使用语句。

<a id="s2.10.2-pros"></a>
<a id="2102-pros"></a>

<a id="lambdas-pros"></a>

#### 2.10.2 优点

方便。

<a id="s2.10.3-cons"></a>
<a id="2103-cons"></a>

<a id="lambdas-cons"></a>

#### 2.10.3 缺点

比局部函数更难阅读和调试。没有名称使堆栈跟踪更难理解。由于函数只能包含一个表达式，表达能力有限。

<a id="s2.10.4-decision"></a>
<a id="2104-decision"></a>

<a id="lambdas-decision"></a>

#### 2.10.4 结论

允许使用 lambda。如果 lambda 函数内的代码跨越多行或长度超过 60 到 80 个字符，定义成普通[嵌套函数](#lexical-scoping)可能更好。

对于乘法等常见运算，用 `operator` 模块中的函数替代 lambda 函数。例如，优先使用 `operator.mul`，少用 `lambda x, y: x * y`。

<a id="s2.11-conditional-expressions"></a>
<a id="211-conditional-expressions"></a>

<a id="conditional-expressions"></a>

### 2.11 条件表达式

简单情况下可以使用。

<a id="s2.11.1-definition"></a>
<a id="2111-definition"></a>

<a id="conditional-expressions-definition"></a>

#### 2.11.1 定义

条件表达式（有时称为“三元运算符”）提供了比 if 语句更简短的语法。例如 `x = 1 if cond else 2`。

<a id="s2.11.2-pros"></a>
<a id="2112-pros"></a>

<a id="conditional-expressions-pros"></a>

#### 2.11.2 优点

比 if 语句更简短方便。

<a id="s2.11.3-cons"></a>
<a id="2113-cons"></a>

<a id="conditional-expressions-cons"></a>

#### 2.11.3 缺点

可能比 if 语句更难阅读。表达式很长时，条件可能不易找到。

<a id="s2.11.4-decision"></a>
<a id="2114-decision"></a>

<a id="conditional-expressions-decision"></a>

#### 2.11.4 结论

简单情况下可以使用。各部分（真值表达式、if 表达式、else 表达式）都必须各自能写在一行内。情况更复杂时使用完整的 if 语句。

<div class='goodcode'></div>

```python
Yes:
    one_line = 'yes' if predicate(value) else 'no'
    slightly_split = ('yes' if predicate(value)
                      else 'no, nein, nyet')
    the_longest_ternary_style_that_can_be_done = (
        'yes, true, affirmative, confirmed, correct'
        if predicate(value)
        else 'no, false, negative, nay')
```

<div class='badcode'></div>

```python
No:
    bad_line_breaking = ('yes' if predicate(value) else
                         'no')
    portion_too_long = ('yes'
                        if some_long_module.some_long_predicate_function(
                            really_long_variable_name)
                        else 'no, false, negative, nay')
```

<a id="s2.12-default-argument-values"></a>
<a id="212-default-argument-values"></a>

<a id="default-arguments"></a>

### 2.12 参数默认值

大多数情况下可以使用。

<a id="s2.12.1-definition"></a>
<a id="2121-definition"></a>

<a id="default-arguments-definition"></a>

#### 2.12.1 定义

可以为函数参数列表末尾的变量指定值，如 `def foo(a, b=0):`。如果调用 `foo` 时只传一个实参，`b` 就设为 0。如果传入两个实参，`b` 的值就是第二个实参。

<a id="s2.12.2-pros"></a>
<a id="2122-pros"></a>

<a id="default-arguments-pros"></a>

#### 2.12.2 优点

函数通常会使用许多默认值，偶尔才需要覆盖。参数默认值让这件事变得简单，无须为少数例外定义大量函数。由于 Python 不支持方法或函数重载，默认参数也是“模拟”重载行为的简单方式。

<a id="s2.12.3-cons"></a>
<a id="2123-cons"></a>

<a id="default-arguments-cons"></a>

#### 2.12.3 缺点

默认参数只在模块加载时求值一次。如果参数是列表或字典等可变对象，可能产生问题。如果函数修改了对象（如在列表中追加元素），默认值也随之改变。

<a id="s2.12.4-decision"></a>
<a id="2124-decision"></a>

<a id="default-arguments-decision"></a>

#### 2.12.4 结论

可以使用，但要注意以下限制。

不要在函数或方法定义中用可变对象作为默认值。

<div class='goodcode'></div>

```python
Yes: def foo(a, b=None):
         if b is None:
             b = []
Yes: def foo(a, b: Sequence | None = None):
         if b is None:
             b = []
Yes: def foo(a, b: Sequence = ()):  # Empty tuple OK since tuples are immutable.
         ...
```

<div class='badcode'></div>

```python
from absl import flags
_FOO = flags.DEFINE_string(...)

No:  def foo(a, b=[]):
         ...
No:  def foo(a, b=time.time()):  # Is `b` supposed to represent when this module was loaded?
         ...
No:  def foo(a, b=_FOO.value):  # sys.argv has not yet been parsed...
         ...
No:  def foo(a, b: Mapping = {}):  # Could still get passed to unchecked code.
         ...
```

<a id="s2.13-properties"></a>
<a id="213-properties"></a>

<a id="properties"></a>

### 2.13 属性（property）

对于获取或设置时只需简单计算或逻辑的属性，可以用 property 控制访问。property 的实现必须符合人们对普通属性访问的普遍预期，即开销小、逻辑直接、行为不出人意料。

<a id="s2.13.1-definition"></a>
<a id="2131-definition"></a>

<a id="properties-definition"></a>

#### 2.13.1 定义

将获取和设置属性的方法调用包装成标准属性访问的方式。

<a id="s2.13.2-pros"></a>
<a id="2132-pros"></a>

<a id="properties-pros"></a>

#### 2.13.2 优点

*   可以提供属性访问和赋值的 API，无须调用[取值和设值](#getters-and-setters)方法。
*   可以用来将属性设为只读。
*   允许延迟计算。
*   当类的内部实现独立于使用者演进时，可以保持公开接口不变。

<a id="s2.13.3-cons"></a>
<a id="2133-cons"></a>

<a id="properties-cons"></a>

#### 2.13.3 缺点

*   与运算符重载类似，可能隐藏副作用。
*   可能使子类的行为难以理解。

<a id="s2.13.4-decision"></a>
<a id="2134-decision"></a>

<a id="properties-decision"></a>

#### 2.13.4 结论

允许使用 property，但与运算符重载一样，只应在必要时使用，且行为应符合一般属性访问的预期。其他情况遵循[取值器和设值器](#getters-and-setters)的规则。

例如，不能只用 property 获取和设置某个内部属性。这里没有任何计算，property 就没有必要（[直接公开属性即可](#getters-and-setters)）。相比之下，可以用 property 控制属性访问或计算*简单*的派生值，因为其逻辑简单，行为符合预期。

应使用 `@property` [装饰器](#s2.17-function-and-method-decorators)创建 property。手动实现属性描述符属于[高级特性](#power-features)。

涉及 property 的继承行为可能不够直观。对于子类可能需要重写和扩展的计算，不要用 property 实现。

<a id="s2.14-truefalse-evaluations"></a>
<a id="214-truefalse-evaluations"></a>

<a id="truefalse-evaluations"></a>

### 2.14 真值判断

尽量利用“隐式”假值（有几项注意事项）。

<a id="s2.14.1-definition"></a>
<a id="2141-definition"></a>

<a id="truefalse-evaluations-definition"></a>

#### 2.14.1 定义

在布尔上下文中，Python 会将某些值视为 `False`。一条简单的经验法则是，所有“空”值都视为假，因此 `0, None, [], {}, ''` 在布尔上下文中均为假。

<a id="s2.14.2-pros"></a>
<a id="2142-pros"></a>

<a id="truefalse-evaluations-pros"></a>

#### 2.14.2 优点

利用 Python 布尔语义的条件更易读，也更不容易出错。大多数情况下，执行速度也更快。

<a id="s2.14.3-cons"></a>
<a id="2143-cons"></a>

<a id="truefalse-evaluations-cons"></a>

#### 2.14.3 缺点

C/C++ 开发者可能觉得这种写法奇怪。

<a id="s2.14.4-decision"></a>
<a id="2144-decision"></a>

<a id="truefalse-evaluations-decision"></a>

#### 2.14.4 结论

尽可能使用“隐式”假值，如用 `if foo:` 代替 `if foo != []:`。不过请记住以下注意事项。

-   始终用 `if foo is None:`（或 `is not None`）检查值是否为 `None`。例如，检查默认值为 `None` 的变量或参数是否被设成了其他值时，应这样做。新值在布尔上下文中也可能是假值！

-   绝不要用 `==` 将布尔变量与 `False` 比较。请改用 `if not x:`。如果需要区分 `False` 和 `None`，就把表达式组合起来，例如 `if not x and x is not None:`。

-   对于序列（字符串、列表、元组），利用空序列为假这一特性。因此，相比 `if len(seq):` 和 `if not len(seq):`，分别优先使用 `if seq:` 和 `if not seq:`。

-   处理整数时，使用隐式假值的风险可能大于收益（例如意外把 `None` 当成 0）。如果已知某个值是整数（且并非 `len()` 的结果），可以直接将其与整数 0 比较。

    <div class='goodcode'></div>

    ```python
    Yes: if not users:
             print('no users')

         if i % 10 == 0:
             self.handle_multiple_of_ten()

         def f(x=None):
             if x is None:
                 x = []
    ```

    <div class='badcode'></div>

    ```python
    No:  if len(users) == 0:
             print('no users')

         if not i % 10:
             self.handle_multiple_of_ten()

         def f(x=None):
             x = x or []
    ```

-   注意，`'0'`（即字符串形式的 `0`）的真值为真。

-   注意，NumPy 数组在隐式布尔上下文中可能抛出异常。检查 `np.array` 是否为空时，优先使用 `.size` 属性（如 `if not users.size`）。

<a id="s2.16-lexical-scoping"></a>
<a id="216-lexical-scoping"></a>

<a id="lexical-scoping"></a>

### 2.16 词法作用域

可以使用。

<a id="s2.16.1-definition"></a>
<a id="2161-definition"></a>

<a id="lexical-scoping-definition"></a>

#### 2.16.1 定义

Python 的嵌套函数可以引用外围函数中定义的变量，但不能给它们赋值。变量绑定按词法作用域解析，即由静态程序文本决定。块内只要有对某个名称的赋值，Python 就会把对该名称的所有引用都视为对局部变量的引用，即使用法出现在赋值之前。如果存在 global 声明，该名称则被视为全局变量。

下面是使用这一特性的例子。

<div class='goodcode'></div>

```python
def get_adder(summand1: float) -> Callable[[float], float]:
    """Returns a function that adds numbers to a given number."""
    def adder(summand2: float) -> float:
        return summand1 + summand2

    return adder
```

<a id="s2.16.2-pros"></a>
<a id="2162-pros"></a>

<a id="lexical-scoping-pros"></a>

#### 2.16.2 优点

往往能使代码更清晰、更优雅。熟悉 Lisp 和 Scheme（以及 Haskell、ML 等）的程序员尤其会感到亲切。

<a id="s2.16.3-cons"></a>
<a id="2163-cons"></a>

<a id="lexical-scoping-cons"></a>

#### 2.16.3 缺点

可能导致令人困惑的错误，如下面这个基于 [PEP-0227](https://peps.python.org/pep-0227/) 的例子。

<div class='badcode'></div>

```python
i = 4
def foo(x: Iterable[int]):
    def bar():
        print(i, end='')
    # ...
    # A bunch of code here
    # ...
    for i in x:  # Ah, i *is* local to foo, so this is what bar sees
        print(i, end='')
    bar()
```

因此 `foo([1, 2, 3])` 会打印 `1 2 3 3`，而非 `1 2 3 4`。

<a id="s2.16.4-decision"></a>
<a id="2164-decision"></a>

<a id="lexical-scoping-decision"></a>

#### 2.16.4 结论

可以使用。

<a id="s2.17-function-and-method-decorators"></a>
<a id="217-function-and-method-decorators"></a>
<a id="function-and-method-decorators"></a>

<a id="decorators"></a>

### 2.17 函数和方法装饰器

仅在有明确好处时审慎使用装饰器。避免使用 `staticmethod`，限制使用 `classmethod`。

<a id="s2.17.1-definition"></a>
<a id="2171-definition"></a>

<a id="decorators-definition"></a>

#### 2.17.1 定义

[函数和方法装饰器](https://docs.python.org/3/glossary.html#term-decorator)（又称“`@` 记法”）。一种常见装饰器是 `@property`，用于把普通方法转换为动态计算的属性。装饰器语法也允许用户自定义装饰器。具体来说，对于某个函数 `my_decorator`，以下写法：

<div class='goodcode'></div>

```python
class C:
    @my_decorator
    def method(self):
        # method body ...
```

等价于：

<div class='goodcode'></div>

```python
class C:
    def method(self):
        # method body ...
    method = my_decorator(method)
```

<a id="s2.17.2-pros"></a>
<a id="2172-pros"></a>

<a id="decorators-pros"></a>

#### 2.17.2 优点

可以优雅地指定对方法的某种变换，如消除重复代码、强制维持不变量等。

<a id="s2.17.3-cons"></a>
<a id="2173-cons"></a>

<a id="decorators-cons"></a>

#### 2.17.3 缺点

装饰器可以对函数的参数或返回值执行任意操作，产生出人意料的隐式行为。另外，装饰器在对象定义时执行。对于模块级对象（类、模块函数等），这发生在导入时。装饰器代码一旦失败，几乎无法恢复。

<a id="s2.17.4-decision"></a>
<a id="2174-decision"></a>

<a id="decorators-decision"></a>

#### 2.17.4 结论

仅在有明确好处时审慎使用装饰器。装饰器应遵循与函数相同的导入和命名规则。装饰器的文档字符串应明确说明该函数是装饰器。为装饰器编写单元测试。

避免在装饰器本身引入外部依赖（如文件、套接字、数据库连接等），因为装饰器运行时（导入时，可能由 `pydoc` 或其他工具触发）这些依赖未必可用。传入有效参数调用装饰器时，应尽可能保证在所有情况下都能成功。

装饰器是“顶层代码”的一种特例。更多讨论见 [main](#s3.17-main)。

除非为了与现有库定义的 API 集成而别无选择，否则切勿使用 `staticmethod`。请改写为模块级函数。

只有在编写具名构造函数或修改必要全局状态（如进程级缓存）的类专属例程时，才使用 `classmethod`。

<a id="s2.18-threading"></a>
<a id="218-threading"></a>

<a id="threading"></a>

### 2.18 多线程

不要依赖内置类型操作的原子性。

虽然字典等 Python 内置数据类型的操作看起来具有原子性，但在某些边界情况下并非如此（如 `__hash__` 或 `__eq__` 实现为 Python 方法时），因此不要依赖其原子性。也不要依赖变量赋值的原子性（因为它又依赖字典）。

线程间传递数据优先使用 `queue` 模块的 `Queue` 数据类型。否则，使用 `threading` 模块及其锁原语。优先使用条件变量和 `threading.Condition`，少用更底层的锁。

<a id="s2.19-power-features"></a>
<a id="219-power-features"></a>

<a id="power-features"></a>

### 2.19 高级特性

避免使用这些特性。

<a id="s2.19.1-definition"></a>
<a id="2191-definition"></a>

<a id="power-features-definition"></a>

#### 2.19.1 定义

Python 是一种极其灵活的语言，提供许多高级特性，如自定义元类、访问字节码、即时编译、动态继承、更改对象的父级、导入技巧、反射（如 `getattr()` 的某些用法）、修改系统内部机制，以及用 `__del__` 方法实现自定义清理等。

<a id="s2.19.2-pros"></a>
<a id="2192-pros"></a>

<a id="power-features-pros"></a>

#### 2.19.2 优点

这些语言特性功能强大，可以使代码更紧凑。

<a id="s2.19.3-cons"></a>
<a id="2193-cons"></a>

<a id="power-features-cons"></a>

#### 2.19.3 缺点

即使并非绝对必要，人们也很容易被这些“酷炫”的特性吸引。底层使用少见特性的代码更难阅读、理解和调试。原作者一开始可能不觉得，但回过头再看时，往往会发现它比更长却更直白的代码更难处理。

<a id="s2.19.4-decision"></a>
<a id="2194-decision"></a>

<a id="power-features-decision"></a>

#### 2.19.4 结论

避免在代码中使用这些特性。

可以使用内部采用这些特性的标准库模块和类（如 `abc.ABCMeta`、`dataclasses` 和 `enum`）。

<a id="s2.20-modern-python"></a>
<a id="220-modern-python"></a>

<a id="modern-python"></a>

### 2.20 现代 Python 中的 from \_\_future\_\_ 导入

新版语言的语义变化可能需要通过特殊的 future 导入才能启用，这样可以在旧版运行时中按文件启用。

<a id="s2.20.1-definition"></a>
<a id="2201-definition"></a>

<a id="modern-python-definition"></a>

#### 2.20.1 定义

通过 `from __future__ import` 语句开启一些较新的特性，可以提前使用预期会在未来 Python 版本中出现的功能。

<a id="s2.20.2-pros"></a>
<a id="2202-pros"></a>

<a id="modern-python-pros"></a>

#### 2.20.2 优点

实践证明，这能让运行时版本升级更加平稳，因为可以逐个文件修改，同时声明兼容性并防止这些文件出现功能回退。现代写法更易维护，因为不容易积累会在日后升级运行时时造成麻烦的技术债务。

<a id="s2.20.3-cons"></a>
<a id="2203-cons"></a>

<a id="modern-python-cons"></a>

#### 2.20.3 缺点

在引入所需 future 语句之前的老版本解释器上，这类代码可能无法运行。需要兼顾老版本的情况更常见于必须支持极多种环境的项目。

<a id="s2.20.4-decision"></a>
<a id="2204-decision"></a>

<a id="modern-python-decision"></a>

#### 2.20.4 结论

<a id="from-future-imports"></a>

##### from \_\_future\_\_ 导入

鼓励使用 `from __future__ import` 语句，让特定源文件现在就能使用更现代的 Python 语法特性。不再需要支持必须通过 `__future__` 导入才能启用这些特性的版本时，可以随时删除相应代码行。

如果代码可能在低至 3.5 的版本上执行，而非仅在 3.7 及以上版本执行，请导入以下内容。

<div class='goodcode'></div>

```python
from __future__ import generator_stop
```

更多信息参见 [Python future 语句定义](https://docs.python.org/3/library/__future__.html)文档。

在确信代码只会用于足够新的环境之前，请不要删除这些导入。即使当前代码尚未使用某个 future 导入启用的特性，在文件中保留它也能防止后续修改无意间依赖旧版行为。

其他 `from __future__` 导入语句可酌情使用。

<a id="s2.21-type-annotated-code"></a>
<a id="s2.21-typed-code"></a>
<a id="221-type-annotated-code"></a>
<a id="typed-code"></a>

<a id="typed-code"></a>

### 2.21 带类型注解的代码

可以用[类型提示](https://docs.python.org/3/library/typing.html)标注 Python 代码。构建时使用 [pyrefly](https://pyrefly.org/) 等工具检查类型。大多数情况下，只要可行，就将类型注解写在源文件中。对于第三方模块或扩展模块，注解可以写在[存根 `.pyi` 文件](https://peps.python.org/pep-0484/#stub-files)中。

<a id="s2.21.1-definition"></a>
<a id="2211-definition"></a>

<a id="typed-code-definition"></a>

#### 2.21.1 定义

类型注解（也称“类型提示”）用于函数或方法的参数和返回值。

<div class='goodcode'></div>

```python
def func(a: int) -> list[int]:
```

也可以用类似语法声明变量类型。

<div class='goodcode'></div>

```python
a: SomeType = some_func()
```

<a id="s2.21.2-pros"></a>
<a id="2212-pros"></a>

<a id="typed-code-pros"></a>

#### 2.21.2 优点

类型注解提高代码的可读性和可维护性。类型检查器能在构建时提前发现许多运行时错误，并限制对[高级特性](#power-features)的使用。

<a id="s2.21.3-cons"></a>
<a id="2213-cons"></a>

<a id="typed-code-cons"></a>

#### 2.21.3 缺点

必须及时更新类型声明。你认为正确的代码可能会被报告类型错误。使用类型检查器也可能限制对[高级特性](#power-features)的使用。

<a id="s2.21.4-decision"></a>
<a id="2214-decision"></a>

<a id="typed-code-decision"></a>

#### 2.21.4 结论

强烈建议在更新代码时启用 Python 类型分析。添加或修改公开 API 时，请加入类型注解并在构建系统中启用类型检查。由于静态分析对 Python 来说还比较新，我们理解某些项目可能因不希望出现的副作用（如类型推断错误）而无法采用它。在这种情况下，鼓励作者酌情在 BUILD 文件或代码本身中添加带 TODO 或缺陷链接的注释，说明当前阻碍采用类型注解的问题。

<a id="s3-python-style-rules"></a>
<a id="3-python-style-rules"></a>

<a id="python-style-rules"></a>

## 3 Python 风格规则

<a id="s3.1-semicolons"></a>
<a id="31-semicolons"></a>

<a id="semicolons"></a>

### 3.1 分号

不要用分号结束一行，也不要用分号将两条语句写在同一行。

<a id="s3.2-line-length"></a>
<a id="32-line-length"></a>

<a id="line-length"></a>

### 3.2 行长

每行最多 *80 个字符*。

以下情况明确不受 80 个字符的限制。

-   很长的导入语句。
-   注释中的网址、路径名或长选项。
-   不含空白且不便跨行拆分的模块级长字符串常量，如网址或路径名。
-   禁用 Pylint 检查的注释（如 `# pylint: disable=invalid-name`）。

不要用反斜杠[显式续行](https://docs.python.org/3/reference/lexical_analysis.html#explicit-line-joining)。

请利用 Python 在[圆括号、方括号和花括号内隐式拼接行](http://docs.python.org/reference/lexical_analysis.html#implicit-line-joining)的机制。必要时，可以在表达式外多加一对圆括号。

注意，此规则不禁止在字符串内用反斜杠转义换行符（见[下文](#strings)）。

<div class='goodcode'></div>

```python
Yes: foo_bar(self, width, height, color='black', design=None, x='foo',
             emphasis=None, highlight=0)
```

<div class='goodcode'></div>

```python

Yes: if (width == 0 and height == 0 and
         color == 'red' and emphasis == 'strong'):

     (bridge_questions.clarification_on
      .average_airspeed_of.unladen_swallow) = 'African or European?'

     with (
         very_long_first_expression_function() as spam,
         very_long_second_expression_function() as beans,
         third_thing() as eggs,
     ):
       place_order(eggs, beans, spam, beans)
```

<div class='badcode'></div>

```python

No:  if width == 0 and height == 0 and \
         color == 'red' and emphasis == 'strong':

     bridge_questions.clarification_on \
         .average_airspeed_of.unladen_swallow = 'African or European?'

     with very_long_first_expression_function() as spam, \
           very_long_second_expression_function() as beans, \
           third_thing() as eggs:
       place_order(eggs, beans, spam, beans)
```

字符串字面量无法写在一行内时，用圆括号隐式拼接各行。

<div class='goodcode'></div>

```python
x = ('This will build a very long long '
     'long long long long long long string')
```

优先在尽可能高的语法层级断行。如果必须断行两次，两次都应在同一语法层级断开。

<div class='goodcode'></div>

```python
Yes: bridgekeeper.answer(
         name="Arthur", quest=questlib.find(owner="Arthur", perilous=True))

     answer = (a_long_line().of_chained_methods()
               .that_eventually_provides().an_answer())

     if (
         config is None
         or 'editor.language' not in config
         or config['editor.language'].use_spaces is False
     ):
       use_tabs()
```

<div class='badcode'></div>

```python
No: bridgekeeper.answer(name="Arthur", quest=questlib.find(
        owner="Arthur", perilous=True))

    answer = a_long_line().of_chained_methods().that_eventually_provides(
        ).an_answer()

    if (config is None or 'editor.language' not in config or config[
        'editor.language'].use_spaces is False):
      use_tabs()

```

注释中的长网址必要时可独占一行。

<div class='goodcode'></div>

```python
Yes:  # See details at
      # http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html
```

<div class='badcode'></div>

```python
No:  # See details at
     # http://www.example.com/us/developer/documentation/api/content/\
     # v2.0/csv_file_name_extension_full_specification.html
```

请留意上面续行示例中各元素的缩进，解释见[缩进](#s3.4-indentation)一节。

[文档字符串](#docstrings)的摘要行必须遵守 80 个字符的限制。

其他情况下，如果某行超过 80 个字符，且 [Black](https://github.com/psf/black) 或 [Pyink](https://github.com/google/pyink) 自动格式化工具也无法将其缩短到限制之内，则允许该行超出上限。鼓励作者在合理时参照以上说明手动断行。

<a id="s3.3-parentheses"></a>
<a id="33-parentheses"></a>

<a id="parentheses"></a>

### 3.3 圆括号

谨慎使用圆括号。

可以用圆括号括起元组，但不强制要求。除非用于隐式续行或表示元组，否则不要在 return 语句或条件语句中使用圆括号。

<div class='goodcode'></div>

```python
Yes: if foo:
         bar()
     while x:
         x = bar()
     if x and y:
         bar()
     if not x:
         bar()
     # For a 1 item tuple the ()s are more visually obvious than the comma.
     onesie = (foo,)
     return foo
     return spam, beans
     return (spam, beans)
     for (x, y) in dict.items(): ...
```

<div class='badcode'></div>

```python
No:  if (x):
         bar()
     if not(x):
         bar()
     return (foo)
```

<a id="s3.4-indentation"></a>
<a id="34-indentation"></a>

<a id="indentation"></a>

### 3.4 缩进

代码块用 *4 个空格*缩进。

切勿使用制表符。隐式续行时，折行后的元素应垂直对齐（见[行长示例](#s3.2-line-length)），或使用 4 个空格的悬挂缩进。右括号（圆括号、方括号或花括号）可以放在表达式末尾，也可以独占一行，独占一行时应与对应左括号所在行的缩进一致。

<div class='goodcode'></div>

```python
Yes:   # Aligned with opening delimiter.
       foo = long_function_name(var_one, var_two,
                                var_three, var_four)
       meal = (spam,
               beans)

       # Aligned with opening delimiter in a dictionary.
       foo = {
           'long_dictionary_key': value1 +
                                  value2,
           ...
       }

       # 4-space hanging indent; nothing on first line.
       foo = long_function_name(
           var_one, var_two, var_three,
           var_four)
       meal = (
           spam,
           beans)

       # 4-space hanging indent; nothing on first line,
       # closing parenthesis on a new line.
       foo = long_function_name(
           var_one, var_two, var_three,
           var_four
       )
       meal = (
           spam,
           beans,
       )

       # 4-space hanging indent in a dictionary.
       foo = {
           'long_dictionary_key':
               long_dictionary_value,
           ...
       }
```

<div class='badcode'></div>

```python
No:    # Stuff on first line forbidden.
       foo = long_function_name(var_one, var_two,
           var_three, var_four)
       meal = (spam,
           beans)

       # 2-space hanging indent forbidden.
       foo = long_function_name(
         var_one, var_two, var_three,
         var_four)

       # No hanging indent in a dictionary.
       foo = {
           'long_dictionary_key':
           long_dictionary_value,
           ...
       }
```

<a id="s3.4.1-trailing-comma"></a>
<a id="s3.4.1-trailing-commas"></a>
<a id="s3.4.1-trailing_comma"></a>
<a id="s3.4.1-trailing_commas"></a>
<a id="341-trailing_comma"></a>
<a id="341-trailing_commas"></a>
<a id="trailing_comma"></a>
<a id="trailing_commas"></a>

<a id="trailing-comma"></a>

#### 3.4.1 元素序列需要尾随逗号吗？

仅当容器的结束符 `]`、`)` 或 `}` 与最后一个元素不在同一行，或元组只有一个元素时，才建议在元素序列末尾加逗号。尾随逗号也是给 Python 自动格式化工具 [Black](https://github.com/psf/black) 或 [Pyink](https://github.com/google/pyink) 的提示。最后一个元素后出现 `,` 时，工具会自动把容器格式化为每行一个元素。

<div class='goodcode'></div>

```python
Yes:   golomb3 = [0, 1, 3]
       golomb4 = [
           0,
           1,
           4,
           6,
       ]
```

<div class='badcode'></div>

```python
No:    golomb4 = [
           0,
           1,
           4,
           6,]
```

<a id="s3.5-blank-lines"></a>
<a id="35-blank-lines"></a>

<a id="blank-lines"></a>

### 3.5 空行

顶层定义之间留两个空行，无论定义的是函数还是类。方法定义之间，以及 `class` 的文档字符串和第一个方法之间，留一个空行。`def` 所在行之后不留空行。函数或方法内部可酌情留单个空行。

空行无须紧挨定义。例如，紧挨在函数、类或方法定义前放置相关注释就很合理。也请考虑把注释放入文档字符串是否更有用。

<a id="s3.6-whitespace"></a>
<a id="36-whitespace"></a>

<a id="whitespace"></a>

### 3.6 空白

标点周围的空格遵循标准排版规则。

圆括号、方括号或花括号的内侧不留空格。

<div class='goodcode'></div>

```python
Yes: spam(ham[1], {'eggs': 2}, [])
```

<div class='badcode'></div>

```python
No:  spam( ham[ 1 ], { 'eggs': 2 }, [ ] )
```

逗号、分号或冒号前不留空格。除非位于行尾，否则逗号、分号或冒号后要留空格。

<div class='goodcode'></div>

```python
Yes: if x == 4:
         print(x, y)
     x, y = y, x
```

<div class='badcode'></div>

```python
No:  if x == 4 :
         print(x , y)
     x , y = y , x
```

开始参数列表、索引或切片的左圆括号或左方括号前不留空格。

<div class='goodcode'></div>

```python
Yes: spam(1)
```

<div class='badcode'></div>

```python
No:  spam (1)
```

<div class='goodcode'></div>

```python
Yes: dict['key'] = list[index]
```

<div class='badcode'></div>

```python
No:  dict ['key'] = list [index]
```

行尾不留空白。

赋值（`=`）、比较（`==, <, >, !=, <>, <=, >=, in, not in, is, is not`）和布尔运算（`and, or, not`）的二元运算符两侧各留一个空格。算术运算符（`+`、`-`、`*`、`/`、`//`、`%`、`**`、`@`）两侧是否加空格，请自行判断。

<div class='goodcode'></div>

```python
Yes: x == 1
```

<div class='badcode'></div>

```python
No:  x<1
```

传递关键字实参或定义参数默认值时，绝不在 `=` 两侧加空格。唯一的例外是[存在类型注解时](#typing-default-values)，参数默认值前的 `=` 两侧*要*加空格。

<div class='goodcode'></div>

```python
Yes: def complex(real, imag=0.0): return Magic(r=real, i=imag)
Yes: def complex(real, imag: float = 0.0): return Magic(r=real, i=imag)
```

<div class='badcode'></div>

```python
No:  def complex(real, imag = 0.0): return Magic(r = real, i = imag)
No:  def complex(real, imag: float=0.0): return Magic(r = real, i = imag)
```

不要用空格将相邻几行的词法单元垂直对齐，这会增加维护负担（适用于 `:`、`#`、`=` 等）。

<div class='goodcode'></div>

```python
Yes:
  foo = 1000  # comment
  long_name = 2  # comment that should not be aligned

  dictionary = {
      'foo': 1,
      'long_name': 2,
  }
```

<div class='badcode'></div>

```python
No:
  foo       = 1000  # comment
  long_name = 2     # comment that should not be aligned

  dictionary = {
      'foo'      : 1,
      'long_name': 2,
  }
```

<a id="Python_Interpreter"></a>
<a id="s3.7-shebang-line"></a>
<a id="37-shebang-line"></a>

<a id="shebang-line"></a>

### 3.7 Shebang 行

大多数 `.py` 文件无须以 `#!` 行开头。根据 [PEP-394](https://peps.python.org/pep-0394/)，程序的主文件以 `#!/usr/bin/env python3`（支持虚拟环境）或 `#!/usr/bin/python3` 开头。

内核用此行找到 Python 解释器，而 Python 在导入模块时会忽略它。只有计划直接执行的文件才需要此行。

<a id="s3.8-comments-and-docstrings"></a>
<a id="s3.8-comments"></a>
<a id="38-comments-and-docstrings"></a>

<a id="documentation"></a>

### 3.8 注释和文档字符串

务必为模块、函数、方法的文档字符串和行内注释采用正确的风格。

<a id="s3.8.1-comments-in-doc-strings"></a>
<a id="381-docstrings"></a>
<a id="comments-in-doc-strings"></a>

<a id="docstrings"></a>

#### 3.8.1 文档字符串

Python 使用*文档字符串*为代码编写说明。文档字符串是作为包、模块、类或函数的第一条语句出现的字符串。这些字符串可以通过对象的 `__doc__` 成员自动提取，供 `pydoc` 使用。（试着对模块运行 `pydoc`，看看效果。）文档字符串一律采用三个双引号 `"""` 的格式（依照 [PEP 257](https://peps.python.org/pep-0257/)）。开头应有一行摘要（不超过 80 个字符的一个物理行），以句号、问号或感叹号结尾。若要补充更多内容（鼓励这样做），必须先留一个空行，再从与首行第一个引号相同的列开始写其余内容。下文还有更多关于文档字符串的格式规则。

<a id="s3.8.2-comments-in-modules"></a>
<a id="382-modules"></a>
<a id="comments-in-modules"></a>

<a id="module-docs"></a>

#### 3.8.2 模块

每个文件都应包含标准许可声明。根据项目所用的许可证（如 Apache 2.0、BSD、LGPL、GPL）选择适当的模板。

文件开头应有一段文档字符串，说明模块的内容和用法。

<div class='goodcode'></div>

```python
"""A one-line summary of the module or program, terminated by a period.

Leave one blank line.  The rest of this docstring should contain an
overall description of the module or program.  Optionally, it may also
contain a brief description of exported classes and functions and/or usage
examples.

Typical usage example:

  foo = ClassFoo()
  bar = foo.function_bar()
"""
```

<a id="s3.8.2.1-test-modules"></a>

<a id="test-docs"></a>

##### 3.8.2.1 测试模块

测试模块无须模块级文档字符串。`unittest.TestCase` 的子类无须类文档字符串，`unittest.TestCase` 子类中的 `test_` 方法也无须方法文档字符串。只重复类名或方法名的文档字符串应省略。

如果文档字符串能提供额外信息，就应加上，例如说明如何运行测试的具体细节，或解释不常见的初始化模式或外部依赖。

<div class='goodcode'></div>

```python
"""This blaze test uses golden files.

You can update those files by running
`blaze run //foo/bar:foo_test -- --update_golden_files` from the `google3`
directory.
"""
```

不要使用不提供任何新信息的文档字符串。

<div class='badcode'></div>

```python
"""Tests for foo.bar."""
```

或

<div class='badcode'></div>

```python
  def test_foo_is_barred(self):
    """Tests that bar is applied to foo."""
```

<a id="s3.8.3-functions-and-methods"></a>
<a id="383-functions-and-methods"></a>
<a id="functions-and-methods"></a>

<a id="function-docs"></a>

#### 3.8.3 函数和方法

本节中的“函数”涵盖方法、函数、生成器和 property。

凡是具备以下一个或多个特征的函数，都必须有文档字符串。

-   属于公开 API。
-   规模不小。
-   逻辑不直观。

文档字符串应提供足够的信息，让人无须阅读函数实现就能调用它。它应说明函数的调用语法和语义，通常无须涉及实现细节，除非这些细节关系到如何使用函数。例如，如果函数的副作用是修改某个参数，就应在文档字符串中说明。其他与调用者无关、微妙但重要的实现细节，最好写成相应代码旁的注释，避免放进函数文档字符串。

文档字符串可以采用描述式（`"""Fetches rows from a Bigtable."""`）或祈使式（`"""Fetch rows from a Bigtable."""`），但同一文件内应保持一致。`@property` 数据描述符的文档字符串应与属性或<a href="#doc-function-args">函数参数</a>的文档字符串采用相同风格（用 `"""The Bigtable path."""`，不用 `"""Returns the Bigtable path."""`）。

函数的某些方面应在下列专门的小节中说明。每节以标题行开始，标题末尾加冒号。各节除标题外都应保持 2 或 4 个空格的悬挂缩进（同一文件内保持一致）。如果函数名和签名提供的信息足够丰富，一行文档字符串就能恰当描述函数，则可以省略这些小节。

<a id="doc-function-args"></a>
[*Args:*](#doc-function-args)
:   按名称逐一列出参数。名称后接说明，中间以冒号和一个空格或换行分隔。如果说明太长，无法写在 80 个字符的一行内，应比参数名多缩进 2 或 4 个空格，形成悬挂缩进（与文件中的其他文档字符串保持一致）。代码中没有相应的类型注解时，说明应包含所需类型。如果函数接收 `*foo`（可变长度参数列表）或 `**bar`（任意关键字参数），或两者都接收，应分别列为 `*foo` 和 `**bar`。

<a id="doc-function-returns"></a>
[*Returns:*（生成器用 *Yields:*）](#doc-function-returns)
:   描述返回值的语义，包括类型注解未提供的类型信息。如果函数只返回 None，则无须此节。如果文档字符串以“Return”“Returns”“Yield”或“Yields”开头（如 `"""Returns row from Bigtable as a tuple of strings."""`），*且*首句足以描述返回值，也可省略此节。不要模仿旧式“NumPy 风格”（[示例](https://numpy.org/doc/1.24/reference/generated/numpy.linalg.qr.html)），它常把返回的元组写成多个分别命名的返回值，却只字不提元组。应这样描述：“Returns: 一个元组 (mat_a, mat_b)，其中 mat_a 是……，另一个是……”。文档字符串中的辅助名称无须与函数体内部使用的名称一致（这些名称不属于 API）。如果函数使用 `yield`（即生成器），`Yields:` 一节应记录 `next()` 返回的对象，而非调用该函数得到的生成器对象本身。

<a id="doc-function-raises"></a>
[*Raises:*](#doc-function-raises)
:   列出与接口相关的所有异常，随后给出说明。采用与 *Args:* 类似的格式，即异常名、冒号、空格或换行，并使用悬挂缩进。不应记录违反文档字符串所规定的 API 时引发的异常，否则反而会使违反 API 约定时的行为成为 API 的一部分。

<div class='goodcode'></div>

```python
def fetch_smalltable_rows(
    table_handle: smalltable.Table,
    keys: Sequence[bytes | str],
    require_all_keys: bool = False,
) -> Mapping[bytes, tuple[str, ...]]:
    """Fetches rows from a Smalltable.

    Retrieves rows pertaining to the given keys from the Table instance
    represented by table_handle.  String keys will be UTF-8 encoded.

    Args:
        table_handle: An open smalltable.Table instance.
        keys: A sequence of strings representing the key of each table
          row to fetch.  String keys will be UTF-8 encoded.
        require_all_keys: If True only rows with values set for all keys will be
          returned.

    Returns:
        A dict mapping keys to the corresponding table row data
        fetched. Each row is represented as a tuple of strings. For
        example:

        {b'Serak': ('Rigel VII', 'Preparer'),
         b'Zim': ('Irk', 'Invader'),
         b'Lrrr': ('Omicron Persei 8', 'Emperor')}

        Returned keys are always bytes.  If a key from the keys argument is
        missing from the dictionary, then that row was not found in the
        table (and require_all_keys must have been False).

    Raises:
        IOError: An error occurred accessing the smalltable.
    """
```

同样，下面这种带换行的 `Args:` 写法也允许使用。

<div class='goodcode'></div>

```python
def fetch_smalltable_rows(
    table_handle: smalltable.Table,
    keys: Sequence[bytes | str],
    require_all_keys: bool = False,
) -> Mapping[bytes, tuple[str, ...]]:
    """Fetches rows from a Smalltable.

    Retrieves rows pertaining to the given keys from the Table instance
    represented by table_handle.  String keys will be UTF-8 encoded.

    Args:
      table_handle:
        An open smalltable.Table instance.
      keys:
        A sequence of strings representing the key of each table row to
        fetch.  String keys will be UTF-8 encoded.
      require_all_keys:
        If True only rows with values set for all keys will be returned.

    Returns:
      A dict mapping keys to the corresponding table row data
      fetched. Each row is represented as a tuple of strings. For
      example:

      {b'Serak': ('Rigel VII', 'Preparer'),
       b'Zim': ('Irk', 'Invader'),
       b'Lrrr': ('Omicron Persei 8', 'Emperor')}

      Returned keys are always bytes.  If a key from the keys argument is
      missing from the dictionary, then that row was not found in the
      table (and require_all_keys must have been False).

    Raises:
      IOError: An error occurred accessing the smalltable.
    """
```

被装饰函数的文档字符串必须说明应用装饰器后函数的行为，因为这才是调用者会观察到的行为。

<div class='goodcode'></div>

```python
@contextlib.contextmanager
def read_from_remote_filesystem(url: str) -> Iterator[RemoteFile]:
    """Open a file for reading from a remote filesystem.

    Args:
      url: The address of the remote file.

    Returns:
      A context manager providing a reference to a remote file.
    """
    reader = remote_file_reader(url)
    try:
        yield reader
    finally:
        reader.close()
```

<a id="s3.8.3.1-overridden-methods"></a>

<a id="overridden-method-docs"></a>

##### 3.8.3.1 重写的方法

如果重写基类方法的方法显式使用了 [`@override`](https://typing.python.org/en/latest/spec/class-compat.html#override) 装饰器，就无须文档字符串。例外情况是重写后的行为实质性地细化了基类方法的约定，或需要提供具体细节（如记录额外的副作用）。此时重写的方法必须有文档字符串，至少说明这些差异。

<div class='goodcode'></div>

```python
from typing import override

class Parent:
  def do_something(self):
    """Parent method, includes docstring."""

# Child class, method annotated with override.
class Child(Parent):
  @override
  def do_something(self):
    pass
```

<div class='badcode'></div>

```python
# Child class, but without @override decorator, a docstring is required.
class Child(Parent):
  def do_something(self):
    pass

# Docstring is trivial, @override is sufficient to indicate that docs can be
# found in the base class.
class Child(Parent):
  @override
  def do_something(self):
    """See base class."""
```

<a id="s3.8.4-comments-in-classes"></a>
<a id="384-classes"></a>
<a id="comments-in-classes"></a>

<a id="class-docs"></a>

#### 3.8.4 类

应在类定义行下方用文档字符串描述该类。公开属性（[property](#properties) 除外）应在其中的 `Attributes` 一节说明，格式与[函数的 `Args`](#doc-function-args) 一节相同。

<div class='goodcode'></div>

```python
class SampleClass:
    """Summary of class here.

    Longer class information...
    Longer class information...

    Attributes:
        likes_spam: A boolean indicating if we like SPAM or not.
        eggs: An integer count of the eggs we have laid.
    """

    def __init__(self, likes_spam: bool = False):
        """Initializes the instance based on spam preference.

        Args:
          likes_spam: Defines if instance exhibits this preference.
        """
        self.likes_spam = likes_spam
        self.eggs = 0

    @property
    def butter_sticks(self) -> int:
        """The number of butter sticks we have."""
```

所有类文档字符串都应以单行摘要开头，说明类的实例代表什么。因此，`Exception` 的子类也应描述异常代表什么，无须描述它可能出现的上下文。类文档字符串不应重复无用信息，例如说明这个类是一个类。

<div class='goodcode'></div>

```python
# Yes:
class CheeseShopAddress:
  """The address of a cheese shop.

  ...
  """

class OutOfCheeseError(Exception):
  """No more cheese is available."""
```

<div class='badcode'></div>

```python
# No:
class CheeseShopAddress:
  """Class that describes the address of a cheese shop.

  ...
  """

class OutOfCheeseError(Exception):
  """Raised when no more cheese is available."""
```

如果类带有装饰器，文档字符串必须说明应用装饰器后类的行为。

<a id="s3.8.5-block-and-inline-comments"></a>
<a id="comments-in-block-and-inline"></a>
<a id="s3.8.5-comments-in-block-and-inline"></a>
<a id="385-block-and-inline-comments"></a>

<a id="comments"></a>

#### 3.8.5 块注释和行内注释

最后一个需要注释的地方是代码中难懂的部分。如果下次[代码审查](http://en.wikipedia.org/wiki/Code_review)时你得解释它，就现在写上注释。复杂操作之前写几行注释，不直观的操作则在行尾加注释。

<div class='goodcode'></div>

```python
# We use a weighted dictionary search to find out where i is in
# the array.  We extrapolate position based on the largest num
# in the array and the array size and then do binary search to
# get the exact number.

if i & (i-1) == 0:  # True if i is 0 or a power of 2.
```

为了便于阅读，行内注释的起始字符 `#` 应与代码至少相隔 2 个空格，之后至少留一个空格再写注释正文。

另一方面，切勿复述代码。假设读者比你更懂 Python（尽管他们并不知道你想做什么）。

<div class='badcode'></div>

```python
# BAD COMMENT: Now go through the b array and make sure whenever i occurs
# the next element is i+1
```

<!-- The next section is copied from the C++ style guide. -->

<a id="s3.8.6-punctuation-spelling-and-grammar"></a>
<a id="386-punctuation-spelling-and-grammar"></a>
<a id="spelling"></a>
<a id="punctuation"></a>
<a id="grammar"></a>

<a id="punctuation-spelling-grammar"></a>

#### 3.8.6 标点、拼写和语法

注意标点、拼写和语法。文笔流畅的注释比写得糟糕的注释更易读。

注释应像叙述性文章一样易读，大小写和标点都要正确。很多时候，完整句子比片段更易读。较短的注释（如代码行尾的注释）有时可以不那么正式，但应保持风格一致。

代码审查者指出你在该用分号的地方用了逗号，可能令人沮丧。不过，源代码保持高度清晰易读十分重要。正确的标点、拼写和语法有助于实现这一目标。

<a id="s3.10-strings"></a>
<a id="310-strings"></a>

<a id="strings"></a>

### 3.10 字符串

使用 [f 字符串](https://docs.python.org/3/reference/lexical_analysis.html#f-strings)、`%` 运算符或 `format` 方法格式化字符串，即使参数全是字符串也一样。根据实际情况选择合适的格式化方式。可以用 `+` 做一次简单拼接，但不要用 `+` 格式化。

<div class='goodcode'></div>

```python
Yes: x = f'name: {name}; score: {n}'
     x = '%s, %s!' % (imperative, expletive)
     x = '{}, {}'.format(first, second)
     x = 'name: %s; score: %d' % (name, n)
     x = 'name: %(name)s; score: %(score)d' % {'name':name, 'score':n}
     x = 'name: {}; score: {}'.format(name, n)
     x = a + b
```

<div class='badcode'></div>

```python
No: x = first + ', ' + second
    x = 'name: ' + name + '; score: ' + str(n)
```

避免在循环中用 `+` 和 `+=` 运算符逐步拼接字符串。某些情况下，用加法累积字符串会使运行时间从线性增长变成平方增长。虽然 CPython 可能优化这类常见操作，但这属于实现细节。优化生效的条件难以预测，也可能变化。请将每个子串加入列表，循环结束后对列表执行 `''.join` 操作，或者将每个子串写入 `io.StringIO` 缓冲区。这些做法能稳定地获得摊还线性时间复杂度。

<div class='goodcode'></div>

```python
Yes: items = ['<table>']
     for last_name, first_name in employee_list:
         items.append('<tr><td>%s, %s</td></tr>' % (last_name, first_name))
     items.append('</table>')
     employee_table = ''.join(items)
```

<div class='badcode'></div>

```python
No: employee_table = '<table>'
    for last_name, first_name in employee_list:
        employee_table += '<tr><td>%s, %s</td></tr>' % (last_name, first_name)
    employee_table += '</table>'
```

同一文件中字符串引号的选择要一致。选定 `'` 或 `"` 后就坚持使用。为了避免用反斜杠转义字符串中的引号，可以换用另一种引号来界定该字符串。

<div class='goodcode'></div>

```python
Yes:
  Python('Why are you hiding your eyes?')
  Gollum("I'm scared of lint errors.")
  Narrator('"Good!" thought a happy Python reviewer.')
```

<div class='badcode'></div>

```python
No:
  Python("Why are you hiding your eyes?")
  Gollum('The lint. It burns. It burns us.')
  Gollum("Always the great lint. Watching. Watching.")
```

多行字符串优先使用 `"""`，少用 `'''`。当且仅当项目的普通字符串也使用 `'` 时，才可以选择对文档字符串以外的所有多行字符串使用 `'''`。无论如何，文档字符串都必须使用 `"""`。

多行字符串无法自动跟随程序其余部分的缩进。若要避免在字符串中嵌入额外空格，可以拼接多个单行字符串，也可以使用多行字符串并通过 [`textwrap.dedent()`](https://docs.python.org/3/library/textwrap.html#textwrap.dedent) 去掉各行开头的空格。

<div class='badcode'></div>

```python
  No:
  long_string = """This is pretty ugly.
Don't do this.
"""
```

<div class='goodcode'></div>

```python
  Yes:
  long_string = """This is fine if your use case can accept
      extraneous leading spaces."""
```

<div class='goodcode'></div>

```python
  Yes:
  long_string = ("And this is fine if you cannot accept\n" +
                 "extraneous leading spaces.")
```

<div class='goodcode'></div>

```python
  Yes:
  long_string = ("And this too is fine if you cannot accept\n"
                 "extraneous leading spaces.")
```

<div class='goodcode'></div>

```python
  Yes:
  import textwrap

  long_string = textwrap.dedent("""\
      This is also fine, because textwrap.dedent()
      will collapse common leading spaces in each line.""")
```

注意，这里的反斜杠没有违反禁止[显式续行](#line-length)的规定，因为它在字符串字面量中用于[转义换行符](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals)。

<a id="s3.10.1-logging"></a>
<a id="3101-logging"></a>
<a id="logging"></a>

<a id="logging"></a>

#### 3.10.1 日志

对于要求首个实参为格式字符串（带 % 占位符）的日志函数，调用时务必将字符串字面量（不能是 f 字符串！）作为第一个实参，格式参数作为后续实参。某些日志实现会将未展开的格式字符串收集为可查询的字段。这样也能避免花时间渲染没有任何日志记录器配置为输出的消息。

<div class='goodcode'></div>

```python
  Yes:
  import tensorflow as tf
  logger = tf.get_logger()
  logger.info('TensorFlow Version is: %s', tf.__version__)
```

<div class='goodcode'></div>

```python
  Yes:
  import os
  from absl import logging

  logging.info('Current $PAGER is: %s', os.getenv('PAGER', default=''))

  homedir = os.getenv('HOME')
  if homedir is None or not os.access(homedir, os.W_OK):
    logging.error('Cannot write to home directory, $HOME=%r', homedir)
```

<div class='badcode'></div>

```python
  No:
  import os
  from absl import logging

  logging.info('Current $PAGER is:')
  logging.info(os.getenv('PAGER', default=''))

  homedir = os.getenv('HOME')
  if homedir is None or not os.access(homedir, os.W_OK):
    logging.error(f'Cannot write to home directory, $HOME={homedir!r}')
```

<a id="s3.10.2-error-messages"></a>
<a id="3102-error-messages"></a>
<a id="error-messages"></a>

<a id="error-messages"></a>

#### 3.10.2 错误消息

错误消息（例如 `ValueError` 等异常上的消息字符串，或向用户显示的消息）应遵循三条准则。

1.  消息必须准确反映实际错误情况。

2.  插入的内容应始终能被一眼识别。

3.  应便于进行简单的自动化处理（例如用 grep 搜索）。

<div class='goodcode'></div>

```python
  Yes:
  if not 0 <= p <= 1:
    raise ValueError(f'Not a probability: {p=}')

  try:
    os.rmdir(workdir)
  except OSError as error:
    logging.warning('Could not remove directory (reason: %r): %r',
                    error, workdir)
```

<div class='badcode'></div>

```python
  No:
  if p < 0 or p > 1:  # PROBLEM: also false for float('nan')!
    raise ValueError(f'Not a probability: {p=}')

  try:
    os.rmdir(workdir)
  except OSError:
    # PROBLEM: Message makes an assumption that might not be true:
    # Deletion might have failed for some other reason, misleading
    # whoever has to debug this.
    logging.warning('Directory already was deleted: %s', workdir)

  try:
    os.rmdir(workdir)
  except OSError:
    # PROBLEM: The message is harder to grep for than necessary, and
    # not universally non-confusing for all possible values of `workdir`.
    # Imagine someone calling a library function with such code
    # using a name such as workdir = 'deleted'. The warning would read:
    # "The deleted directory could not be deleted."
    logging.warning('The %s directory could not be deleted.', workdir)
```

<a id="s3.11-files-sockets-closeables"></a>
<a id="s3.11-files-and-sockets"></a>
<a id="311-files-and-sockets"></a>
<a id="files-and-sockets"></a>

<a id="files"></a>

### 3.11 文件、套接字及类似的有状态资源

文件和套接字使用完毕后要显式关闭。这条规则自然也适用于数据库连接等内部使用套接字的可关闭资源，以及需要以类似方式关闭的其他资源。仅举几例，还包括 [mmap](https://docs.python.org/3/library/mmap.html) 映射、[h5py File 对象](https://docs.h5py.org/en/stable/high/file.html)和 [matplotlib.pyplot 图形窗口](https://matplotlib.org/2.1.0/api/_as_gen/matplotlib.pyplot.close.html)。

让文件、套接字等有状态对象在无须使用时仍保持打开，有许多弊端。

-   它们可能占用文件描述符等有限的系统资源。如果用完后不及时将资源归还系统，处理大量此类对象的代码可能无谓地耗尽资源。
-   保持文件打开可能妨碍其他操作，例如移动或删除文件，或者卸载文件系统。
-   在整个程序中共享的文件和套接字，即使逻辑上已经关闭，仍可能被意外读写。如果真正关闭了它们，读写尝试就会引发异常，使问题更早暴露。

此外，虽然文件和套接字（以及一些行为类似的资源）会在对象销毁时自动关闭，但将对象的生命周期与资源状态绑定是不良做法。

-   无法保证运行时何时实际调用 `__del__` 方法。不同 Python 实现采用不同的内存管理技术，如延迟垃圾回收，可能任意乃至无限期延长对象的生命周期。
-   文件可能因意料之外的引用而存活得比预期更久，例如全局变量或异常回溯中的引用。

几十年来，多种语言的实践反复表明，依赖终结器自动执行具有可观察副作用的清理操作，会引发严重问题（例如参见这篇关于 Java 的[文章](https://wiki.sei.cmu.edu/confluence/display/java/MET12-J.+Do+not+use+finalizers)）。

管理文件及类似资源时，优先使用 [`with` 语句](http://docs.python.org/reference/compound_stmts.html#the-with-statement)。

<div class='goodcode'></div>

```python
with open("hello.txt") as hello_file:
    for line in hello_file:
        print(line)
```

对于不支持 `with` 语句的类文件对象，使用 `contextlib.closing()`。

<div class='goodcode'></div>

```python
import contextlib

with contextlib.closing(urllib.urlopen("http://www.python.org/")) as front_page:
    for line in front_page:
        print(line)
```

在极少数无法使用基于上下文的资源管理方式的情况下，代码文档必须清楚说明如何管理资源的生命周期。

<a id="s3.12-todo-comments"></a>
<a id="312-todo-comments"></a>

<a id="todo"></a>

### 3.12 TODO 注释

临时代码、短期方案或够用但不够完善的代码，使用 `TODO` 注释标记。

`TODO` 注释以全大写的 `TODO` 开头，随后在圆括号中给出指向背景资料的链接，最好是缺陷跟踪条目的链接。优先引用缺陷条目，是因为这些条目有人跟踪，且有后续评论。在这段背景信息之后加上冒号和说明文字。

目的是统一 `TODO` 的格式，便于搜索并找到获取详情的途径。

<div class='goodcode'></div>

```python
# TODO(example.com/12345): Investigate cpufreq optimizations.
```

以前推荐的旧式写法，不鼓励在新代码中使用：

```python
# TODO: example.com/12345 - Investigate cpufreq optimizations.
```

避免添加仅引用个人或团队作为背景信息的 TODO：

<div class='badcode'></div>

```python
# TODO(username): File an issue and use a '*' for repetition.
```

如果 `TODO` 采用“将来某个时间做某事”的形式，请务必指定非常明确的日期（如“在 2009 年 11 月前修复”），或后续维护者能理解的具体事件（如“当所有客户端都能处理 XML 响应时，移除此代码。”）。使用问题跟踪条目最为合适。

<a id="s3.13-imports-formatting"></a>
<a id="313-imports-formatting"></a>

<a id="imports-formatting"></a>

### 3.13 导入格式

导入语句应各自独占一行，[`typing` 和 `collections.abc` 的导入有例外](#typing-imports)。

例如：

<div class='goodcode'></div>

```python
Yes: from collections.abc import Mapping, Sequence
     import os
     import sys
     from typing import Any, NewType
```

<div class='badcode'></div>

```python
No:  import os, sys
```

导入始终放在文件顶部，紧接模块注释和文档字符串之后，位于模块全局变量和常量之前。导入应从最通用到最专用依次分组。

1.  Python future 导入语句。例如：

    <div class='goodcode'></div>

    ```python
    from __future__ import annotations
    ```

    更多信息见[上文](#from-future-imports)。

2.  Python 标准库导入。例如：

    <div class='goodcode'></div>

    ```python
    import sys
    ```

3.  [第三方](https://pypi.org/)模块或包的导入。例如：

    <div class='goodcode'></div>

    ```python
    import tensorflow as tf
    ```

4.  代码仓库子包的导入。例如：

    <div class='goodcode'></div>

    ```python
    from otherproject.ai import mind
    ```

5.  **已弃用：** 与当前文件同属一个顶层子包的应用专属导入。例如：

    <div class='goodcode'></div>

    ```python
    from myproject.backend.hgwells import time_machine
    ```

    旧版 Google Python 风格的代码可能还保留这种做法，但已不再要求。**鼓励新代码省去这一步。** 只需将应用专属子包的导入与其他子包的导入同等处理。

每组内的导入应按各模块的完整包路径（即 `from path import ...` 中的 `path`）忽略大小写，以字典顺序排列。各导入组之间可以留一个空行。

<div class='goodcode'></div>

```python
import collections
import queue
import sys

from absl import app
from absl import flags
import bs4
import cryptography
import tensorflow as tf

from book.genres import scifi
from myproject.backend import huxley
from myproject.backend.hgwells import time_machine
from myproject.backend.state_machine import main_loop
from otherproject.ai import body
from otherproject.ai import mind
from otherproject.ai import soul

# Older style code may have these imports down here instead:
#from myproject.backend.hgwells import time_machine
#from myproject.backend.state_machine import main_loop
```

<a id="s3.14-statements"></a>
<a id="314-statements"></a>

<a id="statements"></a>

### 3.14 语句

通常每行只写一条语句。

只有整条语句能写在一行内时，才可以将条件满足时执行的语句与条件判断写在同一行。特别是，`try`/`except` 永远不能这样写，因为 `try` 和 `except` 无法同时写在一行内。`if` 也只有在没有 `else` 时才能这样写。

<div class='goodcode'></div>

```python
Yes:

  if foo: bar(foo)
```

<div class='badcode'></div>

```python
No:

  if foo: bar(foo)
  else:   baz(foo)

  try:               bar(foo)
  except ValueError: baz(foo)

  try:
      bar(foo)
  except ValueError: baz(foo)
```

<a id="s3.15-accessors"></a>
<a id="s3.15-access-control"></a>
<a id="315-access-control"></a>
<a id="access-control"></a>
<a id="accessors"></a>

<a id="getters-and-setters"></a>

### 3.15 取值器和设值器

如果取值函数和设值函数（也称访问器和修改器）在读取或设置变量值时能发挥实际作用或提供有意义的行为，就应使用它们。

特别是，如果读取或设置变量现在或在可预见的将来会涉及复杂逻辑或显著开销，就应使用这些函数。

例如，如果一对取值器和设值器只是读写一个内部属性，就应直接公开该属性。相比之下，如果设置变量会导致某些状态失效或重建，就应该使用设值函数。函数调用能提示读者，这里可能执行了并不简单的操作。若只需要简单逻辑，也可以考虑 [property](#properties)，或重构代码，消除对取值器和设值器的需求。

取值器和设值器应遵循[命名](#s3.16-naming)规则，例如 `get_foo()` 和 `set_foo()`。

如果过去允许通过 property 访问变量，不要将新的取值函数和设值函数绑定到该 property 上。任何仍尝试用旧方式访问变量的代码都应明显地报错，让使用者意识到操作的复杂度发生了变化。

<a id="s3.16-naming"></a>
<a id="316-naming"></a>

<a id="naming"></a>

### 3.16 命名

`module_name`, `package_name`, `ClassName`, `method_name`, `ExceptionName`,
`function_name`, `GLOBAL_CONSTANT_NAME`, `global_var_name`, `instance_var_name`,
`function_parameter_name`, `local_var_name`, `query_proper_noun_for_thing`,
`send_acronym_via_https`.

名称应具有描述性。这适用于函数、类、变量、属性、文件以及其他任何有名称的实体。

避免缩写。尤其不要使用含义模糊或项目外读者不熟悉的缩写，也不要通过删掉单词中间的字母来缩写。

文件扩展名始终使用 `.py`。切勿使用连字符。

<a id="s3.16.1-names-to-avoid"></a>
<a id="3161-names-to-avoid"></a>

<a id="names-to-avoid"></a>

#### 3.16.1 应避免的名称

-   单字符名称，以下明确允许的情况除外。

    -   计数器或迭代器（如 `i`、`j`、`k`、`v` 等）。
    -   在 `try/except` 语句中用 `e` 作为异常标识符。
    -   在 `with` 语句中用 `f` 作为文件句柄。
    -   没有约束的私有[类型变量](#typing-type-var)（如 `_T = TypeVar("_T")`、`_P = ParamSpec("_P")`）。
    -   与参考论文或算法中的通行记法一致的名称（见[数学记法](#math-notation)）。

    请注意不要滥用单字符名称。一般来说，名称的描述性应与其可见范围成正比。例如，在 5 行的代码块中，`i` 可能是个不错的名称，但在多层嵌套作用域中就可能过于含糊。

-   任何包名或模块名中的连字符（`-`）。

-   `__double_leading_and_trailing_underscore__` 形式的名称（Python 保留）。

-   冒犯性用语。

-   无谓地包含变量类型的名称（如 `id_to_name_dict`）。

<a id="s3.16.2-naming-conventions"></a>
<a id="3162-naming-convention"></a>

<a id="naming-conventions"></a>

#### 3.16.2 命名约定

-   通常遵循 [PEP 8 命名约定][PEP-8-naming-conventions]。

-   “内部”指模块内部，或类中的受保护或私有成员。

-   加单个下划线前缀（`_`）可以在一定程度上保护模块变量和函数（代码检查工具会标记对受保护成员的访问）。注意，允许单元测试访问被测模块中的受保护常量。

-   给实例变量或方法加双下划线前缀（`__`，亦称“dunder”），实际上会通过名称改写将其变成类的私有成员。我们不鼓励这样做，因为它会影响可读性和可测试性，也并非*真正*私有。优先使用单个下划线。

-   把相关的类和顶层函数放在同一个模块中。与 Java 不同，无须限制每个模块只包含一个类。

-   类名使用 CapWords，模块名使用 lower\_with\_under.py。虽然一些旧模块采用 CapWords.py 命名，但现在不鼓励这样做，因为模块恰好以类命名时容易混淆。（“等等，我写的是 `import StringIO` 还是 `from StringIO import StringIO`？”）

    -   注意，[PEP 8 指出][PEP-8-acronyms]：“在 CapWords 中使用首字母缩略词时，缩略词的所有字母都要大写。因此 HTTPServerError 优于 HttpServerError。”

-   新的*单元测试*文件采用符合 PEP 8 的 lower\_with\_under 方法名，例如 `test_<method_under_test>_<state>`。为与使用 CapWords 函数名的旧模块保持一致（\*），以 `test` 开头的方法名可以使用下划线分隔名称中的逻辑部分。一种可行的模式是 `test<MethodUnderTest>_<state>`。

[PEP-8-naming-conventions]: https://peps.python.org/pep-0008/#naming-conventions
[PEP-8-acronyms]: https://peps.python.org/pep-0008/#descriptive-naming-styles

<a id="naming-exemptions"></a>

##### 3.16.2.1 例外

上述通用命名约定有以下例外。

-   当 Python 代码与外部代码库或非 Python 代码库紧密耦合时（如调用 C++ 的外部函数接口 FFI），为了与另一个代码库保持一致，可以采用不同的约定（[一致性](#consistency)）。

<a id="s3.16.3-file-naming"></a>
<a id="3163-file-naming"></a>

<a id="file-naming"></a>

#### 3.16.3 文件命名

Python 文件名必须以 `.py` 为扩展名，不得包含连字符（`-`），以便导入文件并进行单元测试。如果希望不输入扩展名就能运行可执行文件，请使用符号链接，或编写包含 `exec "$0.py" "$@"` 的简单 bash 包装脚本。

<a id="s3.16.4-guidelines-derived-from-guidos-recommendations"></a>
<a id="3164-guidelines-derived-from-guidos-recommendations"></a>

<a id="guidelines-derived-from-guidos-recommendations"></a>

#### 3.16.4 根据 [Guido](https://en.wikipedia.org/wiki/Guido_van_Rossum) 的建议整理的规则

<table rules="all" border="1" summary="根据 Guido 的建议整理的命名规则"
       cellspacing="2" cellpadding="2">

  <tr>
    <th>类型</th>
    <th>公开</th>
    <th>内部</th>
  </tr>

  <tr>
    <td>包</td>
    <td><code>lower_with_under</code></td>
    <td></td>
  </tr>

  <tr>
    <td>模块</td>
    <td><code>lower_with_under</code></td>
    <td><code>_lower_with_under</code></td>
  </tr>

  <tr>
    <td>类</td>
    <td><code>CapWords</code></td>
    <td><code>_CapWords</code></td>
  </tr>

  <tr>
    <td>异常</td>
    <td><code>CapWords</code></td>
    <td></td>
  </tr>

  <tr>
    <td>函数</td>
    <td><code>lower_with_under()</code></td>
    <td><code>_lower_with_under()</code></td>
  </tr>

  <tr>
    <td>全局常量或类常量</td>
    <td><code>CAPS_WITH_UNDER</code></td>
    <td><code>_CAPS_WITH_UNDER</code></td>
  </tr>

  <tr>
    <td>全局变量或类变量</td>
    <td><code>lower_with_under</code></td>
    <td><code>_lower_with_under</code></td>
  </tr>

  <tr>
    <td>实例变量</td>
    <td><code>lower_with_under</code></td>
    <td><code>_lower_with_under</code> （受保护）</td>
  </tr>

  <tr>
    <td>方法名</td>
    <td><code>lower_with_under()</code></td>
    <td><code>_lower_with_under()</code> （受保护）</td>
  </tr>

  <tr>
    <td>函数或方法参数</td>
    <td><code>lower_with_under</code></td>
    <td></td>
  </tr>

  <tr>
    <td>局部变量</td>
    <td><code>lower_with_under</code></td>
    <td></td>
  </tr>

</table>

<a id="s3.17-main"></a>
<a id="317-main"></a>

<a id="math-notation"></a>

#### 3.16.5 数学记法

对于大量涉及数学运算的代码，如果简短变量名与参考论文或算法中的通行记法一致，就应优先使用，即使这些名称通常会违反风格指南。

使用基于通行记法的名称时：

1.  在注释或文档字符串中注明所有命名约定的出处，最好提供指向学术资料本身的超链接。如果无法访问来源，请清楚地记录命名约定。
2.  公开 API 更可能脱离上下文被使用，因此优先采用符合 PEP 8 的 `descriptive_names`。
3.  使用作用范围尽可能小的 `pylint: disable=invalid-name` 指令关闭警告。只有少数变量时，为每个变量在行尾加指令注释。变量较多时，在代码块开头加这条指令。

<a id="main"></a>

### 3.17 主程序

在 Python 中，`pydoc` 和单元测试都要求模块可导入。如果文件打算作为可执行文件使用，其主要功能应放在 `main()` 函数中，并且在执行主程序前始终检查 `if __name__ == '__main__'`，以免导入模块时执行主程序。

使用 [absl](https://github.com/abseil/abseil-py) 时，采用 `app.run`。

<div class='goodcode'></div>

```python
from absl import app
...

def main(argv: Sequence[str]):
    # process non-flag arguments
    ...

if __name__ == '__main__':
    app.run(main)
```

否则使用以下写法。

<div class='goodcode'></div>

```python
def main():
    ...

if __name__ == '__main__':
    main()
```

导入模块时会执行所有顶层代码。注意不要在顶层调用函数、创建对象或执行其他不应在文件被 `pydoc` 时进行的操作。

<a id="s3.18-function-length"></a>
<a id="318-function-length"></a>

<a id="function-length"></a>

### 3.18 函数长度

优先编写短小且职责集中的函数。

我们知道有时长函数很合适，因此没有对函数长度作硬性限制。如果函数超过约 40 行，请考虑能否在不破坏程序结构的前提下拆分它。

即使你的长函数现在运行得很完美，几个月后修改它的人也可能加入新行为，导致难以发现的错误。让函数保持简短明了，让其他人更容易阅读和修改你的代码。

在处理某些代码时，你可能遇到又长又复杂的函数。不要害怕修改现有代码。如果这样的函数难以维护，错误难以调试，或你想在多种场景中使用其中一部分，请考虑把函数拆成更小、更易管理的部分。

<a id="s3.19-type-annotations"></a>
<a id="319-type-annotations"></a>

<a id="type-annotations"></a>

### 3.19 类型注解

<a id="s3.19.1-general-rules"></a>
<a id="s3.19.1-general"></a>
<a id="3191-general-rules"></a>

<a id="typing-general"></a>

#### 3.19.1 通用规则

*   熟悉[类型提示](https://docs.python.org/3/library/typing.html)。

*   通常无须标注 `self` 或 `cls`。如果为了提供正确的类型信息确有必要，可以使用 [`Self`](https://docs.python.org/3/library/typing.html#typing.Self)，例如：

    <div class='goodcode'></div>

    ```python
    from typing import Self

    class BaseClass:
      @classmethod
      def create(cls) -> Self:
        ...

      def difference(self, other: Self) -> float:
        ...
    ```

*   同样，无须强求标注 `__init__` 的返回值（唯一有效的选项是 `None`）。

*   如果不宜表达其他变量或返回值的具体类型，请使用 `Any`。

*   无须为模块中的所有函数添加注解。

    -   至少为公开 API 添加注解。
    -   自行判断，在安全性和清晰度与灵活性之间取得恰当的平衡。
    -   为容易出现类型相关错误（过去有过缺陷或逻辑复杂）的代码添加注解。
    -   为难以理解的代码添加注解。
    -   当代码的类型趋于稳定时，为其添加注解。很多时候，可以给成熟代码中的所有函数添加注解，又不损失太多灵活性。

<a id="s3.19.2-line-breaking"></a>
<a id="3192-line-breaking"></a>

<a id="typing-line-breaking"></a>

#### 3.19.2 断行

尽量遵循现有的[缩进](#indentation)规则。

添加注解后，许多函数签名会变成“每行一个参数”。为了确保返回值类型也独占一行，可以在最后一个参数后加逗号。

<div class='goodcode'></div>

```python
def my_method(
    self,
    first_var: int,
    second_var: Foo,
    third_var: Bar | None,
) -> int:
  ...
```

始终优先在变量之间断行，避免在变量名与类型注解之间等位置断行。不过，如果所有内容都能写在同一行，就写在同一行。

<div class='goodcode'></div>

```python
def my_method(self, first_var: int) -> int:
  ...
```

如果函数名、最后一个参数和返回值类型合在一起太长，请另起一行缩进 4 个空格。断行时，优先让每个参数和返回值类型各占一行，并将右圆括号与 `def` 对齐。

<div class='goodcode'></div>

```python
Yes:
def my_method(
    self,
    other_arg: MyLongType | None,
) -> tuple[MyLongType1, MyLongType1]:
  ...
```

也可以将返回值类型与最后一个参数写在同一行。

<div class='goodcode'></div>

```python
Okay:
def my_method(
    self,
    first_var: int,
    second_var: int) -> dict[OtherLongType, MyLongType]:
  ...
```

`pylint` 允许将右圆括号移到新行并与左圆括号对齐，但这样可读性较差。

<div class='badcode'></div>

```python
No:
def my_method(self,
              other_arg: MyLongType | None,
             ) -> dict[OtherLongType, MyLongType]:
  ...
```

如上例所示，尽量不要将类型断开。不过，有时类型太长，无法写在一行内（此时尽量保持子类型完整）。

<div class='goodcode'></div>

```python
def my_method(
    self,
    first_var: tuple[list[MyLongType1],
                     list[MyLongType2]],
    second_var: list[dict[
        MyLongType3, MyLongType4]],
) -> None:
  ...
```

如果单个名称及其类型就已过长，可以考虑为类型设置[别名](#typing-aliases)。最后的办法是在冒号后断行，再缩进 4 个空格。

<div class='goodcode'></div>

```python
Yes:
def my_function(
    long_variable_name:
        long_module_name.LongTypeName,
) -> None:
  ...
```

<div class='badcode'></div>

```python
No:
def my_function(
    long_variable_name: long_module_name.
        LongTypeName,
) -> None:
  ...
```

<a id="s3.19.3-forward-declarations"></a>
<a id="3193-forward-declarations"></a>

<a id="forward-declarations"></a>

#### 3.19.3 前向声明

如果需要使用同一模块中尚未定义的类名，例如在类自身的声明中引用该类名，或使用在后面才定义的类，请使用 `from __future__ import annotations`，或用字符串表示类名。

<div class='goodcode'></div>

```python
Yes:
from __future__ import annotations

class MyClass:
  def __init__(self, stack: Sequence[MyClass], item: OtherClass) -> None:

class OtherClass:
  ...
```

<div class='goodcode'></div>

```python
Yes:
class MyClass:
  def __init__(self, stack: Sequence['MyClass'], item: 'OtherClass') -> None:

class OtherClass:
  ...
```

<a id="s3.19.4-default-values"></a>
<a id="3194-default-values"></a>

<a id="typing-default-values"></a>

#### 3.19.4 默认值

根据 [PEP-008](https://peps.python.org/pep-0008/#other-recommendations)，*只有*同时带类型注解和默认值的参数才在 `=` 两侧加空格。

<div class='goodcode'></div>

```python
Yes:
def func(a: int = 0) -> int:
  ...
```

<div class='badcode'></div>

```python
No:
def func(a:int=0) -> int:
  ...
```

<a id="s3.19.5-nonetype"></a>
<a id="s3.19.5-none-type"></a>
<a id="3195-nonetype"></a>

<a id="none-type"></a>

#### 3.19.5 NoneType

在 Python 类型系统中，`NoneType` 是“一等”类型。从类型标注的角度看，`None` 是 `NoneType` 的别名。如果参数可以为 `None`，就必须声明！可以使用 `|` 联合类型表达式（推荐用于新的 Python 3.10+ 代码），也可以使用旧式 `Optional` 和 `Union` 语法。

显式写出 `X | None`，避免隐式表示。早期版本的类型检查器允许将 `a: str = None` 解释为 `a: str | None = None`，但现在不再推荐这种行为。

<div class='goodcode'></div>

```python
Yes:
def modern_or_union(a: str | int | None, b: str | None = None) -> str:
  ...
def union_optional(a: Union[str, int, None], b: Optional[str] = None) -> str:
  ...
```

<div class='badcode'></div>

```python
No:
def nullable_union(a: Union[None, str]) -> str:
  ...
def implicit_optional(a: str = None) -> str:
  ...
```

<a id="s3.19.6-type-aliases"></a>
<a id="s3.19.6-aliases"></a>
<a id="3196-type-aliases"></a>
<a id="typing-aliases"></a>

<a id="type-aliases"></a>

#### 3.19.6 类型别名

可以为复杂类型声明别名。

*   别名应采用 CapWords 风格。如果别名仅在本模块中使用，应采用 \_Private 风格。
*   使用 [`type` 语句](https://docs.python.org/reference/simple_stmts.html#the-type-statement)（`type _Name = ...`）或 `typing.TypeAlias`（`_Name: TypeAlias = ...`）声明别名。
*   新代码优先使用 `type`。它无须导入，通过惰性求值支持前向引用，并为类型参数限定作用域（`type Matrix[T] = ...`）。
*   对于用 `type` 语句定义的类型别名，请在 `isinstance` 检查中使用其 `__value__` 属性。
*   本指南[不允许](#imports)使用 `from module import symbol` 这种惯用写法，也不要用类型别名代替它。

<div class='goodcode'></div>

```python
Yes:
type _LossAndGradient = tuple[tf.Tensor, tf.Tensor]
type ComplexMap[K] = Mapping[K, _LossAndGradient]
```

<div class='goodcode'></div>

```python
Yes:
# Legacy explicit TypeAlias (prefer `type` in new code).
from typing import TypeAlias

_LossAndGradient: TypeAlias = tuple[tf.Tensor, tf.Tensor]
ComplexTFMap: TypeAlias = Mapping[str, _LossAndGradient]
```

<div class='badcode'></div>

```python
No:
import immutabledict

immutabledict = immutabledict.immutabledict

# Bare assignments look like ordinary variables to readers and type checkers.
_LossAndGradient = tuple[tf.Tensor, tf.Tensor]
```

```python
# Acceptable for convenience (provided the alias is not used in a public API,
# such as a public function's signature, of this module).
type _ShortName = other_module.SignificantlyInconvenientlyLongName
```

<a id="s3.19.7-ignoring-types"></a>
<a id="s3.19.7-ignore"></a>
<a id="3197-ignoring-types"></a>

<a id="typing-ignore"></a>

#### 3.19.7 忽略类型

可以用特殊注释 `# type: ignore` 禁用某一行的类型检查。

`pyrefly` 提供了禁用特定错误的选项（类似于 lint）。

<div class='goodcode'></div>

```python
# pyrefly: ignore[attribute-error]
```

<a id="s3.19.8-typing-variables"></a>
<a id="s3.19.8-comments"></a>
<a id="3198-typing-internal-variables"></a>

<a id="typing-variables"></a>

#### 3.19.8 变量的类型标注

<a id="annotated-assignments"></a>
[*带注解的赋值*](#annotated-assignments)
:   如果内部变量的类型很难或无法推断，请用带注解的赋值指定类型。在变量名和值之间写上冒号和类型（与带默认值的函数参数写法相同）。

    <div class='goodcode'></div>

    ```python
    a: Foo = SomeUndecoratedFunction()
    ```

<a id="type-comments"></a>
[*类型注释*](#type-comments)
:   虽然代码库中可能还留有此类注释（Python 3.6 之前必须使用），但不要再在行尾添加 `# type: <type name>` 注释。

    <div class='badcode'></div>

    ```python
    a = SomeUndecoratedFunction()  # type: Foo
    ```

<a id="s3.19.9-tuples-vs-lists"></a>
<a id="s3.19.9-tuples"></a>
<a id="3199-tuples-vs-lists"></a>

<a id="typing-tuples"></a>

#### 3.19.9 元组和列表

带类型标注的列表只能包含同一类型的对象。带类型标注的元组既可以包含同一类型的多个对象，也可以包含数量固定、类型不同的元素。后者常用作函数的返回值类型。

<div class='goodcode'></div>

```python
a: list[int] = [1, 2, 3]
b: tuple[int, ...] = (1, 2, 3)
c: tuple[int, str, float] = (1, "2", 3.5)
```

<a id="s3.19.10-typevars"></a>
<a id="s3.19.10-type-var"></a>
<a id="31910-typevar"></a>
<a id="typing-type-var"></a>

<a id="typevars"></a>

#### 3.19.10 类型变量

Python 类型系统支持[泛型](https://docs.python.org/3/library/typing.html#generics)。使用泛型的一种常见方式是使用 `TypeVar` 和 `ParamSpec` 等类型变量。

示例：

<div class='goodcode'></div>

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar
_P = ParamSpec("_P")
_T = TypeVar("_T")
...
def next(l: list[_T]) -> _T:
  return l.pop()

def print_when_called(f: Callable[_P, _T]) -> Callable[_P, _T]:
  def inner(*args: _P.args, **kwargs: _P.kwargs) -> _T:
    print("Function was called")
    return f(*args, **kwargs)
  return inner
```

可以给 `TypeVar` 添加约束。

<div class='goodcode'></div>

```python
AddableType = TypeVar("AddableType", int, float, str)
def add(a: AddableType, b: AddableType) -> AddableType:
  return a + b
```

`typing` 模块中一个常用的预定义类型变量是 `AnyStr`。当多个注解都可以是 `bytes` 或 `str`，且必须为同一类型时，请使用它。

<div class='goodcode'></div>

```python
from typing import AnyStr
def check_length(x: AnyStr) -> AnyStr:
  if len(x) <= 42:
    return x
  raise ValueError()
```

类型变量必须有描述性名称，除非同时满足以下所有条件。

*   对外不可见。
*   没有约束。

<div class='goodcode'></div>

```python
Yes:
  _T = TypeVar("_T")
  _P = ParamSpec("_P")
  AddableType = TypeVar("AddableType", int, float, str)
  AnyFunction = TypeVar("AnyFunction", bound=Callable)
```

<div class='badcode'></div>

```python
No:
  T = TypeVar("T")
  P = ParamSpec("P")
  _T = TypeVar("_T", int, float, str)
  _F = TypeVar("_F", bound=Callable)
```

<a id="s3.19.11-string-types"></a>
<a id="s3.19.11-strings"></a>
<a id="31911-string-types"></a>

<a id="typing-strings"></a>

#### 3.19.11 字符串类型

> 新代码中不要使用 `typing.Text`。它仅用于兼容 Python 2 和 3。

字符串和文本数据使用 `str`。处理二进制数据的代码使用 `bytes`。

<div class='goodcode'></div>

```python
def deals_with_text_data(x: str) -> str:
  ...
def deals_with_binary_data(x: bytes) -> bytes:
  ...
```

如果函数涉及的所有字符串类型始终相同，例如上述代码中的返回值类型与参数类型相同，请使用 [AnyStr](#typing-type-var)。

<a id="s3.19.12-imports-for-typing"></a>
<a id="s3.19.12-imports"></a>
<a id="31912-imports-for-typing"></a>

<a id="typing-imports"></a>

#### 3.19.12 类型标注相关导入

对于 `typing` 或 `collections.abc` 模块中用于支持静态分析和类型检查的符号（包括类型、函数和常量），始终直接导入符号本身。这样常用注解更简洁，也符合各地通行的类型标注实践。明确允许在一行内从 `typing` 和 `collections.abc` 模块导入多个具体符号。例如：

<div class='goodcode'></div>

```python
from collections.abc import Mapping, Sequence
from typing import Any, Generic, cast, TYPE_CHECKING
```

由于这种导入方式会向局部命名空间添加条目，`typing` 或 `collections.abc` 中的名称应视同关键字，无论代码是否有类型注解，都不要在 Python 代码中自行定义。如果某个类型与模块中已有的名称冲突，请使用 `import x as y` 导入。

<div class='goodcode'></div>

```python
from typing import Any as AnyType
```

标注函数签名时，优先使用 `collections.abc.Sequence` 等抽象容器类型，少用 `list` 等具体类型。如果需要具体类型（例如由带类型标注的元素组成的 `tuple`），优先使用 `tuple` 等内置类型，少用 `typing` 模块中的参数化类型别名（如 `typing.Tuple`）。

<div class='badcode'></div>

```python
from typing import List, Tuple

def transform_coordinates(original: List[Tuple[float, float]]) ->
    List[Tuple[float, float]]:
  ...
```

<div class='goodcode'></div>

```python
from collections.abc import Sequence

def transform_coordinates(original: Sequence[tuple[float, float]]) ->
    Sequence[tuple[float, float]]:
  ...
```

<a id="s3.19.13-conditional-imports"></a>
<a id="31913-conditional-imports"></a>

<a id="typing-conditional-imports"></a>

#### 3.19.13 条件导入

仅在特殊情况下使用条件导入，即运行时必须避免执行类型检查所需的额外导入时。不鼓励这种模式，优先考虑重构代码以允许顶层导入等替代方案。

仅类型注解需要的导入可放在 `if TYPE_CHECKING:` 块中。

-   通过条件导入的类型需要用字符串引用，以兼容会实际求值注解表达式的 Python 3.6。
-   这里只应定义仅用于类型标注的实体，包括别名。否则会发生运行时错误，因为运行时不会导入相应模块。
-   该块应紧接在所有普通导入之后。
-   类型标注导入列表内不应有空行。
-   按普通导入列表的方式排序。

<div class='goodcode'></div>

```python
import typing
if typing.TYPE_CHECKING:
  import sketch
def f(x: "sketch.Sketch"): ...
```

<a id="s3.19.14-circular-dependencies"></a>
<a id="s3.19.14-circular-deps"></a>
<a id="31914-circular-dependencies"></a>

<a id="typing-circular-deps"></a>

#### 3.19.14 循环依赖

类型标注导致的循环依赖往往意味着代码设计有问题。这类代码很适合重构。虽然技术上可以保留循环依赖，但由于两个模块必须相互依赖，许多构建系统不允许这样做。

用 `Any` 替换会造成循环导入依赖的模块。设置有意义的[别名](#typing-aliases)，并使用该模块中的真实类型名（`Any` 的任何属性都是 `Any`）。别名定义与最后一条导入之间应留一个空行。

<div class='goodcode'></div>

```python
from typing import Any

some_mod = Any  # some_mod.py imports this module.
...

def my_method(self, var: "some_mod.SomeType") -> None:
  ...
```

<a id="typing-generics"></a>
<a id="s3.19.15-generics"></a>
<a id="31915-generics"></a>

<a id="generics"></a>

#### 3.19.15 泛型

添加注解时，优先在参数列表中为[泛型](https://docs.python.org/3/library/typing.html#generics)类型指定类型参数，否则这些参数将被假定为 [`Any`](https://docs.python.org/3/library/typing.html#the-any-type)。

<div class='goodcode'></div>

```python
# Yes:
def get_names(employee_ids: Sequence[int]) -> Mapping[int, str]:
  ...
```

<div class='badcode'></div>

```python
# No:
# This is interpreted as get_names(employee_ids: Sequence[Any]) -> Mapping[Any, Any]
def get_names(employee_ids: Sequence) -> Mapping:
  ...
```

如果某泛型最适合的类型参数是 `Any`，就显式写出。不过要记住，许多情况下 [`TypeVar`](#typing-type-var) 可能更合适。

<div class='badcode'></div>

```python
# No:
def get_names(employee_ids: Sequence[Any]) -> Mapping[Any, str]:
  """Returns a mapping from employee ID to employee name for given IDs."""
```

<div class='goodcode'></div>

```python
# Yes:
_T = TypeVar('_T')
def get_names(employee_ids: Sequence[_T]) -> Mapping[_T, str]:
  """Returns a mapping from employee ID to employee name for given IDs."""
```

<a id="4-parting-words"></a>

<a id="consistency"></a>

## 4 结语

*保持一致*。

编辑代码时，花几分钟看看周围的代码，了解其风格。如果索引变量名都带 `_idx` 后缀，你也应照做。如果注释周围用井号围成小方框，你的注释也要用井号围起来。

风格指南让大家遵循一套共同的编码约定，使读者能专注于你表达的内容，不必分心琢磨表达方式。这里给出了通用的风格规则，帮助大家熟悉这套约定，但局部风格也很重要。如果你在文件中添加的代码与周围代码风格迥异，就会打乱读者的阅读节奏。

不过，一致性也有其限度。它对局部代码以及通用风格未规定的选择更为重要。通常不应以保持一致为由沿用旧风格，却不考虑新风格的好处，以及代码库随时间推移逐渐向新风格靠拢的趋势。
