<div class="numbered"></div>

# Google HTML/CSS 风格指南

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<div class="numbered"></div>

<a id="Background"></a>

## 背景

本文规定了 HTML 和 CSS 的格式与风格，旨在改善协作、提高代码质量，并为配套基础设施提供支持。指南适用于日常编辑的 HTML 和 CSS 源文件，包括 Sass 和 GSS 文件。只要能保证代码的整体质量，就可以使用工具对代码进行混淆、压缩和编译。

<div class="numbered"></div>

<a id="General"></a>

## 通用规则

<div class="numbered"></div>

<a id="General_Style_Rules"></a>

### 通用风格规则

<div class="numbered"></div>

<a id="Protocol"></a>

#### 协议

嵌入资源时尽可能使用 HTTPS。

图片等媒体文件、样式表和脚本一律使用 HTTPS（`https:`），除非相应文件无法通过 HTTPS 获取。

<div class='badcode'></div>

```html
<!-- Not recommended: omits the protocol -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>

<!-- Not recommended: uses HTTP -->
<script src="http://ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>
```

<div class='badcode'></div>

```css
/* Not recommended: omits the protocol */
@import '//fonts.googleapis.com/css?family=Open+Sans';

/* Not recommended: uses HTTP */
@import 'http://fonts.googleapis.com/css?family=Open+Sans';
```

<div class='goodcode'></div>

```css
/* Recommended */
@import 'https://fonts.googleapis.com/css?family=Open+Sans';
```

<div class="numbered"></div>

<a id="General_Formatting_Rules"></a>

### 通用格式规则

<div class="numbered"></div>

<a id="Indentation"></a>

#### 缩进

每级缩进 2 个空格。

不要用制表符缩进，也不要混用制表符和空格。

<div class='goodcode'></div>

```html
<ul>
  <li>Fantastic
  <li>Great
</ul>
```

<div class='goodcode'></div>

```css
.example {
  color: blue;
}
```

<div class="numbered"></div>

<a id="Capitalization"></a>

#### 大小写

只用小写。

代码一律小写，包括 HTML 元素名、属性名和属性值（`text/CDATA` 除外），以及 CSS 选择器、属性名和属性值（字符串除外）。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<A HREF="/">Home</A>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<img src="google.png" alt="Google">
```

<div class='badcode'></div>

```css
/* Not recommended */
color: #E5E5E5;
```

<div class='goodcode'></div>

```css
/* Recommended */
color: #e5e5e5;
```

<div class="numbered"></div>

<a id="Trailing_Whitespace"></a>

#### 行尾空白

删除行尾空格。

行尾空格没有必要，还可能使差异对比变得复杂。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<p>What?_
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<p>Yes please.
```

<div class="numbered"></div>

<a id="General_Meta_Rules"></a>

### 通用辅助规则

<div class="numbered"></div>

<a id="Encoding"></a>

#### 编码

使用 UTF-8（无 BOM）。

确保编辑器使用 UTF-8 字符编码，且不带字节顺序标记（BOM）。

在 HTML 模板和文档中用 `<meta charset="utf-8">` 指定编码。样式表默认使用 UTF-8，不要另行指定编码。

