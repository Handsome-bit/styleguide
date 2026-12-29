# Go 代码风格

https://google.github.io/styleguide/go

[概览](index) | [指南](guide) | [风格决策](decisions) |
[最佳实践](best-practices)

<!--

-->

{% raw %}

<a id="about"></a>

## 关于本系列

《Go 风格指南》及其配套文档汇集了当前的最佳实践，帮助你写出易读且符合 Go 惯用法的代码。风格指南无须绝对遵守，这些文档也永远无法面面俱到。我们希望尽量减少编写易读 Go 代码时需要自行揣摩的地方，让初学者避开常见错误。风格指南还有助于统一 Google 所有 Go 代码审查者给出的风格建议。

文档                | 链接                                                  | 主要读者            | [规范性][Normative] | [权威性][Canonical]
------------------- | ----------------------------------------------------- | ------------------- | ----------- | -----------
**风格指南**        | https://google.github.io/styleguide/go/guide          | 所有人              | 是          | 是
**风格决策**        | https://google.github.io/styleguide/go/decisions      | 可读性导师          | 是          | 否
**最佳实践**        | https://google.github.io/styleguide/go/best-practices | 所有感兴趣的人      | 否          | 否

[Normative]: #normative
[Canonical]: #canonical

<a id="docs"></a>

### 系列文档

1.  **[风格指南](https://google.github.io/styleguide/go/guide)** 概述 Google 的 Go 代码风格基础。这份文档是最终依据，也是《风格决策》和《最佳实践》中各项建议的依据。

1.  **[风格决策](https://google.github.io/styleguide/go/decisions)** 篇幅较长，汇总了对具体风格问题的决策，并在适当之处讨论背后的原因。

    新数据、语言新特性、新库或新兴模式偶尔会促使这些决策发生变化，但 Google 并不要求每位 Go 程序员都随时了解本文档的最新内容。

1.  **[最佳实践](https://google.github.io/styleguide/go/best-practices)** 记录了一些逐渐形成的模式。它们能解决常见问题，易于阅读，也经得起代码维护需求的考验。

    这些最佳实践并非权威标准，但我们鼓励 Google 的 Go 程序员尽可能采用，以保持代码库风格统一。

这些文档旨在达成以下目标。

*   就权衡不同风格的一套原则达成共识
*   把已有定论的 Go 风格问题写成明确的规范
*   记录 Go 惯用法并提供权威示例
*   记录各种风格决策的利弊
*   尽量减少 Go 可读性审查中令人意外的情况
*   帮助可读性导师使用一致的术语，给出一致的指导

以下各项**不属于**这些文档的目标。

*   穷举可读性审查中可能提出的意见
*   列出每个人都必须时刻牢记并遵守的所有规则
*   代替人们在运用语言特性和选择风格时做出合理判断
*   为消除风格差异而大规模改动代码提供依据

不同 Go 程序员之间、不同团队的代码库之间总会存在差异。不过，尽量保持代码库一致最符合 Google 和 Alphabet 的利益。（关于一致性，详见[指南](guide#consistency)。）为此，你可以酌情改进风格，发现违反指南的地方时，无须逐一纠正。尤其要注意，文档可能随时间推移而变化，无须因此反复改动现有代码库。编写新代码时采用最新的最佳实践，并逐步解决附近的问题即可。

要认识到，风格问题本就带有个人色彩，总是需要权衡取舍。这些文档中的许多建议带有主观性，但和 `gofmt` 一样，它们带来的统一性很有价值。因此，风格建议只有经过充分讨论才会更改。即便对某些条款有异议，我们也鼓励 Google 的 Go 程序员遵循风格指南。

<a id="definitions"></a>

## 术语定义

以下术语贯穿整套风格文档，其含义如下。

*   **权威性（Canonical）** 意味着确立明确且长期有效的规则
    <a id="canonical"></a>

    在本系列文档中，“权威”指所有新旧代码都应遵循、预计长期不会有重大变化的标准。作者和审查者都应理解权威文档中的原则，因此纳入其中的所有内容都必须达到很高的标准。正因如此，权威文档的篇幅通常较短，规定的风格细节也较少。

    https://google.github.io/styleguide/go#canonical

*   **规范性（Normative）** 旨在确保一致性 <a id="normative"></a>

    在本系列文档中，“规范”指供 Go 代码审查者采用、已达成共识的风格要素，目的是让建议、术语和理由保持一致。这些要素可能随时间而变，文档也会反映这些变化，以便审查者保持一致并与时俱进。我们不要求 Go 代码作者熟悉规范性文档，但审查者在可读性审查中会经常参考这些文档。

    https://google.github.io/styleguide/go#normative

*   **惯用（Idiomatic）** 意味着常见且为人熟知 <a id="idiomatic"></a>

    在本系列文档中，“惯用”指在 Go 代码中广泛使用、已经成为大家熟悉且易于辨认的模式。一般来说，如果两种模式在当前情境下能达到相同目的，应优先采用惯用模式，因为读者最熟悉它。

    https://google.github.io/styleguide/go#idiomatic

<a id="references"></a>

## 其他参考资料

本指南假定读者熟悉 [Effective Go]，它为整个 Go 社区的代码提供了共同基准。

以下补充资料供希望自学 Go 代码风格的读者参考，也方便审查者在审查时提供更多背景资料的链接。参与 Go 可读性评审流程的人无须熟悉这些资料，但在审查时可能会遇到相关内容。

[Effective Go]: https://go.dev/doc/effective_go

**外部参考资料**

*   [Go 语言规范](https://go.dev/ref/spec)
*   [Go 常见问题](https://go.dev/doc/faq)
*   [Go 内存模型](https://go.dev/ref/mem)
*   [Go 数据结构](https://research.swtch.com/godata)
*   [Go 接口](https://research.swtch.com/interfaces)
*   [Go 箴言](https://go-proverbs.github.io/)

*   <a id="gotip"></a> Go 技巧系列，敬请期待。

*   <a id="unit-testing-practices"></a> 单元测试实践，敬请期待。

**Testing on the Toilet 系列相关文章**

*   [TotT 之标识符命名][tott-431]
*   [TotT 之状态测试与交互测试][tott-281]
*   [TotT 之高效测试][tott-324]
*   [TotT 之风险驱动测试][tott-329]
*   [TotT 之检测变更的测试为何有害][tott-350]

[tott-431]: https://testing.googleblog.com/2017/10/code-health-identifiernamingpostforworl.html
[tott-281]: https://testing.googleblog.com/2013/03/testing-on-toilet-testing-state-vs.html
[tott-324]: https://testing.googleblog.com/2014/05/testing-on-toilet-effective-testing.html
[tott-329]: https://testing.googleblog.com/2014/05/testing-on-toilet-risk-driven-testing.html
[tott-350]: https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html

**其他外部文章**

*   [Go 与教条](https://research.swtch.com/dogma)
*   [少即是多，而且是指数级的多](https://commandcenter.blogspot.com/2012/06/less-is-exponentially-more.html)
*   [埃斯梅雷尔达的想象力](https://commandcenter.blogspot.com/2011/12/esmereldas-imagination.html)
*   [用正则表达式进行语法分析](https://commandcenter.blogspot.com/2011/08/regular-expressions-in-lexing-and.html)
*   [没人最喜欢 Gofmt 的风格，但人人都最喜欢 Gofmt](https://www.youtube.com/watch?v=PAAkCSZUG1c&t=8m43s)（YouTube）

<!--

-->

{% endraw %}
