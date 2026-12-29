# Markdown 风格指南

Markdown 的一大魅力在于，只要写下纯文本，就能得到排版精美的输出。为了方便下一位作者接手，Markdown 文档应尽可能简洁，并与整套文档的风格保持一致。

我们力求兼顾三个目标。

1.  *源文本易读、可移植。*
2.  *各团队都能长期维护这套 Markdown 文档。*
3.  *语法简单易记。*

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<a id="min_doc"></a>

## 最小可用文档

少量及时更新、准确无误的文档，胜过一大堆松散杂乱、不同程度失修的“资料”。

**Markdown 的理念**是鼓励工程师对自己的文档负责，像维护测试一样积极地更新文档。请努力做到这一点。

*   明确真正需要的文档，如发布文档、API 文档、测试指南。
*   经常清理冗余内容，每次清理一小部分。

<a id="better_best"></a>

## 持续改进胜过追求完美

内部文档审查与代码审查的标准有所不同。审查者应提出改进要求，但通常作者随时都可以援引“持续改进胜过追求完美”这条原则。

快速迭代很有帮助。要实现长期改进，**作者必须在每次小幅改进时保持效率**。适当降低单次变更列表（CL）的门槛，让**更多这样的变更**得以落地。

审查文档变更时，请遵循以下原则。

1.  情况允许就立即批准（LGTM），相信作者会妥善处理意见。
2.  给出具体的替代方案，避免含糊的评论。
3.  较大的改动请自行另提后续 CL。尤其要避免“你*还*应该……”这样的评论。
4.  只有在变更确实让文档变差等极少数情况下，才应阻止提交。可以请作者回退变更。

作为作者，请注意以下两点。

1.  不要在琐事上浪费时间争论。尽早让步，继续前进。
2.  需要时就援引“持续改进胜过追求完美”原则。

## 大小写

保留产品、工具和二进制文件的原名及大小写。例如，推荐下面的写法。

```markdown
# gShoe style guide

`gShoe` is a dead-simple platform for your feet.
```

避免下面的写法。

<div class='badcode'></div>

```markdown
# GShoe style guide

`GShoe` is a dead-simple platform for your feet.
```

<a id="layout"></a>

## 文档布局

一般来说，文档可以参考以下布局，按需调整。

<div class='goodcode'></div>

```markdown
# Document title

Short introduction.

[TOC]

## Topic

Content.

## See also

* https://example.com/more_info
```

1.  `# Document title` 应为一级标题，最好与文件名相同或相近。服务器会把第一个一级标题用作页面的 `<title>`。

2.  `author` 为*可选项*。如果想表明自己是文档负责人，或者对作品十分自豪，可以在标题下署名。不过通常有修订历史就够了。

3.  `Short introduction.` 用一到三句话概括主题。想象自己是个刚打开“扩展 Foo”文档的新手，连你认为理所当然的基础知识都不了解。“Foo 是什么？我为什么要扩展它？”