（有关编码以及何时、如何指定编码的更多信息，参见[处理 HTML 和 CSS 中的字符编码](https://www.w3.org/International/tutorials/tutorial-char-enc/)。）

<div class="numbered"></div>

<a id="Comments"></a>

#### 注释

条件允许时，按需解释代码。

用注释说明代码涵盖哪些内容、有什么用途，以及为什么选择或优先采用这种方案。

（此项可选。要求所有代码都配有完整的文档并不现实。HTML 和 CSS 代码对注释的需求可能因项目复杂度而大相径庭。）

<div class="numbered"></div>

<a id="Action_Items"></a>

#### 待办事项

临时代码、短期方案或够用但不够完善的代码，使用 `TODO` 注释标记。

`TODO` 注释以全大写的 `TODO` 开头，随后在圆括号中给出指向背景资料的链接，最好是缺陷跟踪条目的链接。优先引用缺陷条目，是因为这些条目有人跟踪，且有后续评论。在这段背景信息之后加上冒号和说明文字。

统一 `TODO` 的格式后，就可以通过搜索找到相关背景资料。

<div class='goodcode'></div>

```django
{# TODO(b/12345): Revisit centering. #}
<center>Test</center>
```

<div class="numbered"></div>

<a id="HTML"></a>

## HTML

<div class="numbered"></div>

<a id="HTML_Style_Rules"></a>

### HTML 风格规则

<div class="numbered"></div>

<a id="Document_Type"></a>

#### 文档类型

使用 `<!doctype html>`。

始终在文档开头添加 `<!doctype html>`，让 HTML 处于[标准模式](https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode)。

没有 doctype 的文档会以“怪异模式”渲染，使用其他 doctype 的文档则可能以“有限怪异模式”渲染。在这两种模式下，许多 HTML 和 CSS 核心结构的行为与人们熟知的文档说明不同，容易引发隐蔽的错误和兼容性问题，尤其是在复用依赖标准模式的代码时。

<div class="numbered"></div>

<a id="HTML_Validity"></a>

#### HTML 有效性

尽可能使用有效的 HTML。

除非文件大小方面的性能目标确实无法通过其他方式实现，否则应使用有效的 HTML 代码。

使用 [W3C HTML 验证器](https://validator.w3.org/nu/)等工具进行测试。

HTML 的有效性是一项可衡量的基本质量指标。使用有效的 HTML 有助于了解技术要求和限制，也能确保正确使用 HTML。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<title>Test</title>
<article>This is only a test.
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<!doctype html>
<meta charset="utf-8">
<title>Test</title>
<article>This is only a test.</article>
```

<div class="numbered"></div>

<a id="Semantics"></a>

#### 语义

按 HTML 的设计用途使用它。

根据元素（有时误称为“标签”）的设计用途来使用它。例如，标题用标题元素，段落用 `p` 元素，锚点用 `a` 元素，依此类推。

按用途使用 HTML 对无障碍访问、代码复用和效率都很重要。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<div onclick="goToRecommendations();">All recommendations</div>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<a href="recommendations/">All recommendations</a>
```

<div class="numbered"></div>

<a id="Multimedia_Fallback"></a>

#### 多媒体替代内容

为多媒体提供替代内容。

对于图片、视频、通过 `canvas` 实现的动画对象等多媒体，务必提供替代内容。图片应配上有意义的替代文本（`alt`），视频和音频如有文字稿和字幕也应提供。

替代内容对无障碍访问至关重要。缺少 `@alt` 时，盲人用户几乎无从得知图片的内容，其他用户也可能无法理解视频或音频的内容。

（如果图片的 `alt` 属性会造成信息重复，或图片纯属装饰且暂时无法改用 CSS，就将替代文本留空，如 `alt=""`。）

<div class='badcode'></div>

```html
<!-- Not recommended -->
<img src="spreadsheet.png">
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

<div class="numbered"></div>

<a id="Separation_of_Concerns"></a>

#### 关注点分离

将结构、表现和行为分离。

严格区分结构（标记）、表现（样式）和行为（脚本），并尽可能减少三者之间的交互。

也就是说，务必让文档和模板只包含用于表达结构的 HTML。将所有表现相关的内容移入样式表，将所有行为相关的内容移入脚本。

此外，尽量减少文档和模板链接的样式表和脚本数量，使彼此的接触面尽可能小。

分离结构、表现和行为对维护至关重要。修改 HTML 文档和模板的成本总是高于更新样式表和脚本的成本。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<!doctype html>
<title>HTML sucks</title>
<link rel="stylesheet" href="base.css" media="screen">
<link rel="stylesheet" href="grid.css" media="screen">
<link rel="stylesheet" href="print.css" media="print">
<h1 style="font-size: 1em;">HTML sucks</h1>
<p>I’ve read about this on a few sites but now I’m sure:
  <u>HTML is stupid!!1</u>
<center>I can’t believe there’s no way to control the styling of
  my website without doing everything all over again!</center>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<!doctype html>
<title>My first CSS-only redesign</title>
<link rel="stylesheet" href="default.css">
<h1>My first CSS-only redesign</h1>
<p>I’ve read about this on a few sites but today I’m actually
  doing it: separating concerns and avoiding anything in the HTML of
  my website that is presentational.
<p>It’s awesome!
```

<div class="numbered"></div>

<a id="Entity_References"></a>

#### 实体引用

不要使用实体引用。

只要文件、编辑器和各团队统一使用 UTF-8 编码，就无须使用 `&mdash;`、`&rdquo;` 或 `&#x263a;` 等实体引用。

仅有的例外是在 HTML 中有特殊含义的字符（如 `<` 和 `&`），以及控制字符或“不可见”字符（如不换行空格）。

<div class='badcode'></div>

```html
<!-- Not recommended -->
The currency symbol for the Euro is &ldquo;&eur;&rdquo;.
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
The currency symbol for the Euro is “€”.
```

<div class="numbered"></div>

<a id="Optional_Tags"></a>

#### 可选标签

省略可选标签（可选）。

为了减小文件体积、便于快速浏览，可以考虑省略可选标签。[HTML5 规范](https://html.spec.whatwg.org/multipage/syntax.html#syntax-tag-omission)规定了哪些标签可以省略。

（这一做法与 Web 开发者通常学到的做法差异很大，要推广为通行规范可能需要一段过渡期。为了保持一致和简洁，最好省略全部可选标签，避免只省略一部分。）

<div class='badcode'></div>

```html
<!-- Not recommended -->
<!doctype html>
<html>
  <head>
    <title>Spending money, spending bytes</title>
  </head>
  <body>
    <p>Sic.</p>
  </body>
</html>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<!doctype html>
<title>Saving money, saving bytes</title>
<p>Qed.
```

<div class="numbered"></div>

<a id="type_Attributes"></a>

#### `type` 属性

省略样式表和脚本的 `type` 属性。

样式表（未使用 CSS 的除外）和脚本（未使用 JavaScript 或通过 `type="module"` 加载 JavaScript 模块的除外）都不要使用 `type` 属性。

在这些场景下，HTML5 已将 [`text/css`](https://html.spec.whatwg.org/multipage/obsolete.html#attr-style-type) 和 [`text/javascript`](https://html.spec.whatwg.org/multipage/scripting.html#attr-script-type) 设为默认值，无须指定 `type` 属性。即便是旧版浏览器也可以放心省略。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css"
    type="text/css">
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css">
```

<div class='badcode'></div>

```html
<!-- Not recommended -->
<script src="https://www.google.com/js/gweb/analytics/autotrack.js"
    type="text/javascript"></script>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<script src="https://www.google.com/js/gweb/analytics/autotrack.js"></script>
```

通过 `<script>` 加载 [JavaScript 模块](https://html.spec.whatwg.org/multipage/scripting.html#attr-script-type)时，必须使用 `type="module"`。

<div class='goodcode'></div>

```html
<!-- Recommended -->
<script src="https://example.com/js/app.js" type="module"></script>
```

<div class="numbered"></div>

<a id="id_Attributes"></a>

#### `id` 属性

避免不必要的 `id` 属性。

设置样式时优先使用 `class` 属性，编写脚本时优先使用 `data` 属性。

确实需要 `id` 属性时，属性值中务必包含连字符，以确保其不符合 JavaScript 标识符的语法。例如，使用 `user-profile`，避免只写 `profile` 或 `userProfile`。

元素带有 `id` 属性时，浏览器会将其暴露为[全局 `window` 原型上的具名属性](https://html.spec.whatwg.org/multipage/window-object.html#named-access-on-the-window-object)，可能导致意外行为。虽然含连字符的 `id` 属性值仍可用作属性名，但无法作为 JavaScript 全局变量引用。

<div class='badcode'></div>

```html
<!-- Not recommended: `window.userProfile` will resolve to reference the <div> node -->
<div id="userProfile"></div>
```

<div class='goodcode'></div>

```html
<!-- Recommended: `id` attribute is required and its value includes a hyphen -->
<div aria-describedby="user-profile">
  …
  <div id="user-profile"></div>
  …
</div>
```

<div class="numbered"></div>

<a id="HTML_Formatting_Rules"></a>

### HTML 格式规则

<div class="numbered"></div>

<a id="General_Formatting"></a>

#### 通用格式

每个块级元素、列表元素或表格元素单独起一行，并缩进每个此类子元素。

无论元素的样式如何（CSS 允许元素通过 `display` 属性扮演不同角色），每个块级元素、列表元素或表格元素都要另起一行。

如果这些元素是块级元素、列表元素或表格元素的子元素，还要缩进。

（如果列表项之间的空白引发问题，可以把所有 `li` 元素放在同一行。建议代码检查工具对此发出警告，避免报错。）

<div class='goodcode'></div>

```html
<blockquote>
  <p><em>Space</em>, the final frontier.</p>
</blockquote>
```

<div class='goodcode'></div>

```html
<ul>
  <li>Moe
  <li>Larry
  <li>Curly
</ul>
```

<div class='goodcode'></div>

```html
<table>
  <thead>
    <tr>
      <th scope="col">Income
      <th scope="col">Taxes
  <tbody>
    <tr>
      <td>$ 5.00
      <td>$ 4.50
</table>
```

<div class="numbered"></div>

<a id="HTML_Line-Wrapping"></a>

#### HTML 折行

可以将长行折成多行（可选）。

虽然本指南没有对 HTML 的列数提出限制，但若能显著提高可读性，可以考虑将长行折行。

折行时，每个续行都应缩进，以便区分换行后的属性与子元素。项目内应保持一致的折行方式，最好通过自动格式化工具强制执行。

<div class='goodcode'></div>

```html
<button
  mat-icon-button
  color="primary"
  class="menu-button"
  (click)="openMenu()"
>
  <mat-icon>menu</mat-icon>
</button>
```

<div class='goodcode'></div>

```html
<button mat-icon-button color="primary" class="menu-button"
    (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

<div class='goodcode'></div>

```html
<button
    mat-icon-button
    color="primary"
    class="menu-button"
    (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

<div class='goodcode'></div>

```html
<button mat-icon-button
        color="primary"
        class="menu-button"
        (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

<div class="numbered"></div>

<a id="HTML_Quotation_Marks"></a>

#### HTML 引号

属性值加引号时，使用双引号。

用双引号（`""`）括起属性值，不要用单引号（`''`）。

<div class='badcode'></div>

```html
<!-- Not recommended -->
<a class='maia-button maia-button-secondary'>Sign in</a>
```

<div class='goodcode'></div>

```html
<!-- Recommended -->
<a class="maia-button maia-button-secondary">Sign in</a>
```

<div class="numbered"></div>

<a id="CSS"></a>

## CSS

<div class="numbered"></div>

<a id="CSS_Style_Rules"></a>

### CSS 风格规则

<div class="numbered"></div>

<a id="CSS_Validity"></a>

#### CSS 有效性

尽可能使用有效的 CSS。

除非遇到 CSS 验证器的缺陷，或需要使用专有语法，否则使用有效的 CSS 代码。

使用 [W3C CSS 验证器](https://jigsaw.w3.org/css-validator/)等工具进行测试。

CSS 有效性是可衡量的基本质量指标，有助于发现可能毫无效果、可以删除的 CSS 代码，并确保正确使用 CSS。

<div class="numbered"></div>

<a id="ID_and_Class_Naming"></a>

#### 类命名

使用有意义的类名或通用类名。

类名应始终反映相应元素的用途，也可以使用通用名称。避免描述外观或晦涩难懂的名称。

优先使用具体、能反映元素用途的名称。这类名称最容易理解，也最不容易变化。

通用名称只作为后备方案，用于没有特定含义或与同级元素含义相同的元素。这类名称通常用于“辅助类”。

使用体现功能的名称或通用名称，可以减少对文档或模板的不必要修改。

<div class='badcode'></div>

```css
/* Not recommended: meaningless */
.yee-1901 {}

/* Not recommended: presentational */
.button-green {}
.clear {}
```

<div class='goodcode'></div>

```css
/* Recommended: specific */
.gallery {}
.login {}
.video {}

/* Recommended: generic */
.aux {}
.alt {}
```

<div class="numbered"></div>

<a id="ID_and_Class_Name_Style"></a>

#### 类名风格

类名在满足表达需要的前提下应尽量简短。

尽量用简洁的名称传达类的含义。

这样命名有助于兼顾可理解性和代码效率。

<div class='badcode'></div>

```css
/* Not recommended */
.navigation {}
.atr {}
```

<div class='goodcode'></div>

```css
/* Recommended */
.nav {}
.author {}
```

<div class="numbered"></div>

<a id="ID_and_Class_Name_Delimiters"></a>

#### 类名分隔符

用连字符分隔类名中的单词。

为便于理解和快速浏览，选择器中的单词和缩写之间只能用连字符连接，不能使用其他字符或直接拼接。

<div class='badcode'></div>

```css
/* Not recommended: does not separate the words “demo” and “image” */
.demoimage {}

/* Not recommended: uses underscore instead of hyphen */
.error_status {}
```

<div class='goodcode'></div>

```css
/* Recommended */
.video-id {}
.ads-sample {}
```

<div class="numbered"></div>

<a id="Prefixes"></a>

#### 前缀

为选择器加上应用专属的前缀（可选）。

大型项目以及会嵌入其他项目或外部网站的代码，应为类名添加前缀作为命名空间。前缀使用简短且唯一的标识符，后接连字符。

命名空间有助于防止命名冲突，也能简化维护工作，例如搜索和替换。

<div class='goodcode'></div>

```css
.adw-help {} /* AdWords */
.maia-note {} /* Maia */
```

<div class="numbered"></div>

<a id="Type_Selectors"></a>

#### 类型选择器

避免用类型选择器限定类名。

除非确有必要（例如使用辅助类时），否则不要将元素名与类组合使用。

避免不必要的祖先选择器有助于[提升性能](https://www.stevesouders.com/blog/2009/06/18/simplifying-css-selectors/)。

<div class='badcode'></div>

```css
/* Not recommended */
ul.example {}
div.error {}
```

<div class='goodcode'></div>

```css
/* Recommended */
.example {}
.error {}
```

<div class="numbered"></div>

<a id="ID_Selectors"></a>

#### ID 选择器

避免使用 ID 选择器。

ID 属性值应在整个页面中唯一。当页面包含许多由不同工程师开发的组件时，这一点很难保证。任何情况下都应优先使用类选择器。

<div class='badcode'></div>

```css
/* Not recommended */
#example {}
```

<div class='goodcode'></div>

```css
/* Recommended */
.example {}
```

<div class="numbered"></div>

<a id="Shorthand_Properties"></a>

#### 简写属性

尽可能使用简写属性。

CSS 提供了多种[简写](https://www.w3.org/TR/CSS21/about.html#shorthand)属性（如 `font`），即使只显式设置一个值，也应尽可能使用。

简写属性有助于提高代码效率，使代码易于理解。

<div class='badcode'></div>

```css
/* Not recommended */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;
```

<div class='goodcode'></div>

```css
/* Recommended */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;
```

<div class="numbered"></div>

<a id="0_and_Units"></a>

#### 0 与单位

值为“0”时省略单位，除非必须指定。

值为 `0` 时不要加单位，除非语法要求。

<div class='goodcode'></div>

```css
flex: 0px; /* This flex-basis component requires a unit. */
flex: 1 1 0px; /* Not ambiguous without the unit, but needed in IE11. */
margin: 0;
padding: 0;
```

<div class="numbered"></div>

<a id="Leading_0s"></a>

#### 前导零

数值始终保留前导“0”。

介于 -1 和 1 之间的数值或长度值，小数点前要写 `0`。

<div class='goodcode'></div>

```css
font-size: 0.8em;
```

<div class="numbered"></div>

<a id="Hexadecimal_Notation"></a>

#### 十六进制表示法

尽可能使用三位十六进制表示法。

对于允许这样表示的颜色值，三位十六进制写法更短、更简洁。

<div class='badcode'></div>

```css
/* Not recommended */
color: #eebbcc;
```

<div class='goodcode'></div>

```css
/* Recommended */
color: #ebc;
```

<div class="numbered"></div>

<a id="Important_Declarations"></a>

#### 重要声明

避免使用 `!important` 声明。

这类声明会破坏 CSS 原有的层叠顺序，使样式难以推断和组合。请通过[选择器优先级]覆盖属性。

[选择器优先级]: https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity

<div class='badcode'></div>

```css
/* Not recommended */
.example {
  font-weight: bold !important;
}
```

<div class='goodcode'></div>

```css
/* Recommended */
.example {
  font-weight: bold;
}
```

<div class="numbered"></div>

<a id="Hacks"></a>

#### 变通技巧

避免检测用户代理，也避免使用 CSS “hack”。先尝试其他方法。

为解决样式差异，人们很容易想到检测用户代理，或使用特殊 CSS 过滤器、变通方案和 hack。为使代码库长期保持高效且易于管理，这两类做法都应作为最后的手段。从长远看，放任这类检测和 hack 会损害项目。人们往往会选择最省事的做法，一旦允许且方便大家使用，这类技巧很快就会被滥用。

<div class="numbered"></div>

<a id="CSS_Formatting_Rules"></a>

### CSS 格式规则

<div class="numbered"></div>

<a id="Declaration_Order"></a>

#### 声明顺序

按字母顺序排列声明（可选）。

同一项目内的声明顺序要一致。如果没有工具自动排序并强制统一顺序，可考虑按字母顺序排列声明。这种方式易学、易记，也便于手动维护代码的一致性。

排序时忽略厂商前缀。不过，同一 CSS 属性的多个厂商前缀之间仍应按顺序排列（例如 -moz 排在 -webkit 前面）。

<div class='goodcode'></div>

```css
background: fuchsia;
border: 1px solid;
-moz-border-radius: 4px;
-webkit-border-radius: 4px;
border-radius: 4px;
color: black;
text-align: center;
text-indent: 2em;
```

<div class="numbered"></div>

<a id="Block_Content_Indentation"></a>

#### 块内容缩进

缩进所有块内容。

缩进所有[块内容](https://www.w3.org/TR/CSS21/syndata.html#block)，包括嵌套在规则内的规则以及声明，以体现层次，便于理解。

<div class='goodcode'></div>

```css
@media screen, projection {

  html {
    background: #fff;
    color: #444;
  }

}
```

<div class="numbered"></div>

<a id="Declaration_Stops"></a>

#### 声明结束符

每条声明末尾都加分号。

为保持一致性并方便扩展，每条声明都要以分号结尾。

<div class='badcode'></div>

```css
/* Not recommended */
.test {
  display: block;
  height: 100px
}
```

<div class='goodcode'></div>

```css
/* Recommended */
.test {
  display: block;
  height: 100px;
}
```

<div class="numbered"></div>

<a id="Property_Name_Stops"></a>

#### 属性名后的标点

属性名与值之间的冒号后加一个空格。

为保持一致，属性与值之间始终加一个空格（属性名与冒号之间不加空格）。

<div class='badcode'></div>

```css
/* Not recommended */
h3 {
  font-weight:bold;
}
```

<div class='goodcode'></div>

```css
/* Recommended */
h3 {
  font-weight: bold;
}
```

<div class="numbered"></div>

<a id="Declaration_Block_Separation"></a>

#### 声明块分隔

在最后一个选择器和声明块之间加一个空格。

最后一个选择器和[声明块](https://www.w3.org/TR/CSS21/syndata.html#rule-sets)的左花括号之间始终加一个空格。

左花括号应与该规则的最后一个选择器位于同一行。

<div class='badcode'></div>

```css
/* Not recommended: missing space */
.video{
  margin-top: 1em;
}

/* Not recommended: unnecessary line break */
.video
{
  margin-top: 1em;
}
```

<div class='goodcode'></div>

```css
/* Recommended */
.video {
  margin-top: 1em;
}
```

<div class="numbered"></div>

<a id="Selector_and_Declaration_Separation"></a>

#### 选择器和声明的分隔

用换行分隔选择器和声明。

每个选择器和每条声明都应另起一行。

<div class='badcode'></div>

```css
/* Not recommended */
a:focus, a:active {
  position: relative; top: 1px;
}
```

<div class='goodcode'></div>

```css
/* Recommended */
h1,
h2,
h3 {
  font-weight: normal;
  line-height: 1.2;
}
```

<div class="numbered"></div>

<a id="Rule_Separation"></a>

#### 规则分隔

用换行分隔规则。

规则之间始终留一个空行（换行两次）。

<div class='goodcode'></div>

```css
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```

<div class="numbered"></div>

<a id="CSS_Quotation_Marks"></a>

#### CSS 引号

属性选择器和属性值使用单引号（`''`），不要使用双引号（`""`）。

URI 值中不要使用引号（`url()`）。

唯一的例外是 `@charset` 规则。确实需要使用这条规则时，必须用双引号，[不允许使用单引号](https://www.w3.org/TR/CSS21/syndata.html#charset)。

<div class='badcode'></div>

```css
/* Not recommended */
@import url("https://www.google.com/css/maia.css");

html {
  font-family: "open sans", arial, sans-serif;
}
```

<div class='goodcode'></div>

```css
/* Recommended */
@import url(https://www.google.com/css/maia.css);

html {
  font-family: 'open sans', arial, sans-serif;
}
```

<div class="numbered"></div>

<a id="CSS_Meta_Rules"></a>

### CSS 辅助规则

<div class="numbered"></div>

<a id="Section_Comments"></a>

#### 分节注释

使用分节注释分组（可选）。

尽可能用注释将样式表分节归类。各节之间用空行分隔。

<div class='goodcode'></div>

```css
/* Header */

.adw-header {}

/* Footer */

.adw-footer {}

/* Gallery */

.adw-gallery {}
```

<a id="Parting_Words"></a>

## 结语

*保持一致。*

编辑代码时，花几分钟看看周围的代码，了解其风格。如果所有算术运算符两侧都留了空格，你也应照做。如果注释周围用井号围成小方框，你的注释也要用井号围起来。

风格指南让大家遵循一套共同的编码约定，使读者能专注于你表达的内容，不必分心琢磨表达方式。这里给出了通用的风格规则，帮助大家熟悉这套约定，但局部风格也很重要。如果你在文件中添加的代码与周围代码风格迥异，就会打乱读者的阅读节奏。请避免这种情况。
