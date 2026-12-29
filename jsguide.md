# Google JavaScript 风格指南

> **重要提示：本指南已停止更新。Google 建议迁移到 TypeScript，并遵循 <a href="tsguide.html">TypeScript 指南</a>。**

* TOC
{:toc}

<a id="introduction"></a>

## 1 引言

本文**完整**定义了 Google 的 JavaScript 编码规范。当且仅当 JavaScript 源文件遵守本文所有规则时，才称其*符合 Google 风格*。

与其他编程风格指南一样，本文除了讨论格式是否美观，也涵盖其他约定和编码规范。不过，本文主要关注我们普遍遵守的硬性规则，尽量避免提出难以明确执行的建议（无论由人还是工具执行）。

<a id="terminology-notes"></a>

### 1.1 术语说明

除非另有说明，本文遵循以下约定。

1.  *注释*一词始终指*实现*注释。对于 `/** …
    */` 中供人阅读的文字和供机器读取的注解，统一使用通行术语“JSDoc”，不用“文档注释”这一说法。
2.  本指南中的*必须*、*不得*、*应该*、*不应该*和*可以*采用 [RFC 2119](http://tools.ietf.org/html/rfc2119) 的定义。*优先*和*避免*分别对应*应该*和*不应该*。祈使句和陈述句均为规范性要求，对应*必须*。

文中其他地方也会不时出现“术语说明”。

<a id="guide-notes"></a>

### 1.2 指南说明

本文的示例代码**不具有规范效力**。也就是说，示例虽然符合 Google 风格，但其写法未必是符合规范的*唯一*写法。不得将示例中可选的格式当作规则强制执行。

<a id="source-file-basics"></a>

## 2 源文件基础

<a id="file-name"></a>

### 2.1 文件名

文件名必须全部小写，可以包含下划线（`_`）或连字符（`-`），不得包含其他标点。遵循所在项目的约定。文件扩展名必须是 `.js`。

<a id="file-encoding"></a>

### 2.2 文件编码为 UTF-8

源文件采用 **UTF-8** 编码。

<a id="special-characters"></a>

### 2.3 特殊字符

<a id="whitespace-characters"></a>

#### 2.3.1 空白字符

除行结束符序列外，源文件中任何位置出现的空白字符都只能是 ASCII 水平空格（0x20）。这意味着以下两点。

1.  字符串字面量中的其他所有空白字符都要转义。
2.  **不得**使用制表符缩进。

<a id="special-escape-sequences"></a>

#### 2.3.2 特殊转义序列

凡是有特殊转义序列（`\'`、`\"`、`\\`、`\b`、`\f`、`\n`、`\r`、`\t`、`\v`）的字符，一律使用该序列，不使用相应的数字转义（如 `\x0a`、`\u000a` 或 `\u{a}`）。一律禁用旧式八进制转义。

<a id="non-ascii-characters"></a>

#### 2.3.3 非 ASCII 字符

对于其余非 ASCII 字符，可以直接使用 Unicode 字符（如 `∞`），也可以使用等效的十六进制或 Unicode 转义（如 `\u221e`），选择的唯一依据是哪种方式让代码**更易阅读和理解**。

> 提示：使用 Unicode 转义时，有时甚至在直接使用 Unicode 字符时，附上解释性注释会很有帮助。

<div class='goodcode'></div>

```js
/* Best: perfectly clear even without a comment. */
const units = 'μs';

/* Allowed: but unnecessary as μ is a printable character. */
const units = '\u03bcs'; // 'μs'

/* Good: use escapes for non-printable characters with a comment for clarity. */
return '\ufeff' + content;  // Prepend a byte order mark.
```

<div class='badcode'></div>

```js
/* Poor: the reader has no idea what character this is. */
const units = '\u03bcs';
```

> 提示：切勿仅因担心某些程序无法正确处理非 ASCII 字符就降低代码的可读性。如果出现这种情况，说明这些程序**有问题**，必须**修复**。

<a id="source-file-structure"></a>

## 3 源文件结构

所有新源文件都应为 `goog.module` 文件（包含 `goog.module` 调用的文件）或 ECMAScript（ES）模块（使用 `import` 和 `export` 语句）。

文件**按以下顺序**组成。

1.  许可或版权信息（如有）
2.  `@fileoverview` JSDoc（如有）
3.  `goog.module` 语句（适用于 `goog.module` 文件）
4.  ES `import` 语句（适用于 ES 模块）
5.  `goog.require` 和 `goog.requireType` 语句
6.  文件的实现代码

实际出现的各部分之间**恰好留一个空行**，唯独文件实现代码之前可以留一到两个空行。

<a id="file-copyright"></a>

### 3.1 许可或版权信息（如有）

文件如需包含许可或版权信息，应放在此处。

<a id="file-fileoverview"></a>

### 3.2 `@fileoverview` JSDoc（如有）

格式规则见 [7.5 顶部注释和文件级注释](#jsdoc-top-file-level-comments)。

<a id="file-goog-module"></a>

### 3.3 `goog.module` 语句

每个 `goog.module` 文件必须在单独一行中声明且只声明一个 `goog.module` 名称。包含 `goog.module` 声明的行不得折行，因此不受 80 列限制。

传给 `goog.module` 的完整参数定义了命名空间。它由包名（反映代码所在的部分目录结构的标识符）和可选后缀组成。后缀为该文件定义的主要类、枚举或接口的名称，以 `lowerCamelCase` 形式拼接在末尾。

示例：

<div class='goodcode'></div>

```js
goog.module('search.urlHistory.urlHistoryService');
```

<a id="naming-hierarchy"></a>

#### 3.3.1 层次结构

给模块的命名空间命名时，绝不能让它成为另一个模块命名空间的*直接*子级。

禁止：

<div class='badcode'></div>

```js
goog.module('foo.bar');   // 'foo.bar.qux' would be fine, though
goog.module('foo.bar.baz');
```

目录层次与命名空间的层次对应，嵌套更深的子命名空间位于父命名空间的子目录中。请注意，由于各子命名空间都在同一目录下，“父级”命名空间组的负责人必然要了解所有子命名空间。

<a id="file-declare-legacy-namespace"></a>

#### 3.3.2 `goog.module.declareLegacyNamespace`

唯一的 `goog.module` 语句后面可以调用 `goog.module.declareLegacyNamespace();`。尽可能避免使用 `goog.module.declareLegacyNamespace()`。

示例：

<div class='goodcode'></div>

```js
goog.module('my.test.helpers');
goog.module.declareLegacyNamespace();
goog.setTestOnly();
```

`goog.module.declareLegacyNamespace` 旨在方便从传统的对象层次式命名空间迁移，但会带来一些命名限制。由于子模块名称必须在父命名空间之后创建，所以这个名称**不得**是其他任何 `goog.module` 的子级或父级（例如 `goog.module('parent');` 和 `goog.module('parent.child');` 无法安全共存，`goog.module('parent');` 和 `goog.module('parent.child.grandchild');` 也一样）。

<a id="file-goog-module-exports"></a>

#### 3.3.3 `goog.module` 的导出

通过 `exports` 对象导出类、枚举、函数、常量等符号。可以直接在 `exports` 对象上定义要导出的符号，也可以先在模块内声明，再单独导出。只导出供模块外部使用的符号。不要将未导出的模块内部符号声明为 `@private`。导出符号和模块内部符号的排列顺序没有规定。

示例：

<div class='goodcode'></div>

```js
const /** !Array<number> */ exportedArray = [1, 2, 3];

const /** !Array<number> */ moduleLocalArray = [4, 5, 6];

/** @return {number} */
function moduleLocalFunction() {
  return moduleLocalArray.length;
}

/** @return {number} */
function exportedFunction() {
  return moduleLocalFunction() * 2;
}

exports = {exportedArray, exportedFunction};
```

<div class='goodcode'></div>

```js
/** @const {number} */
exports.CONSTANT_ONE = 1;

/** @const {string} */
exports.CONSTANT_TWO = 'Another constant';
```

不要将 `exports` 对象标注为 `@const`，编译器已将其视为常量。

<div class='badcode'></div>

```js
/** @const */
exports = {exportedFunction};
```

不要使用默认导出，因为它难以转换为 ES 模块语义。

<div class='badcode'></div>

```js
exports = FancyClass;
```

<a id="file-es6-modules"></a>
<a id="file-es-modules"></a>

### 3.4 ES 模块

ES 模块是使用 `import` 和 `export` 关键字的文件。

<a id="es6-module-imports"></a>
<a id="es-module-imports"></a>

#### 3.4.1 导入

导入语句不得折行，因此不受 80 列限制。

<a id="es6-import-paths"></a>
<a id="esm-import-paths"></a>

##### 3.4.1.1 导入路径

ES 模块文件必须用 `import` 语句导入其他 ES 模块文件。不要使用 `goog.require` 导入其他 ES 模块。

<div class='goodcode'></div>

```js
import './sideeffects.js';

import * as goog from '../closure/goog/goog.js';
import * as parent from '../parent.js';

import {name} from './sibling.js';
```

<a id="es6-import-paths-file-extension"></a>
<a id="esm-import-paths-file-extension"></a>

###### 3.4.1.1.1 导入路径中的文件扩展名

导入路径中的 `.js` 文件扩展名不可省略，必须始终保留。

<div class='badcode'></div>

```js
import '../directory/file';
```

<div class='goodcode'></div>

```js
import '../directory/file.js';
```

<a id="importing-the-same-file-multiple-times"></a>

##### 3.4.1.2 多次导入同一文件

不要多次导入同一文件，否则难以确定一个文件总共导入了哪些内容。

<div class='badcode'></div>

```js
// Imports have the same path, but since it doesn't align it can be hard to see.
import {short} from './long/path/to/a/file.js';
import {aLongNameThatBreaksAlignment} from './long/path/to/a/file.js';
```

<a id="naming-es6-imports"></a>
<a id="naming-esm-imports"></a>

##### 3.4.1.3 导入项命名

<a id="naming-module-imports"></a>

###### 3.4.1.3.1 模块导入的命名

模块导入名（`import * as name`）由被导入文件的文件名推导而来，采用 `lowerCamelCase` 风格。

<div class='goodcode'></div>

```js
import * as fileOne from '../file-one.js';
import * as fileTwo from '../file_two.js';
import * as fileThree from '../filethree.js';
```

<div class='goodcode'></div>

```js
import * as libString from './lib/string.js';
import * as math from './math/math.js';
import * as vectorMath from './vector/math.js';
```

有些库惯用的命名空间导入前缀不符合这一规则，但由于开源社区广泛采用，保留这种写法反而更易读。目前只有 [threejs](https://threejs.org/) 库属于这一例外，它使用 `THREE` 前缀。

<a id="naming-default-imports"></a>

###### 3.4.1.3.2 默认导入的命名

默认导入名由被导入文件的文件名推导而来，遵循 [6.2 按标识符类型划分的规则](#naming-rules-by-identifier-type)。

<div class='goodcode'></div>

```js
import MyClass from '../my-class.js';
import myFunction from '../my_function.js';
import SOME_CONSTANT from '../someconstant.js';
```

注意：一般不会遇到这种情况，因为本指南禁止默认导出，参见 [3.4.2.1 具名导出与默认导出](#named-vs-default-exports)。默认导入只用于导入不遵循本指南的模块。

<a id="naming-named-imports"></a>

###### 3.4.1.3.3 具名导入的命名

通常，通过具名导入（`import {name}`）引入的符号应保留原名。避免给导入项起别名（`import {SomeThing as SomeOtherThing}`）。发生命名冲突时，优先使用模块导入（`import *`）或重命名导出项本身。

<div class='goodcode'></div>

```js
import * as bigAnimals from './biganimals.js';
import * as domesticatedAnimals from './domesticatedanimals.js';

new bigAnimals.Cat();
new domesticatedAnimals.Cat();
```

若需要重命名具名导入项，应在别名中使用被导入模块的文件名或路径的一部分。

<div class='goodcode'></div>

```js
import {Cat as BigCat} from './biganimals.js';
import {Cat as DomesticatedCat} from './domesticatedanimals.js';

new BigCat();
new DomesticatedCat();
```

<a id="es6-module-exports"></a>
<a id="es-module-exports"></a>

#### 3.4.2 导出

只导出供模块外部使用的符号。不要将未导出的模块内部符号声明为 `@private`。导出符号和模块内部符号的排列顺序没有规定。

<a id="named-vs-default-exports"></a>

##### 3.4.2.1 具名导出与默认导出

所有代码都要使用具名导出。可以在声明上加 `export` 关键字，也可以使用 `export {name};` 语法。

不要使用默认导出。导入方必须自行给这些值命名，可能导致各模块命名不一致。

<div class='badcode'></div>

```js
// Do not use default exports:
export default class Foo { ... } // BAD!
```

<div class='goodcode'></div>

```js
// Use named exports:
export class Foo { ... }
```

<div class='goodcode'></div>

```js
// Alternate style named exports:
class Foo { ... }

export {Foo};
```

<a id="es6-exports-mutability"></a>
<a id="esm-exports-mutability"></a>

##### 3.4.2.2 导出项的可变性

除模块初始化期间外，不得修改导出的变量。

如果需要修改，可以改用其他方案，例如导出指向含可变字段的对象的常量引用，或为可变数据导出访问函数。

<div class='badcode'></div>

```js
// Bad: both foo and mutateFoo are exported and mutated.
export let /** number */ foo = 0;

/**
 * Mutates foo.
 */
export function mutateFoo() {
  ++foo;
}

/**
 * @param {function(number): number} newMutateFoo
 */
export function setMutateFoo(newMutateFoo) {
  // Exported classes and functions can be mutated!
  mutateFoo = () => {
    foo = newMutateFoo(foo);
  };
}
```

<div class='goodcode'></div>

```js
// Good: Rather than export the mutable variables foo and mutateFoo directly,
// instead make them module scoped and export a getter for foo and a wrapper for
// mutateFooFunc.
let /** number */ foo = 0;
let /** function(number): number */ mutateFooFunc = (foo) => foo + 1;

/** @return {number} */
export function getFoo() {
  return foo;
}

export function mutateFoo() {
  foo = mutateFooFunc(foo);
}

/** @param {function(number): number} mutateFoo */
export function setMutateFoo(mutateFoo) {
  mutateFooFunc = mutateFoo;
}
```

<a id="es6-module-circular-dependencies"></a>
<a id="es-module-export-from"></a>

##### 3.4.2.3 export from

`export from` 语句不得折行，因此不受 80 列限制。此规则适用于 `export from` 的两种形式。

<div class='goodcode'></div>

```js
export {specificName} from './other.js';
export * from './another.js';
```

<a id="es-module-circular-dependencies"></a>

#### 3.4.3 ES 模块间的循环依赖

尽管 ECMAScript 规范允许，也不要在 ES 模块之间建立循环依赖。注意，`import` 和 `export` 语句都可能造成循环依赖。

<div class='badcode'></div>

```js
// a.js
import './b.js';
```

<div class='badcode'></div>

```js
// b.js
import './a.js';

// `export from` can cause circular dependencies too!
export {x} from './c.js';
```

<div class='badcode'></div>

```js
// c.js
import './b.js';

export let x;
```

<a id="es6-module-closure-interop"></a>
<a id="es-module-closure-interop"></a>

#### 3.4.4 与 Closure 互操作

<a id="es6-module-referencing-goog"></a>
<a id="es-module-referencing-goog"></a>

##### 3.4.4.1 引用 goog

要引用 Closure 的 `goog` 命名空间，请导入 Closure 的 `goog.js`。

<div class='goodcode'></div>

```js
import * as goog from '../closure/goog/goog.js';

const {compute} = goog.require('a.name');

export const CONSTANT = compute();
```

`goog.js` 只导出全局 `goog` 的一部分属性，供 ES 模块使用。

<a id="goog-require-in-es6-module"></a>
<a id="goog-require-in-es-module"></a>

##### 3.4.4.2 ES 模块中的 goog.require

在 ES 模块中，`goog.require` 的行为与在 `goog.module` 文件中相同。可以请求任意 Closure 命名空间符号（即用 `goog.provide` 或 `goog.module` 创建的符号），`goog.require` 会返回其值。

<div class='goodcode'></div>

```js
import * as goog from '../closure/goog/goog.js';
import * as anEsModule from './anEsModule.js';

const GoogPromise = goog.require('goog.Promise');
const myNamespace = goog.require('my.namespace');
```

<a id="closure-module-id-in-es6-module"></a>
<a id="closure-module-id-in-es-module"></a>

##### 3.4.4.3 在 ES 模块中声明 Closure 模块 ID

在 ES 模块内，可以用 `goog.declareModuleId` 声明类似 `goog.module` 的模块 ID。这样就可以对该模块 ID 使用 `goog.require`、`goog.module.get` 等操作，如同操作一个没有调用 `goog.module.declareLegacyNamespace` 的 `goog.module`。此操作不会将模块 ID 创建为全局可用的 JavaScript 符号。

对 `goog.declareModuleId` 声明的模块 ID 调用 `goog.require`（或 `goog.module.get`）总会返回模块对象（如同使用 `import *` 导入）。因此，`goog.declareModuleId` 的参数应始终以 `lowerCamelCaseName` 结尾。

注意：在 ES 模块中调用 `goog.module.declareLegacyNamespace` 会出错，它只能在 `goog.module` 文件中调用。没有直接的方式将“旧式”命名空间与 ES 模块关联。

`goog.declareModuleId` 只应用于将 Closure 文件就地升级为采用具名导出的 ES 模块。

<div class='goodcode'></div>

```js
import * as goog from '../closure/goog.js';

goog.declareModuleId('my.esm');

export class Class {};
```

<a id="file-set-test-only"></a>

### 3.5 `goog.setTestOnly`

在 `goog.module` 文件中，可以在 `goog.module` 语句和 `goog.module.declareLegacyNamespace()` 语句（如有）之后调用 `goog.setTestOnly()`。

在 ES 模块中，可以在 `import` 语句之后调用 `goog.setTestOnly()`。

<a id="file-goog-require"></a>

### 3.6 `goog.require` 和 `goog.requireType` 语句

使用 `goog.require` 和 `goog.requireType` 语句导入。通过 `goog.require` 语句导入的名称可用于代码和类型注解，通过 `goog.requireType` 导入的名称只能用于类型注解。

`goog.require` 和 `goog.requireType` 语句组成连续的代码块，中间没有空行。此块紧随 `goog.module` 声明，二者之间[留一个空行](#source-file-structure)。传给 `goog.require` 或 `goog.requireType` 的完整参数是另一文件中用 `goog.module` 定义的命名空间。`goog.require` 和 `goog.requireType` 语句不得出现在文件的任何其他位置。

每个 `goog.require` 或 `goog.requireType` 的结果要么赋给一个常量别名，要么解构成多个常量别名。在类型注解和代码中，只能通过这些别名引用依赖项。除用作 `goog.require` 或 `goog.requireType` 的参数外，任何地方都不得使用完全限定的命名空间。

**例外**：在 externs 文件中声明的类型、变量和函数，在类型注解和代码中必须使用完全限定名。

将 `goog.require` 的结果赋给单个常量别名时，别名必须与被导入模块命名空间中以点分隔的最后一段相同。

**例外**：在某些情况下，可以用命名空间中的更多部分组成较长的别名。别名必须保留原标识符的大小写风格，以便仍能正确识别其类型。可以用较长的别名来区分原本相同的别名，或显著改善可读性。此外，为避免遮蔽 `Element`、`Event`、`Error`、`Map`、`Promise` 等原生类型，必须使用较长的别名（更完整的列表见 MDN 的[标准内置对象](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)和 [Web API](https://developer.mozilla.org/en-US/docs/Web/API)）。

重命名解构得到的别名时，冒号后必须按 [4.6.2 水平空白](#formatting-horizontal-whitespace) 的要求加空格。

同一文件中不应同时针对同一命名空间使用 `goog.require` 和 `goog.requireType` 语句。如果导入的名称同时用于代码和类型注解，应只用一条 `goog.require` 语句导入。

如果导入模块只为利用其副作用，必须调用 `goog.require`（不能调用 `goog.requireType`），可以省略赋值。必须添加注释说明这样做的原因，并抑制编译器警告。

按以下规则对各行排序。先列出左侧为单个名称的所有 require 语句，按这些名称的字母顺序排列。接着是解构式 require，同样按左侧名称排序。最后是独立的 require 调用（通常用于只为副作用而导入的模块）。

> 提示：无须记住此顺序并手动执行。可以让 IDE 报告排序不正确的 require 语句。

如果较长的别名或模块名导致某行超过 80 列，**不得**折行。require 所在行不受 80 列限制。

示例：

<div class='goodcode'></div>

```js
// Standard alias style.
const asserts = goog.require('goog.asserts');
// Namespace-based alias used to disambiguate.
const testingAsserts = goog.require('goog.testing.asserts');
// Standard destructuring into aliases.
const {MyClass} = goog.require('some.package');
const {MyType} = goog.requireType('other.package');
const {clear, clone} = goog.require('goog.array');
const {Rgb} = goog.require('goog.color');
// Namespace-based destructuring into aliases used to disambiguate.
const {MyClass: NsMyClass} = goog.require('other.ns');
const {SomeType: FooSomeType} = goog.requireType('foo.types');
const {clear: objectClear, clone: objectClone} = goog.require('goog.object');
// Namespace-based destructuring into aliases used to prevent masking native type.
const {Element: RendererElement} = goog.require('web.renderer');
// Out of sequence namespace-based aliases used to improve readability.
// Also, require lines longer than 80 columns must not be wrapped.
const {SomeDataStructure: SomeDataStructureModel} = goog.requireType('identical.package.identifiers.models');
const {SomeDataStructure: SomeDataStructureProto} = goog.require('proto.identical.package.identifiers');
// goog.require without an alias in order to trigger side effects.
/** @suppress {extraRequire} Initializes MyFramework. */
goog.require('my.framework.initialization');
```

不推荐：

<div class='badcode'></div>

```js
// Some legacy code uses a "default export" style to export a single class, enum,
// record type, etc. Do not use this pattern in new JS.
// When using a "default export", prefer destructuring into aliases.
const MyClass = goog.require('some.package.MyClass');
const MyType = goog.requireType('some.package.MyType');
```

<div class='badcode'></div>

```js
// If necessary to disambiguate, prefer PackageClass over SomeClass as it is
// closer to the format of the module name.
const SomeClass = goog.require('some.package.Class');
```

禁止：

<div class='badcode'></div>

```js
// Extra terms must come from the namespace.
const MyClassForBizzing = goog.require('some.package.MyClass');
// Alias must include the entire final namespace component.
const MyClass = goog.require('some.package.MyClassForBizzing');
// Alias must not mask native type (should be `const JspbMap` here).
const Map = goog.require('jspb.Map');
// Don't break goog.require lines over 80 columns.
const SomeDataStructure =
    goog.require('proto.identical.package.identifiers.SomeDataStructure');
// Alias must be based on the namespace.
const randomName = goog.require('something.else');
// Missing a space after the colon.
const {Foo:FooProto} = goog.require('some.package.proto.Foo');
// goog.requireType without an alias.
goog.requireType('some.package.with.a.Type');


/**
 * @param {!some.unimported.Dependency} param All external types used in JSDoc
 *     annotations must be goog.require'd, unless declared in externs.
 */
function someFunction(param) {
  // goog.require lines must be at the top level before any other code.
  const alias = goog.require('my.long.name.alias');
  // ...
}
```

<a id="file-implementation"></a>

### 3.7 文件的实现代码

声明完所有依赖信息后，至少留一个空行，再写具体实现。

其中可以包含任何模块内部声明（常量、变量、类、函数等）以及任何导出符号。

<a id="formatting"></a>

## 4 格式

**术语说明**：*类似代码块的结构*指类体、函数体、方法体或用花括号括起的代码块。注意，按 [5.2 数组字面量](#features-array-literals) 和 [5.3 对象字面量](#features-object-literals) 的规定，任何数组或对象字面量都可以视为类似代码块的结构。

> 提示：使用 `clang-format`。JavaScript 社区投入了大量精力，确保 clang-format 能正确处理 JavaScript 文件。`clang-format` 已与几款常用编辑器集成。

<a id="formatting-braces"></a>

### 4.1 花括号

<a id="formatting-braces-all"></a>

#### 4.1.1 所有控制结构都使用花括号

所有控制结构（即 `if`、`else`、`for`、`do`、`while` 等）都要求使用花括号，即使主体只有一条语句。非空块的第一条语句必须另起一行。

禁止：

<div class='badcode'></div>

```js
if (someVeryLongCondition())
  doSomething();

for (let i = 0; i < foo.length; i++) bar(foo[i]);
```

**例外**：没有 else 分支、无需折行即可写在一行内的简单 if 语句，如果能提高可读性，可以省略花括号并写在一行内。这是控制结构可以省略花括号和换行的唯一情况。

<div class='goodcode'></div>

```js
if (shortCondition()) foo();
```

<a id="formatting-nonempty-blocks"></a>

#### 4.1.2 非空块采用 K&R 风格

*非空*块和类似代码块的结构的花括号遵循 Kernighan 和 Ritchie 风格（“[埃及式括号](https://blog.codinghorror.com/new-programming-jargon/#3)”）。

*   左花括号前不换行。
*   左花括号后换行。
*   右花括号前换行。
*   *如果*右花括号结束一条语句、一个函数或类声明的主体，或一个类方法，则在其后换行。具体来说，若其后紧跟 `else`、`catch`、`while`、逗号、分号或右圆括号，则*不*换行。

示例：

<div class='goodcode'></div>

```js
class InnerClass {
  constructor() {}

  /** @param {number} foo */
  method(foo) {
    if (condition(foo)) {
      try {
        // Note: this might fail.
        something();
      } catch (err) {
        recover();
      }
    }
  }
}
```

<a id="formatting-empty-blocks"></a>

#### 4.1.3 空块可以简写

空块或空的类似代码块的结构*可以*在左花括号后立即写右花括号，中间不加任何字符、空格或换行（即 `{}`），**除非**该块属于*多块语句*（直接包含多个块的语句，如 `if`/`else` 或 `try`/`catch`/`finally`）。

示例：

<div class='goodcode'></div>

```js
function doNothing() {}
```

禁止：

<div class='badcode'></div>

```js
if (condition) {
  // …
} else if (otherCondition) {} else {
  // …
}

try {
  // …
} catch (e) {}
```

<a id="formatting-block-indentation"></a>

### 4.2 块缩进增加 2 个空格

每进入一个新的块或类似代码块的结构，缩进就增加两个空格。块结束时，恢复到上一级缩进。块内的代码和注释均遵守这一缩进层级。（参见 [4.1.2 非空块采用 K&R 风格](#formatting-nonempty-blocks) 中的示例。）

<a id="formatting-array-literals"></a>

#### 4.2.1 数组字面量可按代码块排版

任何数组字面量都可以按代码块排版。例如，以下写法都有效（**并未**列举全部情况）。

<div class='goodcode'></div>

```js
const a = [
  0,
  1,
  2,
];

const b =
    [0, 1, 2];
```

<div class='goodcode'></div>

```js
const c = [0, 1, 2];

someMethod(foo, [
  0, 1, 2,
], bar);
```

也允许其他组合，尤其是在需要强调元素之间的语义分组时，但不应仅为了减少大型数组占用的行数而采用这些组合。

<a id="formatting-object-literals"></a>

#### 4.2.2 对象字面量可按代码块排版

任何对象字面量都可以按代码块排版。[4.2.1 数组字面量可按代码块排版](#formatting-array-literals) 中的示例同样适用。例如，以下写法都有效（**并未**列举全部情况）。

<div class='goodcode'></div>

```js
const a = {
  a: 0,
  b: 1,
};

const b =
    {a: 0, b: 1};
```

<div class='goodcode'></div>

```js
const c = {a: 0, b: 1};

someMethod(foo, {
  a: 0, b: 1,
}, bar);
```

<a id="formatting-class-literals"></a>

#### 4.2.3 类字面量

类字面量（无论是声明还是表达式）按块缩进。方法后和类*声明*的右花括号后不加分号（含有类*表达式*的语句，如赋值语句，仍以分号结尾）。继承时，除非父类是模板化类型，否则使用 `extends` 关键字即可。模板化类型的子类必须在 `@extends` JSDoc 注解中显式指定模板类型，即使只是传递同名的模板参数。

示例：

<div class='goodcode'></div>

```js
/** @template T */
class Foo {
  /** @param {T} x */
  constructor(x) {
    /** @type {T} */
    this.x = x;
  }
}

/** @extends {Foo<number>} */
class Bar extends Foo {
  constructor() {
    super(42);
  }
}

exports.Baz = class extends Bar {
  /** @return {number} */
  method() {
    return this.x;
  }
};
```

<div class='badcode'></div>

```js
/** @extends {Bar} */ // <-- unnecessary @extends
exports.Baz = class extends Bar {
  /** @return {number} */
  method() {
    return this.x;
  }
};
```

<a id="formatting-function-expressions"></a>

#### 4.2.4 函数表达式

在函数调用的实参列表中声明匿名函数时，函数体要比之前的缩进层级多缩进两个空格。

示例：

<div class='goodcode'></div>

```js
prefix.something.reallyLongFunctionName('whatever', (a1, a2) => {
  // Indent the function body +2 relative to indentation depth
  // of the 'prefix' statement one line above.
  if (a1.equals(a2)) {
    someOtherLongFunctionName(a1);
  } else {
    andNowForSomethingCompletelyDifferent(a2.parrot);
  }
});

some.reallyLongFunctionCall(arg1, arg2, arg3)
    .thatsWrapped()
    .then((result) => {
      // Indent the function body +2 relative to the indentation depth
      // of the '.then()' call.
      if (result) {
        result.use();
      }
    });
```

<a id="formatting-switch-statements"></a>

#### 4.2.5 switch 语句

与其他块一样，switch 块中的内容增加 2 个空格的缩进。

switch 标签后换行，缩进增加 2 个空格，如同进入一个新块。词法作用域有要求时，可以显式加块。下一个 switch 标签恢复到上一级缩进，如同结束了一个块。

`break` 和接下来的 case 之间可以留一个空行。

示例：

<div class='goodcode'></div>

```js
switch (animal) {
  case Animal.BANDERSNATCH:
    handleBandersnatch();
    break;

  case Animal.JABBERWOCK:
    handleJabberwock();
    break;

  default:
    throw new Error('Unknown animal');
}
```

<a id="formatting-statements"></a>

### 4.3 语句

<a id="formatting-one-statement-perline"></a>

#### 4.3.1 每行一条语句

每条语句之后换行。

<a id="formatting-semicolons-are-required"></a>

#### 4.3.2 必须使用分号

每条语句必须以分号结尾。禁止依赖自动分号插入机制。

<a id="formatting-column-limit"></a>

### 4.4 每行最多 80 列

JavaScript 代码每行最多 80 个字符。除下列情况外，超出此限制的行必须按 [4.5 折行](#formatting-line-wrapping) 中的说明折行。

**例外：**

1.  `goog.module`、`goog.require` 和 `goog.requireType` 语句（见 [3.3 `goog.module` 语句](#file-goog-module) 和 [3.6 `goog.require` 和 `goog.requireType` 语句](#file-goog-require)）。
2.  ES 模块的 `import` 和 `export from` 语句（见 [3.4.1 导入](#es-module-imports) 和 [3.4.2.3 export from](#es-module-export-from)）。
3.  无法遵守列数限制，或遵守限制会导致内容难以查找的行。例如：
    *   在源代码中应可直接点击的长网址。
    *   供复制粘贴的 shell 命令。
    *   可能需要完整复制或搜索的长字符串字面量（如很长的文件路径）。

<a id="formatting-line-wrapping"></a>

### 4.5 折行

**术语说明**：*折行*指将语法上本可写在一行内的一段代码拆成多行，以满足列数限制。

没有一种全面、确定的公式能*精确*说明在各种情形下如何折行。同一段代码往往有好几种合理的折行方式。

注意：折行通常是为了避免超过列数限制，但即使代码能写在列数限制之内，作者也可以自行决定折行。

> 提示：提取方法或局部变量也许就能解决问题，无须折行。

<a id="formatting-where-to-break"></a>

#### 4.5.1 折行位置

折行的首要原则是优先在**较高的语法层级**断行。

推荐：

<div class='goodcode'></div>

```js
currentEstimate =
    calc(currentEstimate + x * currentEstimate) /
        2.0;
```

不推荐：

<div class='badcode'></div>

```js
currentEstimate = calc(currentEstimate + x *
    currentEstimate) / 2.0;
```

在上例中，语法层级由高到低依次为赋值、除法、函数调用、参数、数字常量。

在运算符处折行时遵守以下规则。

1.  在运算符处折行时，在符号之后断行。（注意，这与 Google Java 风格的做法不同。）
    1.  此规则不适用于点号（`.`），因为它实际上并非运算符。
2.  方法名或构造函数名与紧随其后的左圆括号（`(`）保持在一起。
3.  逗号（`,`）与前面的词法单元保持在一起。
4.  绝不能在 return 和返回值之间换行，否则会改变代码的含义。
5.  含类型名的 JSDoc 注解在“{”后断行。这是必要的，因为类型可选的注解（@const、@private、@param 等）不会扫描下一行。

> 注意：折行的首要目标是让代码清晰易懂，无须追求行数最少。

<a id="formatting-indent"></a>

#### 4.5.2 续行至少多缩进 4 个空格

折行时，除非适用块缩进规则，否则首行之后的每一行（即*续行*）都要比原行至少多缩进 4 个空格。

有多个续行时，可以酌情增加超过 4 个空格的缩进。一般来说，语法层级越深的续行，缩进越大，且为 4 的倍数。当且仅当两行开头的元素在语法上并列时，两行才使用相同的缩进层级。

[4.6.3 不推荐水平对齐](#formatting-horizontal-alignment) 讨论了用数量不等的空格将某些词法单元与前面各行对齐的做法。我们不推荐这样做。

<a id="formatting-whitespace"></a>

### 4.6 空白

<a id="formatting-vertical-whitespace"></a>

#### 4.6.1 垂直空白

以下位置留一个空行。

1.  类或对象字面量中相邻的方法之间。
    1.  例外：对象字面量中连续两个属性定义之间（中间没有其他代码）可以留空行。按需使用这种空行对字段进行*逻辑分组*。
2.  在方法体内适当留出少量空行，对语句进行*逻辑分组*。函数体开头和结尾不得留空行。
3.  类或对象字面量的第一个方法之前或最后一个方法之后*可以*留空行（既不鼓励也不反对）。
4.  本文其他章节要求留空行的位置（如 [3.6 `goog.require` 和 `goog.requireType` 语句](#file-goog-require)）。

允许连续出现*多个*空行，但从不要求，也不鼓励。

<a id="formatting-horizontal-whitespace"></a>

#### 4.6.2 水平空白

水平空白的用法取决于所在位置，大致分为*行首*、*行尾*和*行内*三类。行首空白（即缩进）见其他章节。禁止使用行尾空白。

除语言或其他风格规则要求的情况外，在字面量、注释和 JSDoc 之外，**仅**在下列行内位置再加一个 ASCII 空格。

1.  在 `function` 和 `super` 以外的任何保留字（如 `if`、`for` 或 `catch`）与同一行紧随的左圆括号（`(`）之间。
2.  在任何保留字（如 `else` 或 `catch`）与同一行前面的右花括号（`}`）之间。
3.  任何左花括号（`{`）之前，以下两种情况除外。
    1.  对象字面量作为函数的第一个实参或数组字面量的第一个元素时，在其前面不加空格（如 `foo({a: [{c: d}]})`）。
    2.  模板展开中，语言本身禁止在这里加空格（例如 `` `ab${1 + 2}cd` `` 有效，`` `xy$ {3}z` `` 无效）。
4.  任何二元或三元运算符的两侧。
5.  逗号（`,`）或分号（`;`）之后。注意，这些字符前*绝不*允许有空格。
6.  对象字面量中的冒号（`:`）之后。
7.  引出行尾注释的双斜线（`//`）两侧。这里允许使用多个空格，但没有硬性要求。
8.  块注释的起始符之后，以及结束符的两侧（例如简写的类型声明、类型转换和参数名注释中的 `this.foo = /** @type {number} */ (bar)`、`function(/** string */ foo)
    {` 或 `baz(/* buzz= */ true)`）。

<a id="formatting-horizontal-alignment"></a>

#### 4.6.3 不推荐水平对齐

**术语说明**：*水平对齐*指在代码中额外添加数量不等的空格，使某些词法单元恰好出现在前面某行特定词法单元的正下方。

Google 风格允许这种做法，但**通常不推荐**。即使原有代码已经水平对齐，也无须继续*保持*对齐。

下面先是不对齐的例子，随后是对齐的例子。两者都允许，但不推荐后者。

<div class='goodcode'></div>

```js
{
  tiny: 42, // this is great
  longer: 435, // this too
};

{
  tiny:   42,  // permitted, but future edits
  longer: 435, // may leave it unaligned
};
```

> 提示：对齐有助于阅读，却会给日后的维护带来麻烦。设想以后只需改动一行。改动可能破坏原本美观的格式，这是允许的。但更常见的是，开发者（也许就是你）会顺手调整邻近几行的空白，进而引起一连串重新排版。原本一行的改动就有了“波及范围”。最坏的情况是带来毫无意义的忙碌，即使在最好的情况下，也会干扰版本历史、拖慢代码审查并加剧合并冲突。

<a id="formatting-function-arguments"></a>

#### 4.6.4 函数实参

优先把函数的所有实参和函数名写在同一行。如果这样会超过 80 列，必须以易读的方式折行。为节省空间，可以尽可能接近 80 列再折行，也可以让每个实参独占一行以提高可读性。应缩进 4 个空格。允许与圆括号对齐，但不推荐。以下是最常见的实参折行方式。

<div class='goodcode'></div>

```js
// Arguments start on a new line, indented four spaces. Preferred when the
// arguments don't fit on the same line with the function name (or the keyword
// "function") but fit entirely on the second line. Works with very long
// function names, survives renaming without reindenting, low on space.
doSomething(
    descriptiveArgumentOne, descriptiveArgumentTwo, descriptiveArgumentThree) {
  // …
}

// If the argument list is longer, wrap at 80. Uses less vertical space,
// but violates the rectangle rule and is thus not recommended.
doSomething(veryDescriptiveArgumentNumberOne, veryDescriptiveArgumentTwo,
    tableModelEventHandlerProxy, artichokeDescriptorAdapterIterator) {
  // …
}

// Four-space, one argument per line.  Works with long function names,
// survives renaming, and emphasizes each argument.
doSomething(
    veryDescriptiveArgumentNumberOne,
    veryDescriptiveArgumentTwo,
    tableModelEventHandlerProxy,
    artichokeDescriptorAdapterIterator) {
  // …
}
```

[矩形规则](https://github.com/google/google-java-format/wiki/The-Rectangle-Rule)要求折行表达式的每一部分都能放入各自的外接矩形中，该矩形包含这一部分的全部文字，且不含其他任何部分的文字。

<a id="formatting-grouping-parentheses"></a>

### 4.7 推荐用圆括号分组

只有作者与审查者一致认为省略圆括号后代码几乎不可能引起合理的误解，且添加圆括号也不会使代码更易读时，才能省略可选的分组圆括号。假设每位读者都背熟了整张运算符优先级表是*不*合理的。

不要在 `delete`、`typeof`、`void`、`return`、`throw`、`case`、`in`、`of` 或 `yield` 后面的整个表达式外加不必要的圆括号。

类型转换必须使用圆括号，如 `/** @type {!Foo} */ (foo)`。

<a id="formatting-comments"></a>

### 4.8 注释

本节讨论*实现注释*。JSDoc 在 [7 JSDoc](#jsdoc) 中单独说明。

<a id="formatting-block-comment-style"></a>

#### 4.8.1 块注释风格

块注释的缩进与周围代码一致，可以采用 `/* … */` 或 `//` 风格。多行 `/* … */` 注释的后续各行必须以 `*` 开头，并与上一行的 `*` 对齐，以便读者无须额外上下文就能看出这是注释。

<div class='goodcode'></div>

```js
/*
 * This is
 * okay.
 */

// And so
// is this.

/* This is fine, too. */
```

不要用星号或其他字符画框围住注释。

不要将 JSDoc（`/** … */`）用于实现注释。

<a id="formatting-param-name-comments"></a>

#### 4.8.2 参数名注释

当实参值和方法名不足以表达含义，又无法通过重构使方法更清晰时，应使用“参数名”注释。推荐将注释放在值前面并带上“=”。

<div class='goodcode'></div>

```js
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

为与周围代码保持一致，也可以将注释放在值后面，省略“=”。

<div class='goodcode'></div>

```js
someFunction(obviousParam, true /* shouldRender */, 'hello' /* name */);
```

<a id="language-features"></a>

## 5 语言特性

JavaScript 包含许多值得商榷甚至危险的特性。本节明确哪些特性可以使用、哪些不得使用，以及使用时的附加限制。

本指南未讨论的语言特性均可使用，本指南对其用法不作建议。

<a id="features-local-variable-declarations"></a>

### 5.1 局部变量声明

<a id="features-use-const-and-let"></a>

#### 5.1.1 使用 `const` 和 `let`

所有局部变量都用 `const` 或 `let` 声明。除非需要重新赋值，否则默认使用 `const`。不得使用 `var` 关键字。

<a id="features-one-variable-per-declaration"></a>

#### 5.1.2 每次声明一个变量

每条局部变量声明只声明一个变量，不使用 `let a = 1, b = 2;` 这样的声明。

<a id="features-declared-when-needed"></a>

#### 5.1.3 按需声明，尽早初始化

**不要**习惯性地在块或类似代码块的结构开头声明局部变量。应在合理范围内尽量靠近首次使用的位置声明，以缩小作用域，并尽早初始化。

<a id="features-declare-types-as-needed"></a>

#### 5.1.4 按需声明类型

JSDoc 类型注解可以放在声明的上一行。如果没有其他 JSDoc，也可以直接写在同一行的变量名之前。

示例：

<div class='goodcode'></div>

```js
const /** !Array<number> */ data = [];

/**
 * Some description.
 * @type {!Array<number>}
 */
const data = [];
```

不允许混用行内风格和 JSDoc 风格。编译器只处理第一个 JSDoc，行内注解会丢失。

<div class='badcode'></div>

```js
/** Some description. */
const /** !Array<number> */ data = [];
```

许多情况下，编译器能推断出模板化类型，却无法推断出模板参数。尤其是当用于初始化的字面量或构造函数调用不含任何模板参数类型的值（如空数组、空对象、空 `Map` 或空 `Set`），或变量在闭包中被修改时。在这些情况下，局部变量类型注解特别有用，否则编译器会将模板参数推断为未知类型。

<div class='goodcode'></div>

```js
/** @param {!Array<string>} ids */
function process(ids) {
  // Inferred as !Set<string> from the argument, so no annotation is needed.
  const uniqueIds = new Set(ids);
}

// Empty collections need an annotation.
const /** !Map<string, number> */ wordCounts = new Map();
const /** !Set<string> */ seenIds = new Set();
```

<div class='badcode'></div>

```js
// The key and value types of the Map are inferred as unknown.
const wordCounts = new Map();
```

<a id="features-array-literals"></a>

### 5.2 数组字面量

<a id="features-arrays-trailing-comma"></a>

#### 5.2.1 使用尾随逗号

最后一个元素和右方括号之间只要有换行，就加上尾随逗号。

示例：

<div class='goodcode'></div>

```js
const values = [
  'first value',
  'second value',
];
```

<a id="features-arrays-ctor"></a>

#### 5.2.2 不要使用可变参数 `Array` 构造函数

增减实参时，这种构造函数容易导致错误。请改用字面量。

禁止：

<div class='badcode'></div>

```js
const a1 = new Array(x1, x2, x3);
const a2 = new Array(x1, x2);
const a3 = new Array(x1);
const a4 = new Array();
```

除第三种情况外，以上写法都符合预期。如果 `x1` 是非负整数，`a3` 就是长度为 `x1` 且所有元素均为 `undefined` 的数组。如果 `x1` 是其他数字，就会抛出异常。如果是其他类型的值，则会得到单元素数组。

应改写为

<div class='goodcode'></div>

```js
const a1 = [x1, x2, x3];
const a2 = [x1, x2];
const a3 = [x1];
const a4 = [];
```

适当时，允许用 `new Array(length)` 显式分配指定长度的数组。

<a id="features-arrays-non-numeric-properties"></a>

#### 5.2.3 非数字属性

不要在数组上定义或使用非数字属性（`length` 除外）。请改用 `Map`（或 `Object`）。

<a id="features-arrays-destructuring"></a>

#### 5.2.4 解构

可以在赋值左侧使用数组字面量进行解构（例如，从单个数组或可迭代对象中解包多个值）。末尾可以包含一个“剩余”元素（`...` 与变量名之间没有空格）。未使用的元素应省略。

<div class='goodcode'></div>

```js
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray;
```

函数参数也可以使用解构（注意，参数名必填，但会被忽略）。如果解构的数组参数可选，务必指定 `[]` 为默认值，并在左侧为元素提供默认值。

<div class='goodcode'></div>

```js
/** @param {!Array<number>=} param1 */
function optionalDestructuring([a = 4, b = 2] = []) { … };
```

禁止：

<div class='badcode'></div>

```js
function badDestructuring([a, b] = [4, 2]) { … };
```

在函数参数或返回值中打包或解包多个值时，尽可能优先使用对象解构，少用数组解构。这样可以为各个元素命名，并分别指定不同的类型。

<div class='goodcode'></div>

```js
/** @return {{name: string, age: number}} */
function getUser() {
  return {name: 'Alice', age: 30};
}
const {name, age} = getUser();
```

<div class='badcode'></div>

```js
/** @return {!Array<string|number>} */
function getUser() {
  return ['Alice', 30];
}
const [name, age] = getUser();
```

<a id="features-arrays-spread-operator"></a>

#### 5.2.5 展开运算符

数组字面量中可以使用展开运算符（`...`），将一个或多个其他可迭代对象中的元素展开。应使用展开运算符代替较为繁琐的 `Array.prototype` 写法。`...` 后不加空格。

示例：

<div class='goodcode'></div>

```js
[...foo]   // preferred over Array.prototype.slice.call(foo)
[...foo, ...bar]   // preferred over foo.concat(bar)
```

<a id="features-object-literals"></a>

### 5.3 对象字面量

<a id="features-objects-use-trailing-comma"></a>

#### 5.3.1 使用尾随逗号

最后一个属性和右花括号之间只要有换行，就加上尾随逗号。

<a id="features-objects-ctor"></a>

#### 5.3.2 不要使用 `Object` 构造函数

虽然 `Object` 没有 `Array` 的那些问题，但为保持一致也禁止使用。请改用对象字面量（`{}` 或 `{a: 0, b: 1, c: 2}`）。

<a id="features-objects-mixing-keys"></a>

#### 5.3.3 不要混用带引号和不带引号的键

对象字面量既可以表示*结构体*（使用不带引号的键或符号，或二者兼用），也可以表示*字典*（使用带引号的键或计算键，或二者兼用）。同一对象字面量中不要混用这两类键。

禁止：

<div class='badcode'></div>

```js
{
  width: 42, // struct-style unquoted key
  'maxWidth': 43, // dict-style quoted key
}
```

这一规则也适用于将属性名传给 `hasOwnProperty` 这样的函数。尤其要注意，这样做会使编译后的代码出错，因为编译器无法重命名或混淆字符串字面量。

禁止：

<div class='badcode'></div>

<!-- {% raw %} -->

```js
/** @type {{width: number, maxWidth: (number|undefined)}} */
const o = {width: 42};
if (o.hasOwnProperty('maxWidth')) {
  ...
}
```

<!-- {% endraw %} -->

最好这样实现：

<div class='goodcode'></div>

<!-- {% raw %} -->

```js
/** @type {{width: number, maxWidth: (number|undefined)}} */
const o = {width: 42};
if (o.maxWidth != null) {
  ...
}
```

<!-- {% endraw %} -->

<a id="features-objects-computed-property-names"></a>

#### 5.3.4 计算属性名

允许使用计算属性名（如 `{['key' + foo()]: 42}`）。除非计算出的属性是[符号](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)（如 `[Symbol.iterator]`），否则视为字典式（带引号的）键，即不得与不带引号的键混用。枚举值也可用作计算键，但不应在同一个字面量中与非枚举键混用。

<a id="features-objects-method-shorthand"></a>

#### 5.3.5 方法简写

在对象字面量上定义方法时，可以使用方法简写（`{method()
{… }}`），代替冒号后紧跟 `function` 或箭头函数字面量的写法。

示例：

<div class='goodcode'></div>

```js
return {
  stuff: 'candy',
  method() {
    return this.stuff;  // Returns 'candy'
  },
};
```

注意，方法简写或 `function` 中的 `this` 指向对象字面量本身，箭头函数中的 `this` 则指向对象字面量外部的作用域。

示例：

<div class='goodcode'></div>

```js
class {
  getObjectLiteral() {
    this.stuff = 'fruit';
    return {
      stuff: 'candy',
      method: () => this.stuff,  // Returns 'fruit'
    };
  }
}
```

<a id="features-objects-shorthand-properties"></a>

#### 5.3.6 属性简写

对象字面量允许使用属性简写。

示例：

<div class='goodcode'></div>

```js
const foo = 1;
const bar = 2;
const obj = {
  foo,
  bar,
  method() { return this.foo + this.bar; },
};
assertEquals(3, obj.method());
```

<a id="features-objects-destructuring"></a>

#### 5.3.7 解构

可以在赋值左侧使用对象解构模式，从单个对象中解包多个值。

函数参数也可以使用对象解构，但应尽量简单，只使用单层、不带引号的简写属性。参数解构中不得使用更深层的嵌套或计算属性。默认值应写在解构参数左侧（用 `{str = 'some default'} = {}`，不用 `{str} =
{str: 'some default'}`）。如果被解构的对象本身可选，必须默认设为 `{}`。解构参数的 JSDoc 中可以使用任意名称（编译器要求提供名称，但不会使用它）。

示例：

<div class='goodcode'></div>

<!-- {% raw %} -->

```js
/**
 * @param {string} ordinary
 * @param {{num: (number|undefined), str: (string|undefined)}=} param1
 *     num: The number of times to do something.
 *     str: A string to do stuff to.
 */
function destructured(ordinary, {num, str = 'some default'} = {}) {}
```

<!-- {% endraw %} -->

禁止：

<div class='badcode'></div>

<!-- {% raw %} -->

```js
/** @param {{x: {num: (number|undefined), str: (string|undefined)}}} param1 */
function nestedTooDeeply({x: {num, str}}) {};
/** @param {{num: (number|undefined), str: (string|undefined)}=} param1 */
function nonShorthandProperty({num: a, str: b} = {}) {};
/** @param {{a: number, b: number}} param1 */
function computedKey({a, b, [a + b]: c}) {};
/** @param {{a: number, b: string}=} param1 */
function nontrivialDefault({a, b} = {a: 2, b: 4}) {};
```

<!-- {% endraw %} -->

`goog.require` 语句也可以使用解构，此时不得折行。无论多长，整个语句都必须写在一行内（见 [3.6 `goog.require` 和 `goog.requireType` 语句](#file-goog-require)）。

<a id="features-objects-enums"></a>

#### 5.3.8 枚举

在对象字面量上添加 `@enum` 注解来定义枚举。枚举必须是模块内部的，或直接赋给 `exports` 上的属性，不得嵌套在类型或对象下。

枚举定义后不得再添加属性。枚举必须是常量。所有枚举值必须是字符串字面量或数字。

<div class='goodcode'></div>

```js
/**
 * Supported temperature scales.
 * @enum {string}
 */
const TemperatureScale = {
  CELSIUS: 'celsius',
  FAHRENHEIT: 'fahrenheit',
};

/**
 * An enum with two values.
 * @enum {number}
 */
const Value = {
  /** The value used shall have been the first. */
  FIRST_VALUE: 1,
  /** The second among two values. */
  SECOND_VALUE: 2,
};
```

对于字符串枚举，所有值都必须静态初始化，不能通过算术运算符、模板字面量替换、函数调用乃至变量引用计算得到。

<div class='badcode'></div>

```js
const ABSOLUTE_ZERO = '-273°F';

/**
 * Not supported computed values in string enum.
 * @enum {string}
 */
const TemperatureInFahrenheit = {
  MIN_POSSIBLE: ABSOLUTE_ZERO,
  ZERO_FAHRENHEIT: 0 + '°F',
  ONE_FAHRENHEIT: `${Values.FIRST_VALUE}°F`,
  TWO_FAHRENHEIT: Values.SECOND_VALUE + '°F',
  SOME_FAHRENHEIT: getTemperatureInFahrenheit() + '°F',
};
```

注意：虽然 TypeScript 支持更多形式的枚举值（如 `A:
'a'+'b'` 等），但将枚举值限制为字符串字面量和数字有助于迁移到 TypeScript。对于复杂值，可考虑使用不带 `@enum` 的 const 对象。

<a id="features-classes"></a>

### 5.4 类

<a id="features-classes-constructors"></a>

#### 5.4.1 构造函数

构造函数可选。子类的构造函数必须先调用 `super()`，才能设置字段或以其他方式访问 `this`。接口应在构造函数中声明非方法属性。

<a id="features-classes-fields"></a>

#### 5.4.2 字段

在构造函数中定义具体对象的所有字段（即方法以外的所有属性）。从不重新赋值的字段用 `@const` 标注（无须深度不可变）。非公开字段用相应的可见性注解（`@private`、`@protected`、`@package`）标注。`@private` 字段的名称可以以下划线结尾。不得在构造函数的嵌套作用域或具体类的 `prototype` 上定义字段。

示例：

<div class='goodcode'></div>

```js
class Foo {
  constructor() {
    /** @private @const {!Bar} */
    this.bar_ = computeBar();

    /** @protected @const {!Baz} */
    this.baz = computeBaz();
  }
}
```

> 提示：构造函数执行完毕后，切勿给实例添加或删除属性，这会严重妨碍虚拟机优化。必要时，应在构造函数中将稍后才初始化的字段显式设为 `undefined`，避免后续改变对象形状。给对象添加 `@struct` 可检查是否添加或访问了未声明的属性。类默认带有这一注解。

<a id="features-classes-computed-properties"></a>

#### 5.4.3 计算属性

类中只有属性为符号时才允许使用计算属性。不允许使用字典式属性（即 [5.3.3 不要混用带引号和不带引号的键](#features-objects-mixing-keys) 中定义的带引号的键或计算得出的非符号键）。凡是逻辑上可迭代的类，都应定义 `[Symbol.iterator]` 方法。除此之外，谨慎使用 `Symbol`。

> 提示：使用其他任何内置符号（如 `Symbol.isConcatSpreadable`）时要小心，编译器不会为它们提供兼容实现，因此在旧版浏览器中无法使用。

<a id="features-classes-static-methods"></a>

#### 5.4.4 静态方法

在不影响可读性的前提下，优先使用模块内部函数，少用私有静态方法。

代码不应依赖静态方法的动态分派，因为这会妨碍 Closure Compiler 优化。静态方法只应在基类本身上调用。如果某变量的值在运行时既可能是该构造函数，也可能是子类构造函数，就不应通过它调用静态方法（若这样做，定义方法时必须加上 `@nocollapse`）。不得直接在自身未定义该方法的子类上调用它。静态方法中不要访问 `this`。

禁止：

<div class='badcode'></div>

```js
// Context for the examples below; by itself this code is allowed.
class Base {
  /** @nocollapse */ static foo() {}
}
class Sub extends Base {}

// discouraged: don't call static methods dynamically
function callFoo(cls) { cls.foo(); }

// Disallowed: don't call static methods on subclasses that don't define it themselves
Sub.foo();

// Disallowed: don't access this in static methods.
class Clazz {
  static foo() {
    return this.staticField;
  }
}
Class.staticField = 1;
```

<a id="features-classes-old-style"></a>

#### 5.4.5 旧式类声明

虽然优先使用 ES6 类，但在某些情况下，ES6 类可能并不可行。例如：

1.  现在或将来存在无法立即改用 ES6 类语法的子类，包括创建子类的框架。如果这样的基类采用 ES6 语法，所有未使用 ES6 类语法的下游子类都需要修改。
2.  某些框架要求在调用父类构造函数前就知道 `this` 的值。对于父类为 ES6 类的构造函数，只有 `super` 调用返回后才能访问实例的 `this` 值。

本指南的其他规定仍适用于这类代码。合适时都应使用 `let`、`const`、默认参数、剩余参数和箭头函数。

`goog.defineClass` 允许采用类似 ES6 类语法的方式定义类。

<div class='goodcode'></div>

```js
let C = goog.defineClass(S, {
  /**
   * @param {string} value
   */
  constructor(value) {
    S.call(this, 2);
    /** @const */
    this.prop = value;
  },

  /**
   * @param {string} param
   * @return {number}
   */
  method(param) {
    return 0;
  },
});
```

另外，虽然所有新代码都应优先使用 `goog.defineClass`，但也允许使用更传统的语法。

<div class='goodcode'></div>

```js
/**
  * @constructor @extends {S}
  * @param {string} value
  */
function C(value) {
  S.call(this, 2);
  /** @const */
  this.prop = value;
}
goog.inherits(C, S);

/**
 * @param {string} param
 * @return {number}
 */
C.prototype.method = function(param) {
  return 0;
};
```

每个实例独有的属性应在构造函数中定义。如有父类，应先调用父类构造函数。方法应定义在构造函数的原型上。

正确定义构造函数的原型层次结构比看上去更难！因此，最好使用 [Closure 库](https://github.com/google/closure-library)中的 `goog.inherits`。

<a id="features-classes-prototypes"></a>

#### 5.4.6 不要直接操作 `prototype`

使用 `class` 关键字定义类，比定义 `prototype` 属性更清晰易读。虽然按 [5.4.5 旧式类声明](#features-classes-old-style) 的说明定义类时，这些对象仍有用，但普通实现代码不应操作它们。明确禁止使用混入（mixin）和修改内置对象的原型。

**例外**：框架代码（如 Polymer 或 Angular）可能需要使用 `prototype`，不应为了避开它而采用更糟糕的变通方案。

<a id="features-classes-getters-and-setters"></a>

#### 5.4.7 取值器与设值器

不要使用 [JavaScript 的 getter 和 setter 属性](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)。其行为可能出乎意料、难以推断，编译器对它们的支持也有限。请改为提供普通方法。

**例外**：有时无法避免定义 getter 或 setter（如使用 Angular、Polymer 等数据绑定框架，或为兼容无法调整的外部 API）。仅在这些情况下，才可以*谨慎*使用 getter 和 setter，前提是使用方法简写关键字 `get` 和 `set` 或 `Object.defineProperties` 定义（不能用 `Object.defineProperty`，它会妨碍属性重命名）。getter **不得**改变可观察状态。

禁止：

<div class='badcode'></div>

```js
class Foo {
  get next() { return this.nextId++; }
}
```

<a id="features-classes-overriding-tostring"></a>

#### 5.4.8 重写 toString

可以重写 `toString` 方法，但该方法必须始终成功执行，且绝不能有可见的副作用。

> 提示：尤其要小心在 toString 中调用其他方法，异常情况可能导致无限循环。

<a id="features-classes-interfaces"></a>

#### 5.4.9 接口

可以用 `@interface` 或 `@record` 声明接口。类或对象字面量可以显式（即通过 `@implements`）或隐式实现用 `@record` 声明的接口。

接口上的所有方法都必须是非静态方法，方法体必须为空块。字段必须在类构造函数中声明为未初始化的成员。

示例：

<div class='goodcode'></div>

```js
/**
 * Something that can frobnicate.
 * @record
 */
class Frobnicator {
  constructor() {
    /** @type {number} The number of attempts before giving up. */
    this.attempts;
  }

  /**
   * Performs the frobnication according to the given strategy.
   * @param {!FrobnicationStrategy} strategy
   */
  frobnicate(strategy) {}
}
```

<a id="features-classes-abstract-classes"></a>

#### 5.4.10 抽象类

在适当时使用抽象类。抽象类和抽象方法必须用 `@abstract` 标注。不要使用 `goog.abstractMethod`。参见[抽象类和抽象方法](https://github.com/google/closure-compiler/wiki/@abstract-classes-and-methods)。

<a id="static-containers"></a>

#### 5.4.11 不要创建静态容器类

不要仅为提供命名空间而使用只包含静态方法或属性的容器类。

<div class='badcode'></div>

```js
// container.js
// Bad: Container is an exported class that has only static methods and fields.
class Container {
  /** @return {number} */
  static bar() {
    return 1;
  }
}

/** @const {number} */
Container.FOO = 1;

exports = {Container};
```

请分别导出各个常量和函数。

<div class='goodcode'></div>

```js
/** @return {number} */
exports.bar = () => {
  return 1;
}

/** @const {number} */
exports.FOO = 1;
```

<a id="nested-namespaces"></a>

#### 5.4.12 不要定义嵌套命名空间

不要在另一个模块内部名称上定义嵌套类型（如类、typedef、枚举或接口）。

<div class='badcode'></div>

<!-- {% raw %} -->

```js
// foo.js
goog.module('my.namespace');

class Foo {...}

Foo.Bar = class {...};

/** @enum {number} */
Foo.Baz = {...};

/** @typedef {{value: number}} */
Foo.Qux;

/** @interface */
Foo.Quuz = class {...}

exports.Foo = Foo;
```

<!-- {% endraw %} -->

这些值应作为顶层导出项。选择清晰的名称（例如，本可嵌套在 Foo 上的 Converter 可命名为 FooConverter）。不过，当模块名与类名的一部分重复时，可考虑省去重复部分，例如用 `foo.Foo` 和 `foo.Converter`，避免 `foo.Foo` 和 `foo.FooConverter`。导入方可以在有必要时添加前缀以表明含义（如 `import {Converter as FooConverter} from './foo';`），但将整个模块作为命名空间导入时，很难消除重复。

<div class='goodcode'></div>

<!-- {% raw %} -->

```js
// foo.js
goog.module('my.namespace');

class Foo {...}

class FooBar {...}

/** @enum {string} */
let FooBaz = {...};

/** @typedef {{value: number}} */
let FooQux;

/** @interface */
class FooQuuz {...};

export = {
  Foo,
  FooBar,
  FooBaz,
  FooQux,
  FooQuuz,
};
```

<!-- {% endraw %} -->

<a id="features-functions"></a>

### 5.5 函数

<a id="features-functions-top-level-functions"></a>

#### 5.5.1 顶层函数

顶层函数可以直接在 `exports` 对象上定义，也可以先在本地声明，再按需导出。有关导出的更多信息，参见 [3.3.3 `goog.module` 的导出](#file-goog-module-exports)。

示例：

<div class='goodcode'></div>

```js
/** @param {string} str */
exports.processString = (str) => {
  // Process the string.
};
```

<div class='goodcode'></div>

```js
/** @param {string} str */
const processString = (str) => {
  // Process the string.
};

exports = {processString};
```

<a id="features-functions-nested-functions"></a>

#### 5.5.2 嵌套函数与闭包

函数内部可以嵌套函数定义。如果给嵌套函数命名有帮助，应将它赋给局部 `const`。

<a id="features-functions-arrow-functions"></a>

#### 5.5.3 箭头函数

箭头函数语法简洁，也简化了嵌套函数中 `this` 作用域的处理。嵌套函数优先使用箭头函数，少用 `function` 关键字（但另见 [5.3.5 方法简写](#features-objects-method-shorthand)）。

确定 `this` 的作用域时，优先使用箭头函数，少用 `f.bind(this)`、`goog.bind(f, this)`、`const self = this` 等其他方法。箭头函数尤其适合调用回调函数，因为可以显式指定传给回调的参数，而绑定会不加区分地传递所有参数。

箭头左侧包含零个或多个参数。只有一个非解构参数时，参数外的圆括号可省略。使用圆括号时，可以在行内指定参数类型（见 [7.8 方法和函数注释](#jsdoc-method-and-function-comments)）。

> 提示：即使单参数箭头函数也始终使用圆括号，可以避免添加参数时忘记加括号，导致代码虽然仍能解析，却不再按预期运行。

箭头右侧是函数体。默认使用块语句（用花括号括起的零条或多条语句）。以下两种情况下，函数体也可以是隐式返回的单个表达式。一是程序逻辑要求返回值，二是单次函数或方法调用前有 `void` 运算符（使用 `void` 能确保返回 `undefined`，防止意外暴露值，也能表明意图）。如果单表达式形式更易读（例如表达式简短或简单），则优先使用。

示例：

<div class='goodcode'></div>

```js
/**
 * Arrow functions can be documented just like normal functions.
 * @param {number} numParam A number to add.
 * @param {string} strParam Another number to add that happens to be a string.
 * @return {number} The sum of the two parameters.
 */
const moduleLocalFunc = (numParam, strParam) => numParam + Number(strParam);

// Uses the single expression syntax with `void` because the program logic does
// not require returning a value.
getValue((result) => void alert(`Got ${result}`));

class CallbackExample {
  constructor() {
    /** @private {number} */
    this.cachedValue_ = 0;

    // For inline callbacks, you can use inline typing for parameters.
    // Uses a block statement because the value of the single expression should
    // not be returned and the expression is not a single function call.
    getNullableValue((/** ?number */ result) => {
      this.cachedValue_ = result == null ? 0 : result;
    });
  }
}
```

禁止：

<div class='badcode'></div>

```js
/**
 * A function with no params and no returned value.
 * This single expression body usage is illegal because the program logic does
 * not require returning a value and we're missing the `void` operator.
 */
const moduleLocalFunc = () => anotherFunction();
```

<a id="features-functions-generators"></a>

#### 5.5.4 生成器

生成器支持多种实用的抽象，可按需使用。

定义生成器函数时，若有 `function` 关键字，将 `*` 紧接在其后，并与函数名用一个空格分隔。使用委托式 yield 时，将 `*` 紧接在 `yield` 关键字后。

示例：

<div class='goodcode'></div>

```js
/** @return {!Iterator<number>} */
function* gen1() {
  yield 42;
}

/** @return {!Iterator<number>} */
const gen2 = function*() {
  yield* gen1();
}

class SomeClass {
  /** @return {!Iterator<number>} */
  * gen() {
    yield 42;
  }
}
```

<a id="features-functions-parameter-return-types"></a>

#### 5.5.5 参数和返回值类型

通常应通过 JSDoc 注解记录函数参数和返回值类型。更多信息见 [7.8 方法和函数注释](#jsdoc-method-and-function-comments)。

<a id="features-functions-default-parameters"></a>

##### 5.5.5.1 默认参数

允许在参数列表中用等号指定可选参数。可选参数的等号两侧必须有空格，命名规则与必需参数完全相同（即不加 `opt_` 前缀），JSDoc 类型必须带 `=` 后缀，位置必须在必需参数之后，初始化表达式不得产生可观察的副作用。具体函数的所有可选参数都必须有默认值，即使该值是 `undefined`。抽象方法和接口方法则必须省略参数默认值。

示例：

<div class='goodcode'></div>

```js
/**
 * @param {string} required This parameter is always needed.
 * @param {string=} optional This parameter can be omitted.
 * @param {!Node=} node Another optional parameter.
 */
function maybeDoSomething(required, optional = '', node = undefined) {}

/** @interface */
class MyInterface {
  /**
   * Interface and abstract methods must omit default parameter values.
   * @param {string=} optional
   */
  someMethod(optional) {}
}
```

谨慎使用默认参数。如果可选参数较多且没有自然顺序，优先使用解构（见 [5.3.7 解构](#features-objects-destructuring)）来创建易读的 API。

注意：与 Python 默认参数的情况不同，这里可以使用返回全新可变对象（如 `{}` 或 `[]`）的初始化表达式，因为每次用到默认值时都会重新求值，各次调用不会共享同一个对象。

> 提示：尽管可以用包括函数调用在内的任意表达式进行初始化，仍应尽可能简单。避免使用暴露共享可变状态的初始化表达式，否则容易在函数调用之间引入意外的耦合。

<a id="features-functions-rest-parameters"></a>

##### 5.5.5.2 剩余参数

使用*剩余*参数代替访问 `arguments`。剩余参数的 JSDoc 类型带 `...` 前缀。剩余参数必须位于参数列表末尾。`...` 与参数名之间不加空格。不要将剩余参数命名为 `var_args`。切勿将局部变量或参数命名为 `arguments`，否则会遮蔽同名的内置标识符，引起混淆。

示例：

<div class='goodcode'></div>

```js
/**
 * @param {!Array<string>} array This is an ordinary parameter.
 * @param {...number} numbers The remainder of arguments are all numbers.
 */
function variadic(array, ...numbers) {}
```

<a id="features-functions-generics"></a>

#### 5.5.6 泛型

需要时，在函数或方法定义上方的 JSDoc 中使用 `@template TYPE` 声明泛型函数和方法。

<a id="features-functions-spread-operator"></a>

#### 5.5.7 展开运算符

函数调用可以使用展开运算符（`...`）。将数组或可迭代对象解包为可变参数函数的多个实参时，优先用展开运算符，少用 `Function.prototype.apply`。`...` 后不加空格。

示例：

<div class='goodcode'></div>

```js
function myFunction(...elements) {}
myFunction(...array, ...iterable, ...generator());
```

<a id="features-string-literals"></a>

### 5.6 字符串字面量

<a id="features-strings-use-single-quotes"></a>

#### 5.6.1 使用单引号

普通字符串字面量用单引号（`'`）括起，不用双引号（`"`）。

> 提示：如果字符串中包含单引号，可以考虑用模板字符串，省去对引号的转义。

普通字符串字面量不得跨行。

<a id="features-strings-template-strings"></a>

#### 5.6.2 模板字面量

优先使用模板字面量（以 `` ` `` 为定界符），避免复杂的字符串拼接，尤其是涉及多个字符串字面量时。模板字面量可以跨行。

模板字面量跨行时，无须遵循外围块的缩进。如果增加的空白无关紧要，也可以遵循该缩进。

示例：

<div class='goodcode'></div>

```js
function arithmetic(a, b) {
  return `Here is a table of arithmetic operations:
${a} + ${b} = ${a + b}
${a} - ${b} = ${a - b}
${a} * ${b} = ${a * b}
${a} / ${b} = ${a / b}`;
}
```

<a id="features-strings-no-line-continuations"></a>

#### 5.6.3 禁止续行符

普通字符串字面量和模板字符串字面量中都不要使用*续行符*（即在字符串字面量内用反斜杠结束一行）。虽然 ES5 允许这种写法，但如果反斜杠后有行尾空白，就可能导致棘手的错误，读者也不容易察觉。

禁止：

<div class='badcode'></div>

```js
const longString = 'This is a very long string that far exceeds the 80 \
    column limit. It unfortunately contains long stretches of spaces due \
    to how the continued lines are indented.';
```

应改写为

<div class='goodcode'></div>

```js
const longString = 'This is a very long string that far exceeds the 80 ' +
    'column limit. It does not contain long stretches of spaces since ' +
    'the concatenated strings are cleaner.';
```

模板字面量同样如此。

<div class='goodcode'></div>

```js
const longString = `Hello ${name}, this is a very long string that far ` +
    `exceeds the 80 column limit, so it is split into concatenated ` +
    `template literals.`;
```

<a id="features-number-literals"></a>

### 5.7 数字字面量

数字可以用十进制、十六进制、八进制或二进制表示。十六进制、八进制和二进制必须分别使用小写前缀 `0x`、`0o`、`0b`。除非后面紧跟 `x`、`o` 或 `b`，否则绝不要加前导零。

<a id="features-control-structures"></a>

### 5.8 控制结构

<a id="features-for-loops"></a>

#### 5.8.1 for 循环

自 ES6 起，JavaScript 有三种不同的 `for` 循环。三种都可以使用，但应尽可能优先使用 `for`-`of` 循环。

`for`-`in` 循环只能用于字典式对象（见 [5.3.3 不要混用带引号和不带引号的键](#features-objects-mixing-keys)），不应用于遍历数组。在 `for`-`in` 循环中应使用 `Object.prototype.hasOwnProperty` 排除不需要的原型属性。尽可能优先使用 `for`-`of` 和 `Object.keys`，少用 `for`-`in`。

<a id="features-exceptions"></a>

#### 5.8.2 异常

异常是语言的重要组成部分，出现异常情况时就应使用。始终抛出 `Error` 或 `Error` 的子类实例，切勿抛出字符串字面量或其他对象。构造 `Error` 时始终使用 `new`。

这一规则也适用于 `Promise` 的拒绝值，因为在异步函数中 `Promise.reject(obj)` 等价于 `throw obj;`。

自定义异常是函数传递额外错误信息的好办法。凡是原生 `Error` 类型不足以满足需要时，都应定义并使用自定义异常。

优先抛出异常，少用临时设计的错误处理方式（如传递错误容器的引用类型，或返回带有错误属性的对象）。

<a id="features-empty-catch-blocks"></a>

##### 5.8.2.1 空 catch 块

捕获异常后什么也不做，极少是正确的处理方式。如果确实适合在 catch 块中不做任何处理，要用注释说明理由。

<div class='goodcode'></div>

```js
try {
  return handleNumericResponse(response);
} catch (ok) {
  // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```

禁止：

<div class='badcode'></div>

```js
  try {
    shouldFail();
    fail('expected an error');
  } catch (expected) {
  }
```

> 提示：与某些其他语言不同，上述模式在这里根本行不通，因为它会捕获 `fail` 抛出的错误。请改用 `assertThrows()`。

<a id="features-switch-statements"></a>

#### 5.8.3 switch 语句

术语说明：switch 块的花括号内有一个或多个语句组。每组由一个或多个 switch 标签（`case
FOO:` 或 `default:`）及其后的一条或多条语句构成。

<a id="features-switch-fall-through"></a>

##### 5.8.3.1 用注释说明贯穿执行

在 switch 块中，每个语句组要么直接结束执行（使用 `break` 或 `return`，或用 `throw` 抛出异常），要么用注释说明执行将会或可能继续进入下一组。只要能表达贯穿执行的含义即可（通常写 `// fall through`）。switch 块的最后一组无须这条特殊注释。

示例：

<div class='goodcode'></div>

```js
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

<a id="features-switch-default-case"></a>

##### 5.8.3.2 包含 `default` 分支

每个 switch 语句都包含一个 `default` 语句组，即使其中没有代码。`default` 语句组必须放在最后。

<a id="features-this"></a>

### 5.9 this

只在以下位置使用 `this`：类构造函数和方法、在类构造函数和方法中定义的箭头函数，以及直接外围函数的 JSDoc 显式声明了 `@this` 的函数。

切勿用 `this` 指代全局对象、`eval` 的上下文、事件目标，或本无必要却通过 `call()` 或 `apply()` 调用的函数。

<a id="features-equality-checks"></a>

### 5.10 相等性检查

除下述情况外，使用严格相等运算符（`===`/`!==`）。

<a id="features-equality-checks-exceptions"></a>

#### 5.10.1 需要隐式类型转换的例外情况

同时匹配 `null` 和 `undefined` 值：

<div class='goodcode'></div>

```js
if (someObjectOrPrimitive == null) {
  // Checking for null catches both null and undefined for objects and
  // primitives, but does not catch other falsy values like 0 or the empty
  // string.
}
```

<a id="disallowed-features"></a>

### 5.11 禁用特性

<a id="disallowed-features-with"></a>

#### 5.11.1 with

不要使用 `with` 关键字。它会使代码更难理解，而且从 ES5 开始，严格模式已禁止使用它。

<a id="disallowed-features-dynamic-code-evaluation"></a>

#### 5.11.2 动态执行代码

不要使用 `eval` 或 `Function(...string)` 构造函数（代码加载器除外）。这些特性存在潜在风险，在设置了[内容安全策略（CSP）](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)的环境中根本无法工作。

<a id="disallowed-features-automatic-semicolon-insertion"></a>

#### 5.11.3 自动分号插入

始终用分号结束语句（前文提到的函数声明和类声明除外）。

<a id="disallowed-features-non-standard-features"></a>

#### 5.11.4 非标准特性

不要使用非标准特性。包括已移除的旧特性（如 `WeakMap.clear`）、尚未标准化的新特性（如当前 TC39 工作草案、任意阶段的提案或已提出但尚未完成的 Web 标准），以及仅部分浏览器实现的专有特性。只使用当前 ECMA-262 或 WHATWG 标准定义的特性。（当然，针对特定 API 编写的项目，如 Chrome 扩展或 Node.js 项目，可以使用这些 API。）禁止使用非标准的语言“扩展”（如某些外部转译器提供的扩展）。

<a id="disallowed-features-wrapper-objects"></a>

#### 5.11.5 原始类型的包装对象

切勿对原始类型的对象包装器（`Boolean`、`Number`、`String`、`Symbol`）使用 `new`，也不要将其写入类型注解。

禁止：

<div class='badcode'></div>

```js
const /** Boolean */ x = new Boolean(false);
if (x) alert(typeof x);  // alerts 'object' - WAT?
```

可以将包装器作为函数调用，以强制转换类型（优先于使用 `+` 或拼接空字符串）或创建符号。

示例：

<div class='goodcode'></div>

```js
const /** boolean */ x = Boolean(0);
if (!x) alert(typeof x);  // alerts 'boolean', as expected
```

<a id="disallowed-features-modifying-builtin-objects"></a>

#### 5.11.6 修改内置对象

切勿通过给构造函数或原型添加方法来修改内置类型。避免依赖这样做的库。注意，JSCompiler 运行时库会尽可能提供符合标准的兼容实现，除此之外，任何代码都不得修改内置对象。

除非绝对必要（例如第三方 API 要求），否则不要向全局对象添加符号。

<a id="disallowed-features-omitting-parents-with-new"></a>

#### 5.11.7 调用构造函数时省略 `()`

在 `new` 语句中调用构造函数时，绝不能省略圆括号 `()`。

禁止：

<div class='badcode'></div>

```js
new Foo;
```

请改用：

<div class='goodcode'></div>

```js
new Foo();
```

省略圆括号可能导致难以察觉的错误。下面两行并不等价。

<div class='goodcode'></div>

```js
new Foo().Bar();
new Foo.Bar();
```

<a id="naming"></a>

## 6 命名

<a id="naming-rules-common-to-all-identifiers"></a>

### 6.1 所有标识符的通用规则

标识符只能使用 ASCII 字母和数字，下文提及的少数情况可以使用下划线，极少数情况（如 Angular 等框架要求时）可以使用美元符号。

在合理范围内，名称应尽量具有描述性。不必为节省横向空间费心，让初读代码的人能立即理解代码更为重要。不要使用含义模糊或项目外读者不熟悉的缩写，也不要通过删掉单词中间的字母来缩写。

<div class='goodcode'></div>

```js
errorCount          // No abbreviation.
dnsConnectionIndex  // Most people know what "DNS" stands for.
referrerUrl         // Ditto for "URL".
customerId          // "Id" is both ubiquitous and unlikely to be misunderstood.
```

禁止：

<div class='badcode'></div>

```js
n                   // Meaningless.
nErr                // Ambiguous abbreviation.
nCompConns          // Ambiguous abbreviation.
wgcConnections      // Only your group knows what this stands for.
pcReader            // Lots of things can be abbreviated "pc".
cstmrId             // Deletes internal letters.
kSecondsPerDay      // Do not use Hungarian notation.
```

**例外**：作用域不超过 10 行的变量，包括*不*属于导出 API 的参数，*可以*使用短名称（如单个字母）。

<a id="naming-rules-by-identifier-type"></a>

### 6.2 按标识符类型划分的规则

<a id="naming-package-names"></a>

#### 6.2.1 包名

包名一律使用 `lowerCamelCase`。例如使用 `my.exampleCode.deepSpace`，不用 `my.examplecode.deepspace` 或 `my.example_code.deep_space`。

**例外**：包名可以遵循 TypeScript 基于路径的模式。通常全部小写，并保留文件名中的下划线。

<a id="naming-class-names"></a>

#### 6.2.2 类名

类、接口、记录和 typedef 的名称采用 `UpperCamelCase`。未导出的类只是局部符号，不标为 `@private`。

类型名通常为名词或名词短语，例如 `Request`、`ImmutableView` 或 `VisibilityMode`。此外，接口名有时也可以是形容词或形容词短语（如 `Readable`）。

<a id="naming-method-names"></a>

#### 6.2.3 方法名

方法名采用 `lowerCamelCase`。`@private` 方法的名称可以以下划线结尾。

方法名通常为动词或动词短语，例如 `sendMessage` 或 `stop_`。属性从不强制要求提供 getter 和 setter 方法。如果提供，getter 应命名为 `getFoo`（布尔值也可以用 `isFoo` 或 `hasFoo`），setter 应命名为 `setFoo(value)`。

JsUnit 测试方法名中也可以使用下划线来分隔名称的逻辑组成部分。典型模式是 `test<MethodUnderTest>_<state>_<expectedOutcome>`，例如 `testPop_emptyStack_throws`。测试方法的命名并没有唯一正确的方式。

<a id="naming-enum-names"></a>

#### 6.2.4 枚举名

与类名相似，枚举名采用 `UpperCamelCase`，通常应为单数名词。枚举中的各项采用 `CONSTANT_CASE` 命名。

<a id="naming-constant-names"></a>

#### 6.2.5 常量名

常量名采用 `CONSTANT_CASE`，即字母全部大写，单词之间用下划线分隔。常量名没有理由以下划线结尾，因为私有静态属性可以用模块内部的局部量（隐式私有）替代。

<a id="naming-definition-of-constant"></a>

##### 6.2.5.1 “常量”的定义

每个常量都是 `@const` 静态属性或模块内部的 `const` 声明，但并非所有 `@const` 静态属性和模块内部的 `const` 都是常量。在选用常量命名风格前，先考虑该字段是否真能算作*深度不可变*的常量。例如，只要实例的任何可观察状态可以改变，它就几乎肯定不算常量。仅仅打算永不修改对象通常还不够。

示例：

<div class='goodcode'></div>

```js
// Constants
const NUMBER = 5;
/** @const */ exports.NAMES = goog.debug.freeze(['Ed', 'Ann']);
/** @enum */ exports.SomeEnum = { ENUM_CONSTANT: 'value' };

// Not constants
let letVariable = 'non-const';

class MyClass {
  constructor() { /** @const {string} */ this.nonStatic = 'non-static'; }
};
/** @type {string} */
MyClass.staticButMutable = 'not @const, can be reassigned';

const /** Set<string> */ mutableCollection = new Set();

const /** MyImmutableContainer<SomeMutableType> */ stillMutable =
    new MyImmutableContainer(mutableInner);

const {Foo} = goog.require('my.foo');  // mirrors imported name

const logger = log.getLogger('loggers.are.not.immutable');
```

常量名通常为名词或名词短语。

<a id="naming-local-aliases"></a>

##### 6.2.5.2 局部别名

凡是局部别名比完全限定名更易读的情况，都应使用局部别名。遵循与 `goog.require` 相同的规则（[3.6 `goog.require` 和 `goog.requireType` 语句](#file-goog-require)），保留原名的最后一部分。函数内也可以使用别名。别名必须使用 `const`。

示例：

<div class='goodcode'></div>

```js
const staticHelper = importedNamespace.staticHelper;
const CONSTANT_NAME = ImportedClass.CONSTANT_NAME;
const {assert, assertInstanceof} = asserts;
```

<a id="naming-non-constant-field-names"></a>

#### 6.2.6 非常量字段名

非常量字段名（无论是否为静态字段）采用 `lowerCamelCase`，私有字段名可以以下划线结尾。

这类名称通常为名词或名词短语，例如 `computedValues` 或 `index_`。

<a id="naming-parameter-names"></a>

#### 6.2.7 参数名

参数名采用 `lowerCamelCase`。注意，即使参数接收的是构造函数也同样适用。

公开方法不应使用单字符参数名。

**例外**：第三方框架有要求时，参数名可以以 `$` 开头。此例外不适用于其他任何标识符（如局部变量或属性）。

<a id="naming-local-variable-names"></a>

#### 6.2.8 局部变量名

除上述模块内部（顶层）常量外，局部变量名采用 `lowerCamelCase`。函数作用域内的常量仍采用 `lowerCamelCase`。注意，即使变量保存的是构造函数，也使用 `lowerCamelCase`。

<a id="naming-template-parameter-names"></a>

#### 6.2.9 模板参数名

模板参数名应当简短，由单个单词或字母组成，且必须全部大写，如 `TYPE` 或 `THIS`。

<div class='goodcode'></div>

```js
/** @template T */
/** @template KEY, VALUE */
```

<div class='badcode'></div>

```js
/** @template ElementType */
/** @template KEY_TYPE */
```

<a id="naming-module-local-names"></a>

#### 6.2.10 模块内部名称

模块内部未导出的名称隐式私有，不标为 `@private`。这适用于类、函数、变量、常量、枚举和其他模块内部标识符。

<a id="naming-camel-case-defined"></a>

### 6.3 驼峰命名法的定义

有时，将英语短语转换成驼峰形式有多种合理的方式，例如短语包含首字母缩略词或“IPv6”“iOS”等特殊构造时。为了使结果更可预测，Google 风格规定了以下几乎能唯一确定结果的方案。

从名称的自然语言形式开始。

1.  将短语转成纯 ASCII，并去掉所有撇号。例如，“Müller's algorithm”可以转成“Muellers algorithm”。
2.  按空格和剩余标点（通常是连字符）将结果拆成单词。
    1.  建议：如果某个词在日常用法中已惯用驼峰形式，就将它分解成各个组成部分（如将“AdWords”拆成“ad words”）。注意，“iOS”之类的词本身并非真正的驼峰形式，它不遵循任何约定，因此这条建议不适用。
3.  现在将所有字母（包括首字母缩略词）转成小写，再按以下方式仅将单词首字母改为大写。
    1.  每个单词的首字母大写，得到 `UpperCamelCase`；或
    2.  除第一个单词以外，其余单词的首字母大写，得到 `lowerCamelCase`。
4.  最后，将所有单词连接为一个标识符。

注意，原单词的大小写几乎完全忽略。

`lowerCamelCase` 示例：

原始短语                | 正确                | 错误
:---------------------: | :-----------------: | :-----------------:
"XML HTTP request"      | `xmlHttpRequest`    | `XMLHTTPRequest`
"new customer ID"       | `newCustomerId`     | `newCustomerID`
"inner stopwatch"       | `innerStopwatch`    | `innerStopWatch`
"supports IPv6 on iOS?" | `supportsIpv6OnIos` | `supportsIPv6OnIOS`
"YouTube importer"      | `youTubeImporter`   | `youtubeImporter`*

*可以接受，但不推荐。

将每个正确的 `lowerCamelCase` 示例的首字母大写，即可得到 `UpperCamelCase` 的示例。

注意：英语中有些词是否加连字符并无定论。例如，“nonempty”和“non-empty”都正确，所以方法名 `checkNonempty` 和 `checkNonEmpty` 也都正确。

<a id="jsdoc"></a>

## 7 JSDoc

所有类、字段和方法都使用 [JSDoc](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler)。

<a id="jsdoc-general-form"></a>

### 7.1 通用形式

JSDoc 块的基本格式如下例所示。

<div class='goodcode'></div>

```js
/**
 * Multiple lines of JSDoc text are written here,
 * wrapped normally.
 * @param {number} arg A number to do something to.
 */
function doSomething(arg) { … }
```

也可以采用以下单行形式。

<div class='goodcode'></div>

```js
/** @const @private {!Foo} A short bit of JSDoc. */
this.foo_ = foo;
```

如果单行注释超长而折成多行，就必须使用多行风格，`/**` 和 `*/` 各自独占一行。

许多工具会从 JSDoc 注释中提取元数据，进行代码验证和优化。因此这些注释的格式**必须**正确。

<a id="jsdoc-markdown"></a>

### 7.2 Markdown

JSDoc 使用 Markdown 编写，必要时也可包含 HTML。

注意，自动提取 JSDoc 的工具（如 [JsDossier](https://github.com/jleyba/js-dossier)）往往会忽略纯文本格式。因此，如果这样写：

<div class='badcode'></div>

```js
/**
 * Computes weight based on three factors:
 *   items sent
 *   items received
 *   last timestamp
 */
```

结果会是这样：

```
Computes weight based on three factors: items sent items received last timestamp
```

请改写成 Markdown 列表：

<div class='goodcode'></div>

```js
/**
 * Computes weight based on three factors:
 *
 *  - items sent
 *  - items received
 *  - last timestamp
 */
```

<a id="jsdoc-tags"></a>

### 7.3 JSDoc 标签

Google 风格允许使用一部分 JSDoc 标签。完整列表见 [9.1 JSDoc 标签参考](#appendices-jsdoc-tag-reference)。大多数标签必须独占一行，且位于行首。

禁止：

<div class='badcode'></div>

```js
/**
 * The "param" tag must occupy its own line and may not be combined.
 * @param {number} left @param {number} right
 */
function add(left, right) { ... }
```

无须额外数据的简单标签（如 `@private`、`@const`、`@final`、`@export`）可以合并在同一行，适当时还可以加上可选的类型。

<div class='goodcode'></div>

```js
/**
 * Place more complex annotations (like "implements" and "template")
 * on their own lines. Multiple simple tags (like "export" and "final")
 * may be combined in one line.
 * @export @final
 * @implements {Iterable<TYPE>}
 * @template TYPE
 */
class MyClass {
  /**
   * @param {!ObjType} obj Some object.
   * @param {number=} num An optional number.
   */
  constructor(obj, num = 42) {
    /** @private @const {!Array<!ObjType|number>} */
    this.data_ = [obj, num];
  }
}
```

何时合并标签以及按什么顺序排列都没有硬性规定，但要保持一致。

有关在 JavaScript 中标注类型的一般信息，参见[为 Closure Compiler 标注 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 和 [Closure 类型系统中的类型](https://github.com/google/closure-compiler/wiki/Types-in-the-Closure-Type-System)。

<a id="jsdoc-line-wrapping"></a>

### 7.4 折行

块标签折行后，续行缩进 4 个空格。折行后的描述文字可以与前几行的描述对齐，但不推荐这种水平对齐方式。

<div class='goodcode'></div>

```js
/**
 * Illustrates line wrapping for long param/return descriptions.
 * @param {string} foo This is a param with a description too long to fit in
 *     one line.
 * @return {number} This returns something that has a description too long to
 *     fit in one line.
 */
exports.method = function(foo) {
  return 5;
};
```

`@desc` 或 `@fileoverview` 的描述折行时不要缩进。

<a id="jsdoc-top-file-level-comments"></a>

### 7.5 顶部注释和文件级注释

文件顶部可以写文件概述。版权声明、作者信息和默认[可见性级别](#jsdoc-visibility-annotations)均可选。如果文件内容不止一个类定义，通常建议提供文件概述。顶部注释旨在让不熟悉代码的读者了解文件内容，可以介绍文件内容以及依赖关系或兼容性信息。续行不缩进。

示例：

<div class='goodcode'></div>

```js
/**
 * @fileoverview Description of file, its uses and information
 * about its dependencies.
 * @package
 */
```

<a id="jsdoc-class-comments"></a>

### 7.6 类注释

类、接口和记录必须有说明文字，并注明模板参数、实现的接口、可见性或其他适用的标签。类说明应提供充分信息，让读者了解何时、如何使用该类，以及正确使用该类所需的其他注意事项。构造函数的文字说明可以省略。定义类时，除非继承泛型类，否则不将 `@constructor` 和 `@extends` 注解与 `class` 关键字一起使用。定义 `@interface` 或 `@record` 时，定义子类使用 `@extends` 注解，绝不使用 `extends` 关键字。

<div class='goodcode'></div>

```js
/**
 * A fancier event target that does cool things.
 * @implements {Iterable<string>}
 */
class MyFancyTarget extends EventTarget {
  /**
   * @param {string} arg1 An argument that makes this more interesting.
   * @param {!Array<number>} arg2 List of numbers to be processed.
   */
  constructor(arg1, arg2) {
    // ...
  }
};

/**
 * Records are also helpful.
 * @extends {Iterator<TYPE>}
 * @record
 * @template TYPE
 */
class Listable {
  /** @return {TYPE} The next item in line to be returned. */
  next() {}
}
```

<a id="jsdoc-enum-and-typedef-comments"></a>

### 7.7 枚举与 typedef 注释

所有枚举和 typedef 都必须在上一行用适当的 JSDoc 标签（`@typedef` 或 `@enum`）说明。公开的枚举和 typedef 还必须有描述。每个枚举项也可以在上一行用 JSDoc 注释说明。

<div class='goodcode'></div>

```js
/**
 * A useful type union, which is reused often.
 * @typedef {!FruitType|!FruitTypeEnum}
 */
let CoolUnionType;

/**
 * Types of fruits.
 * @enum {string}
 */
const FruitTypeEnum = {
  /** This kind is very sour. */
  SOUR: 'sour',
  /** The less-sour kind. */
  SWEET: 'sweet',
};
```

typedef 适合定义简短的记录类型，也适合为联合类型、复杂函数或泛型类型定义别名。字段很多的记录类型应避免使用 typedef，因为无法单独记录各个字段，也不能使用模板或递归引用。大型记录类型优先使用 `@record`。

<a id="jsdoc-method-and-function-comments"></a>

### 7.8 方法和函数注释

方法和具名函数必须记录参数和返回值类型，即使 `@override` 的签名完全相同也不例外。必要时应记录 `this` 的类型。如果函数没有任何非空的 `return` 语句，可以省略返回值类型。

如果从方法的其他 JSDoc 内容或签名就能看出方法、参数和返回值的含义，可以省略其描述（但不能省略类型）。

方法描述以说明方法功能的动词短语开头。该短语用第三人称陈述，仿佛前面省略了“This method ...”，不要使用祈使句。

如果方法重写了父类的方法，必须加上 `@override` 注解。重写的方法必须显式写出所有 `@param` 和 `@return` 注解，即使没有细化父类方法中的任何类型。这样做是为了与 TypeScript 保持一致。

<div class='goodcode'></div>

```js
/** A class that does something. */
class SomeClass extends SomeBaseClass {
  /**
   * Operates on an instance of MyClass and returns something.
   * @param {!MyClass} obj An object that for some reason needs detailed
   *     explanation that spans multiple lines.
   * @param {!OtherClass} obviousOtherClass
   * @return {boolean} Whether something occurred.
   */
  someMethod(obj, obviousOtherClass) { ... }

  /**
   * @param {string} param
   * @return {string}
   * @override
   */
  overriddenMethod(param) { ... }
}

/**
 * Demonstrates how top-level functions follow the same rules.  This one
 * makes an array.
 * @param {TYPE} arg
 * @return {!Array<TYPE>}
 * @template TYPE
 */
function makeArray(arg) { ... }
```

如果只需记录函数的参数和返回值类型，可以在函数签名中使用行内 JSDoc。行内 JSDoc 直接指定返回值和参数类型，不带标签。

<div class='goodcode'></div>

```js
function /** string */ foo(/** number */ arg) {...}
```

如果需要描述或标签，在方法上方用一条 JSDoc 注释统一说明。例如，有返回值的方法需要 `@return` 标签。

<div class='goodcode'></div>

```js
class MyClass {
  /**
   * @param {number} arg
   * @return {string}
   */
  bar(arg) {...}
}
```

<div class='badcode'></div>

```js
// Illegal inline JSDocs.

class MyClass {
  /** @return {string} */ foo() {...}
}

/** No function description allowed inline here. */ function bar() {...}

function /** Function description is also illegal here. */ baz() {...}
```

匿名函数通常可以省略注解。如果自动类型推断不够准确，或显式标注能改善可读性，可按以下方式标注参数和返回值类型。

<div class='goodcode'></div>

```js
promise.then(
    /** @return {string} */
    (/** !Array<string> */ items) => {
      doSomethingWith(items);
      return items[0];
    });
```

函数类型表达式见 [7.10.4 函数类型表达式](#jsdoc-function-types)。

<a id="jsdoc-property-comments"></a>

### 7.9 属性注释

属性类型必须记录。对于私有属性，如果名称和类型提供的信息已足以理解代码，可以省略描述。

公开导出的常量与属性采用相同的注释方式。

<div class='goodcode'></div>

```js
/** My class. */
class MyClass {
  /** @param {string=} someString */
  constructor(someString = 'default string') {
    /** @private @const {string} */
    this.someString_ = someString;

    /** @private @const {!OtherType} */
    this.someOtherThing_ = functionThatReturnsAThing();

    /**
     * Maximum number of things per pane.
     * @type {number}
     */
    this.someProperty = 4;
  }
}

/**
 * The number of times we'll try before giving up.
 * @const {number}
 */
MyClass.RETRY_COUNT = 33;
```

<a id="jsdoc-type-annotations"></a>

### 7.10 类型注解

`@param`、`@return`、`@this` 和 `@type` 标签带有类型注解。`@const`、`@export` 和所有可见性标签也可以选择带上类型注解。附在 JSDoc 标签上的类型注解必须始终用花括号括起。

<a id="jsdoc-nullability"></a>

#### 7.10.1 可空性

类型系统分别用修饰符 `!` 和 `?` 表示不可空和可空。这些修饰符必须写在类型之前。

不同类型对可空性修饰符的要求不同，大致分为两类。

1.  原始类型（`string`、`number`、`boolean`、`symbol`、`undefined`、`null`）和字面量（`{function(...): ...}` 和 `{{foo:
    string...}}`）的类型注解默认始终不可空。用 `?` 修饰符表示可空，省略多余的 `!`。
2.  引用类型（通常为所有采用 `UpperCamelCase` 的类型，包括 `some.namespace.ReferenceType`）指向在其他地方定义的类、枚举、记录或 typedef。仅凭名称无法判断这些类型是否可空。对这些类型，始终显式使用 `?` 或 `!` 修饰符，以免在使用处产生歧义。

错误：

<div class='badcode'></div>

```js
const /** MyObject */ myObject = null; // Non-primitive types must be annotated.
const /** !number */ someNum = 5; // Primitives are non-nullable by default.
const /** number? */ someNullableNum = null; // ? should precede the type.
const /** !{foo: string, bar: number} */ record = ...; // Already non-nullable.
const /** MyTypeDef */ def = ...; // Not sure if MyTypeDef is nullable.

// Not sure if object (nullable), enum (non-nullable, unless otherwise
// specified), or typedef (depends on definition).
const /** SomeCamelCaseName */ n = ...;
```

正确：

<div class='goodcode'></div>

```js
const /** ?MyObject */ myObject = null;
const /** number */ someNum = 5;
const /** ?number */ someNullableNum = null;
const /** {foo: string, bar: number} */ record = ...;
const /** !MyTypeDef */ def = ...;
const /** ?SomeCamelCaseName */ n = ...;
```

<a id="jsdoc-type-casts"></a>

#### 7.10.2 类型转换

当编译器无法准确推断表达式的类型，且 [goog.asserts](https://google.github.io/closure-library/api/goog.asserts.html) 中的断言函数也无法解决时，可以添加类型注解注释，并用圆括号括起表达式来收窄类型。注意，圆括号不可省略。

<div class='goodcode'></div>

```js
/** @type {number} */ (x)
```

<a id="jsdoc-template-parameter-types"></a>

#### 7.10.3 模板参数类型

始终指定模板参数。这样编译器可以更好地工作，读者也更容易理解代码的作用。

错误：

<div class='badcode'></div>

```js
const /** !Object */ users = {};
const /** !Array */ books = [];
const /** !Promise */ response = ...;
```

正确：

<div class='goodcode'></div>

```js
const /** !Object<string, !User> */ users = {};
const /** !Array<string> */ books = [];
const /** !Promise<!Response> */ response = ...;

const /** !Promise<undefined> */ thisPromiseReturnsNothingButParameterIsStillUseful = ...;
const /** !Object<string, *> */ mapOfEverything = {};
```

以下情况不应使用模板参数。

*   `Object` 用于表示类型层次结构，而非类似映射的结构。

<a id="jsdoc-function-types"></a>

#### 7.10.4 函数类型表达式

**术语说明**：*函数类型表达式*指包含 `function` 关键字的函数类型注解（参见以下示例）。

在给出函数定义的地方，不要使用函数类型表达式。使用 `@param` 和 `@return` 或行内注解指定参数和返回值类型（见 [7.8 方法和函数注释](#jsdoc-method-and-function-comments)）。这也适用于匿名函数以及定义后赋给 const 的函数（此时函数的 JSDoc 位于整个赋值表达式上方）。

例如，`@typedef`、`@param` 或 `@return` 内部需要使用函数类型表达式。对于函数类型的变量或属性，如果没有立即用函数定义进行初始化，也要使用函数类型表达式。

<div class='goodcode'></div>

```js
  /** @private {function(string): string} */
  this.idGenerator_ = googFunctions.identity;
```

使用函数类型表达式时，始终显式指定返回值类型。否则，默认返回值类型是“未知”（`?`），这会导致奇怪且出乎意料的行为，极少符合实际需要。

错误：存在类型错误，却没有警告。

<div class='badcode'></div>

```js
/** @param {function()} generateNumber */
function foo(generateNumber) {
  const /** number */ x = generateNumber();  // No compile-time type error here.
}

foo(() => 'clearly not a number');
```

正确：

<div class='goodcode'></div>

```js
/**
 * @param {function(): *} inputFunction1 Can return any type.
 * @param {function(): undefined} inputFunction2 Definitely doesn't return
 *      anything.
 * NOTE: the return type of `foo` itself is safely implied to be {undefined}.
 */
function foo(inputFunction1, inputFunction2) {...}
```

<a id="jsdoc-whitespace"></a>

#### 7.10.5 空白

类型注解中，每个逗号或冒号后必须有一个空格或换行。可以为提高可读性或避免超出列数限制而增加换行。换行位置和缩进应遵循适用的规则（如 [4.5 折行](#formatting-line-wrapping) 和 [4.2 块缩进增加 2 个空格](#formatting-block-indentation)）。类型注解中不允许有其他空白。

正确：

<div class='goodcode'></div>

<!-- {% raw %} -->

```js
/** @type {function(string): number} */

/** @type {{foo: number, bar: number}} */

/** @type {number|string} */

/** @type {!Object<string, string>} */

/** @type {function(this: Object<string, string>, number): string} */

/**
 * @type {function(
 *     !SuperDuperReallyReallyLongTypedefThatForcesTheLineBreak,
 *     !OtherVeryLongTypedef): string}
 */

/**
 * @type {!SuperDuperReallyReallyLongTypedefThatForcesTheLineBreak|
 *     !OtherVeryLongTypedef}
 */
```

<!-- {% endraw %} -->

错误：

<div class='badcode'></div>

<!-- {% raw %} -->

```js
// Only put a space after the colon
/** @type {function(string) : number} */

// Put spaces after colons and commas
/** @type {{foo:number,bar:number}} */

// No space in union types
/** @type {number | string} */
```

<!-- {% endraw %} -->

<a id="jsdoc-visibility-annotations"></a>

### 7.11 可见性注解

可以在 `@fileoverview` 块中或任何导出的符号或属性上指定可见性注解（`@private`、`@package`、`@protected`）。不要为局部变量指定可见性，无论它位于函数内部还是模块顶层。`@private` 名称可以以下划线结尾。

<a id="policies"></a>

## 8 执行原则

<a id="policies-be-consistent"></a>

### 8.1 Google 风格未明确规定的问题应保持一致

对于本规范未明确裁定的风格问题，优先遵循同一文件中其他代码已有的做法。如果仍无法决定，可以考虑仿照同一包中的其他文件。

<a id="policies-compiler-warnings"></a>

### 8.2 编译器警告

<a id="policies-use-a-standard-warning-set"></a>

#### 8.2.1 使用标准警告集

项目应尽可能使用 `--warning_level=VERBOSE`。

<a id="policies-how-to-handle-a-warning"></a>

#### 8.2.2 如何处理警告

采取任何行动前，先确保自己准确理解了警告的含义。如果不确定警告为何出现，请寻求帮助。

理解警告后，依次尝试以下解决方案。

1.  **首先，修复或绕开问题。** 尽力解决警告所指的实际问题，或另寻途径完成任务，彻底避开这种情况。
2.  **否则，判断是否为误报。** 如果确信警告无效，代码确实安全、正确，请添加足以说服读者的注释，并使用 `@suppress` 注解。
3.  **再不行，就留下 TODO 注释。** 这是**最后的手段**。若采用这一做法，**不要抑制警告。** 在能够妥善处理之前，警告应始终可见。

<a id="policies-suppress-a-warning-at-the-narrowest-reasonable-scope"></a>

#### 8.2.3 在合理的最小范围内抑制警告

抑制警告的范围应尽可能小且合理，通常只涉及单个局部变量或很短的方法。常常会仅为此目的而提取变量或方法。

示例

<div class='goodcode'></div>

```js
/** @suppress {uselessCode} Unrecognized 'use asm' declaration */
function fn() {
  'use asm';
  return 0;
}
```

即使在一个类中需要多次抑制警告，也好过让整个类看不到这类警告。

<a id="policies-deprecation"></a>

### 8.3 弃用

用 `@deprecated` 注解标记已弃用的方法、类或接口。弃用注释必须给出简单明确的说明，指导使用者修改调用处。

<a id="policies-code-not-in-google-style"></a>

### 8.4 不符合 Google 风格的代码

你偶尔会在代码库中遇到不符合 Google 风格的文件。它们可能来自收购的项目，也可能写于 Google 风格对某个问题作出规定之前，或因其他原因采用不同风格。

<a id="policies-reformatting-existing-code"></a>

#### 8.4.1 重新格式化现有代码

更新现有代码的风格时，遵循以下准则。

1.  无须修改所有现有代码来满足最新风格指南。重新格式化要在代码改动量和一致性之间权衡。风格规则不断演进，为始终合规而反复微调会造成不必要的改动。不过，如果要对某个文件作大幅修改，就应使该文件符合 Google 风格。
2.  注意不要让顺手做的风格修正模糊变更列表（CL）的重点。如果发现自己做了大量与 CL 核心目标关系不大的风格修改，请将这些修改拆分到单独的 CL 中。

<a id="policies-newly-added-code-use-google-style"></a>

#### 8.4.2 新增代码使用 Google 风格

全新文件采用 Google 风格，不受同一包中其他文件的风格影响。

向不符合 Google 风格的文件添加新代码时，建议先重新格式化现有代码，同时遵循 [8.4.1 重新格式化现有代码](#policies-reformatting-existing-code) 的建议。

如果没有重新格式化，新代码应尽可能与同一文件中的现有代码保持一致，但不得违反风格指南。

<a id="policies-local-style-rules"></a>

### 8.5 局部风格规则

团队和项目可以在本文之外增加风格规则，但必须接受代码清理变更可能不遵守这些额外规则，也不得以违反任何额外规则为由阻止此类清理。警惕过多且无实际用途的规则。风格指南无意为所有可能的场景规定风格，你也不应如此。

<a id="policies-generated-code-mostly-exempt"></a>

### 8.6 生成的代码大多可豁免

构建过程生成的源代码无须符合 Google 风格。不过，手写源代码会引用的任何生成标识符都必须遵循命名要求。作为特例，这类标识符可以包含下划线，有助于避免与手写标识符冲突。

<a id="appendices"></a>

## 9 附录

<a id="appendices-jsdoc-tag-reference"></a>

### 9.1 JSDoc 标签参考

JSDoc 在 JavaScript 中有多种用途。除生成文档外，它还用于控制工具的行为，其中最广为人知的是 Closure Compiler 类型注解。

<a id="appendices-type-annotations"></a>

#### 9.1.1 类型注解和其他 Closure Compiler 注解

有关 Closure Compiler 所用 JSDoc 的说明，参见[为 Closure Compiler 标注 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 和 [Closure 类型系统中的类型](https://github.com/google/closure-compiler/wiki/Types-in-the-Closure-Type-System)。

<a id="appendices-documentation-annotations"></a>

#### 9.1.2 文档注解

除[为 Closure Compiler 标注 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 中介绍的 JSDoc 外，以下标签也很常用，且得到各种文档生成工具（如 [JsDossier](https://github.com/jleyba/js-dossier)）的良好支持，仅用于编写文档。

##### 9.1.2.1 `@author` 或 `@owner` —— *不推荐。*

**不推荐。**

语法：`@author username@google.com (First Last)`

<div class='goodcode'></div>

```js
/**
 * @fileoverview Utilities for handling textareas.
 * @author kuth@google.com (Uthur Pendragon)
 */
```

记录文件作者或测试负责人，通常只用于 `@fileoverview` 注释。单元测试仪表板使用 `@owner` 标签确定谁负责测试结果。

##### 9.1.2.2 `@bug`

语法：`@bug bugnumber`

<div class='goodcode'></div>

```js
/** @bug 1234567 */
function testSomething() {
  // …
}

/**
 * @bug 1234568
 * @bug 1234569
 */
function testTwoBugs() {
  // …
}
```

说明给定的测试函数针对哪些缺陷进行回归测试。

如果涉及多个缺陷，每个缺陷应单独写一行 `@bug`，以便尽可能方便地搜索回归测试。

##### 9.1.2.3 `@code` —— *已弃用，请勿使用。*

**已弃用，请勿使用。请改用 Markdown 反引号。**

语法：`{@code ...}`

过去曾将 `` `BatchItem` `` 写成 `{@code BatchItem}`。

<div class='goodcode'></div>

```js
/** Processes pending `BatchItem` instances. */
function processBatchItems() {}
```

表明 JSDoc 描述中的某个词是代码，以便在生成的文档中正确排版。

##### 9.1.2.4 `@desc`

语法：`@desc Message description`

<div class='goodcode'></div>

```js
/** @desc Notifying a user that their account has been created. */
exports.MSG_ACCOUNT_CREATED = goog.getMsg(
    'Your account has been successfully created.');
```

##### 9.1.2.5 `@link`

语法：`{@link ...}`

此标签用于在生成的文档内创建交叉引用链接。

<div class='goodcode'></div>

```js
/** Processes pending {@link BatchItem} instances. */
function processBatchItems() {}
```

**历史说明：** @link 标签也曾用于在生成的文档中创建外部链接。外部链接一律改用 Markdown 链接语法。

<div class='goodcode'></div>

```js
/**
 * This class implements a useful subset of the
 * [native Event interface](https://dom.spec.whatwg.org/#event).
 */
class ApplicationEvent {}
```

##### 9.1.2.6 `@see`

语法：`@see Link`

<div class='goodcode'></div>

```js
/**
 * Adds a single item, recklessly.
 * @see #addSafely
 * @see goog.Collect
 * @see goog.RecklessAdder#add
 */
```

引用另一个类函数或方法，供查阅。

##### 9.1.2.7 `@supported`

语法：`@supported Description`

<div class='goodcode'></div>

```js
/**
 * @fileoverview Event Manager
 * Provides an abstracted interface to the browsers' event systems.
 * @supported IE10+, Chrome, Safari
 */
```

在文件概述中指明该文件支持哪些浏览器。

在第三方代码中还可能看到其他类型的 JSDoc 注解。[JSDoc Toolkit 标签参考](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference) 中列出了这些注解，但 Google 风格不认可它们。

<a id="appendices-framework-specific-annotations"></a>

#### 9.1.3 框架专用注解

以下注解仅适用于特定框架。

##### 9.1.3.1 Angular 1 的 `@ngInject`

##### 9.1.3.2 Polymer 的 `@polymerBehavior`

[https://github.com/google/closure-compiler/wiki/Polymer-Pass](https://github.com/google/closure-compiler/wiki/Polymer-Pass)

<a id="appendices-notes-about-standard-closure-compiler-annotations"></a>

#### 9.1.4 关于标准 Closure Compiler 注解的说明

以下标签过去属于标准标签，目前已弃用。

##### 9.1.4.1 `@expose` —— *已弃用，请勿使用。*

**已弃用，请勿使用。请改用 `@export`、`@nocollapse` 或同时使用二者。**

##### 9.1.4.2 `@inheritDoc` —— *已弃用，请勿使用。*

**已弃用，请勿使用。请改用 `@override`。**

<a id="appendices-commonly-misunderstood-style-rules"></a>

### 9.2 常被误解的风格规则

以下汇总了一些鲜为人知或常被误解的 Google JavaScript 风格规定。（以下陈述均为事实，并非“误解”清单。）

*   源文件不要求包含版权声明或 `@author` 署名。（也没有明确推荐这两者。）
*   类成员的排列顺序没有硬性规定（[5.4 类](#features-classes)）。
*   空块通常可以简写为 `{}`，详见（[4.1.3 空块可以简写](#formatting-empty-blocks)）。
*   折行的首要原则是优先在较高的语法层级断行（[4.5.1 折行位置](#formatting-where-to-break)）。
*   字符串字面量、注释和 JSDoc 中允许使用非 ASCII 字符。如果直接使用字符比等效的 Unicode 转义更易读，实际上还推荐这样做（[2.3.3 非 ASCII 字符](#non-ascii-characters)）。

<a id="appendices-style-related-tools"></a>

### 9.3 风格相关工具

以下工具从不同方面支持 Google 风格。

<a id="appendices-tools-closure-compiler"></a>

#### 9.3.1 Closure Compiler

此程序执行类型检查及其他检查、优化和其他转换（如将代码降级到 ECMAScript 5）。

<a id="appendices-clang-format"></a>

#### 9.3.2 `clang-format`

此程序将 JavaScript 源代码重新格式化为 Google 风格，还遵循一些并非必需但通常能提高可读性的排版惯例。`clang-format` 的输出符合风格指南。

不强制使用 `clang-format`。作者可以修改其输出，审查者也可以要求这样修改。有争议时按常规方式解决。不过，各子目录树可以自行选择在局部强制执行。

<a id="appendices-closure-compiler-linter"></a>

#### 9.3.3 Closure Compiler 代码检查工具

此程序检查多种常见错误和反模式。

<a id="appendices-conformance-framework"></a>

#### 9.3.4 合规检查框架

JS 合规检查框架是 Closure Compiler 的组成部分。它提供了一种简单的方法，让开发者可以在标准检查之外，为代码库指定一组额外检查。例如，合规检查可以禁止访问某个属性、调用某个函数或缺失类型信息（未知类型）。

这些规则常用于落实关键限制（例如限制定义可能破坏代码库的全局变量）和安全规范（例如规范 `eval` 的使用或对 `innerHTML` 的赋值）。也可以采用较宽松的规则来提高代码质量。

更多信息参见 [JS 合规检查框架](https://github.com/google/closure-compiler/wiki/JS-Conformance-Framework)的官方文档。

<a id="appendices-legacy-exceptions"></a>

### 9.4 旧平台的例外规则

<a id="appendices-legacy-exceptions-overview"></a>

#### 9.4.1 概述

本节说明代码作者无法使用现代 ECMAScript 语法时应遵循的例外和附加规则。在这种情况下，需要对推荐风格作如下例外处理。

*   允许使用 `var` 声明
*   允许使用 `arguments`
*   允许可选参数没有默认值

<a id="appendices-legacy-exceptions-var"></a>

#### 9.4.2 使用 `var`

<a id="appendices-legacy-exceptions-var-scope"></a>

##### 9.4.2.1 `var` 声明没有块级作用域

`var` 声明的作用域从最近的外围函数、脚本或模块的开头开始，可能导致意外行为，尤其是函数闭包引用循环中的 `var` 声明时。以下代码给出了示例。

<div class='badcode'></div>

```js
for (var i = 0; i < 3; ++i) {
  var iteration = i;
  setTimeout(function() { console.log(iteration); }, i*1000);
}

// logs 2, 2, 2 -- NOT 0, 1, 2
// because `iteration` is function-scoped, not local to the loop.
```

<a id="appendices-legacy-exceptions-var-declare"></a>

##### 9.4.2.2 尽量靠近首次使用的位置声明变量

尽管 `var` 声明的作用域从外围函数的开头开始，为了可读性，`var` 声明仍应尽量靠近首次使用的位置。不过，如果变量在块外被引用，就不要把它的 `var` 声明放在块内。例如：

<div class='goodcode'></div>

```js
function sillyFunction() {
  var count = 0;
  for (var x in y) {
    // "count" could be declared here, but don't do that.
    count++;
  }
  console.log(count + ' items in y');
}
```

<a id="appendices-legacy-exceptions-var-const"></a>

##### 9.4.2.3 用 @const 标注常量

对于在支持 `const` 关键字时本应使用该关键字的全局声明，改为在 `var` 声明上标注 `@const`（局部变量可选）。

<div class='goodcode'></div>

```js
/** @const */
var MAX_RETRIES = 3;
```

<a id="appendices-legacy-exceptions-function"></a>

#### 9.4.3 不要使用块级作用域的函数声明

**不要**这样写：

<div class='badcode'></div>

```js
if (x) {
  function foo() {}
}
```

虽然大多数在 ECMAScript 6 之前实现的 JavaScript 虚拟机都支持块内函数声明，但当时没有标准规定。不同实现彼此不一致，也与现行 ECMAScript 标准对块级作用域函数声明规定的行为不一致。ECMAScript 5 及更早的标准只允许在脚本或函数的根语句列表中声明函数，并在严格模式下明确禁止在块级作用域内声明函数。

为得到一致的行为，在块内定义函数时，改用函数表达式初始化 `var`。

<div class='goodcode'></div>

```js
if (x) {
  var foo = function() {};
}
```

<a id="appendices-legacy-exceptions-goog-provide"></a>

#### 9.4.4 使用 `goog.provide`/`goog.require` 管理依赖

<a id="appendices-legacy-exceptions-goog-provide-summary"></a>

##### 9.4.4.1 概要

**警告：`goog.provide` 依赖管理已弃用。** 所有新文件都应使用 [`goog.module`](#source-file-structure)，即使项目中的旧文件使用 `goog.provide` 也是如此。以下规则仅适用于已有的 `goog.provide` 文件。

*   先写所有 `goog.provide`，再写所有 `goog.require`。两组语句之间留一个空行。
*   按字母顺序排列条目（大写在前）。
*   `goog.provide` 和 `goog.require` 语句不要折行。必要时可以超过 80 列。
*   只提供顶层符号。

`goog.provide` 语句应集中放在最前面，随后是全部 `goog.require` 语句。两组语句之间应留一个空行。

与其他语言的导入语句类似，`goog.provide` 和 `goog.require` 语句应各写在一行内，即使超过每行 80 列的限制也是如此。

各行应按字母顺序排列，大写字母在前。

<div class='goodcode'></div>

```js
goog.provide('namespace.MyClass');
goog.provide('namespace.helperFoo');

goog.require('an.extremelyLongNamespace.thatSomeoneThought.wouldBeNice.andNowItIsLonger.Than80Columns');
goog.require('goog.dom');
goog.require('goog.dom.TagName');
goog.require('goog.dom.classes');
goog.require('goog.dominoes');
```

同一个类上定义的所有成员都应放在同一文件中。如果一个文件包含同一个类上定义的多个成员（如枚举、内部类等），就只应提供顶层类。

这样写：

<div class='goodcode'></div>

```js
goog.provide('namespace.MyClass');
```

不要这样写：

<div class='badcode'></div>

```js
goog.provide('namespace.MyClass');
goog.provide('namespace.MyClass.CONSTANT');
goog.provide('namespace.MyClass.Enum');
goog.provide('namespace.MyClass.InnerClass');
goog.provide('namespace.MyClass.TypeDef');
goog.provide('namespace.MyClass.staticMethod');
```

也可以提供命名空间上的成员。

<div class='goodcode'></div>

```js
goog.provide('foo.bar');
goog.provide('foo.bar.CONSTANT');
goog.provide('foo.bar.method');
```

<a id="appendices-legacy-exceptions-goog-scope"></a>

##### 9.4.4.2 使用 `goog.scope` 设置别名

**警告：`goog.scope` 已弃用。** 新文件不应使用 `goog.scope`，即使项目中已在使用 `goog.scope`。

在用 `goog.provide`/`goog.require` 管理依赖的代码中，可以用 `goog.scope` 缩短对命名空间内符号的引用。

每个文件只能添加一次 `goog.scope` 调用，并且始终放在全局作用域。

`goog.scope(function() {` 调用的开头之前必须恰好留一个空行，并且要放在所有 `goog.provide` 语句、`goog.require` 语句或顶层注释之后。调用必须在文件最后一行结束。在作用域的结束语句后追加 `// goog.scope`。注释与分号之间用两个空格分隔。

与 C++ 命名空间类似，`goog.scope` 声明下的内容不要缩进，继续从第 0 列写起。

只给不会被重新赋值为其他对象的名称设置别名（例如大多数构造函数、枚举和命名空间）。不要这样做（构造函数的别名写法见下文）。

<div class='badcode'></div>

```js
goog.scope(function() {
var Button = goog.ui.Button;

Button = function() { ... };
...
```

别名必须与对应全局名称的最后一个属性同名。

<div class='goodcode'></div>

```js
goog.provide('my.module.SomeType');

goog.require('goog.dom');
goog.require('goog.ui.Button');

goog.scope(function() {
var Button = goog.ui.Button;
var dom = goog.dom;

// Alias new types after the constructor declaration.
my.module.SomeType = function() { ... };
var SomeType = my.module.SomeType;

// Declare methods on the prototype as usual:
SomeType.prototype.findButton = function() {
  // Button as aliased above.
  this.button = new Button(dom.getElement('my-button'));
};
...
});  // goog.scope
```

<a id="appendices-legacy-exceptions-forward-declare"></a>

##### 9.4.4.3 `goog.forwardDeclare`

消除同一库中文件之间的循环依赖时，优先使用 `goog.requireType`，少用 `goog.forwardDeclare`。与 `goog.require` 不同，`goog.requireType` 语句允许在命名空间定义前就导入它。

`goog.forwardDeclare` 语句必须遵守与 `goog.require` 和 `goog.requireType` 相同的风格规则。由 `goog.forwardDeclare`、`goog.require` 和 `goog.requireType` 语句组成的整个块按字母顺序排列。

旧代码用 `goog.forwardDeclare` 消除*跨库边界*的循环引用。不过，构建工具对这种模式支持不佳，不应使用。应通过调整代码组织方式（拆分或合并库）来避免跨库循环依赖。

<a id="appendices-legacy-exceptions-module-get"></a>

##### 9.4.4.4 `goog.module.get(name)`

如果 `goog.provide` 文件依赖 `goog.module` 文件，`goog.provide` 文件通常无法通过全局名称引用该模块的导出项。除了用 `goog.require()` 引入模块，`goog.provide` 文件还必须调用 `goog.module.get('module.name')` 获取模块的导出对象。

注意：只调用 `goog.module.get('module.name')` 不会让代码在构建时依赖该模块。建立构建依赖需要 `goog.require`。

<a id="appendices-legacy-exceptions-declareLegacyNamespace"></a>

##### 9.4.4.5 `goog.module.declareLegacyNamespace()`

**警告：`goog.module.declareLegacyNamespace` 仅供过渡使用。**

`goog.module.declareLegacyNamespace` 只能在将 JavaScript 文件及其使用方从 `goog.provide` 迁移到 `goog.module` 期间使用。更新 [`goog.module`](#source-file-structure) 的使用方，让它们自身也使用 `goog.module`。尽可能移除对 `goog.module.declareLegacyNamespace` 的调用。

如果短期内无法将旧式命名空间的使用方从 `goog.provide` 更新到 `goog.module`，请将文件内容包在一次 `goog.scope` 调用中，使用 `goog.module.get` 导入旧式命名空间，然后删除 `goog.module` 中对 `goog.module.declareLegacyNamespace` 的调用。

在 `goog.module(name)` 内调用 `goog.module.declareLegacyNamespace()` 会像调用 `goog.provide()` 一样，将模块的命名空间声明为全局名称。这样，非 `goog.module` 命名空间就可以直接访问该模块的导出项，无须调用 `goog.module.get(name)`。