4.  `[TOC]` 参见 [`[TOC]` 文档](#toc)。

5.  `## Topic` 后面的标题应从二级开始。

6.  `## See also` 将其他链接放在文末，方便想深入了解或尚未找到所需信息的读者查阅。

<a id="toc"></a>

## 目录（TOC）

### 使用 `[TOC]` 指令

除非全部内容在笔记本电脑的首屏[^above]内就能显示完，否则请使用 [`[TOC]` 指令][TOC-docs]。

只有在 Gitiles 等支持目录的托管平台上才使用这条指令。

[TOC-docs]: https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md#Table-of-contents
[^above]: “首屏以内”（above the fold）指页面刚打开时就能看到的内容。“首屏以外”（below the fold）指需要向下滚动页面，或展开报纸等纸质文档才能看到的内容。

### 将 `[TOC]` 指令放在简介后面

将 `[TOC]` 指令放在页面简介之后、第一个二级标题之前。例如下方所示。

<div class='goodcode'></div>

```markdown
# My Page

This is my introduction **before** the TOC.

[TOC]

## My first H2
```

<div class='badcode'></div>

```markdown
# My Page

[TOC]

This is my introduction **after** the TOC where it should not be.

## My first H2
```

使用屏幕阅读器或键盘操作时，`[TOC]` 的位置非常重要。

`[TOC]` 会把目录的 HTML 插入 DOM，位置取决于指令在 Markdown 文件中的位置。例如，如果放在文件末尾，屏幕阅读器要到读完整篇文档后才会读到目录。

<a id="80"></a>

## 每行最多 80 个字符

Markdown 沿用了每行最多 80 个字符的惯例。为什么？因为我们大多数人写代码时也这样做。

*   **工具集成**。我们的工具都围绕代码设计，文档的格式越接近代码规范，这些工具就越好用。例如，Code Search 不会自动折行。

*   **质量**。工程师在编写和编辑 Markdown 时越能沿用熟悉的编码习惯，文档质量就越高。Markdown 让我们得以充分利用已有的优秀审查文化。

<a id="80_exceptions"></a>

### 例外

以下内容不受 80 字符限制。

*   链接
*   表格
*   标题
*   代码块

因此，包含链接的行可以连同相关标点一起超过第 80 列。

<div class='goodcode'></div>

```markdown
*   See the
    [foo docs](https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md)
    and find the logfile.
```

但请注意，链接前后的文本仍需换行。

表格也可以超长。不过，建议参考[编写简短易读的表格的最佳实践](#tables)。

<div class='goodcode'></div>

```markdown
Foo                                                                           | Bar | Baz
----------------------------------------------------------------------------- | --- | ---
Somehow-unavoidable-long-cell-filled-with-content-that-simply-refuses-to-wrap | Foo | Bar
```

<a id="trailing"></a>

## 行尾空白

不要在行尾保留空白字符。需要强制换行时，在行尾添加反斜杠。

<!-- Both instances of `<br />' use a non-breaking space to avoid wrapping. -->

[CommonMark 规范](https://spec.commonmark.org/0.30/#hard-line-breaks)规定，行尾两个空格表示插入一个 `<br />` 标签。但许多目录会在提交前检查行尾空白，许多 IDE 也会自动清除这些空白。

可以在行尾加反斜杠，但要节制。

<div class='goodcode'></div>

```markdown
For some reason I just really want a break here,\
though it's probably not necessary.
```

最好完全避免使用 `<br />`。连续两个换行符会生成段落标签，请习惯这种写法。

<a id="headings"></a>

## 标题

<a id="atx"></a>

### ATX 风格的标题

<div class='goodcode'></div>

```markdown
# Heading 1

## Heading 2
```

用 `=` 或 `-` 作下划线的标题不好维护，也与其余标题的语法不一致。编辑时还得想一想，`---` 表示一级还是二级标题？

<div class='badcode'></div>

```markdown
Heading - do you remember what level?
---------
```

### 标题名称应完整且唯一

为每个标题选用独一无二、能充分说明内容的名称，包括各级子标题。链接锚点是根据标题生成的，这样能让自动生成的锚点链接直观清晰。

例如，避免以下写法。

<div class='badcode'></div>

```markdown
## Foo
### Summary
### Example
## Bar
### Summary
### Example
```

推荐以下写法。

<div class='goodcode'></div>

```markdown
## Foo
### Foo summary
### Foo example
## Bar
### Bar summary
### Bar example
```

<a id="heading_spacing"></a>

### 为标题留出间距

建议在 `#` 后加空格，标题前后各留一个空行。

<div class='goodcode'></div>

```markdown
...text before.

## Heading 2

Text after...
```

缺少间距的源文本读起来会有些吃力。

<div class='badcode'></div>

```markdown
...text before.

##Heading 2
Text after...
```

<a id="heading-targets"></a>

### 为标题设置目标锚点，防止深层链接失效

*即使你自己不这么做*，其他人也会创建直达文档中特定位置的链接。为了避免修改文档时破坏外部链接，请始终为标题显式设置目标锚点。

即使默认锚点与标题相同也要这样做，编辑标题后原链接才能继续使用。标题过长或含标点时，这样做还能让网址更易读。

<div class='goodcode'></div>

```markdown
<a id="topic"></a>

## Topic

<a id="explicit-subtopic"></a>

### Sub-Topic

<a id="short-subtopic"></a>

### Sub-Topic With A Super Long Name - One That Makes An Ugly Target, Maybe?
```

<a id="h1"></a>

### 只使用一个一级标题

用一个一级标题作为文档标题。后续标题应为二级或更低级别。详情见[文档布局](#layout)。

某些主题只显示第一个一级标题，其余的都会隐藏。

### 文档标题和章节标题的大小写

请遵循[大小写规范](https://developers.google.com/style/capitalization#capitalization-in-titles-and-headings)，详见 [Google 开发者文档风格指南](https://developers.google.com/style/)。

<a id="lists"></a>

## 列表

<a id="numbered-lists"></a>

### 长列表也要按实际顺序编号

列表应逐项正确编号，方便直接阅读源文本。

<div class='goodcode'></div>

```markdown
1.  Foo
2.  Bar
    1.  Foofoo
    2.  Barbar
3.  Baz
```

<a id="lazy_lists"></a> 过去我们建议所有列表项都用相同的编号，省去手动更新序号的麻烦。如今自动格式化工具能让序号始终保持正确，这条建议已不再适用。

<div class='badcode'></div>

```markdown
1.  Foo
1.  Bar
1.  Baz
```

<a id="nested_lists"></a>

### 嵌套列表的间距

嵌套列表时，有序列表和无序列表都缩进 4 个空格。

<div class='goodcode'></div>

```markdown
1.  Use 2 spaces after the item number, so the text itself is indented 4 spaces.
    Use a 4-space indent for wrapped text.
2.  Use 2 spaces again for the next item.

*   Use 3 spaces after a bullet, so the text itself is indented 4 spaces.
    Use a 4-space indent for wrapped text.
    1.  Use 2 spaces with numbered lists, as before.
        Wrapped text in a nested list needs an 8-space indent.
    2.  Looks nice, doesn't it?
*   Back to the bulleted list, indented 3 spaces.
```

以下写法也能用，但很凌乱。

<div class='badcode'></div>

```markdown
* One space,
with no indent for wrapped text.
     1. Irregular nesting...
```

即使没有嵌套，缩进 4 个空格也能使折行后的布局保持一致。

<div class='goodcode'></div>

```markdown
*   Foo,
    wrapped with a 4-space indent.

1.  Two spaces for the list item
    and 4 spaces before wrapped text.
2.  Back to 2 spaces.
```

<a id="code"></a>

## 代码

标记为 `code` 的文本有两层含义。

1.  按原样渲染。这是给 Markdown 渲染器的指令。
2.  用 `<code>` 标签包裹。这能向读者传达你的意图。

两种用法都正确，而且通常同时适用。

这里的“代码”含义很宽泛。凡是想让文字原样呈现时，都可以用 `code`，例如以下内容。

*   代码片段
*   命令行片段
*   文件名
*   虚构的示例路径和网址

<a id="inline"></a>

### 行内代码

&#96;反引号&#96; 标出的 `inline code` 会按原样渲染。可以用来引用短代码、字段名等。

<div class='goodcode'></div>

```markdown
You'll want to run `really_cool_script.sh arg`.

Pay attention to the `foo_bar_whammy` field in that table.
```

泛指某种文件类型时使用行内代码。引用实际存在的特定文件时则有所区别。

<div class='goodcode'></div>

```markdown
Be sure to update your `README.md`!
```

<a id="code_escape"></a>

### 利用行内代码转义

如果不希望文本按普通 Markdown 处理，例如虚构路径或示例网址会被错误地自动转换为链接，就用反引号将其包起来。

<div class='goodcode'></div>

```markdown
An example Markdown shortlink would be: `markdown/foo/markdown/bar.md`
```

<div class='goodcode'></div>

```markdown
An example query might be: `https://www.google.com/search?q=$TERM`
```

<a id="codeblocks"></a>

### 代码块

引用多行代码时，使用围栏式代码块。

<div class='goodcode'></div>

~~~markdown
```python
def Foo(self, bar):
  self.bar = bar
```
~~~

只有在代码块中需要使用三个反引号、可能导致代码块提前结束时，才用 [CommonMark 波浪号围栏](https://spec.commonmark.org/0.30/#fenced-code-blocks)包住含反引号的代码块。

<div class='goodcode'></div>

````markdown
~~~markdown
```python
def Foo(self, bar):
  self.bar = bar
```
~~~
````

<a id="declare"></a>

#### 声明语言

最好显式声明语言，省去语法高亮工具和文本编辑器猜测的麻烦。

<a id="indented_codeblock"></a>

#### 优先使用围栏式代码块，避免缩进式代码块

缩进四个空格也会被解析为代码块。不过我们强烈建议所有代码块都使用围栏。

缩进式代码块在源文本里有时显得更清爽，但有几个缺点。

*   无法指定语言，而某些 Markdown 功能依赖语言标识。
*   代码块的起止位置不明确。
*   使用 Code Search 时更难搜到缩进式代码块。

<a id="escape_newlines"></a>

#### 转义换行符

大多数命令行片段供读者直接复制到终端执行，所以最好转义所有换行符。请在行尾使用一个反斜杠。

<div class='goodcode'></div>

~~~markdown
```shell
$ some command --flag --foo=longlonglonglonglongvalue \
  --bar=anotherlonglonglonglonglonglonglonglonglonglongvalue
```
~~~

<a id="nest_codeblock"></a>

#### 在列表中嵌套代码块

在列表中插入代码块时，请确保缩进合适，避免打断列表。

<div class='goodcode'></div>

~~~markdown
*   Bullet.

    ```c++
    int foo;
    ```

*   Next bullet.
~~~

也可以用 4 个空格创建嵌套代码块。在列表已有缩进的基础上再缩进 4 个空格即可。

```markdown
*   Bullet.

        int foo;

*   Next bullet.
```

<a id="links"></a>

## 链接

长链接会让 Markdown 源文本难以阅读，也会打破每行 80 个字符的限制。**尽可能缩短链接**。

<a id="relativelinks"></a>

### 仅在同一目录内使用相对路径

在同一目录内使用相对路径比较安全。示例如下。

<div class='goodcode'></div>

```markdown
[...](other-page-in-same-dir.md)
[...](/path/to/another/dir/other-page.md)
```

如果需要用 `../` 指定其他目录，请避免使用相对链接。

<div class='badcode'></div>

```markdown
[...](../../another/dir/other-page.md)
```

<a id="link_title"></a>

### 使用信息明确的 Markdown 链接文字

Markdown 链接语法允许你设置链接文字。请善用这项功能。用户往往只是浏览文档，很少逐字细读。

链接很醒目，但“这里”“链接”之类的字样，或照抄目标网址，无法为匆忙浏览的读者提供有用信息，还浪费空间。

<div class='badcode'></div>

```markdown
See the Markdown guide for more info: [link](markdown.md), or check out the
style guide [here](style.md).

Check out a typical test result:
[https://example.com/logs/aba28c38-d9d1-4b57-9072-324cc5025ff7](https://example.com/logs/aba28c38-d9d1-4b57-9072-324cc5025ff7).
```

建议先自然地写完句子，再回头给最合适的短语加上链接。

<div class='goodcode'></div>

```markdown
See the [Markdown guide](markdown.md) for more info, or check out the
[style guide](style.md).

Check out a
[typical test result](https://example.com/logs/aba28c38-d9d1-4b57-9072-324cc5025ff7).
```

<a id="parameters"></a>

### 删除多余参数

搜索查询生成的链接大多带有许多不影响访问目标的参数，其中很多参数（如 `user=username`）在提供页面时也会被替换。

<a id="reference_links"></a>

### 谨慎使用引用式链接

对于长链接或图片网址，可以把链接的使用和定义分开，如下所示。

<!-- Known bug: We use a zero-width non-breaking space (U+FEFF) here to prevent -->
<!-- reference links from rendering within code blocks. -->

<div class='goodcode'></div>

```markdown
See the [markdown style guide][style], which has suggestions for making docs
more readable.

[style]: https://google.github.io/styleguide/docguide/style.html
```

<a id="reference_links_long"></a>

#### 长链接使用引用式链接

如果内联长链接会影响周围文本的可读性，就用引用式链接。它的代价是读源文本时不容易看出链接指向哪里，还要引入额外语法。

下例中的链接没有长到妨碍阅读，因此不适合使用引用式链接。

<div class='badcode'></div>

```markdown
The [style guide][style_guide] says not to use reference links unless you have
to.

[style_guide]: https://example.com/style
```

直接使用行内链接即可。

<div class='goodcode'></div>

```markdown
https://example.com/style says not to use reference links unless you have to.
```

下例中的目标网址足够长，适合使用引用式链接。

<div class='goodcode'></div>

```markdown
The [style guide] says not to use reference links unless you have to.

[style guide]: https://docs.google.com/document/d/13HQBxfhCwx8lVRuN2Wf6poqvAfVeEXmFVcawP5I6B3c/edit
```

表格中可以多用引用式链接。Markdown 不支持把同一单元格的文字分成多行，小表格也更易读，因此保持表格内容简短尤其重要。

例如，行内链接使这张表格更难阅读。

<div class='badcode'></div>

```markdown
Site                                                             | Description
---------------------------------------------------------------- | -----------------------
[site 1](http://google.com/excessively/long/path/example_site_1) | This is example site 1.
[site 2](http://google.com/excessively/long/path/example_site_2) | This is example site 2.
```

使用引用式链接就能控制行长。

<div class='goodcode'></div>

```markdown
Site     | Description
-------- | -----------------------
[site 1] | This is example site 1.
[site 2] | This is example site 2.

[site 1]: http://google.com/excessively/long/path/example_site_1
[site 2]: http://google.com/excessively/long/path/example_site_2
```

<a id="reference_links_dedupe"></a>

#### 使用引用式链接减少重复

同一篇文档多次链接到同一个目标时，可考虑用引用式链接减少重复。

<a id="reference_links_define"></a>

#### 在首次使用后定义引用式链接

建议把引用式链接的定义放在首次使用它的小节末尾，紧挨下一个标题。若编辑器对位置有自己的要求，顺其自然就好，最后总是工具说了算。

这里的“小节”指两个标题之间的所有文本。可以把引用式链接想象成脚注，把当前小节想象成当前页。

这样安排便于查看源文本时找到链接目标，也能保持正文流畅整洁。在引用式链接很多的长文档中，这样还能避免文末脚注太多，难以找到所需的链接目标。

有一条例外。多个小节共用的引用式链接应在文末定义，以免更新或移动小节时留下失效的链接。

下例中，引用定义离首次使用的位置太远，使文档难以阅读。

<div class='badcode'></div>

```markdown
# Header

Some text with a [link][link_def].

Some more text with the same [link][link_def].

## Header 2

... lots of text ...

## Header 3

Some more text using a [different_link][different_link_def].

[link_def]: http://reallyreallyreallylonglink.com
[different_link_def]: http://differentreallyreallylonglink.com
```

请把定义放在首次使用之后、下一个标题之前。

<div class='goodcode'></div>

```markdown
# Header

Some text with a [link][link_def].

Some more text with the same [link][link_def].

[link_def]: http://reallyreallyreallylonglink.com

## Header 2

... lots of text ...

## Header 3

Some more text using a [different_link][different_link_def].

[different_link_def]: http://differentreallyreallylonglink.com
```

<a id="images"></a>

## 图片

少用图片，优先选用简单的截图。本指南提倡用纯文本让用户更快进入交流正题，减少读者分心和作者拖延。不过，有时直接展示想表达的内容确实很有帮助。

参见[图片语法](https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md#Images)。

*   如果向读者*展示*比用文字*描述*更容易，就使用图片。例如，说明如何操作用户界面时，配图往往更简单。

*   务必提供合适的文字来描述图片。看不到图片的视障读者也需要理解其中的内容！

<a id="self-closed-iframe"></a>

## 不要使用自闭合的 iframe

`<iframe>` 元素看起来可能和 `<input>` 或 `<img>` 一样可以自闭合，实际上却不行。由于 HTML 的解析方式，使用自闭合的 iframe 可能意外吞掉后续内容。

请看下面的示例。

<div class='badcode'></div>

```markdown
<iframe src="https://example.com" />
<div>Some text here</div>
```

令人意外的是，`<iframe>` 并未闭合，`<div>` 成了它的子元素。这会导致内容渲染异常，`<div>` 及其后的所有内容都无法显示。

正确做法是始终显式关闭 `<iframe>`，如下例所示。

<div class='goodcode'></div>

```markdown
<iframe src="https://example.com"></iframe>
<div>Some text here</div>
```

<a id="tables"></a>

## 合理使用表格

需要展示供人快速浏览的表格数据时，才使用表格。

如果用列表就能轻松展示数据，请避免使用表格。在 Markdown 中，列表更容易编写和阅读。

例如下表。

<div class='badcode'></div>

```markdown
Fruit  | Metrics      | Grows on | Acute curvature    | Attributes                                                                                                  | Notes
------ | ------------ | -------- | ------------------ | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------
Apple  | Very popular | Trees    |                    | [Juicy](https://example.com/SomeReallyReallyReallyReallyReallyReallyReallyReallyLongQuery), Firm, Sweet               | Apples keep doctors away.
Banana | Very popular | Trees    | 16 degrees average | [Convenient](https://example.com/SomeDifferentReallyReallyReallyReallyReallyReallyReallyReallyLongQuery), Soft, Sweet | Contrary to popular belief, most apes prefer mangoes. Don't you? See the [design doc][banana_v2] for the newest hotness in bananiels.
```

这张表有几个典型问题。

*   **分布不佳**。有几列在各行中的内容完全相同，还有些单元格空着。这通常说明表格不适合展示这些数据。

*   **行列失衡**。相对于列数，行数太少。无论哪个方向上比例失衡，表格都容易沦为排版僵硬的文本。

*   有些单元格**文字冗长**。表格应该言简意赅，让人一目了然。

有时用[列表](#lists)和小标题就足以传达相同的信息。来看看改成列表后的效果。

<div class='goodcode'></div>

```markdown
## Fruits

Both types are highly popular, sweet, and grow on trees.

### Apple

*   [Juicy](https://example.com/SomeReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyLongURL)
*   Firm

Apples keep doctors away.

### Banana

*   [Convenient](https://example.com/SomeDifferentReallyReallyReallyReallyReallyReallyReallyReallyLongQuery)
*   Soft
*   16 degrees average acute curvature.

Contrary to popular belief, most apes prefer mangoes. Don't you?

See the [design doc][banana_v2] for the newest hotness in bananiels.
```

这里的列表留白更多，读者也更容易找到感兴趣的内容。

不过，有时表格确实是最佳选择。例如，数据具有以下特点。

*   在行列两个维度上分布相对均匀。
*   有许多属性各异的并列项目。

这时表格就很合适。紧凑的表格还能提升可读性。

<div class='goodcode'></div>

```markdown
Transport        | Favored by     | Advantages
---------------- | -------------- | -----------------------------------------------
Swallow          | Coconuts       | [Fast when unladen][airspeed]
Bicycle          | Miss Gulch     | [Weatherproof][tornado_proofing]
X-34 landspeeder | Whiny farmboys | [Cheap][tosche_station] since the XP-38 came out

[airspeed]: https://example.com/airspeed.h
[tornado_proofing]: https://example.com/kansas/
[tosche_station]: https://example.com/power_converter.h
```

注意，这里使用[引用式链接](#reference_links)来控制单元格的长度。

<a id="html"></a>

## 尽量使用 Markdown，少用 HTML

尽可能使用标准 Markdown 语法，避免用 HTML 变通。如果某个效果难以实现，请重新考虑是否真的需要它。除了[大型表格](#tables)，Markdown 已经能满足几乎所有需求。

每一次借助 HTML 变通都会降低 Markdown 文档的可读性和可移植性，进而影响与其他工具的集成效果。这些工具可能直接显示纯文本，也可能渲染源文件。参见[编写理念](philosophy.md)。

<a id="skimmable-docs"></a>

## 调整分句顺序，方便快速浏览

下面的写法通常更方便浏览。

```
If you have use case A then you should take some unfamiliar action B
```

相比之下，下面的写法就不够方便。

```
You should take some unfamiliar action B if you have use case A
```

因为不涉及场景 A 的读者可以跳过有关 B 的内容。

同理，下面的写法通常更方便浏览。

```
You should take action C because of reason D
```

相比之下，下面的写法就不够方便。

```
Reason D therefore you should take action C
```

因为已经打算采取行动 C 的读者无须阅读有关 D 的内容。
