<div class="numbered"></div>

# TS/JS 风格指南

本指南以 Google 内部的 TypeScript 风格指南为基础，略作调整，删去了仅适用于 Google 内部的章节。Google 内部环境对 TypeScript 的约束与外部环境可能不同。如果你编写的代码将来要引入 Google，这些建议尤其有用。在其他环境中，它们未必适用。

本版本由志愿者按需推送，没有自动部署流程。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<div class="numbered"></div>

<a id="introduction"></a>

## 引言

<div class="numbered"></div>

<a id="terminology-notes"></a>

### 术语说明

本指南中的*必须*、*不得*、*应该*、*不应该*和*可以*采用 [RFC 2119](https://tools.ietf.org/html/rfc2119) 的定义。*优先*和*避免*分别对应*应该*和*不应该*。祈使句和陈述句均为规范性要求，对应*必须*。

<div class="numbered"></div>

<a id="guide-notes"></a>

### 指南说明

所有示例均**不具有规范效力**，仅用于说明风格指南的规范性条文。也就是说，示例虽然符合 Google 风格，但其写法未必是符合规范的*唯一*写法。不得将示例中可选的格式当作规则强制执行。

<div class="numbered"></div>

<a id="source-file-basics"></a>

## 源文件基础

<a id="file-encoding"></a>

<div class="numbered"></div>

<a id="file-encoding-utf-8"></a>

### 文件编码为 UTF-8

源文件采用 **UTF-8** 编码。

<a id="special-characters"></a>

<div class="numbered"></div>

<a id="whitespace-characters"></a>

#### 空白字符

除行结束符序列外，源文件中任何位置出现的空白字符都只能是 ASCII 水平空格（0x20）。这意味着字符串字面量中的其他所有空白字符都要转义。

<div class="numbered"></div>

<a id="special-escape-sequences"></a>

#### 特殊转义序列

凡是有特殊转义序列（`\'`、`\"`、`\\ `、`\b`、`\f`、`\n`、`\r`、`\t`、`\v`）的字符，一律使用该序列，不使用相应的数字转义（如 `\x0a`、`\u000a` 或 `\u{a}`）。一律禁用旧式八进制转义。

<div class="numbered"></div>

<a id="non-ascii-characters"></a>

#### 非 ASCII 字符

对于其余非 ASCII 字符，直接使用 Unicode 字符（如 `∞`）。对于不可打印的字符，可以使用等效的十六进制或 Unicode 转义（如 `\u221e`），并附上解释性注释。

<div class='goodcode'></div>

```ts
// Perfectly clear, even without a comment.
const units = 'μs';

// Use escapes for non-printable characters.
const output = '\ufeff' + content;  // byte order mark
```

<div class='badcode'></div>

```ts
// Hard to read and prone to mistakes, even with the comment.
const units = '\u03bcs'; // Greek letter mu, 's'

// The reader has no idea what this is.
const output = '\ufeff' + content;
```

<a id="modules"></a>
<a id="source-organization"></a>

<div class="numbered"></div>

<a id="source-file-structure"></a>

## 源文件结构

文件**按以下顺序**组成。

1.  版权信息（如有）
2.  含 `@fileoverview` 或其他文件级 JSDoc 标签的 JSDoc（如有，可同时包含两者）。
3.  导入（如有）
4.  文件的实现代码

实际出现的各部分之间**恰好留一个空行**。

<div class="numbered"></div>

<a id="file-copyright"></a>

### 版权信息

文件如需许可或版权信息，请将其添加到文件顶部的 JSDoc 中。

<a id="file-fileoverview"></a>
<a id="jsdoc-top-file-level-comments"></a>

<div class="numbered"></div>

<a id="fileoverview"></a>

### `@fileoverview` JSDoc

文件顶部可以有 `@fileoverview` JSDoc，用于描述文件内容、用途或依赖关系。续行不缩进。

示例：

<div class='goodcode'></div>

```ts
/**
 * @fileoverview Description of file. Lorem ipsum dolor sit amet, consectetur
 * adipiscing elit, sed do eiusmod tempor incididunt.
 */
```

<div class="numbered"></div>

<a id="imports"></a>

### 导入

ES6 和 TypeScript 有四种导入语句。

<!-- mdformat off -->

| 导入类型                  | 示例                          | 用途            |
| ---------------------------- | -------------------------------- | ------------------ |
| 模块导入[^module_import]       | `import * as foo from '...';`    | TypeScript 导入 |
| 具名导入[^destructuring_import] | `import {SomeThing} from '...';` | TypeScript 导入 |
| 默认导入                      | `import SomeThing from '...';`   | 仅用于要求此形式的其他外部代码 |
| 副作用导入                  | `import '...';`                  | 仅在导入库的唯一目的是触发加载时的副作用时使用（如注册自定义元素） |

<!-- mdformat on -->

<div class='goodcode'></div>

```ts
// Good: choose between two options as appropriate (see below).
import * as ng from '@angular/core';
import {Foo} from './foo';

// Only when needed: default imports.
import Button from 'Button';

// Sometimes needed to import libraries for their side effects:
import 'jasmine';
import '@polymer/paper-button';
```

[^module_import]: TypeScript 的命名空间导入常称为“模块导入”。
[^destructuring_import]: TypeScript 的具名导入有时称为“解构导入”，因为它的语法与解构赋值相似。

<div class="numbered"></div>

<a id="import-paths"></a>

#### 导入路径

TypeScript 代码*必须*通过路径导入其他 TypeScript 代码。路径*可以*是相对路径（即以 `.` 或 `..` 开头），也可以基于根目录（如 `root/path/to/file`）。

引用同一个（逻辑）项目内的文件时，代码*应该*使用相对导入（`./foo`），避免使用绝对导入 `path/to/foo`。这样移动项目时无须修改这些导入。

考虑限制向上回溯父目录（`../../../`）的层数，层数太多会使模块和路径结构难以理解。

<div class='goodcode'></div>

```ts
import {Symbol1} from 'path/from/root';
import {Symbol2} from '../parent/file';
import {Symbol3} from './sibling';
```

<!-- Keep the previous id for backwards compatibility with links. -->

<a id="module-versus-destructuring-import"></a>

<div class="numbered"></div>

<a id="namespace-versus-named-imports"></a>

#### 命名空间导入与具名导入

命名空间导入和具名导入均可使用。

对于文件中频繁使用的符号或名称含义清晰的符号，如 Jasmine 的 `describe` 和 `it`，优先使用具名导入。必要时可以用 `as` 为具名导入项指定更清晰的别名。

需要使用大型 API 中的许多符号时，优先使用命名空间导入。虽然命名空间导入使用 `*` 字符，其含义却与其他语言的“通配符”导入不同。它为模块的全部导出项赋予一个名称，模块导出的每个符号都成为该名称上的属性。对于名称常见的导出符号（如 `Model` 或 `Controller`），命名空间导入无须声明别名即可提高可读性。

<div class='badcode'></div>

```ts
// Bad: overlong import statement of needlessly namespaced names.
import {Item as TableViewItem, Header as TableViewHeader, Row as TableViewRow,
  Model as TableViewModel, Renderer as TableViewRenderer} from './table_view';

let item: TableViewItem|undefined;
```

<div class='goodcode'></div>

```ts
// Better: use the module for namespacing.
import * as tableView from './table_view';

let item: tableView.Item|undefined;
```

<div class='badcode'></div>

```ts
import * as testing from './testing';

// Bad: The module name does not improve readability.
testing.describe('foo', () => {
  testing.it('bar', () => {
    testing.expect(null).toBeNull();
    testing.expect(undefined).toBeUndefined();
  });
});
```

<div class='goodcode'></div>

```ts
// Better: give local names for these common functions.
import {describe, it, expect} from './testing';

describe('foo', () => {
  it('bar', () => {
    expect(null).toBeNull();
    expect(undefined).toBeUndefined();
  });
});
```

<div class="numbered"></div>

<a id="jspb-import-by-path"></a>

##### 特例：Apps JSPB proto

Apps JSPB proto 必须使用具名导入，即使会让导入语句很长。

这条规则有助于提高构建性能、消除无用代码，因为 `.proto` 文件通常包含许多 `message`，而这些内容往往无须全部一起使用。通过解构导入，构建系统能更细致地确定对 Apps JSPB 消息的依赖，同时保留基于路径导入的便利性。

<div class='goodcode'></div>

```ts
// Good: import the exact set of symbols you need from the proto file.
import {Foo, Bar} from './foo.proto';

function copyFooBar(foo: Foo, bar: Bar) {...}
```

<div class="numbered"></div>

<a id="renaming-imports"></a>

#### 重命名导入项

代码*应该*通过命名空间导入或重命名导出项本身来解决命名冲突。必要时，*可以*重命名导入项（`import {SomeThing as SomeOtherThing}`）。

以下是重命名可能有帮助的三种情况。

1.  需要避免与其他导入符号发生冲突。
2.  导入的符号名由工具生成。
3.  导入的符号名称本身含义不清，重命名能使代码更清晰。例如，使用 RxJS 时，将 `from` 函数改名为 `observableFrom` 可能更易读。

<div class="numbered"></div>

<a id="exports"></a>

### 导出

所有代码都使用具名导出。

<div class='goodcode'></div>

```ts
// Use named exports:
export class Foo { ... }
```

不要使用默认导出。这样可以确保所有导入都遵循统一模式。

<div class='badcode'></div>

```ts
// Do not use default exports:
export default class Foo { ... } // BAD!
```

为什么？

默认导出没有统一的名称，给集中维护带来困难，却对代码负责人没多少好处，甚至可能降低可读性。

<div class='badcode'></div>

```ts
import Foo from './bar';  // Legal.
import Bar from './bar';  // Also legal.
```

具名导出有一个好处，即导入语句试图导入未声明的内容时会报错。在 `foo.ts` 中：

<div class='badcode'></div>

```ts
const foo = 'blah';
export default foo;
```

再看 `bar.ts` 中的代码：

<div class='badcode'></div>

```ts
import {fizz} from './foo';
```

结果为 `error TS2614: Module '"./foo"' has no exported member 'fizz'.`。再看另一种 `bar.ts`：

<div class='badcode'></div>

```ts
import fizz from './foo';
```

结果为 `fizz === foo`，这很可能出乎意料，且难以调试。

此外，默认导出会鼓励人们把一切都塞进一个大对象，统一放在同一命名空间下。

<div class='badcode'></div>

```ts
export default class Foo {
  static SOME_CONSTANT = ...
  static someHelpfulFunction() { ... }
  ...
}
```

上述模式已有文件作用域，可作为命名空间。它又引入了一个可能多余的作用域（类 `Foo`），在其他文件中既可用作类型也可用作值，容易引起歧义。

优先使用文件作用域提供命名空间，并使用具名导出。

<div class='goodcode'></div>

```ts
export const SOME_CONSTANT = ...
export function someHelpfulFunction(): void { ... }
export class Foo {
  // only class stuff here
}
```

<div class="numbered"></div>

<a id="export-visibility"></a>

#### 导出项的可见性

TypeScript 不支持限制导出符号的可见性。只导出模块外部使用的符号。一般应尽量缩小模块对外提供的 API 范围。出现在导出 API 中的类型也算在模块外部使用，因此*应该*一并导出，方便用户在类型注解中引用其名称。

<div class="numbered"></div>

<a id="mutable-exports"></a>

#### 可变导出项

无论技术上是否支持，可变导出项都可能让代码难以理解和调试，尤其是跨多个模块重新导出时。这条风格规则也可以表述为禁止使用 `export let`。

<div class='badcode'></div>

```ts
export let foo = 3;
// In pure ES6, foo is mutable and importers will observe the value change after a second.
// In TS, if foo is re-exported by a second file, importers will not see the value change.
window.setTimeout(() => {
  foo = 4;
}, 1000 /* ms */);
```

如果需要让外部访问可变绑定，*应该*改用显式的取值函数。

<div class='goodcode'></div>

```ts
let foo = 3;
window.setTimeout(() => {
  foo = 4;
}, 1000 /* ms */);
// Use an explicit getter to access the mutable export.
export function getFoo(): number { return foo; };
```

按条件导出两个值之一是常见模式。先判断条件，再执行导出。确保模块主体执行完毕后，所有导出项均已确定，不再改变。

<div class='goodcode'></div>

```ts
function pickApi() {
  if (useOtherApi()) return OtherApi;
  return RegularApi;
}
export const SomeApi: Api = pickApi();
```

<a id="static-containers"></a>

<div class="numbered"></div>

<a id="container-classes"></a>

#### 容器类

不要仅为提供命名空间而创建带静态方法或属性的容器类。

<div class='badcode'></div>

```ts
export class Container {
  static FOO = 1;
  static bar() { return 1; }
}
```

请分别导出各个常量和函数。

<div class='goodcode'></div>

```ts
export const FOO = 1;
export function bar() { return 1; }
```

<div class="numbered"></div>

<a id="import-export-type"></a>

### 导入和导出类型

<div class="numbered"></div>

<a id="import-type"></a>

#### 导入类型

如果导入的符号仅用作类型，可以使用 `import type {...}`。导入值时使用常规导入。

<div class='goodcode'></div>

```ts
import type {Foo} from './foo';
import {Bar} from './foo';

import {type Foo, Bar} from './foo';
```

为什么？

TypeScript 编译器会自动区分这两种情况，不会为类型引用插入运行时加载代码。那么为什么还要标明类型导入呢？

TypeScript 编译器有两种运行模式。

-   开发模式下，我们通常希望快速迭代。编译器在没有完整类型信息的情况下将代码转译为 JavaScript。这样快得多，但某些情况下要求使用 `import type`。
-   生产模式下，我们追求正确性。编译器会全面检查类型，确保 `import type` 的使用正确。

注意：如果为了利用副作用而需要强制在运行时加载，请使用 `import '...';`。参见[导入](#imports)。

<div class="numbered"></div>

<a id="export-type"></a>

#### 导出类型

重新导出类型时使用 `export type`，例如：

<div class='goodcode'></div>

```ts
export type {AnInterface} from './foo';
```

为什么？

`export type` 使逐文件转译时也能重新导出类型。见 [`isolatedModules` 文档](https://www.typescriptlang.org/tsconfig#exports-of-non-value-identifiers)。

`export type` 看起来还能避免导出某个 API 的值符号，但也无法提供保证，下游代码仍可能通过其他路径导入该 API。要明确区分并保证 API 分别用作类型和值，更好的方法是实际拆分符号，例如分为 `UserService` 和 `AjaxUserService`。这样更不容易出错，也更能表明意图。

<div class="numbered"></div>

<a id="dynamic-import-type"></a>

#### 动态 `import()` 类型

不要在类型注解中使用 `import()` 函数。

<div class='badcode'></div>

```ts
let f: import('./foo').Foo;
```

如果需要确保生成的 JavaScript 一定不含该导入，请改用 `import type`。

<div class='goodcode'></div>

```ts
import type {Foo} from './foo';
```

<a id="namespaces-vs-modules"></a>

<div class="numbered"></div>

<a id="use-modules-not-namespaces"></a>

#### 使用模块，禁用命名空间

TypeScript 支持两种组织代码的方式，即*命名空间*和*模块*，但本指南禁止使用命名空间。也就是说，代码*必须*通过 `import {foo} from 'bar';` 这种形式的导入和导出来引用其他文件中的代码。

代码*不得*使用 `namespace Foo { ... }` 结构。只有在与外部第三方代码对接确有需要时，才*可以*使用 `namespace`。要在语义上给代码划分命名空间，请使用独立的文件。

代码*不得*使用 `require`（如 `import x = require('...');`）导入。使用 ES6 模块语法。

<div class='badcode'></div>

```ts
// Bad: do not use namespaces:
namespace Rocket {
  function launch() { ... }
}

// Bad: do not use <reference>
/// <reference path="..."/>

// Bad: do not use require()
import x = require('mydep');
```

> 注意：TypeScript 的 `namespace` 过去称为内部模块，曾使用 `module` 关键字，写作 `module Foo { ... }`。这种形式也不要使用。始终使用 ES6 导入。

<a id="language-rules"></a>

<div class="numbered"></div>

<a id="language-features"></a>

## 语言特性

本节明确哪些特性可以使用、哪些不得使用，以及使用时的附加限制。

本指南未讨论的语言特性均*可以*使用，本指南对其用法不作建议。

<a id="features-local-variable-declarations"></a>

<div class="numbered"></div>

<a id="local-variable-declarations"></a>

### 局部变量声明

<a id="variables"></a>
<a id="features-use-const-and-let"></a>

<div class="numbered"></div>

<a id="use-const-and-let"></a>

#### 使用 const 和 let

始终用 `const` 或 `let` 声明变量。除非变量需要重新赋值，否则默认使用 `const`。切勿使用 `var`。

<div class='goodcode'></div>

```ts
const foo = otherValue;  // Use if "foo" never changes.
let bar = someValue;     // Use if "bar" is ever assigned into later on.
```

与大多数其他语言的变量一样，`const` 和 `let` 具有块级作用域。JavaScript 中的 `var` 具有函数作用域，可能引发难以理解的错误。不要使用它。

<div class='badcode'></div>

```ts
var foo = someValue;     // Don't use - var scoping is complex and causes bugs.
```

变量在声明之前*不得*使用。

<a id="features-one-variable-per-declaration"></a>

<div class="numbered"></div>

<a id="one-variable-per-declaration"></a>

#### 每次声明一个变量

每条局部变量声明只声明一个变量，不使用 <code class="badcode">let a = 1, b = 2;</code> 这样的声明。

<a id="features-array-literals"></a>

<div class="numbered"></div>

<a id="array-literals"></a>

### 数组字面量

<a id="features-arrays-ctor"></a>

<div class="numbered"></div>

<a id="array-constructor"></a>

#### 不要使用 `Array` 构造函数

无论是否带 `new`，都*不要*使用 `Array()` 构造函数。其用法令人困惑且相互矛盾。

<!--
Silencing a CommonTypos warning for incorrect array constructor usage.
common_typos_disable
-->

<div class='badcode'></div>

```ts
const a = new Array(2); // [undefined, undefined]
const b = new Array(2, 3); // [2, 3];
```

<!-- common_typos_enable -->

始终用方括号表示法初始化数组，或用 `from` 初始化指定大小的 `Array`。

<div class='goodcode'></div>

```ts
const a = [2];
const b = [2, 3];

// Equivalent to Array(2):
const c = [];
c.length = 2;

// [0, 0, 0, 0, 0]
Array.from<number>({length: 5}).fill(0);
```

<a id="features-arrays-non-numeric-properties"></a>

<div class="numbered"></div>

<a id="do-not-define-properties-on-arrays"></a>

#### 不要在数组上定义属性

不要在数组上定义或使用非数字属性（`length` 除外）。请改用 `Map`（或 `Object`）。

<a id="features-arrays-destructuring"></a>

<div class="numbered"></div>

<a id="array-destructuring"></a>

#### 数组解构

可以在赋值左侧使用数组字面量进行解构（例如从单个数组或可迭代对象中解包多个值）。末尾可以包含一个“剩余”元素（`...` 与变量名之间没有空格）。未使用的元素应省略。

<div class='goodcode'></div>

```ts
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray;
```

不要导出通过解构得到的变量（`export const [a, b] = ...`），因为 [`isolatedDeclarations`](#isolated-declarations) 不支持这种写法。

函数参数也可以使用解构。如果解构的数组参数可选，务必指定 `[]` 为默认值，并在左侧为元素提供默认值。

<div class='goodcode'></div>

```ts
function destructured([a = 4, b = 2] = []) { … }
```

禁止：

<div class='badcode'></div>

```ts
function badDestructuring([a, b] = [4, 2]) { … }
```

提示：在函数参数或返回值中打包或解包多个值时，尽可能优先使用对象解构，少用数组解构。这样可以为各个元素命名，并分别指定不同的类型。

<a id="features-object-literals"></a>

<div class="numbered"></div>

<a id="object-literals"></a>

### 对象字面量

<a id="features-objects-ctor"></a>

<div class="numbered"></div>

<a id="object-constructor"></a>

#### 不要使用 `Object` 构造函数

禁止使用 `Object` 构造函数。请改用对象字面量（`{}` 或 `{a: 0, b: 1, c: 2}`）。

<div class="numbered"></div>

<a id="iterating-objects"></a>

#### 遍历对象

用 `for (... in ...)` 遍历对象容易出错，因为它会包含原型链上的可枚举属性。

不要使用未经筛选的 `for (... in ...)` 语句。

<div class='badcode'></div>

```ts
for (const x in someObj) {
  // x could come from some parent prototype!
}
```

用 `if` 语句显式筛选值，或使用 `for (... of Object.keys(...))`。

<div class='goodcode'></div>

```ts
for (const x in someObj) {
  if (!someObj.hasOwnProperty(x)) continue;
  // now x was definitely defined on someObj
}
for (const x of Object.keys(someObj)) { // note: for _of_!
  // now x was definitely defined on someObj
}
for (const [key, value] of Object.entries(someObj)) { // note: for _of_!
  // now key was definitely defined on someObj
}
```

<a id="using-the-spread-operator"></a>

<div class="numbered"></div>

<a id="object-spread-syntax"></a>

#### 使用展开语法

展开语法 `{...bar}` 是为对象创建浅拷贝的便捷写法。初始化对象时使用展开语法，后面的值会替换前面同一个键对应的值。

<div class='goodcode'></div>

```ts
const foo = {
  num: 1,
};

const foo2 = {
  ...foo,
  num: 5,
};

const foo3 = {
  num: 5,
  ...foo,
}

foo2.num === 5;
foo3.num === 1;
```

避免展开原型并非 Object 原型的对象（如类定义、类实例、函数），因为其行为不直观（只有自身的可枚举属性会被浅拷贝）。

<div class='badcode'></div>

```ts
// Creates {0: 'a', 1: 'b', 2: 'c'} but has no length
const fooStrings = ['a', 'b', 'c'];
const ids = {...fooStrings};
```

<div class='goodcode'></div>

```ts
const options = {foo: 1, bar: 2};
const extended = {...options, baz: 3};
```

<a id="features-objects-computed-property-names"></a>

<div class="numbered"></div>

<a id="computed-property-names"></a>

#### 计算属性名

允许使用计算属性名（如 `{['key' + foo()]: 42}`）。除非计算出的属性是[符号](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)（如 `[Symbol.iterator]`），否则视为字典式（带引号的）键，即不得与不带引号的键混用。

<a id="features-objects-destructuring"></a>

<div class="numbered"></div>

<a id="object-destructuring"></a>

#### 对象解构

可以在赋值左侧使用对象解构模式，从单个对象中解包多个值。与数组一样，不要导出通过解构得到的变量。

函数参数也可以使用对象解构，但应尽量简单，只使用单层、不带引号的简写属性。参数解构中不得使用更深层的嵌套或计算属性。默认值应写在解构参数左侧（用 `{str = 'some default'} = {}`，不用 <code class="badcode">{str} = {str: 'some default'}</code>）。如果被解构的对象本身可选，必须默认设为 `{}`。

示例：

<div class='goodcode'></div>

```ts
interface Options {
  /** The number of times to do something. */
  num?: number;

  /** A string to do stuff to. */
  str?: string;
}

function destructured({num, str = 'default'}: Options = {}) {}
```

禁止：

<div class='badcode'></div>

```ts
function nestedTooDeeply({x: {num, str}}: {x: Options}) {}
function nontrivialDefault({num, str}: Options = {num: 42, str: 'default'}) {}
```

<a id="formatting-class-literals"></a>
<a id="features-classes"></a>

<div class="numbered"></div>

<a id="classes"></a>

### 类

<div class="numbered"></div>

<a id="class-declarations"></a>

#### 类声明

类声明*不得*以分号结尾。

<div class='goodcode'></div>

```ts
class Foo {
}
```

<div class='badcode'></div>

```ts
class Foo {
}; // Unnecessary semicolon
```

相应地，包含类表达式的语句*必须*以分号结尾。

<div class='goodcode'></div>

```ts
const Baz = class extends Bar {
  method(): number {
    return this.x;
  }
}; // Semicolon here as this is a statement, not a declaration
```

<div class='badcode'></div>

```ts
const Baz = class extends Bar {
  method(): number {
    return this.x;
  }
}
```

对于在类声明的花括号与类的其他内容之间留空行的做法，既不鼓励也不反对。

<div class='goodcode'></div>

```ts
// No spaces around braces - fine.
class Baz {
  method(): number {
    return this.x;
  }
}

// A single space around both braces - also fine.
class Foo {

  method(): number {
    return this.x;
  }

}
```

<div class="numbered"></div>

<a id="no-ctor-only-members"></a>

#### 不要创建仅在构造函数中使用的成员变量

如果变量只在构造函数中使用，就可以将其改为作用域限于构造函数体的变量。这样类保存的状态更少，后续开发者也更容易理解。

有些类的方法只在构造函数中调用，更新的那部分状态也只在构造期间使用。基于相同的理由，这部分状态也应改为构造函数的局部变量。

<div class='badcode'></div>

```ts
class MyClass {
  // BAD: onlyUsedInCtor is only used in the constructor and nowhere else after
  // class initialization.
  private readonly onlyUsedInCtor = ...;
  private readonly otherDataStructure = ...;
  constructor(
    // BAD: Services only used in the constructor but kept after ctor execution.
    private readonly serviceA: ServiceA,
    private readonly serviceB: ServiceB,
    private readonly serviceC: ServiceC,
  ) {
    this.computeThing(
      this.serviceA.getA(), this.serviceB.getB(), this.serviceC.getC(),
    );
    this.otherDataStructure = computeOther(this.onlyUsedInCtor);
  }

  private computeThing(a: A, b: B, c: C) {
    this.onlyUsedInCtor = someFunctionOf(a, b, c);
  }
}
```

<div class='goodcode'></div>

```ts
class MyClass {
  private readonly otherDataStructure = ...;
  constructor(
    // GOOD: Services only used in constructor and dropped after ctor finishes.
    serviceA: ServiceA,
    serviceB: ServiceB,
    serviceC: ServiceC,
  ) {
    // GOOD: onlyUsedInCtor is a constructor-local variable.
    const onlyUsedInCtor =
      someFunctionOf(serviceA.getA(), serviceB.getB(), serviceC.getC());
    this.otherDataStructure = computeOther(onlyUsedInCtor);
  }
}
```

<div class="numbered"></div>

<a id="class-method-declarations"></a>

#### 类方法声明

类中各个方法声明之间*不得*使用分号分隔。

<div class='goodcode'></div>

```ts
class Foo {
  doThing() {
    console.log("A");
  }
}
```

<div class='badcode'></div>

```ts
class Foo {
  doThing() {
    console.log("A");
  }; // <-- unnecessary
}
```

方法声明与周围代码之间应留一个空行。

<div class='goodcode'></div>

```ts
class Foo {
  doThing() {
    console.log("A");
  }

  getOtherThing(): number {
    return 4;
  }
}
```

<div class='badcode'></div>

```ts
class Foo {
  doThing() {
    console.log("A");
  }
  getOtherThing(): number {
    return 4;
  }
}
```

<a id="features-classes-overriding-tostring"></a>

<div class="numbered"></div>

<a id="overriding-tostring"></a>

##### 重写 toString

可以重写 `toString` 方法，但该方法必须始终成功执行，且绝不能有可见的副作用。

提示：尤其要小心在 toString 中调用其他方法，异常情况可能导致无限循环。

<a id="features-classes-static-methods"></a>

<div class="numbered"></div>

<a id="static-methods"></a>

#### 静态方法

<div class="numbered"></div>

<a id="avoid-private-static-methods"></a>

##### 避免使用私有静态方法

在不影响可读性的前提下，优先使用模块内部函数，少用私有静态方法。

<div class="numbered"></div>

<a id="avoid-static-method-dynamic-dispatch"></a>

##### 不要依赖动态分派

代码*不应该*依赖静态方法的动态分派。静态方法*应该*只在直接定义它的基类本身上调用。如果某变量在运行时的值既可能是该构造函数，也可能是子类构造函数，就*不应该*通过它调用静态方法（若这样做，定义方法时*必须*加上 `@nocollapse`），也*不得*直接在自身未定义该方法的子类上调用它。

禁止：

<div class='badcode'></div>

```ts
// Context for the examples below (this class is okay by itself)
class Base {
  /** @nocollapse */ static foo() {}
}
class Sub extends Base {}

// Discouraged: don't call static methods dynamically
function callFoo(cls: typeof Base) {
  cls.foo();
}

// Disallowed: don't call static methods on subclasses that don't define it themselves
Sub.foo();

// Disallowed: don't access this in static methods.
class MyClass {
  static foo() {
    return this.staticField;
  }
}
MyClass.staticField = 1;
```

<div class="numbered"></div>

<a id="static-this"></a>

##### 避免在静态上下文中引用 `this`

代码*不得*在静态上下文中使用 `this`。

JavaScript 允许通过 `this` 访问静态字段。与其他语言不同，静态字段也会被继承。

<div class='badcode'></div>

```ts
class ShoeStore {
  static storage: Storage = ...;

  static isAvailable(s: Shoe) {
    // Bad: do not use `this` in a static method.
    return this.storage.has(s.id);
  }
}

class EmptyShoeStore extends ShoeStore {
  static storage: Storage = EMPTY_STORE;  // overrides storage from ShoeStore
}
```

为什么？

这种代码通常出人意料。作者可能没想到可以通过 this 指针访问静态字段，也可能惊讶于它们可以被重写，因为这项特性并不常用。

这种代码还会助长保留大量静态状态的反模式，影响可测试性。

<a id="disallowed-features-omitting-parents-with-new"></a>
<a id="features-classes-constructors"></a>

<div class="numbered"></div>

<a id="constructors"></a>

#### 构造函数

调用构造函数*必须*使用圆括号，即使不传任何实参也一样。

<div class='badcode'></div>

```ts
const x = new Foo;
```

<div class='goodcode'></div>

```ts
const x = new Foo();
```

省略圆括号可能导致难以察觉的错误。下面两行并不等价。

<div class='goodcode'></div>

```js
new Foo().Bar();
new Foo.Bar();
```

无须提供空构造函数或只委托给父类的构造函数，因为未指定构造函数时，ES2015 会提供默认的类构造函数。不过，带有参数属性、可见性修饰符或参数装饰器的构造函数，即使函数体为空也*不应该*省略。

<div class='badcode'></div>

```ts
class UnnecessaryConstructor {
  constructor() {}
}
```

<div class='badcode'></div>

```ts
class UnnecessaryConstructorOverride extends Base {
    constructor(value: number) {
      super(value);
    }
}
```

<div class='goodcode'></div>

```ts
class DefaultConstructor {
}

class ParameterProperties {
  constructor(private myService) {}
}

class ParameterDecorators {
  constructor(@SideEffectDecorator myService) {}
}

class NoInstantiation {
  private constructor() {}
}
```

构造函数与上下代码之间应各留一个空行。

<div class='goodcode'></div>

```ts
class Foo {
  myField = 10;

  constructor(private readonly ctorParam) {}

  doThing() {
    console.log(ctorParam.getThing() + myField);
  }
}
```

<div class='badcode'></div>

```ts
class Foo {
  myField = 10;
  constructor(private readonly ctorParam) {}
  doThing() {
    console.log(ctorParam.getThing() + myField);
  }
}
```

<div class="numbered"></div>

<a id="class-members"></a>

#### 类成员

<div class="numbered"></div>

<a id="private-fields"></a>

##### 禁用 #private 字段

不要使用私有字段（也称为私有标识符）。

<div class='badcode'></div>

```ts
class Clazz {
  #ident = 1;
}
```

请改用 TypeScript 的可见性标注。

<div class='goodcode'></div>

```ts
class Clazz {
  private ident = 1;
}
```

为什么？

TypeScript 将私有标识符降级编译时，生成的代码体积会明显增大，性能也会显著下降。ES2015 以前的版本不支持私有标识符，最低只能降级编译到 ES2015。同时，如果已用静态类型检查强制执行可见性规则，私有标识符也带不来实质性好处。

<div class="numbered"></div>

<a id="use-readonly"></a>

##### 使用 readonly

在构造函数之外从不重新赋值的属性要加 `readonly` 修饰符（无须深度不可变）。

<div class="numbered"></div>

<a id="parameter-properties"></a>

##### 参数属性

如果只是将显而易见的初始值传给类成员，请使用 TypeScript 的[参数属性](https://www.typescriptlang.org/docs/handbook/2/classes.html#parameter-properties)。

<div class='badcode'></div>

```ts
class Foo {
  private readonly barService: BarService;

  constructor(barService: BarService) {
    this.barService = barService;
  }
}
```

<div class='goodcode'></div>

```ts
class Foo {
  constructor(private readonly barService: BarService) {}
}
```

如果参数属性需要文档说明，[使用 `@param` JSDoc 标签](#parameter-property-comments)。

在导出的类中，[`isolatedDeclarations`](#isolated-declarations) 要求某些可选参数属性显式写出 `|undefined`（例如应写成 `opts?: Options|undefined`，而 `name?: string` 无须添加），即使是 `private` 属性也不例外。

<div class="numbered"></div>

<a id="field-initializers"></a>

##### 字段初始化表达式

如果类成员的初始化不依赖构造函数参数或参数属性，就在声明处初始化。有时这样就能完全省去构造函数。

<div class='badcode'></div>

```ts
class Foo {
  private readonly userList: string[];

  constructor() {
    this.userList = [];
  }
}
```

<div class='goodcode'></div>

```ts
class Foo {
  private readonly userList: string[] = [];
}
```

由于 TypeScript 将这种模式转译为 JavaScript 的方式，目前可以在字段初始化表达式中引用参数属性。转译方式正在改为与 JavaScript 语言语义一致，将来这种引用会导致 TypeScript 编译错误，因此应避免这种模式。

<div class='badcode'></div>

```ts
class Foo {
  // BAD: references a property (`this.state`) that will be
  // initialized after this field.
  private readonly userList = initializeUserList(this.state);

  constructor(private readonly state: InitialState) {}
}
```

<div class='goodcode'></div>

```ts
class Foo {
  // GOOD: this must be initialized in the constructor
  private readonly userList: string[];

  // This might allow converting the parameter property into a normal
  // constructor parameter.
  constructor(state: InitialState) {
    this.userList = initializeUserList(state);
  }
}
```

提示：构造函数执行完毕后，切勿给实例添加或删除属性，这会严重妨碍虚拟机优化类的“形状”。稍后可能填充的可选字段应显式初始化为 `undefined`，防止后续改变形状。

<div class="numbered"></div>

<a id="properties-used-outside-of-class-lexical-scope"></a>

##### 在类的词法作用域之外使用的属性

如果属性的使用位置超出了所属类的词法作用域，就*不得*将其可见性设为 `private`，因为它在该类的词法作用域之外被使用。

例外：只在模板中使用的 Angular 组件属性可以使用 `private` 可见性。

根据属性的实际情况，使用 `protected` 或 `public`。

TypeScript 代码*不得*使用 `obj['foo']` 绕过属性的可见性限制。

为什么？

当属性标为 `private` 时，你就在向自动化系统和读者声明，只有声明该属性的类的方法会访问它。两者都会依赖这项声明。例如，即使其他文件设法绕过了可见性限制，未使用代码检查仍会将看似未使用的私有属性标记出来。

虽然 `obj['foo']` 看起来可以绕过 TypeScript 编译器的可见性检查，但调整构建规则可能使这种写法失效，而且它也不符合[优化兼容性](#optimization-compatibility)要求。

<a id="features-classes-getters-and-setters"></a>

<div class="numbered"></div>

<a id="classes-getters-and-setters"></a>

##### 取值器与设值器

类成员*可以*使用取值器和设值器，二者统称访问器。取值方法*必须*是[纯函数](https://en.wikipedia.org/wiki/Pure_function)（即结果一致且无副作用，取值器*不得*改变可观察状态）。访问器也有助于限制内部实现细节或冗长实现细节的可见性（见下文）。

<div class='goodcode'></div>

```ts
class Foo {
  constructor(private readonly someService: SomeService) {}

  get someMember(): string {
    return this.someService.someVariable;
  }

  set someMember(newValue: string) {
    this.someService.someVariable = newValue;
  }
}
```

<div class='badcode'></div>

```ts
class Foo {
  nextId = 0;
  get next() {
    return this.nextId++; // Bad: getter changes observable state
  }
}
```

如果用访问器隐藏类属性，被隐藏的属性*可以*加上任何完整单词作为前缀或后缀，如 `internal` 或 `wrapped`。使用这些私有属性时，尽可能通过访问器存取值。一个属性*必须*至少有一个访问器包含实质性逻辑。不要仅为隐藏属性而定义直接转发的访问器。请公开该属性（或考虑将其标为 `readonly`，避免只定义取值器而不定义设值器）。

<div class='goodcode'></div>

```ts
class Foo {
  private wrappedBar = '';
  get bar() {
    return this.wrappedBar || 'bar';
  }

  set bar(wrapped: string) {
    this.wrappedBar = wrapped.trim();
  }
}
```

<div class='badcode'></div>

```ts
class Bar {
  private barInternal = '';
  // Neither of these accessors have logic, so just make bar public.
  get bar() {
    return this.barInternal;
  }

  set bar(value: string) {
    this.barInternal = value;
  }
}
```

*不得*使用 `Object.defineProperty` 定义取值器和设值器，因为它会妨碍属性重命名。

<a id="features-classes-computed-properties"></a>

<div class="numbered"></div>

<a id="class-computed-properties"></a>

##### 计算属性

类中只有属性为符号时才允许使用计算属性。不允许使用字典式属性（即带引号的键或计算得出的非符号键）。凡是逻辑上可迭代的类，都应定义 `[Symbol.iterator]` 方法。除此之外，谨慎使用 `Symbol`。

提示：使用其他任何内置符号（如 `Symbol.isConcatSpreadable`）时要小心，编译器不会为它们提供兼容实现，因此在旧版浏览器中无法使用。

<div class="numbered"></div>

<a id="visibility"></a>

#### 可见性

限制属性、方法乃至整个类型的可见性，有助于保持代码解耦。

*   尽可能限制符号的可见性。
*   考虑将私有方法改为同一文件中位于所有类之外的未导出函数，并将私有属性移入单独的未导出类中。
*   TypeScript 符号默认公开。除非要在构造函数中声明非只读的公开参数属性，否则绝不要使用 `public` 修饰符。

<div class='badcode'></div>

```ts
class Foo {
  public bar = new Bar();  // BAD: public modifier not needed

  constructor(public readonly baz: Baz) {}  // BAD: readonly implies it's a property which defaults to public
}
```

<div class='goodcode'></div>

```ts
class Foo {
  bar = new Bar();  // GOOD: public modifier not needed

  constructor(public baz: Baz) {}  // public modifier allowed
}
```

另见[导出项的可见性](#export-visibility)。

<div class="numbered"></div>

<a id="disallowed-class-patterns"></a>

#### 禁止的类用法

<a id="features-classes-prototypes"></a>

<div class="numbered"></div>

<a id="class-prototypes"></a>

##### 不要直接操作 `prototype`

使用 `class` 关键字定义类，比定义 `prototype` 属性更清晰易读。普通实现代码不应操作这些对象。明确禁止使用混入（mixin）和修改内置对象的原型。

**例外**：框架代码（如 Polymer 或 Angular）可能需要使用 `prototype`，不应为了避开它而采用更糟糕的变通方案。

<a id="features-functions"></a>

<div class="numbered"></div>

<a id="functions"></a>

### 函数

<div class="numbered"></div>

<a id="terminology"></a>

#### 术语

函数有很多种，彼此之间有细微差别。本指南采用以下与 [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions) 一致的术语。

*   “函数声明”：使用 `function` 关键字的声明（不属于表达式）。
*   “函数表达式”：使用 `function` 关键字的表达式，通常用于赋值或作为参数传递。
*   “箭头函数”：使用 `=>` 语法的表达式。
*   “块体”：箭头函数右侧带有花括号的部分。
*   “简写体”：箭头函数右侧不带花括号的部分。

本节不涉及方法和类或构造函数。

<div class="numbered"></div>

<a id="function-declarations"></a>

#### 具名函数优先采用函数声明

定义具名函数时，优先使用函数声明，少用箭头函数或函数表达式。

<div class='goodcode'></div>

```ts
function foo() {
  return 42;
}
```

<div class='badcode'></div>

```ts
const foo = () => 42;
```

例如，在需要显式类型注解时，*可以*使用箭头函数。

<div class='goodcode'></div>

```ts
interface SearchFunction {
  (source: string, subString: string): boolean;
}

const fooSearch: SearchFunction = (source, subString) => { ... };
```

<a id="features-functions-nested-functions"></a>

<div class="numbered"></div>

<a id="nested-functions"></a>

#### 嵌套函数

嵌套在其他方法或函数中的函数，*可以*视情况使用函数声明或箭头函数。尤其在方法体中，优先使用箭头函数，因为它能访问外部的 `this`。

<a id="use-arrow-functions-in-expressions"></a>

<div class="numbered"></div>

<a id="function-expressions"></a>

#### 不要使用函数表达式

不要使用函数表达式。请改用箭头函数。

<div class='goodcode'></div>

```ts
bar(() => { this.doSomething(); })
```

<div class='badcode'></div>

```ts
bar(function() { ... })
```

**例外：** *只有*在代码必须动态重新绑定 `this`（但[不推荐](#rebinding-this)这样做）或定义生成器函数（没有对应的箭头语法）时，才*可以*使用函数表达式。

<a id="features-functions-arrow-functions"></a>
<a id="expression-bodies-vs-block-bodies"></a>

<div class="numbered"></div>

<a id="arrow-function-bodies"></a>

#### 箭头函数体

视情况为箭头函数使用简写体（即表达式）或块体。

<div class='goodcode'></div>

```ts
// Top level functions use function declarations.
function someFunction() {
  // Block bodies are fine:
  const receipts = books.map((b: Book) => {
    const receipt = payMoney(b.price);
    recordTransaction(receipt);
    return receipt;
  });

  // Concise bodies are fine, too, if the return value is used:
  const longThings =
      myValues.filter((v) => v.length > 1000).map((v) => String(v));

  function payMoney(amount: number) {
    // function declarations are fine, but must not access `this`.
  }

  // Nested arrow functions may be assigned to a const.
  const computeTax = (amount: number) => amount * 0.12;
}
```

只有实际使用函数的返回值时才能使用简写体。其他情况下，块体可确保返回类型为 `void`，并防止潜在的副作用。

<div class='badcode'></div>

```ts
// BAD: use a block body if the return value of the function is not used.
myPromise.then((v) => console.log(v));
// BAD: this typechecks, but the return value still leaks.
let f: () => void;
f = () => 1;
```

<div class='goodcode'></div>

```ts
// GOOD: return value is unused, use a block body.
myPromise.then((v) => {
  console.log(v);
});
// GOOD: code may use blocks for readability.
const transformed = [1, 2, 3].map((v) => {
  const intermediate = someComplicatedExpr(v);
  const more = acrossManyLines(intermediate);
  return worthWrapping(more);
});
// GOOD: explicit `void` ensures no leaked return value
myPromise.then((v) => void console.log(v));
```

提示：不使用结果时，可以用 `void` 运算符确保采用表达式体的箭头函数返回 `undefined`。

<div class="numbered"></div>

<a id="rebinding-this"></a>

#### 重新绑定 `this`

除非专门用于重新绑定 `this` 指针，否则函数表达式和函数声明*不得*使用 `this`。大多数情况下，用箭头函数或显式参数即可避免重新绑定 `this`。

<div class='badcode'></div>

```ts
function clickHandler() {
  // Bad: what's `this` in this context?
  this.textContent = 'Hello';
}
// Bad: the `this` pointer reference is implicitly set to document.body.
document.body.onclick = clickHandler;
```

<div class='goodcode'></div>

```ts
// Good: explicitly reference the object from an arrow function.
document.body.onclick = () => { document.body.textContent = 'hello'; };
// Alternatively: take an explicit parameter
const setTextFn = (e: HTMLElement) => { e.textContent = 'hello'; };
document.body.onclick = setTextFn.bind(null, document.body);
```

优先使用箭头函数，少用 `f.bind(this)`、`goog.bind(f, this)` 或 `const self = this` 等其他绑定 `this` 的方法。

<div class="numbered"></div>

<a id="functions-as-callbacks"></a>

#### 优先传递箭头函数作为回调

调用回调函数时，可能传入意料之外的实参。它们虽然能通过类型检查，却仍会导致逻辑错误。

避免将具名回调直接传给高阶函数，除非能确定两个函数的调用签名都很稳定。尤其要留意不常使用的可选参数。

<div class='badcode'></div>

```ts
// BAD: Arguments are not explicitly passed, leading to unintended behavior
// when the optional `decimals` argument gets the array indices 0, 1, and 2.
const strs = [1.23, 4.56, 7.89].map(googFormat.numericValueToString);
// > ['1', '4.6', '7.89'];
```

优先传入一个箭头函数，将参数显式转发给具名回调。

<div class='goodcode'></div>

```ts
// GOOD: Arguments are explicitly passed to the callback
const strs = [1.23, 4.56, 7.89].map((n) => googFormat.numericValueToString(n));
// > ['1.23', '4.56', '7.89']

// GOOD: Function is locally defined and is designed to be used as a callback
function dayFilter(element: string|null|undefined) {
  return element != null && element.endsWith('day');
}

const days = ['tuesday', undefined, 'juice', 'wednesday'].filter(dayFilter);
```

<div class="numbered"></div>

<a id="arrow-functions-as-properties"></a>

#### 将箭头函数用作属性

类通常*不应该*包含初始化为箭头函数的属性。这种属性要求调用方知道被调用函数的 `this` 已绑定，容易让人更难弄清 `this` 指向什么，使用此类处理器的调用处和引用处看上去也像是有错（即必须了解其他位置的代码才能确认其正确性）。代码*应该*始终通过箭头函数调用实例方法（`const handler = (x) => { this.listener(x); };`），*不应该*获取或传递实例方法的引用（~~`const handler = this.listener; handler(x);`~~）。

> 注意：在某些特定情况下，例如在模板中绑定函数时，将箭头函数用作属性很有用，可以使代码更易读。请根据实际情况判断。另见下文的 [`Event Handlers`](#event-handlers) 一节。

<div class='badcode'></div>

```ts
class DelayHandler {
  constructor() {
    // Problem: `this` is not preserved in the callback. `this` in the callback
    // will not be an instance of DelayHandler.
    setTimeout(this.patienceTracker, 5000);
  }
  private patienceTracker() {
    this.waitedPatiently = true;
  }
}
```

<div class='badcode'></div>

```ts
// Arrow functions usually should not be properties.
class DelayHandler {
  constructor() {
    // Bad: this code looks like it forgot to bind `this`.
    setTimeout(this.patienceTracker, 5000);
  }
  private patienceTracker = () => {
    this.waitedPatiently = true;
  }
}
```

<div class='goodcode'></div>

```ts
// Explicitly manage `this` at call time.
class DelayHandler {
  constructor() {
    // Use anonymous functions if possible.
    setTimeout(() => {
      this.patienceTracker();
    }, 5000);
  }
  private patienceTracker() {
    this.waitedPatiently = true;
  }
}
```

<div class="numbered"></div>

<a id="event-handlers"></a>

#### 事件处理器

如果无须移除事件处理器（例如事件由类本身发出），*可以*使用箭头函数。如果需要移除处理器，就应使用箭头函数属性，因为它会自动捕获 `this`，并提供一个用于移除处理器的稳定引用。

<div class='goodcode'></div>

```ts
// Event handlers may be anonymous functions or arrow function properties.
class Component {
  onAttached() {
    // The event is emitted by this class, no need to uninstall.
    this.addEventListener('click', () => {
      this.listener();
    });
    // this.listener is a stable reference, we can uninstall it later.
    window.addEventListener('onbeforeunload', this.listener);
  }
  onDetached() {
    // The event is emitted by window. If we don't uninstall, this.listener will
    // keep a reference to `this` because it's bound, causing a memory leak.
    window.removeEventListener('onbeforeunload', this.listener);
  }
  // An arrow function stored in a property is bound to `this` automatically.
  private listener = () => {
    confirm('Do you want to exit the page?');
  }
}
```

不要在注册事件处理器的表达式中使用 `bind`，因为它会创建临时引用，导致处理器无法移除。

<div class='badcode'></div>

```ts
// Binding listeners creates a temporary reference that prevents uninstalling.
class Component {
  onAttached() {
    // This creates a temporary reference that we won't be able to uninstall
    window.addEventListener('onbeforeunload', this.listener.bind(this));
  }
  onDetached() {
    // This bind creates a different reference, so this line does nothing.
    window.removeEventListener('onbeforeunload', this.listener.bind(this));
  }
  private listener() {
    confirm('Do you want to exit the page?');
  }
}
```

<a id="features-functions-default-parameters"></a>

<div class="numbered"></div>

<a id="parameter-initializers"></a>

#### 参数初始化表达式

可选的函数参数*可以*指定默认初始化表达式，在省略实参时使用。初始化表达式*不得*产生任何可观察的副作用，且*应该*尽量简单。

<div class='goodcode'></div>

```ts
function process(name: string, extraContext: string[] = []) {}
function activate(index = 0) {}
```

<div class='badcode'></div>

```ts
// BAD: side effect of incrementing the counter
let globalCounter = 0;
function newId(index = globalCounter++) {}

// BAD: exposes shared mutable state, which can introduce unintended coupling
// between function calls
class Foo {
  private readonly defaultPaths: string[];
  frobnicate(paths = defaultPaths) {}
}
```

谨慎使用默认参数。如果可选参数较多且没有自然顺序，优先使用[解构](#features-objects-destructuring)创建易读的 API。

<a id="features-functions-rest-parameters"></a>
<a id="features-functions-spread-operator"></a>

<div class="numbered"></div>

<a id="rest-and-spread"></a>

#### 适当时优先使用剩余参数和展开语法

使用*剩余*参数代替访问 `arguments`。绝不要将局部变量或参数命名为 `arguments`，否则会遮蔽同名的内置标识符，引起混淆。

<div class='goodcode'></div>

```ts
function variadic(array: string[], ...numbers: number[]) {}
```

使用函数展开语法代替 `Function.prototype.apply`。

<a id="features-functions-generators"></a>

<div class="numbered"></div>

<a id="formatting-functions"></a>

#### 函数格式

函数体开头和结尾不得留空行。

函数体内部*可以*酌情插入单个空行，对语句进行*逻辑分组*。

生成器应将 `*` 紧接在 `function` 和 `yield` 关键字之后，如 `function* foo()` 和 `yield* iter`，避免 ~~`function *foo()`~~ 或 ~~`yield *iter`~~。

建议给单参数箭头函数的左侧加上圆括号，但不强制要求。

剩余参数和展开语法中的 `...` 后不要加空格。

<div class='goodcode'></div>

```ts
function myFunction(...elements: number[]) {}
myFunction(...array, ...iterable, ...generator());
```

<div class="numbered"></div>

<a id="function-length"></a>

#### 函数长度

函数和类方法要短小、职责集中。

虽然对函数和方法的长度没有硬性限制，但如果超过约 40 行，就应考虑能否在不破坏程序结构的前提下拆分。

这没有精确的判断方法，但以下迹象可能表明方法过于复杂。

*   存在多层嵌套。
*   包含多个独立的代码块，每一块都需要注释解释其作用。
*   必须在不同位置处理不同类型的异常。
*   一个屏幕无法完整显示。

如果这样的函数难以维护、错误难以调试，或你希望在多种场景中使用其中一部分，就考虑把它拆成更小、更易管理的部分。注意，只用一次的私有辅助方法或类并没有问题，它们可以有效提高代码的可读性。

<div class="numbered"></div>

<a id="features-this"></a>

### this

只在以下位置使用 `this`：类构造函数和方法、显式声明了 `this` 类型的函数（如 `function func(this: ThisType, ...)`），或在允许使用 `this` 的作用域中定义的箭头函数。

切勿用 `this` 指代全局对象、`eval` 的上下文、事件目标，或本无必要却通过 `call()` 或 `apply()` 调用的函数。

<div class='badcode'></div>

```ts
this.alert('Hello');
```

<div class="numbered"></div>

<a id="primitive-literals"></a>

### 原始类型字面量

<a id="features-string-literals"></a>

<div class="numbered"></div>

<a id="string-literals"></a>

#### 字符串字面量

<a id="features-strings-use-single-quotes"></a>

<div class="numbered"></div>

<a id="use-single-quotes"></a>

##### 使用单引号

普通字符串字面量用单引号（`'`）括起，不用双引号（`"`）。

例外：如果字符串中包含单引号，可以使用双引号作为定界符，省去对单引号的转义。

<a id="syntax-no-line-continuations"></a>
<a id="features-strings-no-line-continuations"></a>

<div class="numbered"></div>

<a id="no-line-continuations"></a>

##### 禁止续行符

普通字符串字面量和模板字符串字面量中都不要使用*续行符*（即在字符串字面量内用反斜杠结束一行）。虽然 ES5 允许这种写法，但如果反斜杠后有行尾空白，就可能导致棘手的错误，读者也不容易察觉。

禁止：

<div class='badcode'></div>

```ts
const LONG_STRING = 'This is a very very very very very very very long string. \
    It inadvertently contains long stretches of spaces due to how the \
    continued lines are indented.';
```

应改写为

<div class='goodcode'></div>

```ts
const LONG_STRING = 'This is a very very very very very very long string. ' +
    'It does not contain long stretches of spaces because it uses ' +
    'concatenated strings.';
const SINGLE_STRING =
    'http://it.is.also/acceptable_to_use_a_single_long_string_when_breaking_would_hinder_search_discoverability';
```

<a id="features-strings-template-strings"></a>

<div class="numbered"></div>

<a id="template-literals"></a>

##### 模板字面量

优先使用模板字面量（以 `` ` `` 为定界符），避免复杂的字符串拼接，尤其是涉及多个字符串字面量时。模板字面量可以跨行。

模板字面量跨行时，无须遵循外围块的缩进。如果增加的空白无关紧要，也可以遵循该缩进。

示例：

<div class='goodcode'></div>

```ts
function arithmetic(a: number, b: number) {
  return `Here is a table of arithmetic operations:
${a} + ${b} = ${a + b}
${a} - ${b} = ${a - b}
${a} * ${b} = ${a * b}
${a} / ${b} = ${a / b}`;
}
```

<a id="features-number-literals"></a>

<div class="numbered"></div>

<a id="number-literals"></a>

#### 数字字面量

数字可以用十进制、十六进制、八进制或二进制表示。十六进制、八进制和二进制必须分别使用小写前缀 `0x`、`0o`、`0b`。除非后面紧跟 `x`、`o` 或 `b`，否则绝不要加前导零。

<div class="numbered"></div>

<a id="type-coercion"></a>

#### 类型强制转换

TypeScript 代码*可以*使用 `String()` 和 `Boolean()` 函数（注意，不加 `new`！）、字符串模板字面量或 `!!` 来强制转换类型。

<div class='goodcode'></div>

```ts
const bool = Boolean(0);
const str = String(aNumber);
const bool2 = !!str;
const str2 = `result: ${bool2}`;
```

枚举类型的值（包括枚举类型与其他类型的联合类型）*不得*用 `Boolean()` 或 `!!` 转成布尔值，必须用比较运算符显式比较。

<div class='badcode'></div>

```ts
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
let enabled = Boolean(level);

const maybeLevel: SupportLevel|undefined = ...;
enabled = !!maybeLevel;
```

<div class='goodcode'></div>

```ts
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
let enabled = level !== SupportLevel.NONE;

const maybeLevel: SupportLevel|undefined = ...;
enabled = maybeLevel !== undefined && maybeLevel !== SupportLevel.NONE;
```

为什么？

在大多数场景中，枚举名在运行时映射到哪个数字或字符串并不重要，因为源代码中按名称引用枚举值。因此，工程师习惯于不去考虑这一点。如果遇到它*确实*重要的场景，结果就会出乎意料，应尽量避免。枚举转布尔值就是一例。尤其是默认情况下，第一个声明的枚举值为假值（因为它是 0），其余均为真值，这很可能出乎意料。读到使用某个枚举值的代码时，读者甚至可能不知道它是否是第一个声明的值。

不推荐通过拼接字符串将值转成字符串，因为我们会检查加号两侧操作数的类型是否匹配。

<div class="numbered"></div>

<a id="coercing-to-numbers"></a>

##### 强制转换为数字

解析数字可能以各种方式失败，边界情况常出人意料，而且不同解析方法的行为互有差异，有时甚至不一致（例如对空白、空字符串、科学记数法、溢出为无穷大、进制前缀等的处理）。此外，在错误的层次执行解析往往意味着代码设计有问题。代码*必须*检查所有数字强制转换的结果，显式处理任何可能出现且不抛出异常的失败情况（例如处理所有 `NaN` 结果）。

代码*不得*使用一元加号（如 `+str`）或 `parseFloat` 将字符串强制转换为数字。前者在代码审查中很容易被忽略，后者会默默忽略输入字符串末尾的无效内容。两种情况都优先改用 `Number`。

除非需要使用非十进制的基数，否则代码*不得*使用 `parseInt`。此时，在解析前*必须*检查输入字符串的有效性（即所有字符均为有效数位），确保末尾的无效内容不会被悄然忽略。还*必须*检查结果是否为 `NaN`。

<div class='badcode'></div>

```ts
const x = +y;
const x1 = parseFloat(y1);
```

<div class='goodcode'></div>

```ts
const x = Number(y);
if (!isFinite(x)) throw new Error(...);
```

<a id="type-coercion-implicit"></a>

<div class="numbered"></div>

<a id="implicit-coercion"></a>

##### 隐式转换

在会隐式转换为布尔值的条件子句中（具体指 `if`、`for` 和 `while` 语句中的条件），不要再显式转换为布尔值。

<div class='badcode'></div>

```ts
const foo: MyInterface|null = ...;
if (!!foo) {...}
while (!!foo) {...}
```

<div class='goodcode'></div>

```ts
const foo: MyInterface|null = ...;
if (foo) {...}
while (foo) {...}
```

[与显式转换一样](#type-coercion)，枚举类型的值（包括枚举类型与其他类型的联合类型）*不得*隐式转换为布尔值，必须用比较运算符显式比较。

<div class='badcode'></div>

```ts
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
if (level) {...}

const maybeLevel: SupportLevel|undefined = ...;
if (maybeLevel) {...}
```

<div class='goodcode'></div>

```ts
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
if (level !== SupportLevel.NONE) {...}

const maybeLevel: SupportLevel|undefined = ...;
if (maybeLevel !== undefined && maybeLevel !== SupportLevel.NONE) {...}
```

其他类型的值可以隐式转换为布尔值，也可以用比较运算符显式比较。

<div class='goodcode'></div>

```ts
// Explicitly comparing > 0 is OK:
if (arr.length > 0) {...}
// so is relying on boolean coercion:
if (arr.length) {...}
```

<a id="features-control-structures"></a>

<div class="numbered"></div>

<a id="control-structures"></a>

### 控制结构

<a id="formatting-braces"></a>
<a id="formatting-braces-all"></a>

<div class="numbered"></div>

<a id="control-flow-statements-blocks"></a>

#### 控制流语句和块

控制流语句（`if`、`else`、`for`、`do`、`while` 等）始终用花括号将所含代码括成块，即使主体只有一条语句。非空块的第一条语句必须另起一行。

<div class='goodcode'></div>

```ts
for (let i = 0; i < x; i++) {
  doSomethingWith(i);
}

if (x) {
  doSomethingWithALongMethodNameThatForcesANewLine(x);
}
```

<div class='badcode'></div>

```ts
if (x)
  doSomethingWithALongMethodNameThatForcesANewLine(x);

for (let i = 0; i < x; i++) doSomethingWith(i);
```

**例外：** 可以写在一行内的 `if` 语句*可以*省略块。

<div class='goodcode'></div>

```ts
if (x) x.doFoo();
```

<div class="numbered"></div>

<a id="assignment-in-control-statements"></a>

##### 控制语句中的赋值

尽量避免在控制语句内部给变量赋值。在控制语句中，赋值很容易被误认为相等性检查。

<div class='badcode'></div>

```ts
if (x = someFunction()) {
  // Assignment easily mistaken with equality check
  // ...
}
```

<div class='goodcode'></div>

```ts
x = someFunction();
if (x) {
  // ...
}
```

如果更适合在控制语句中赋值，就在赋值表达式外多加一对圆括号，表明这是有意为之。

```ts
while ((x = someFunction())) {
  // Double parenthesis shows assignment is intentional
  // ...
}
```

<a id="features-for-loops"></a>

<div class="numbered"></div>

<a id="iterating-containers"></a>

##### 遍历容器

遍历数组时优先使用 `for (... of someArr)`。也允许使用 `Array.prototype.forEach` 和普通的 `for` 循环。

<div class='goodcode'></div>

```ts
for (const x of someArr) {
  // x is a value of someArr.
}

for (let i = 0; i < someArr.length; i++) {
  // Explicitly count if the index is needed, otherwise use the for/of form.
  const x = someArr[i];
  // ...
}
for (const [i, x] of someArr.entries()) {
  // Alternative version of the above.
}
```

`for`-`in` 循环只能用于字典式对象（更多信息见[下文](#optimization-compatibility-for-property-access)）。不要使用 `for (... in ...)` 遍历数组，因为它返回的是数组下标（而且是字符串！），并非元素值，这有悖直觉。

<div class='badcode'></div>

```ts
for (const x in someArray) {
  // x is the index!
}
```

在 `for`-`in` 循环中应使用 `Object.prototype.hasOwnProperty` 排除不需要的原型属性。尽可能优先使用 `for`-`of` 配合 `Object.keys`、`Object.values` 或 `Object.entries`，少用 `for`-`in`。

<div class='goodcode'></div>

```ts
for (const key in obj) {
  if (!obj.hasOwnProperty(key)) continue;
  doWork(key, obj[key]);
}
for (const key of Object.keys(obj)) {
  doWork(key, obj[key]);
}
for (const value of Object.values(obj)) {
  doWorkValOnly(value);
}
for (const [key, value] of Object.entries(obj)) {
  doWork(key, value);
}
```

<a id="formatting-grouping-parentheses"></a>

<div class="numbered"></div>

<a id="grouping-parentheses"></a>

#### 分组圆括号

只有作者与审查者一致认为省略圆括号后代码几乎不可能引起合理的误解，且添加圆括号也不会使代码更易读时，才能省略可选的分组圆括号。假设每位读者都背熟了整张运算符优先级表是*不*合理的。

不要在 `delete`、`typeof`、`void`、`return`、`throw`、`case`、`in`、`of` 或 `yield` 后面的整个表达式外加不必要的圆括号。

<a id="exceptions"></a>
<a id="features-exceptions"></a>

<div class="numbered"></div>

<a id="exception-handling"></a>

#### 异常处理

异常是语言的重要组成部分，出现异常情况时就应使用。

自定义异常是函数传递额外错误信息的好办法。凡是原生 `Error` 类型不足以满足需要时，都应定义并使用自定义异常。

优先抛出异常，少用临时设计的错误处理方式（如传递错误容器的引用类型，或返回带有错误属性的对象）。

<div class="numbered"></div>

<a id="instantiate-errors-using-new"></a>

##### 用 `new` 实例化错误对象

实例化异常时始终使用 `new Error()`，不要直接调用 `Error()`。两种方式都会创建新的 `Error` 实例，但使用 `new` 与其他对象的实例化方式更一致。

<div class='goodcode'></div>

```ts
throw new Error('Foo is not a valid bar.');
```

<div class='badcode'></div>

```ts
throw Error('Foo is not a valid bar.');
```

<div class="numbered"></div>

<a id="only-throw-errors"></a>

##### 只抛出错误对象

虽然 JavaScript 允许抛出任意值，但只有抛出的值是 `Error` 时才会填充堆栈跟踪信息。**不要**抛出原始值（包括字符串、数字、null 或 undefined），也不要抛出不属于 `Error` 或其子类实例的对象。这一限制也适用于所有可能抛出其参数的 API，包括 `Promise.reject` 和 `AbortSignal` 的各种 `abort` 方法。

<div class='badcode'></div>

```ts
// bad: does not get a stack trace.
throw 'oh noes!';
// For promises
new Promise((resolve, reject) => void reject('oh noes!'));
Promise.reject();
Promise.reject('oh noes!');
// For abort signals
new AbortController().abort('my custom abort error');
AbortSignal.abort('my other custom abort error');
```

只抛出 `Error` 或其子类的实例。

<div class='goodcode'></div>

```ts
// Throw only Errors
throw new Error('oh noes!');
// ... or subtypes of Error.
class MyError extends Error {}
throw new MyError('my oh noes!');
// For promises
new Promise((resolve) => resolve()); // No reject is OK.
new Promise((resolve, reject) => void reject(new Error('oh noes!')));
Promise.reject(new Error('oh noes!'));
// For abort signals
new AbortController().abort();  // No reason is OK.
AbortSignal.abort();
new AbortController().abort(new Error('my custom abort error'));
AbortSignal.abort(new Error('my other custom abort error'));
```

注意：调用 `AbortController#abort` 或 `AbortSignal.abort` 时不传实参是合法的，因为默认会创建一个新的“AbortError”`DOMException`，并将其赋给 `AbortSignal#reason`（见 [MDN](https://developer.mozilla.org/en-US/docs/Web/API/AbortController/abort#reason)）。

<div class="numbered"></div>

<a id="catching-and-rethrowing"></a>

##### 捕获并重新抛出

捕获错误时，代码*应该*假定抛出的所有错误都是 `Error` 的实例。

<div class='goodcode'></div>

```ts
function assertIsError(e: unknown): asserts e is Error {
  if (!(e instanceof Error)) throw new Error("e is not an Error");
}

try {
  doSomething();
} catch (e: unknown) {
  // All thrown errors must be Error subtypes. Do not handle
  // other possible values unless you know they are thrown.
  assertIsError(e);
  displayError(e.message);
  // or rethrow:
  throw e;
}
```

异常处理器*不得*防御性地处理非 `Error` 类型，除非确知被调用的 API 违反上述规则，会抛出非 `Error` 的值。这种情况下应添加注释，明确说明这些非 `Error` 值来自哪里。

<div class='goodcode'></div>

```ts
try {
  badApiThrowingStrings();
} catch (e: unknown) {
  // Note: bad API throws strings instead of errors.
  if (typeof e === 'string') { ... }
}
```

为什么？

避免[过度防御式编程](https://en.wikipedia.org/wiki/Defensive_programming#Offensive_programming)。在大部分代码都不会遇到的问题上反复设置同样的防护，只会产生无用的样板代码。

<a id="features-empty-catch-blocks"></a>

<div class="numbered"></div>

<a id="empty-catch-blocks"></a>

##### 空 catch 块

捕获异常后什么也不做，极少是正确的处理方式。如果确实适合在 catch 块中不做任何处理，要用注释说明理由。

<div class='goodcode'></div>

```ts
  try {
    return handleNumericResponse(response);
  } catch (e: unknown) {
    // Response is not numeric. Continue to handle as text.
  }
  return handleTextResponse(response);
```

禁止：

<div class='badcode'></div>

```ts
  try {
    shouldFail();
    fail('expected an error');
  } catch (expected: unknown) {
  }
```

提示：与某些其他语言不同，上述模式在这里根本行不通，因为它会捕获 `fail` 抛出的错误。请改用 `assertThrows()`。

<a id="features-switch-statements"></a>
<a id="features-switch-default-case"></a>

<div class="numbered"></div>

<a id="error-cause"></a>

##### ErrorOptions 的 cause 必须是 Error 对象

给 ErrorOptions 参数传递实参时，必须用错误类型的子类型实例初始化 `cause` 属性。这样就能形成一条错误对象链，提供有用的堆栈跟踪信息。

<div class='goodcode'></div>

```ts
try {
  ...
} catch (e: unknown) {
  if (e instanceof Error) {
    throw new Error('Something went wrong', {cause: e});
  }
}
```

<div class='badcode'></div>

```ts
const status = doSomething();
if (status !== success) {
  throw new Error('doSomething failed', {cause: status});
}
```

如果 `cause` 的初始化表达式引用了 catch 子句中类型为 unknown 的变量，可以省略类型检查，因为我们的代码库假设只会抛出 `Error` 对象。

<div class='goodcode'></div>

```ts
try {
  ...
} catch (e: unknown) {
  // No need to check the type of e.
  throw new Error('Something went wrong', {cause: e});
}
```

在 TypeScript 中，`Error` 类型恰好可以赋给 `ErrorOptions`。因此有可能误将错误对象作为 ErrorOptions 参数传入，这很可能是代码中的缺陷。

<div class='badcode'></div>

```ts
try {
  ...
} catch (e: unknown) {
  if (e instanceof Error) {
    throw new Error('Something went wrong', e);
  }
}
```

<div class="numbered"></div>

<a id="switch-statements"></a>

#### switch 语句

所有 `switch` 语句都*必须*包含一个 `default` 语句组，即使其中没有代码。`default` 语句组必须放在最后。

<div class='goodcode'></div>

```ts
switch (x) {
  case Y:
    doSomethingElse();
    break;
  default:
    // nothing to do.
}
```

在 switch 块中，每个语句组通过 `break`、`return` 语句或抛出异常直接结束执行。非空语句组（`case ...`）*不得*贯穿执行到下一组（由编译器强制检查）。

<div class='badcode'></div>

```ts
switch (x) {
  case X:
    doSomething();
    // fall through - not allowed!
  case Y:
    // ...
}
```

空语句组允许贯穿执行到下一组。

<div class='goodcode'></div>

```ts
switch (x) {
  case X:
  case Y:
    doSomething();
    break;
  default: // nothing to do.
}
```

<a id="features-equality-checks"></a>
<a id="features-equality-checks-exceptions"></a>

<div class="numbered"></div>

<a id="equality-checks"></a>

#### 相等性检查

始终使用严格相等（`===`）和严格不等（`!==`）运算符。双等号类运算符会引发容易出错的类型强制转换，既难以理解，JavaScript 虚拟机执行起来也更慢。另见 [JavaScript 相等性表](https://dorey.github.io/JavaScript-Equality-Table/)。

<div class='badcode'></div>

```ts
if (foo == 'bar' || baz != bam) {
  // Hard to understand behaviour due to type coercion.
}
```

<div class='goodcode'></div>

```ts
if (foo === 'bar' || baz !== bam) {
  // All good here.
}
```

**例外：** 与字面量 `null` 比较时，*可以*使用 `==` 和 `!=` 运算符，同时涵盖 `null` 和 `undefined` 两种值。

<div class='goodcode'></div>

```ts
if (foo == null) {
  // Will trigger when foo is null or undefined.
}
```

<div class="numbered"></div>

<a id="type-and-non-nullability-assertions"></a>

#### 类型断言和非空断言

类型断言（`x as SomeType`）和非空断言（`y!`）并不安全。两者只会让 TypeScript 编译器停止报错，却不会为这些断言插入相应的运行时检查，因此程序可能在运行时崩溃。

因此，如果没有显而易见或明确说明的理由，就*不应该*使用类型断言和非空断言。

避免以下写法：

<div class='badcode'></div>

```ts
(x as Foo).foo();

y!.bar();
```

如果需要断言类型或非空性，最佳做法是显式编写相应的运行时检查。

<div class='goodcode'></div>

```ts
// assuming Foo is a class.
if (x instanceof Foo) {
  x.foo();
}

if (y) {
  y.bar();
}
```

有时根据代码局部的某个特性，可以确定使用断言是安全的。这时*应该*补充说明，解释为何可以接受这种不安全的行为。

<div class='goodcode'></div>

```ts
// x is a Foo, because ...
(x as Foo).foo();

// y cannot be null, because ...
y!.bar();
```

如果类型断言或非空断言的理由显而易见，*可以*省略注释。例如，生成的 proto 代码总是可空，但在当前代码的上下文中，大家可能都知道某些字段后端一定会提供。请自行判断。

<div class="numbered"></div>

<a id="type-assertions-syntax"></a>

##### 类型断言语法

类型断言*必须*使用 `as` 语法，不用尖括号语法。这样访问成员时就必须用圆括号括起断言。

<div class='badcode'></div>

```ts
const x = (<Foo>z).length;
const y = <Foo>z.length;
```

<div class='goodcode'></div>

```ts
// z must be Foo because ...
const x = (z as Foo).length;
```

<div class="numbered"></div>

<a id="double-assertions"></a>

##### 双重断言

根据 [TypeScript 手册](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)，TypeScript 只允许通过类型断言将类型转换为原类型的*更具体*或*更宽泛*的形式。添加不符合这一条件的类型断言（`x as Foo`）会报错：“将类型 ‘X’ 转换为类型 ‘Y’ 可能有误，因为这两种类型没有足够的重叠。”

如果确信断言安全，可以执行*双重断言*。这需要先转换为 `unknown`，因为它比所有类型都更宽泛。

<div class='goodcode'></div>

```ts
// x is a Foo here, because...
(x as unknown as Foo).fooMethod();
```

中间类型使用 `unknown`，不用 `any` 或 `{}`。

<div class="numbered"></div>

<a id="type-assertions-and-object-literals"></a>

##### 类型断言和对象字面量

用类型注解（`: Foo`）代替类型断言（`as Foo`）来指定对象字面量的类型。这样当接口字段随时间变化时，可以发现重构引入的错误。

<div class='badcode'></div>

```ts
interface Foo {
  bar: number;
  baz?: string;  // was "bam", but later renamed to "baz".
}

const foo = {
  bar: 123,
  bam: 'abc',  // no error!
} as Foo;

function func() {
  return {
    bar: 123,
    bam: 'abc',  // no error!
  } as Foo;
}
```

<div class='goodcode'></div>

```ts
interface Foo {
  bar: number;
  baz?: string;
}

const foo: Foo = {
  bar: 123,
  bam: 'abc',  // complains about "bam" not being defined on Foo.
};

function func(): Foo {
  return {
    bar: 123,
    bam: 'abc',   // complains about "bam" not being defined on Foo.
  };
}
```

<div class="numbered"></div>

<a id="keep-try-blocks-focused"></a>

#### 让 try 块职责集中

在不影响可读性的前提下，尽量减少 try 块中的代码。

<div class='badcode'></div>

```ts
try {
  const result = methodThatMayThrow();
  use(result);
} catch (error: unknown) {
  // ...
}
```

<div class='goodcode'></div>

```ts
let result;
try {
  result = methodThatMayThrow();
} catch (error: unknown) {
  // ...
}
use(result);
```

把不会抛出异常的代码移出 try/catch 块，可以帮助读者看出哪个方法会抛出异常。有些不抛出异常的内联调用可以保留在块内，因为可能不值得为它们引入临时变量，增加复杂度。

**例外：** 循环内部的 try 块可能引起性能问题。可以扩大 try 块的范围，让它包含整个循环。

<div class="numbered"></div>

<a id="decorators"></a>

### 装饰器

装饰器是带 `@` 前缀的语法，如 `@MyDecorator`。

不要定义新装饰器。只使用以下框架定义的装饰器。

-   Angular（如 `@Component`、`@NgModule` 等）
-   Polymer（如 `@property`）

为什么？

我们通常希望避免使用装饰器，因为它们原本是一项实验性特性，后来已经偏离 TC39 提案，而且存在已知且不会修复的缺陷。

使用装饰器时，装饰器*必须*紧贴在被装饰的符号之前，中间没有空行。

```ts
/** JSDoc comments go before decorators */
@Component({...})  // Note: no empty line after the decorator.
class MyComp {
  @Input() myField: string;  // Decorators on fields may be on the same line...

  @Input()
  myOtherField: string;  // ... or wrap.
}
```

<div class="numbered"></div>

<a id="disallowed-features"></a>

### 禁用特性

<a id="disallowed-features-wrapper-objects"></a>

<div class="numbered"></div>

<a id="primitive-types-wrapper-classes"></a>

#### 原始类型的包装对象

TypeScript 代码*不得*实例化原始类型 `String`、`Boolean` 和 `Number` 的包装类。包装类的行为可能出人意料，例如在布尔上下文中，`new Boolean(false)` 的求值结果为 `true`。

<div class='badcode'></div>

```ts
const s = new String('hello');
const b = new Boolean(false);
const n = new Number(5);
```

可以将包装器作为函数调用，以强制转换类型（优先于使用 `+` 或拼接空字符串）或创建符号。更多信息见[类型强制转换](#type-coercion)。

<a id="formatting-semicolons-are-required"></a>
<a id="disallowed-features-automatic-semicolon-insertion"></a>

<div class="numbered"></div>

<a id="automatic-semicolon-insertion"></a>

#### 自动分号插入

不要依赖自动分号插入（ASI）。显式使用分号结束所有语句，避免因分号插入错误而产生缺陷。

<div class="numbered"></div>

<a id="enums"></a>

#### const 枚举

代码*不得*使用 `const enum`，请改用普通的 `enum`。

为什么？

TypeScript 枚举本身就不可修改。`const enum` 是一项单独的优化相关语言特性，会让该模块的 JavaScript 使用者看不到枚举。

<div class="numbered"></div>

<a id="debugger-statements"></a>

#### debugger 语句

生产代码*不得*包含 debugger 语句。

<div class='badcode'></div>

```ts
function debugMe() {
  debugger;
}
```

<a id="disallowed-features-with"></a>

<div class="numbered"></div>

<a id="diallowed-features-with"></a>

#### `with`

不要使用 `with` 关键字。它会使代码更难理解，而且[从 ES5 起在严格模式下已被禁止](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/with)。

<a id="disallowed-features-dynamic-code-evaluation"></a>

<div class="numbered"></div>

<a id="dynamic-code-evaluation"></a>

#### 动态执行代码

不要使用 `eval` 或 `Function(...string)` 构造函数（代码加载器除外）。这些特性存在潜在风险，在使用严格[内容安全策略](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)的环境中根本无法工作。

<a id="disallowed-features-non-standard-features"></a>

<div class="numbered"></div>

<a id="non-standard-features"></a>

#### 非标准特性

不要使用 ECMAScript 或 Web 平台的非标准特性。

具体包括以下几类。

-   已在 ECMAScript 或 Web 平台上标记为弃用或完全移除的旧特性（见 [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features)）。
-   尚未标准化的 ECMAScript 新特性。
    -   避免使用当前 TC39 工作草案中的特性或仍处于[提案流程](https://tc39.es/process-document/)中的特性。
    -   只使用当前 ECMA-262 规范定义的 ECMAScript 特性。
-   已提出但尚未完成的 Web 标准。
    -   尚未完成[提案流程](https://whatwg.org/faq#adding-new-features)的 WHATWG 提案。
-   非标准的语言“扩展”（如某些外部转译器提供的扩展）。

针对特定 JavaScript 运行时的项目，如仅支持最新 Chrome 的项目、Chrome 扩展、Node.JS 和 Electron 项目，当然可以使用相应 API。考虑使用只有部分浏览器实现的专有 API 时要谨慎，先看看是否有通用库可以封装这些 API。

<a id="disallowed-features-modifying-builtin-objects"></a>

<div class="numbered"></div>

<a id="modifying-builtin-objects"></a>

#### 修改内置对象

切勿通过给构造函数或原型添加方法来修改内置类型。避免依赖这样做的库。

除非绝对必要（例如第三方 API 要求），否则不要向全局对象添加符号。

<a id="syntax"></a>
<a id="naming-rules-common-to-all-identifiers"></a>

<div class="numbered"></div>

<a id="naming"></a>

## 命名

<div class="numbered"></div>

<a id="identifiers"></a>

### 标识符

标识符*必须*只使用 ASCII 字母、数字、下划线（用于常量和结构化的测试方法名称），极少数情况下可以使用“$”符号。

<div class="numbered"></div>

<a id="naming-style"></a>

#### 命名风格

TypeScript 通过类型表达信息，因此名称*不应该*附加类型中已经包含的信息。（有关还应省略哪些内容，另见[测试博客](https://testing.googleblog.com/2017/10/code-health-identifiernamingpostforworl.html)。）

这条规则有以下具体例子。

*   私有属性或方法的名称不要以前导或尾随下划线标记。
*   可选参数不要使用 `opt_` 前缀。
    *   访问器参见下文的[访问器规则](#classes-getters-and-setters)。
*   除非在当前环境中已是惯例，否则不要给接口加特殊标记（~~`IMyInterface`~~ 或 ~~`MyFooInterface`~~）。为类引入接口时，所取名称要体现引入接口的初衷（例如，如果接口表达的是用于 JSON 存储或序列化的格式，可以使用 `class TodoItem` 和 `interface TodoItemStorage`）。
*   给 `Observable` 加 `$` 后缀是外部常见的约定，有助于区分可观察值与具体值。各团队可自行判断这一约定是否有用，但项目内部*应该*保持一致。

<a id="identifiers-abbreviations"></a>

<div class="numbered"></div>

<a id="descriptive-names"></a>

#### 描述性名称

名称*必须*具有描述性，让初次阅读的人一看就懂。不要使用含义模糊或项目外读者不熟悉的缩写，也不要通过删掉单词中间的字母来缩写。

*   **例外：** 作用域不超过 10 行的变量，包括*不*属于导出 API 的参数，*可以*使用短名称（如单个字母）。

<div class='goodcode'></div>

```ts
// Good identifiers:
errorCount          // No abbreviation.
dnsConnectionIndex  // Most people know what "DNS" stands for.
referrerUrl         // Ditto for "URL".
customerId          // "Id" is both ubiquitous and unlikely to be misunderstood.
```

<div class='badcode'></div>

```ts
// Disallowed identifiers:
n                   // Meaningless.
nErr                // Ambiguous abbreviation.
nCompConns          // Ambiguous abbreviation.
wgcConnections      // Only your group knows what this stands for.
pcReader            // Lots of things can be abbreviated "pc".
cstmrId             // Deletes internal letters.
kSecondsPerDay      // Do not use Hungarian notation.
customerID          // Incorrect camelcase of "ID".
```

<a id="naming-camel-case-defined"></a>

<div class="numbered"></div>

<a id="camel-case"></a>

#### 驼峰命名法

名称中的缩写（如首字母缩略词）按完整单词处理，即用 `loadHttpUrl`，不用 ~~`loadHTTPURL`~~，除非平台名称另有要求（如 `XMLHttpRequest`）。

<div class="numbered"></div>

<a id="identifiers-dollar-sign"></a>

#### 美元符号

标识符通常*不应该*使用 `$`，除非第三方框架的命名约定有此要求。关于在 `Observable` 值上使用 `$` 的更多信息，[见上文](#naming-style)。

<a id="naming-class-names"></a>
<a id="naming-method-names"></a>
<a id="naming-enum-names"></a>
<a id="naming-constant-names"></a>
<a id="naming-local-variable-names"></a>
<a id="naming-non-constant-field-names"></a>
<a id="naming-parameter-names"></a>

<div class="numbered"></div>

<a id="naming-rules-by-identifier-type"></a>

### 按标识符类型划分的规则

大多数标识符都应根据类型遵循下表中的大小写风格。

<!-- mdformat off -->

| 风格            | 类别 |
| ---------------- | -------- |
| `UpperCamelCase` | 类 / 接口 / 类型 / 枚举 / 装饰器 / 类型参数 / TSX 中的组件函数 / JSXElement 类型参数 |
| `lowerCamelCase` | 变量 / 参数 / 函数 / 方法 / 属性 / 模块别名 |
| `CONSTANT_CASE`  | 全局常量值，包括枚举值。见下文[常量](#identifiers-constants)。 |
| `#ident`         | 禁止使用私有标识符。 |

<!-- mdformat on -->

<a id="naming-template-parameter-names"></a>

<div class="numbered"></div>

<a id="identifiers-type-parameters"></a>

#### 类型参数

如 `Array<T>` 中的类型参数，*可以*使用单个大写字母（`T`）或 `UpperCamelCase`。

<div class="numbered"></div>

<a id="identifiers-test-names"></a>

#### 测试名称

xUnit 风格测试框架中的测试方法名*可以*用 `_` 分隔各组成部分，如 `testX_whenY_doesZ()`。

<div class="numbered"></div>

<a id="identifiers-underscore-prefix-suffix"></a>

#### 下划线（`_`）前缀和后缀

下划线前缀表示语法要求提供此标识符，但不会使用它。鼓励在下划线后使用有意义的名称，也允许单独使用 `_`。

<div class='goodcode'></div>

```ts
(_projectId, api) => of(!params.disabledApis.includes(api));

[].filter((_, i) => i % 2 === 0);

for await (const _item of getAllTheThings()) {
  count++;
}

using _cleanupFoo = foo();
```

不要对参数列表末尾未使用的参数使用这种风格，应省略这些参数。

专为重写而设计的方法，允许在末尾保留未使用的参数。

<div class='badcode'></div>

```ts
[].filter((element, _index) => !element.hasSomeProperty());
```

<div class='goodcode'></div>

```ts
[].filter(element => !element.hasSomeProperty());
```

标识符不得使用 `_` 作为后缀。

> 提示：如果只需要数组（或 TypeScript 元组）中的部分元素，可以在解构语句中插入额外的逗号，跳过中间的元素。
>
> ```ts
> const [a, , b] = [1, 5, 10];  // a <- 1, b <- 10
> ```

<div class="numbered"></div>

<a id="identifiers-imports"></a>

#### 导入

模块的命名空间导入采用 `lowerCamelCase`，文件名采用 `snake_case`，因此正确的导入写法中两者的大小写风格并不相同，例如：

<div class='goodcode'></div>

```ts
import * as fooBar from './foo_bar';
```

有些库惯用的命名空间导入前缀不符合这一规则，但由于开源社区广泛采用，保留这种写法反而更易读。目前只有以下库属于这一例外。

*   [jquery](https://jquery.com/)，使用 `$` 前缀
*   [threejs](https://threejs.org/)，使用 `THREE` 前缀

<div class="numbered"></div>

<a id="identifiers-constants"></a>

#### 常量

**不可变**：`CONSTANT_CASE` 表示一个值*按设计*不应改变。对于技术上可修改的值（即未深度冻结的值），也*可以*使用这种风格，表明使用者不得修改它们。

<div class='goodcode'></div>

```ts
const UNIT_SUFFIXES = {
  'milliseconds': 'ms',
  'seconds': 's',
};
// Even though per the rules of JavaScript UNIT_SUFFIXES is
// mutable, the uppercase shows users to not modify it.
```

常量也可以是类的 `static readonly` 属性。

<div class='goodcode'></div>

```ts
class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;

  bar() {
    return 2 * Foo.MY_SPECIAL_NUMBER;
  }
}
```

**全局**：只有模块级声明的符号、模块级类的静态字段和模块级枚举的值才*可以*使用 `CONST_CASE`。如果一个值在程序的生命周期中可以实例化多次（如函数内部声明的局部变量，或嵌套在函数内的类的静态字段），就*必须*使用 `lowerCamelCase`。[局部作用域中的别名](#aliases)除外，它们应沿用原标识符的格式。

如果某个值是实现接口的箭头函数，则*可以*将其声明为 `lowerCamelCase`。

<a id="naming-local-aliases"></a>

<div class="numbered"></div>

<a id="aliases"></a>

#### 别名

在局部作用域为已有符号设置别名时，使用已有标识符的格式。局部别名*必须*与源符号原有的命名和格式一致。变量的局部别名用 `const` 声明，类字段则使用 `readonly` 属性。

> 注意：如果创建别名只是为了向所用框架的模板暴露符号，记得同时使用适当的[访问修饰符](#properties-used-outside-of-class-lexical-scope)。

<div class='goodcode'></div>

```ts
const {BrewStateEnum} = SomeType;
const CAPACITY = 5;

class Teapot {
  readonly BrewStateEnum = BrewStateEnum;
  readonly CAPACITY = CAPACITY;
}
```

<div class="numbered"></div>

<a id="overridden-and-implemented-members"></a>

#### 重写和实现的成员

如果属性或方法重写、实现或收窄了基类或接口的成员，或出现在通过上下文确定类型的对象字面量中，其名称和大小写就必须与原有声明一致才能通过编译。因此，大小写规则只适用于成员的原始声明。除非外部约定另有要求，原始声明*必须*遵守规则。条件允许时，可考虑修正原始声明中的名称。

<div class='badcode'></div>

```ts
interface ServerResponse {
  // Disallowed: property names must use lowerCamelCase (or CONSTANT_CASE).
  // The correct name here would be `errorCode`.
  error_code: number;
}
```

<div class='goodcode'></div>

```ts
// When the existing name is required to match an external contract, suppress
// the lint warning on the original declaration and include a rationale:
declare interface ServerResponse {
  // Required to match external contract.
  // tslint:disable-next-line:enforce-name-casing
  error_code: number;
}

// Extending, implementing, or contextually matching the existing declaration
// is allowed to follow its naming convention without another suppression:
interface ErrorResponse extends ServerResponse {
  error_code: 400 | 500;
}
```

<div class="numbered"></div>

<a id="type-system"></a>

## 类型系统

<div class="numbered"></div>

<a id="type-inference"></a>

### 类型推断

对于所有类型表达式（变量、字段、返回值类型等），代码*可以*依赖 TypeScript 编译器的类型推断，但模块的[导出 API](#isolated-declarations) 需要显式类型注解的情况除外。

<div class='goodcode'></div>

```ts
const x = 15;  // Type inferred.
```

类型显而易见时，省略类型注解。例如，未导出的变量或参数以 `string`、`number` 或 `boolean` 字面量初始化时，就可以省略类型注解。

<div class='badcode'></div>

```ts
let count: number = 0;  // Bad: type annotation here is redundant
```

<div class='goodcode'></div>

```ts
let count = 0;
```

如果显式泛型类型与类型注解重复，也要省略。

<div class='badcode'></div>

```ts
// Bad: Specifying '<string>' twice is unnecessary.
const x: Set<string> = new Set<string>();
```

<div class='goodcode'></div>

```ts
const x = new Set<string>();             // Preferred when local
export const y: Set<string> = new Set(); // Annotation required for exports
```

如果构造函数或工厂函数的实参使 TypeScript 无法从上下文推断出注解指定的类型，请保留赋值右侧显式指定的泛型类型实参。TypeScript 会先根据调用实参推断类型实参，无法推断时才会使用声明中的类型注解。传入 `null`、`[]`、范围较窄的联合类型成员或类型混杂的条目，可能会将不变泛型推断为更窄的类型，或导致重载解析失败。

<div class='goodcode'></div>

```ts
// Good: Explicit right-hand type arguments are required for compilation.
export const selectedId: BehaviorSubject<string|null> =
    new BehaviorSubject<string|null>(null);
export const items: BehaviorSubject<Item[]> = new BehaviorSubject<Item[]>([]);
export const labels: Map<KeyA|KeyB, string> = new Map<KeyA|KeyB, string>([
  [KeyA.ONE, 'one'],
  [KeyB.TWO, 'two'],
]);
```

对于较复杂的表达式，类型注解有助于提高程序的可读性。

<div class='badcode'></div>

```ts
// Hard to reason about the type of 'value' without an annotation.
const value = await rpc.getSomeValue().transform();
```

<div class='goodcode'></div>

```ts
// Can tell the type of 'value' at a glance.
const value: string[] = await rpc.getSomeValue().transform();
```

除了下文对[导出 API](#isolated-declarations) 的要求，是否需要添加注解由代码审查者决定。

<div class="numbered"></div>

<a id="isolated-declarations"></a>

#### 导出 API

无论是否启用 TypeScript 编译器的 [`isolatedDeclarations`](https://www.typescriptlang.org/tsconfig/#isolatedDeclarations) 选项，模块的导出 API 都*必须*按该选项的要求显式标注类型。这包括导出的声明、导出类的非 `private` 成员，以及它们的类型所引用的其他声明。`isolatedDeclarations` 可以根据字面量推断类型，包括基本类型字面量、由它们组成的对象字面量和 `as const` 数组。使用大多数其他初始值（例如含插值的模板字面量、`RegExp` 字面量、`new` 表达式、调用或对其他符号的引用）时，必须标注类型。大多数返回值类型（包括 `void`）也必须标注。

<div class='badcode'></div>

```ts
// Bad: exported interpolation fails isolatedDeclarations.
export const PATH = `/users/${id}`;

export class Foo {
  readonly Color = Color;  // Bad: public field needs a type.
  cache = new Map<string, string>();  // Bad: public field needs a type.
}
```

<div class='goodcode'></div>

```ts
// Good: explicit types for isolatedDeclarations.
export const PATH: string = `/users/${id}`;

export class Foo {
  readonly Color: typeof Color = Color;
  cache: Map<string, string> = new Map();
  private index = new Map<string, number>();  // OK: private field.
}
```

<div class="numbered"></div>

<a id="return-types"></a>

#### 返回值类型

模块的导出 API *必须*按 [`isolatedDeclarations`](#isolated-declarations) 的要求声明返回值类型，包括 `void`。

<div class='goodcode'></div>

```ts
export function logMessage(message: string): void { ... }
export function isEnabled() { return true; }  // OK: no annotation needed.

export class Foo {
  dispose(): void { ... }
  private helper() { ... }  // OK: private method.
}
```

<div class='badcode'></div>

```ts
export function logMessage(message: string) { ... }  // Bad: needs `: void`.
```

对于其他函数和方法，是否添加返回值类型注解由代码作者决定。对于复杂难懂的返回值类型，审查者*可以*要求添加注解加以说明。项目*可以*在内部规定始终要求注明返回值类型，但这并非 TypeScript 的通用风格要求。

将函数和方法隐式推断的返回值类型显式写出，有两个好处。

-   为代码读者提供更精确的说明。
-   将来若有代码改动改变函数的返回值类型，能更快地暴露潜在的类型错误。

<a id="null-vs-undefined"></a>

<div class="numbered"></div>

<a id="undefined-and-null"></a>

### undefined 和 null

TypeScript 支持 `undefined` 和 `null` 类型。可空类型可以通过联合类型构造（`string|null`），`undefined` 也类似。`undefined` 和 `null` 的联合没有专门语法。

TypeScript 代码可以用 `undefined` 或 `null` 表示值缺失，没有统一的优先选择。许多 JavaScript API 使用 `undefined`（如 `Map.get`），而许多 DOM 和 Google API 使用 `null`（如 `Element.getAttribute`），因此具体用哪一个取决于上下文。

<div class="numbered"></div>

<a id="nullableundefined-type-aliases"></a>

#### 可空或含 undefined 的类型别名

类型别名中的联合类型*不得*包含 `|null` 或 `|undefined`。可空别名通常意味着空值在应用中过多层级之间传递，掩盖了最初导致 `null` 的问题根源。这类别名还会让人看不清类或接口上的特定值何时可能缺失。

代码*必须*只在实际使用别名时才添加 `|null` 或 `|undefined`。*应该*采用下述技巧，在靠近空值产生的位置处理空值。

<div class='badcode'></div>

```ts
// Bad
type CoffeeResponse = Latte|Americano|undefined;

class CoffeeService {
  getLatte(): CoffeeResponse { ... };
}
```

<div class='goodcode'></div>

```ts
// Better
type CoffeeResponse = Latte|Americano;

class CoffeeService {
  getLatte(): CoffeeResponse|undefined { ... };
}
```

<a id="structural-types-vs-nominal-types"></a>

<div class="numbered"></div>

<a id="use-structural-types"></a>

### 使用结构类型

TypeScript 采用结构类型系统，而非名义类型系统。也就是说，只要某个值至少具有某类型要求的全部属性，且各属性的类型递归匹配，该值就与此类型匹配。

提供基于结构的实现时，在符号声明处显式注明类型（这样能更精确地检查类型和报告错误）。

<div class='goodcode'></div>

```ts
const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

<div class='badcode'></div>

```ts
const badFoo = {
  a: 123,
  b: 'abc',
}
```

用接口定义结构类型，不用类

<div class='goodcode'></div>

```ts
interface Foo {
  a: number;
  b: string;
}

const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

<div class='badcode'></div>

```ts
class Foo {
  readonly a: number;
  readonly b: number;
}

const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

为什么？

上面的“badFoo”对象依赖类型推断。可以给“badFoo”添加额外字段，其类型根据对象本身推断。

将“badFoo”传给接收“Foo”的函数时，错误会出现在函数调用处，无法在对象声明处发现。显式注明类型也有助于在大型代码库中调整接口对外提供的成员。

```ts
interface Animal {
  sound: string;
  name: string;
}

function makeSound(animal: Animal) {}

/**
 * 'cat' has an inferred type of '{sound: string}'
 */
const cat = {
  sound: 'meow',
};

/**
 * 'cat' does not meet the type contract required for the function, so the
 * TypeScript compiler errors here, which may be very far from where 'cat' is
 * defined.
 */
makeSound(cat);

/**
 * Horse has a structural type and the type error shows here rather than the
 * function call.  'horse' does not meet the type contract of 'Animal'.
 */
const horse: Animal = {
  sound: 'niegh',
};

const dog: Animal = {
  sound: 'bark',
  name: 'MrPickles',
};

makeSound(dog);
makeSound(horse);
```

<a id="interfaces-vs-type-aliases"></a>

<div class="numbered"></div>

<a id="prefer-interfaces"></a>

### 优先使用接口，少用类型字面量别名

TypeScript 支持用[类型别名](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases)给类型表达式命名。它可以给原始类型、联合类型、元组及其他任何类型命名。

不过，为对象声明类型时，请使用接口，避免给对象字面量表达式定义类型别名。

<div class='goodcode'></div>

```ts
interface User {
  firstName: string;
  lastName: string;
}
```

<div class='badcode'></div>

```ts
type User = {
  firstName: string,
  lastName: string,
}
```

为什么？

两种形式几乎等价。为保持一致，我们应选定一种写法并沿用。此外，还有[值得了解的技术理由支持优先使用接口](https://ncjamieson.com/prefer-interfaces/)。该页面引用了 TypeScript 团队负责人的话：“坦率地说，我认为凡是接口能够建模的东西，都应该直接用接口。类型别名在显示和性能方面存在这么多问题，使用它并没有好处。”

<div class="numbered"></div>

<a id="arrayt-type"></a>

### `Array<T>` 类型

对于简单类型（只含字母、数字和点号），使用数组语法糖 `T[]` 或 `readonly T[]`，避免较长的 `Array<T>` 或 `ReadonlyArray<T>` 形式。

对于元素为简单类型且非 `readonly` 的多维数组，使用语法糖形式（`T[][]`、`T[][][]` 等），避免较长的形式。

更复杂的情况都使用较长的 `Array<T>` 形式。

这些规则适用于每一层嵌套。例如，嵌套在较复杂类型中的简单 `T[]` 仍应使用语法糖，写为 `T[]`。

<div class='goodcode'></div>

```ts
let a: string[];
let b: readonly string[];
let c: ns.MyObj[];
let d: string[][];
let e: Array<{n: number, s: string}>;
let f: Array<string|number>;
let g: ReadonlyArray<string|number>;
let h: InjectionToken<string[]>;  // Use syntax sugar for nested types.
let i: ReadonlyArray<string[]>;
let j: Array<readonly string[]>;
```

<div class='badcode'></div>

```ts
let a: Array<string>;  // The syntax sugar is shorter.
let b: ReadonlyArray<string>;
let c: Array<ns.MyObj>;
let d: Array<string[]>;
let e: {n: number, s: string}[];  // The braces make it harder to read.
let f: (string|number)[];         // Likewise with parens.
let g: readonly (string | number)[];
let h: InjectionToken<Array<string>>;
let i: readonly string[][];
let j: (readonly string[])[];
```

<div class="numbered"></div>

<a id="indexable-key-string-type"></a>

### 可索引类型与索引签名（`{[key: string]: T}`）

在 JavaScript 中，常用对象作为关联数组（也称为“映射”“哈希表”或“字典”）。在 TypeScript 中，可以用[索引签名](https://www.typescriptlang.org/docs/handbook/2/objects.html#index-signatures)（`[k: string]: T`）为这类对象指定类型。

```ts
const fileSizes: {[fileName: string]: number} = {};
fileSizes['readme.txt'] = 541;
```

在 TypeScript 中，为键提供有意义的标签。（标签只用于说明，没有其他用途。）

<div class='badcode'></div>

```ts
const users: {[key: string]: number} = ...;
```

<div class='goodcode'></div>

```ts
const users: {[userName: string]: number} = ...;
```

> 可考虑改用 ES6 的 `Map` 和 `Set` 类型。JavaScript 对象会有[出人意料且不合需要的行为](http://2ality.com/2012/01/objects-as-maps.html)，ES6 的类型也更能明确表达意图。此外，`Map` 的键和 `Set` 的元素都可以使用 `string` 以外的类型。

TypeScript 内置的 `Record<Keys, ValueType>` 类型可以构造具有确定键集合的类型。它与关联数组的区别在于键在静态分析时已知。相关建议见[下文](#mapped-conditional-types)。

<div class="numbered"></div>

<a id="mapped-conditional-types"></a>

### 映射类型和条件类型

TypeScript 的[映射类型](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)和[条件类型](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)允许根据其他类型定义新类型。TypeScript 标准库包含多种基于这些特性的类型运算符（`Record`、`Partial`、`Readonly` 等）。

借助这些类型系统特性，可以简洁地指定类型，构建功能强大且类型安全的抽象。不过，它们也有一些缺点。

*   与显式指定属性和类型关系（如使用接口和继承，示例见下文）相比，类型运算符要求读者在脑中计算类型表达式。这可能使程序难读得多，尤其是同时涉及类型推断和跨文件表达式时。
*   映射类型和条件类型的求值模型缺乏充分的规范说明，尤其是与类型推断结合时。人们未必能充分理解它，该模型也常随 TypeScript 编译器版本而变化。代码可能“碰巧”编译通过，或看起来给出了正确结果。因此，使用类型运算符的代码日后维护起来更费力。
*   从复杂类型或通过推断得到的类型中派生新类型时，映射类型和条件类型最能发挥威力。反过来，这也是最容易写出难以理解和维护的程序的时候。
*   一些语言工具对这些类型系统特性的支持并不好。例如，IDE 的查找引用功能（以及依赖它的属性重命名重构）找不到 `Pick<T, Keys>` 类型中的属性，Code Search 也不会为其生成超链接。

风格建议如下。

*   始终采用能表达代码含义的最简单的类型结构。
*   少量重复或冗长的代价往往远低于复杂类型表达式的长期成本。
*   在考虑上述因素的前提下，可以使用映射类型和条件类型。

例如，TypeScript 内置的 `Pick<T, Keys>` 类型允许取另一类型 `T` 的子集来创建新类型，但简单的接口继承往往更容易理解。

```ts
interface User {
  shoeSize: number;
  favoriteIcecream: string;
  favoriteChocolate: string;
}

// FoodPreferences has favoriteIcecream and favoriteChocolate, but not shoeSize.
type FoodPreferences = Pick<User, 'favoriteIcecream'|'favoriteChocolate'>;
```

这等价于在 `FoodPreferences` 上逐一写出各个属性。

```ts
interface FoodPreferences {
  favoriteIcecream: string;
  favoriteChocolate: string;
}
```

为减少重复，`User` 可以继承 `FoodPreferences`，或者嵌套一个表示饮食偏好的字段（这或许更好）。

<div class='goodcode'></div>

```ts
interface FoodPreferences { /* as above */ }
interface User extends FoodPreferences {
  shoeSize: number;
  // also includes the preferences.
}
```

在这里使用接口，可以明确属性的分组，改善 IDE 支持，便于进一步优化，也可以说使代码更易理解。

<div class="numbered"></div>

<a id="any"></a>

### `any` 类型

TypeScript 的 `any` 类型既是其他所有类型的父类型，也是它们的子类型，并且允许访问任意属性。因此 `any` 很危险，它可以掩盖严重的编程错误，削弱使用静态类型原本的价值。

**考虑*不*使用 `any`。** 想使用 `any` 时，可以考虑以下做法之一。

-   [提供更具体的类型](#any-specific)
-   [使用 `unknown`](#any-unknown)
-   [抑制代码检查警告并记录原因](#any-suppress)

<div class="numbered"></div>

<a id="any-specific"></a>

#### 提供更具体的类型

使用接口、内联对象类型或类型别名。

<div class='goodcode'></div>

```ts
// Use declared interfaces to represent server-side JSON.
declare interface MyUserJson {
  name: string;
  email: string;
}

// Use type aliases for types that are repetitive to write.
type MyType = number|string;

// Or use inline object types for complex returns.
function getTwoThings(): {something: number, other: string} {
  // ...
  return {something, other};
}

// Use a generic type, where otherwise a library would say `any` to represent
// they don't care what type the user is operating on (but note "Return type
// only generics" below).
function nicestElement<T>(items: T[]): T {
  // Find the nicest element in items.
  // Code can also put constraints on T, e.g. <T extends HTMLElement>.
}
```

<div class="numbered"></div>

<a id="any-unknown"></a>

#### 用 `unknown` 代替 `any`

`any` 类型允许将其值赋给其他任意类型，并允许访问其任意属性。很多时候，这种行为既无必要，也不符合预期，代码只需表达类型未知即可。此时使用内置类型 `unknown`，它既能表达这一概念，又因不允许任意访问属性而安全得多。

<div class='goodcode'></div>

```ts
// Can assign any value (including null or undefined) into this but cannot
// use it without narrowing the type or casting.
const val: unknown = value;
```

<div class='badcode'></div>

```ts
const danger: any = value /* result of an arbitrary expression */;
danger.whoops();  // This access is completely unchecked!
```

要安全使用 `unknown` 类型的值，请用[类型守卫](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-guards-and-differentiating-types)收窄类型。

<div class="numbered"></div>

<a id="any-suppress"></a>

#### 抑制 `any` 的代码检查警告

有时使用 `any` 是合理的，例如在测试中构造模拟对象时。此时请添加注释抑制代码检查警告，并说明理由。

<div class='goodcode'></div>

```ts
// This test only needs a partial implementation of BookService, and if
// we overlooked something the test will fail in an obvious way.
// This is an intentionally unsafe partial mock
// tslint:disable-next-line:no-any
const mockBookService = ({get() { return mockBook; }} as any) as BookService;
// Shopping cart is not used in this test
// tslint:disable-next-line:no-any
const component = new MyComponent(mockBookService, /* unused ShoppingCart */ null as any);
```

<div class="numbered"></div>

<a id="empty-interface-type"></a>

### `{}` 类型

`{}` 类型也称为*空接口*类型，表示没有属性的接口。空接口类型没有指定任何属性，因此除 null 和 undefined 外的任何值都可以赋给它。

<div class='badcode'></div>

```ts
let player: {};

player = {
  health: 50,
}; // Allowed.

console.log(player.health) // Property 'health' does not exist on type '{}'.
```

<div class='badcode'></div>

```ts
function takeAnything(obj:{}) {

}

takeAnything({});
takeAnything({ a: 1, b: 2 });
```

大多数情况下，Google3 代码**不应该**使用 `{}`。`{}` 表示除 null 和 undefined 外的任何原始类型或对象类型，这种含义很少适用。优先选用下列更具描述性的类型之一。

*   `unknown` 可以保存任何值，包括 `null` 或 `undefined`，通常更适合表示内部细节不透明的值。
*   `Record<string, T>` 更适合字典式对象。它显式指明所含值的类型 `T`（该类型本身可以是 `unknown`），因此能提供更好的类型安全性。
*   `object` 还排除了原始类型，只保留非 null、非 undefined 的函数和对象，但对可用的属性不作其他假设。

<div class="numbered"></div>

<a id="tuple-types"></a>

### 元组类型

如果想创建一个 Pair 类型，请改用元组类型。

<div class='badcode'></div>

```ts
interface Pair {
  first: string;
  second: string;
}
function splitInHalf(input: string): Pair {
  ...
  return {first: x, second: y};
}
```

<div class='goodcode'></div>

```ts
function splitInHalf(input: string): [string, string] {
  ...
  return [x, y];
}

// Use it like:
const [leftHalf, rightHalf] = splitInHalf('my string');
```

不过，为属性取有意义的名称往往更清晰。

如果声明 `interface` 过于繁琐，也可以使用内联的对象字面量类型。

<div class='goodcode'></div>

```ts
function splitHostPort(address: string): {host: string, port: number} {
  ...
}

// Use it like:
const address = splitHostPort(userAddress);
use(address.port);

// You can also get tuple-like behavior using destructuring:
const {host, port} = splitHostPort(userAddress);
```

<div class="numbered"></div>

<a id="wrapper-types"></a>

### 包装类型

有几种与 JavaScript 原始类型相关的类型，任何时候都*不应该*使用。

-   `String`、`Boolean` 和 `Number` 的含义与对应的原始类型 `string`、`boolean` 和 `number` 略有不同。始终使用小写形式。
-   `Object` 与 `{}` 和 `object` 都有相似之处，但略为宽松。若要包含除 `null` 和 `undefined` 以外的所有值，请使用 `{}`。若还需排除其他原始类型（上面提到的三种，再加上 `symbol` 和 `bigint`），请使用小写的 `object`。

此外，绝不要把包装类型当作构造函数调用（即使用 `new`）。

<div class="numbered"></div>

<a id="return-type-only-generics"></a>

### 仅用于返回值类型的泛型

避免创建泛型参数仅用于返回值类型的 API。使用已有的这类 API 时，始终显式指定泛型参数。

<a id="appendices-style-related-tools"></a>

<div class="numbered"></div>

<a id="toolchain-requirements"></a>

## 工具链要求

Google 风格要求以特定方式使用若干工具，概述如下。

<a id="google-format"></a>
<a id="use-the-google3-formatter"></a>
<a id="source-code-formatting"></a>
<a id="appendices-clang-format"></a>
<a id="formatting"></a>
<a id="formatting-array-literals"></a>
<a id="formatting-block-indentation"></a>
<a id="formatting-column-limit"></a>
<a id="formatting-empty-blocks"></a>
<a id="formatting-function-expressions"></a>
<a id="formatting-nonempty-blocks"></a>
<a id="formatting-object-literals"></a>
<a id="formatting-one-statement-perline"></a>
<a id="formatting-statements"></a>
<a id="formatting-switch-statements"></a>
<a id="formatting-vertical-whitespace"></a>
<a id="formatting-whitespace"></a>

<div class="numbered"></div>

<a id="typescript-compiler"></a>

### TypeScript 编译器

所有 TypeScript 文件都必须通过标准工具链的类型检查。

<div class="numbered"></div>

<a id="ts-ignore"></a>

#### @ts-ignore

不要使用 `@ts-ignore`，也不要使用其变体 `@ts-expect-error` 或 `@ts-nocheck`。

为什么？

表面上看，它们是“修复”编译器错误的简便方法，但具体的编译错误往往源于更大的问题，而这个问题通常有更直接的修复方式。

例如，如果用 `@ts-ignore` 抑制类型错误，就很难预测周围代码最终会看到哪些类型。对于许多类型错误，[如何恰当使用 `any`](#any) 中的建议很有帮助。

单元测试中可以使用 `@ts-expect-error`，但通常*不应该*这样做。`@ts-expect-error` 会抑制所有错误，很容易意外匹配过多，连更严重的错误也一并抑制。考虑以下做法。

-   测试在运行时需要处理未经检查的值的 API 时，将值转换为预期类型或 `any`，并添加解释性注释。这样可以把错误抑制范围限制在单个表达式内。
-   抑制代码检查警告并说明原因，类似于[抑制 `any` 的代码检查警告](#any-suppress)。

<a id="appendices-conformance-framework"></a>

<div class="numbered"></div>

<a id="conformance"></a>

### 合规检查

Google TypeScript 包含多个*合规检查框架*，如 [tsetse](https://tsetse.info) 和 [tsec](https://github.com/google/tsec)。

这些规则常用于落实关键限制（例如限制定义可能破坏代码库的全局变量）和安全规范（例如规范 `eval` 的使用或对 `innerHTML` 的赋值）。也可以采用较宽松的规则来提高代码质量。

符合 Google 风格的 TypeScript 必须遵守所有适用的全局或框架内部合规规则。

<a id="jsdoc"></a>
<a id="formatting-comments"></a>

<div class="numbered"></div>

<a id="comments-documentation"></a>

## 注释和文档

<div class="numbered"></div>

<a id="jsdoc-vs-comments"></a>

#### JSDoc 与普通注释

注释分为两类，即 JSDoc（`/** ... */`）和非 JSDoc 的普通注释（`// ...` 或 `/* ... */`）。

*   使用 `/** JSDoc */` 注释编写文档，即代码使用者应阅读的注释。
*   使用 `// line comments` 编写实现注释，即只涉及代码本身实现的注释。

工具（如编辑器和文档生成器）能理解 JSDoc 注释，普通注释则只供其他人阅读。

<a id="formatting-block-comment-style"></a>

<div class="numbered"></div>

<a id="multi-line-comments"></a>

#### 多行注释

多行注释的缩进与周围代码一致。*必须*使用多条单行注释（`//` 风格），不得使用块注释风格（`/* */`）。

<div class='goodcode'></div>

```ts
// This is
// fine
```

<div class='badcode'></div>

```ts
/*
 * This should
 * use multiple
 * single-line comments
 */

/* This should use // */
```

不要用星号或其他字符画框围住注释。

<div class="numbered"></div>

<a id="jsdoc-general-form"></a>

### JSDoc 通用形式

JSDoc 注释的基本格式如下例所示。

<div class='goodcode'></div>

```ts
/**
 * Multiple lines of JSDoc text are written here,
 * wrapped normally.
 * @param arg A number to do something to.
 */
function doSomething(arg: number) { … }
```

也可以采用以下单行形式。

<div class='goodcode'></div>

```ts
/** This short jsdoc describes the function. */
function doSomething(arg: number) { … }
```

如果单行注释超长而折成多行，就*必须*使用多行风格，`/**` 和 `*/` 各自独占一行。

许多工具会从 JSDoc 注释中提取元数据，进行代码验证和优化。因此这些注释的格式*必须*正确。

<div class="numbered"></div>

<a id="jsdoc-markdown"></a>

### Markdown

JSDoc 使用 Markdown 编写，必要时*可以*包含 HTML。

这意味着解析 JSDoc 的工具会忽略纯文本格式。因此，如果这样写：

<div class='badcode'></div>

```ts
/**
 * Computes weight based on three factors:
 *   items sent
 *   items received
 *   last timestamp
 */
```

渲染结果会是这样：

```
Computes weight based on three factors: items sent items received last timestamp
```

请改写成 Markdown 列表：

<div class='goodcode'></div>

```ts
/**
 * Computes weight based on three factors:
 *
 * - items sent
 * - items received
 * - last timestamp
 */
```

<div class="numbered"></div>

<a id="jsdoc-tags"></a>

### JSDoc 标签

Google 风格允许使用一部分 JSDoc 标签。大多数标签必须独占一行，且位于行首。

<div class='goodcode'></div>

```ts
/**
 * The "param" tag must occupy its own line and may not be combined.
 * @param left A description of the left param.
 * @param right A description of the right param.
 */
function add(left: number, right: number) { ... }
```

<div class='badcode'></div>

```ts
/**
 * The "param" tag must occupy its own line and may not be combined.
 * @param left @param right
 */
function add(left: number, right: number) { ... }
```

<div class="numbered"></div>

<a id="jsdoc-line-wrapping"></a>

### 折行

块标签折行后，续行缩进 4 个空格。折行后的描述文字*可以*与前几行的描述对齐，但不推荐这种水平对齐方式。

<div class='goodcode'></div>

```ts
/**
 * Illustrates line wrapping for long param/return descriptions.
 * @param foo This is a param with a particularly long description that just
 *     doesn't fit on one line.
 * @return This returns something that has a lengthy description too long to fit
 *     in one line.
 */
exports.method = function(foo) {
  return 5;
};
```

`@desc` 或 `@fileoverview` 的描述折行时不要缩进。

<div class="numbered"></div>

<a id="document-all-top-level-exports-of-modules"></a>

### 为模块的所有顶层导出项编写文档

用 `/** JSDoc */` 注释向代码使用者传达信息。避免仅仅重复属性名或参数名。凡是审查者认为无法从名称一眼看出用途的属性和方法，无论是否导出或公开，也都*应该*编写文档。

**例外：** 仅为供工具使用而导出的符号，如 @NgModule 类，无须注释。

<div class="numbered"></div>

<a id="jsdoc-class-comments"></a>

### 类注释

类的 JSDoc 注释应提供充分信息，让读者了解何时、如何使用该类，以及正确使用该类所需的其他注意事项。构造函数的文字说明可以省略。

<div class="numbered"></div>

<a id="method-and-function-comments"></a>

### 方法和函数注释

如果从方法的其他 JSDoc 内容或方法名和类型签名就能看出方法、参数和返回值的含义，可以省略其描述。

方法描述以说明方法功能的动词短语开头。该短语用第三人称陈述，仿佛前面省略了“This method ...”，不要使用祈使句。

<div class="numbered"></div>

<a id="parameter-property-comments"></a>

### 参数属性注释

[参数属性](https://www.typescriptlang.org/docs/handbook/2/classes.html#parameter-properties)指带有 `private`、`protected`、`public` 或 `readonly` 修饰符之一的构造函数参数。参数属性同时声明参数和实例属性，并隐式为该属性赋值。例如，`constructor(private readonly foo: Foo)` 声明构造函数接收参数 `foo`，同时还声明了一个私有只读属性 `foo`，并在执行构造函数其余部分前将参数赋给该属性。

使用 JSDoc 的 `@param` 注解为这些字段编写文档。编辑器会在构造函数调用处和属性访问处显示说明。

<div class='goodcode'></div>

```ts
/** This class demonstrates how parameter properties are documented. */
class ParamProps {
  /**
   * @param percolator The percolator used for brewing.
   * @param beans The beans to brew.
   */
  constructor(
    private readonly percolator: Percolator,
    private readonly beans: CoffeeBean[]) {}
}
```

<div class='goodcode'></div>

```ts
/** This class demonstrates how ordinary fields are documented. */
class OrdinaryClass {
  /** The bean that will be used in the next call to brew(). */
  nextBean: CoffeeBean;

  constructor(initialBean: CoffeeBean) {
    this.nextBean = initialBean;
  }
}
```

<a id="omit-comments-that-are-redundant-with-typescript"></a>
<a id="do-not-use-override"></a>

<div class="numbered"></div>

<a id="jsdoc-type-annotations"></a>

### JSDoc 类型注解

在 TypeScript 源代码中，JSDoc 类型注解是多余的。不要在 `@param` 或 `@return` 块中声明类型，也不要在使用 `implements`、`enum`、`private`、`override` 等关键字的代码上写 `@implements`、`@enum`、`@private`、`@override` 等注解。

<div class="numbered"></div>

<a id="redundant-comments"></a>

### 让注释真正提供额外信息

对于未导出的符号，函数或参数的名称和类型有时已足够说明问题。不过，除了变量名之外再提供一些文档，*通常*对代码有益！

*   避免只重复参数名和类型的注释，例如：

    <div class='badcode'></div>

    ```ts
    /** @param fooBarService The Bar service for the Foo application. */
    ```

*   因此，只有在能提供额外信息时才要求写 `@param` 和 `@return` 行，其他情况下*可以*省略。

    <div class='goodcode'></div>

    ```ts
    /**
     * POSTs the request to start coffee brewing.
     * @param amountLitres The amount to brew. Must fit the pot size!
     */
    brew(amountLitres: number, logger: Logger): Promise<PotStatus> {
      // ...
    }
    ```

<a id="formatting-param-name-comments"></a>

<div class="numbered"></div>

<a id="comments-when-calling-a-function"></a>

#### 调用函数时的注释

当方法名和参数值不足以表达参数含义时，应使用“参数名”注释。

添加这些注释之前，考虑重构方法，改为接收一个接口并对其解构，这能显著提高调用处的可读性。

“参数名”注释放在参数值前，包含参数名和 `=` 后缀。

<div class='goodcode'></div>

```ts
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

现有代码可能使用旧式参数名注释，将注释放在参数值~之后~，并省略 `=`。为保持一致，可以在同一文件中继续使用这种风格。

```ts
someFunction(obviousParam, true /* shouldRender */, 'hello' /* name */);
```

<div class="numbered"></div>

<a id="place-documentation-prior-to-decorators"></a>

### 将文档放在装饰器之前

当类、方法或属性既有 `@Component` 之类的装饰器，又有 JSDoc 时，请务必将 JSDoc 写在装饰器之前。

*   不要将 JSDoc 写在装饰器和被装饰的语句之间。

    <div class='badcode'></div>

    ```ts
    @Component({
      selector: 'foo',
      template: 'bar',
    })
    /** Component that prints "bar". */
    export class FooComponent {}
    ```

*   将 JSDoc 块写在装饰器之前。

    <div class='goodcode'></div>

    ```ts
    /** Component that prints "bar". */
    @Component({
      selector: 'foo',
      template: 'bar',
    })
    export class FooComponent {}
    ```

<div class="numbered"></div>

<a id="policies"></a>

## 执行原则

<a id="policies-be-consistent"></a>
<a id="policies-newly-added-code-use-google-style"></a>

<div class="numbered"></div>

<a id="consistency"></a>

### 一致性

对于本规范未明确裁定的风格问题，遵循同一文件中其他代码已有的做法（“保持一致”）。如果仍无法决定，可以考虑仿照同一目录中的其他文件。

全新文件*必须*采用 Google 风格，不受同一包中其他文件的风格影响。向不符合 Google 风格的文件添加新代码时，建议先重新格式化现有代码，同时遵循[下文](#reformatting-existing-code)的建议。如果没有重新格式化，新代码*应该*尽可能与同一文件中的现有代码保持一致，但*不得*违反风格指南。

<a id="policies-code-not-in-google-style"></a>
<a id="policies-reformatting-existing-code"></a>

<div class="numbered"></div>

<a id="reformatting-existing-code"></a>

#### 重新格式化现有代码

你偶尔会在代码库中遇到不符合 Google 风格的文件。它们可能来自收购的项目，也可能写于 Google 风格对某个问题作出规定之前，或因其他原因采用不同风格。

更新现有代码的风格时，遵循以下准则。

1.  无须修改所有现有代码来满足最新风格指南。重新格式化要在代码改动量和一致性之间权衡。风格规则不断演进，为始终合规而反复微调会造成不必要的改动。不过，如果要对某个文件作大幅修改，就应使该文件符合 Google 风格。
1.  注意不要让顺手做的风格修正模糊变更列表（CL）的重点。如果发现自己做了大量与 CL 核心目标关系不大的风格修改，请将这些修改拆分到单独的 CL 中。

<a id="policies-deprecation"></a>

<div class="numbered"></div>

<a id="deprecation"></a>

### 弃用

用 `@deprecated` JSDoc 注解标记已弃用的方法、类或接口。弃用注释必须给出简单明确的说明，指导使用者修改调用处。

<a id="policies-generated-code-mostly-exempt"></a>

<div class="numbered"></div>

<a id="generated-code"></a>

### 生成的代码大多可豁免

构建过程生成的源代码无须符合 Google 风格。不过，手写源代码会引用的任何生成标识符都必须遵循命名要求。作为特例，这类标识符可以包含下划线，有助于避免与手写标识符冲突。

<a id="goals"></a>

<div class="numbered"></div>

<a id="style-guide-goals"></a>

#### 风格指南的目标

一般来说，工程师最了解自己的代码需要什么。如果存在多个选项且选择取决于具体情况，就应让各方自行决定。因此，默认的回答应当是“不写入指南”。

以下几点是例外，也是我们制定一些全局规则的原因。提出风格指南建议时，请对照以下几点进行评估。

1.  **代码应避免已知会导致问题的模式，尤其是容易给语言初学者带来问题的模式。**

2.  **不同项目的代码应在无关紧要的写法上保持一致。**

    当两种选择只有表面差别时，应考虑统一选用一种，以免无缘无故地各自演变，也避免在代码审查中进行无谓的争论。

    示例：

    -   名称的大小写风格。
    -   `x as T` 语法与等效的 `<T>x` 语法（禁用）。
    -   `Array<[number, number]>` 与 `[number, number][]`。

3.  **代码应便于长期维护。**

    原作者停止维护之后，代码通常还会继续使用很久，而 TypeScript 团队必须确保 Google 的所有代码今后都能继续工作。

    示例：

    -   我们用软件自动修改代码，因此也自动格式化代码，让软件容易满足空白规则。
    -   我们要求统一使用一组编译器选项。这样，编写 TS 库时可以假定使用特定选项，使用者也始终可以放心使用共享库。
    -   代码必须导入所使用的库（“严格依赖”），以免依赖项内部的重构改变使用方的依赖关系。
    -   我们要求使用者编写测试。没有测试，我们就无法确信对语言的改动不会破坏使用者的代码。

4.  **代码审查者应专注于提高代码质量，避免把精力花在执行缺乏依据的规则上。**

    如果某条规则可以通过自动检查来实现，这通常是个好迹象，也有助于实现原则 3。

    如果某项规定确实无关紧要，例如只涉及语言的冷僻细节，或只是避免一个极少发生的错误，那就很可能值得省略。
