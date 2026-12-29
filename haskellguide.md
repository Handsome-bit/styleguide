# Google Haskell 风格指南

修订版 1.01

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<a id="Background"></a>

## 背景

Haskell 是一门成熟的通用纯函数式语言。它以强静态类型系统（支持类型推断）、惰性求值（严格来说是“非严格”求值）语义、高阶函数、参数多态、类型类及单子效应著称。

Haskell 的语法相当简洁，大部分风格选择都与代码想表达的语义密切相关。编写 Haskell 时需要任意取舍的地方本来就少，因此本指南的硬性规定也相对较少。

Google 开发的开源项目应遵循本指南的要求。

<a id="Structure"></a>

## 结构

<a id="Haddock"></a>

### Haddock

模块及其导出的所有顶层元素都应有 Haddock 文档。

Haddock 应紧挨在所说明的元素之前。声明中清楚可见的参数名和类型无须重复。

写完整的句子，首字母大写，正确使用标点。

**例外**。极其简单的类型同义词或其他一目了然的声明可以省略 Haddock。

<div class='goodcode'></div>

```haskell
type Forest p a = [Tree p a]    -- simple enough to not need Haddock

-- | Returns values in the Forest from entries that cover the given prefix.
-- The value list is ordered from most general to most specific entries.
forestLookup :: (Prefix p) => p -> Forest p a -> [a]
```

在 Haddock 中适度使用行内链接。鼓励添加链接，但无须为每个 API 名称都加链接。满足以下条件时再添加。

*   你认为用户确实有可能点击链接以了解详情，并且
*   该 API 名称在这条注释中首次出现（无须重复添加链接）。

<a id="Exports"></a>

### 导出

*   每个模块都应显式列出导出项。
*   格式与其他列表一致，在 `module` 后另起一行。
*   逻辑相关的多个导出项可以写在同一行。
*   排列顺序应有条理，Haddock 会按这个顺序展示。

此外，不要只为“方便”就重新导出模块。不过，以下两种情况允许重新导出。

*   可以重新导出 `Internal` 模块中原本不会导出的内容。
*   可以专设一个“包”模块，仅用于导出同一包内的常用模块。

**例外**。如果大部分导出定义由 Template Haskell 生成，可以省略显式导出列表，逐个列出名称反而会适得其反。

<a id="Imports"></a>

### 导入

*   可以将导入项分组，组间留一个空行。
*   建议分为外部模块和内部模块两组。
*   组内必须按完整模块名的字母顺序排序。
*   可以限定导入，也可以只导入特定元素，两种方式可以并用。
*   同一包中的模块可以整体导入，但不鼓励这样做。

一般用模块名的最后一部分作为限定名。

相关模块可以使用相同前缀。

**例外**。有些模块本就适合省略导入列表，如 `Data.Bits`，此时可以省略。

以下模块的简短限定名在 Haskell 源码中广泛使用，因此可以沿用。

```haskell
import qualified Data.ByteString as BS
import qualified Data.ByteString.Lazy as BL
import qualified Data.HashMap.Strict as HM    -- or Data.HashMap.Lazy as needed
import qualified Data.HashSet as HS
import qualified Data.Map as M
import qualified Data.Set as S
import qualified Data.Text as T
import qualified Data.Text.Lazy as TL
```

综合示例如下。

<div class='goodcode'></div>

```haskell
import Data.Bits                             -- okay for some modules
import Data.Maybe (mapMaybe, maybeToList)    -- better to list what you use...
import qualified Data.Ratio as Ratio         -- ...or import qualified
import qualified Data.Text as T              -- short name allowed for this
import qualified Data.Text.Encoding as T     -- reuse name for related modules
import qualified Data.Text.IO as T
import qualified Text.Parsec as Parsec
import qualified Text.Parsec.Expr as Parsec

import AnInternalProject.Data.WhoopTree      -- okay to import all, but discouraged
```

<a id="Pragmas"></a>

### 编译指示

GHC 选项和 `LANGUAGE` 编译指示放在文件最前面。

*   如有需要，开头放一条 `{-# OPTIONS_GHC ... #-}` 指令。
*   如有需要，接着按顺序为每个语言扩展各写一条 `{-# LANGUAGE ... #-}` 指令。

`OPTIONS_GHC` 指令只用于特定源文件的选项，例如测试代码的 `-fno-warn-orphans`。通用编译选项（如 `-O2`）应放在 `.cabal` 文件中。

凡是需要用 `LANGUAGE` 编译指示启用的特性，都必须在相应源文件中逐一列明，切勿在 `.cabal` 文件中通过标志全局开启。这样以后的开发者阅读代码时就能知道哪些语言扩展已生效。

只有经测试证实能在关心的场景中提速，才应使用 `INLINE`、`INLINEABLE` 等编译指示。使用时，紧跟在对应声明之后。

以下 GHC 语言扩展没有争议，可以按需使用。不过仍应权衡它们对代码的改进是否值得读者付出额外的理解成本。

*   `DeriveDataTypeable`、`DeriveGeneric`、`DeriveFunctor`、`DeriveFoldable` 和 `DeriveTraversable`
*   `BangPatterns`
*   `CPP`
*   `FlexibleContexts`
*   `ForeignFunctionInterface`
*   `GADTs`
*   `GeneralizedNewtypeDeriving`
*   `MagicHash`
*   `MultiParamTypeClasses`
*   `NamedFieldPuns`
*   `OverloadedStrings`
*   `PatternGuards`
*   `Rank2Types`, `RankNTypes`
*   `RecordWildCards` 和 `DisambiguateRecordFields`
*   `ScopedTypeVariables`
*   `TemplateHaskell`
*   `TupleSections`
*   `TypeFamilies`
*   `ViewPatterns`

应避免使用其他 GHC 扩展。它们未必稳定，会增加读者的学习负担，还可能迫使调用方也使用这些扩展。

<a id="Warnings"></a>

### 警告

代码应通过 GHC 编译且不产生警告。

给 GHC 传入 `-Wall` 参数能得到很有用的警告。编译时应同时使用 `-Wall` 和 `-Werror`，确保警告不会被忽略。

（把 `:set -Wall ...` 添加到 `~/.ghc/ghci.conf` 文件中，就能在 GHCi 中获得同样的效果。）

极少数情况下，必须在一个既未声明相应类型类也未声明相应类型的模块中声明实例。这时可在相关文件顶部添加 `{-# OPTIONS_GHC -fno-warn-orphans #-}` 来抑制孤儿实例警告。

<a id="Style"></a>

## 风格

<a id="Layout"></a>

### 布局

用布局规则代替花括号和分号。

除单行代码外，使用布局规则代替花括号和分号，让代码更清晰。

<a id="Type_Declarations"></a>

### 类型声明

所有顶层函数都应有类型声明。

虽然 Haskell 支持类型推断，但所有顶层函数仍应包含类型声明。至少类型声明本身就是很好的文档。

在合理范围内，尽量采用多态性最强的类型。

<a id="Comments"></a>

### 注释

除编译指示和必须写在行中间的注释外，所有注释都用 `--`。

如果同一行的双连字符前还有文字，前面应至少留两个空格。若后面有注释文字，则紧接着留一个空格。

如 Haddock 一节所述，所有顶层元素之前都应加上供 Haddock 使用的注释。重点说明函数的用途，无须介绍实现细节。

实现应能从代码中看明白。如果某处写法的理由不明显，或有特别棘手的细节，请在代码中加注释说明。

<a id="if_then_else"></a>

### if…then…else

可考虑用守卫和模式匹配代替 `if`…`then`…`else`。

在函数最外层，模式匹配和守卫通常比嵌套的 `if` 和 `case` 结构更清晰。在其他位置，`if` 可能更清楚。请自行判断。

<div class='badcode'></div>

```haskell
nth :: Int -> [a] -> Maybe a
nth i xs = if null xs || i < 0
    then Nothing
    else if i == 0
        then Just (head xs)
        else nth (i-1) (tail xs)
```

<div class='goodcode'></div>

```haskell
nth :: Int -> [a] -> Maybe a
nth i _     | i < 0 = Nothing
nth _ []            = Nothing
nth 0 (x:xs)        = Just x
nth i (_:xs)        = nth (i-1) xs
```

<a id="Idioms"></a>

## 惯用法

函数式编程催生了许多新的编程惯用法。鼓励采用以下写法。

<a id="Partial_Functions"></a>

### 偏函数

[偏函数](https://www.haskell.org/haskellwiki/Partial_functions)只对部分可能的参数有定义。

尽量避免使用 `Prelude` 和基础库中的偏函数。常见例子有 `head`、`(!!)`、`minimum`、`fromJust` 和 `read`。

**例外**。如果紧邻的模式匹配、守卫或其他逻辑能确保安全使用这些函数，就可以调用。

<div class='goodcode'></div>

```haskell
defaultChoice :: [String] -> String
defaultChoice [] = "beige"
defaultChoice opts = minimum opts
  -- okay because pattern match ensures non-empty

digitsReversed :: Integer -> Integer
digitsReversed i = (* signum i) . read . reverse . show $ abs i
  -- okay because show of a non-negative value only produces digits
```

不要编写偏函数。

**例外**。如果模块维护的不变量能保证模块内部函数绝不会遇到某些情况，可以在这些分支调用 `error`。这样比返回不准确的结果或试探性地恢复不变量更好。

```haskell
data PTrie = PT { ptSubs :: [(String, PTrie)] }
  -- Invariant this module maintains: There is no non-empty prefix that is
  -- shared by any two sub-PTries of a given node.

insert :: String -> PTrie -> PTrie
insert s pt = case filter (not . null . greatestCommonPrefix s) $ ptSubs pt of
  [] -> ...   -- no node matches
  [a] -> ...  -- one node matches, need to recurse or split
  _ -> error "PTrie.insert PTrie has subs with a common prefix"
```

<a id="Point_Free"></a>

### 无点风格

[无点风格](http://www.haskell.org/haskellwiki/Haskell/Pointfree)完全可以使用，往往能让代码更简洁，让人专注于代码的操作本身，少去关注操作对象。

不过应避免滥用。例如，不要为了处理多个参数而写出拗口的无点表达式。

<div class='badcode'></div>

```haskell
f = (g .) . h       -- makes most of us puzzle it out
```

<div class='goodcode'></div>

```haskell
f x = g . h x       -- most readers will get this immediately
f x y = g $ h x y   -- depending on the functions, this may or may not be better
```

<a id="Combinators"></a>

### 组合子

采用组合子设计的库可以为其他开发者提供非常强大的工具。Parsec 和 PrettyPrint 就是值得借鉴的例子。

<a id="QuickCheck"></a>

### QuickCheck

尽可能用 QuickCheck 编写测试，效果往往出人意料地好。需要显式测试的特殊情况可用 HUnit。用 Test Framework 把所有测试组织起来。

通常需要编写 `Arbitrary` 的实例。应将它们放在相应的 `_Test` 模块中（用相应选项关闭孤儿实例警告）。应确保各情况权重相同，否则应说明理由。

<a id="Naming"></a>

## 命名

<a id="General_Rules"></a>

### 一般规则

标识符混用大小写，不加下划线。

Haskell 对命名有相当严格的规定，由语言本身强制执行，这里不再赘述。

Haskell 社区以混合大小写为主，因此应避免使用下划线。以下情况可以使用。

*   未使用的参数或模式元素，如 `_`
*   未使用但需要更具描述性的名称的参数或模式匹配元素，如 `_sizeHint`。
*   标识 QuickCheck 性质、测试、测试组或测试模块，如 `prop_UnionIsAssociative`、`test_SetOperations` 或 `Data.MultiWaySet_Test`
*   如果最自然的名称恰好是 Haskell 保留字，在末尾加一个下划线，如 `type_`。

按照惯例，在名称末尾加撇号（`'`）表示变化后的值，如 `fib` 和 `fib'`。

列表名按惯例用复数。例如，对列表做模式匹配可以写作 `(a:as)`。（另见下文的短变量名。）

<div class='badcode'></div>

```haskell
simpleMetricComputer :: Double -> Set Things -> Double
simpleMetricComputer _ things = ...
    -- it isn't clear what the first argument is

map :: (a -> b) -> [a] -> [b]
map _f [] = []
map f (a:as) = f a : map f as
    -- no need to name _f in first clause, as it is clear from the second clause
```

<div class='goodcode'></div>

```haskell
simpleMetricComputer :: Double -> Set Things -> Double
simpleMetricComputer _sizeHint things = ...
    -- clear what the first argument is for, and that it isn't used

map :: (a -> b) -> [a] -> [b]
map _ [] = []
map f (a:as) = f a : map f as
    -- first argument in first clause is clear from context and second clause
```

<a id="Short_Variables"></a>

### 短变量名

可以使用短变量名和单字母变量名。

如果变量的作用域只有几行，可以甚至鼓励使用短变量名或单字母变量名。这样通常能突出代码结构。

<div class='badcode'></div>

```haskell
nextAfter :: Eq element => element -> [element] -> Maybe element
nextAfter match (current:next:remainder) =
    if current == match then Just next
                        else nextAfter match (next:remainder)
nextAfter _ _ = Nothing
```

<div class='goodcode'></div>

```haskell
nextAfter :: Eq a => a -> [a] -> Maybe a
nextAfter m (x:y:ys) =
    if x == m then Just y
              else nextAfter m (y:ys)
nextAfter _ _ = Nothing
```

<a id="Module_Names"></a>

### 模块

模块名用单数。

使用 `Data.Map` 和 `Data.ByteString.Internal`，避免使用 `Data.Maps` 和 `Data.ByteString.Internals`。

<a id="Abbreviations"></a>

### 缩写

名称中的缩写应混用大小写。

<div class='badcode'></div>

```haskell
HTTPResponse
IPBlock
```

<div class='goodcode'></div>

```haskell
HttpResponse
IpBlock
```

**例外**。少数术语长久以来都有特定的大小写写法，可以沿用。但这不适用于 `HTTP` 之类仅因是缩写而通常全大写的名称。

<div class='goodcode'></div>

```haskell
GREoIPsec  -- acceptable because specific precedent for this form exists
```

<a id="Formatting"></a>

## 格式

<a id="Vertical_Spacing"></a>

### 垂直间距

节制使用空行，让一屏能看到更多上下文。

通常声明之间空一行即可。模块导入与首个顶层声明之间应空两行，必要时文件的各主要部分之间也空两行。where 子句中的声明之间无须空行，但声明较多或较长时可以酌情使用。

<div class='goodcode'></div>

```haskell
{-# OPTIONS_GHC -fno-warn-orphans #-}
{-# LANGUAGE TupleSections #-}

-- | Run-length encoding types and functions.
--
-- Run-length encoded sequences are a quick and efficient compression scheme
-- that is so on and so forth....

module RunLength
    ( RunList
    , rleEncode
    , relDecode
    ) where

import Data.List (replicate)


type RunList a = [(Int, a)]

-- | Run-length encode a sequence of elements.
rleEncode :: (Eq a) => [a] -> RunList a
rleEncode [] = []
rleEncode (a:as) = go 1 a as
  where
    go n a [] = [(n,a)]
    go n a (b:bs) | a == b    =         go (n+1) b bs
                  | otherwise = (n,a) : go 1     b bs
-- | Run-length decode a RunList.
rleDecode :: RunList a -> [a]
rleDecode = concatMap (uncurry replicate)
```

<a id="Horizontal_Spacing"></a>

### 水平间距

*   每行 80 列
*   行尾不留空格

水平间距应有助于展示表达式结构。可以也鼓励用空格来突出各子句之间的结构关系。

<div class='goodcode'></div>

```haskell
-- | Run-length encode a sequence of elements.
rleEncode :: (Eq a) => [a] -> RunList a
rleEncode [] = []
rleEncode (a:as) = go 1 a as
  where                        -- see rules for "where" below
    go n a [] = [(n,a)]
    go n a (b:bs) | a == b    =         go (n+1) b bs
                  | otherwise = (n,a) : go 1     b bs
```

数据声明也应遵循这些规则。

<div class='goodcode'></div>

```haskell
data Tree a = Branch a (Tree a) (Tree a)
            | Leaf

data HttpException
    = InvalidStatusCode Int
    | MissingContentHeader
```

<a id="Indentation"></a>

### 缩进

*   以 4 个空格为一级缩进
*   不用制表符

缩进在 Haskell 中具有重要的语义作用，因此每级缩进用 4 个空格。

表达式的续行相对于上一行的缩进再缩进一级，不以所延续结构的起始位置为准。（不过也请参考上一节用对齐突出结构的建议，自行判断。）

<div class='goodcode'></div>

```haskell
arbitrary = arbitrary >>= \b -> if b
    then do
        cidr <- choose (0, 32)
        ip <- pick 32 cidr
        return $ makeBlock (IPv4 ip) cidr
    else do
        cidr <- choose (0, 64)
        hi <- pick 64 cidr
        lo <- pick 64 (cidr - 64)
        return $ makeBlock (IPv6 hi lo) cidr
```

<a id="Comment_Formatting"></a>

### 注释

*   使用 `--` 注释
*   代码与注释之间至少留两个空格

行尾注释与代码之间留两个空格。数据类型定义中的注释应对齐。

<div class='goodcode'></div>

```haskell
data CommandSummary = CommandSummary
    { ciName :: T.Text        -- ^ name and short summary on one line
    , ciSynopsis :: T.Text    -- ^ invocation template, like "foo [-f] file..."
    , ciOptions :: [([T.Text], T.Text)]
                              -- ^ a list of pairs of options synonyms and their
                              -- summary description
    }
```

<a id="Where"></a>

### where

为了将局部声明与主表达式分开，`where` 采用*悬挂缩进*。在其他场合（模块、类型类和实例声明中）将 `where` 写在行尾。

```haskell
module Main.TestRouters
    ( TestPrefix, TestMetric(..)
    , prop_routeSameAsNaive
    ) where

class PrefixLength a where
    prefixLength :: a -> Int

instance Arbitrary TestMetric where
    arbitrary = arbitraryBoundedEnum
    shrink = shrinkNothing

updateFlowTable :: (Ord m, Eq p) =>
    FlowMod m p t -> FlowTable m p t -> FlowTable m p t
updateFlowTable u tbl = case u of
    AddFlow m p t -> let (cs,ds) = break ((<= m) . fst) (clean p)
                     in cs ++ (m, (p, t)) : ds
    DeleteFlow p  -> clean p
  where
    clean p = filter ((/= p) . fst . snd) tbl
```

<a id="Deriving"></a>

### deriving

`deriving` 子句可以紧跟声明，也可以单独占一行。

```haskell
data Light = Stop | Slow | Go
    deriving (Eq, Ord, Enum, Bounded, Show)

newtype Max a = Max a deriving (Eq, Ord, Show)

data HttpStats
    = StatusOk
    | StatusRedirectMoved
    | StatusRedirectTemporary
    | StatusNotFound
    deriving (Eq, Show)

data Employee = Employee
    { empName :: String
    , empId :: Integer
    , empDepartment :: Integer
    } deriving (Eq, Ord, Show)
```

<a id="case_of"></a>

### case…of

`of` 与 `case` 写在同一行。各分支要缩进。

如果有助于阅读，可以对齐 `->` 箭头。

<div class='goodcode'></div>

```haskell
foobar = case something of
    Just j  -> foo
    Nothing -> bar
```

<a id="let_in"></a>

### let…in

`in` 放在 `let` 所在行的下一行，并与之对齐。

<div class='goodcode'></div>

```haskell
access add = let (s,a) = add `divMod` segmentSize
                 (p,b) = a `divMod` pageSize
             in getPageByte b . getSegmentPage p <$> getSegment s
```

较短的 `let` 表达式可以整句写在一行。

<div class='goodcode'></div>

```haskell
formatItem x = let (a,b) = x `divMod` 1000 in show a ++ '/' : show b
```

<a id="if_then_else_2"></a>

### if…then…else

将 `then` 和 `else` 缩进。

`then` 和 `else` 相对于 `if` 所在行的缩进再缩进一级，不以 `if` 本身的位置为准。

<div class='goodcode'></div>

```haskell
foo = if ....
    then ...
    else ...

foo = do
    someCode
    if condition
        then someMoreCode
        else someAlternativeCode

foo = bar $ \qux -> if predicate qux
    then doSomethingSilly
    else someOtherCode
```

嵌套的 do 块同样适用这条规则。

<div class='goodcode'></div>

```haskell
foo = do
    instruction <- decodeInstruction
    skip <- load Memory.skip
    if skip == 0x0000
        then do
            execute instruction
            addCycles $ instructionCycles instruction
        else do
            store Memory.skip 0x0000
            addCycles 1
```

**例外**。如果表达式很短，可以全部写在一行。

<div class='goodcode'></div>

```haskell
adjective n = if odd n then "odd" else "even"
```

<a id="List_Formatting"></a>

### 列表格式

跨行的列表采用“逗号前置”格式。

对于跨行的列表及其他由括号或花括号包围的结构，后续各行以逗号开头，结束括号独占一行。这适用于导出列表、导入列表、列表值、记录字段声明和记录值。

逻辑相关的多个值可以放在同一行，以逗号加空格分隔。

<div class='goodcode'></div>

```haskell
exceptions =
    [ InvalidStatusCode
    , MissingContentHeader
    , InternalServerError
    ]
```

<div class='goodcode'></div>

```haskell
data Person = Person
    { firstName :: !String  -- ^ First name
    , lastName  :: !String  -- ^ Last name
    , age       :: !Int     -- ^ Age
    } deriving (Eq, Show)
```

<div class='goodcode'></div>

```haskell
module CPU
    ( CpuState(..), powerOnState

    , zeroPage
    , bitN, bitV, bitD, bitI, bitZ, bitC

    , assignBit
    , assignZN

    , setZN, setAZN, setXZN, setYZN
    , setZVNbit, setACZVN, setCZN

    , fetch, store
    , clearBus
    , fetchIndirectAddr
    , nextPC, fetchPC

    , push, pull, pushAddr, pullAddr, pushP, pullP
    ) where
```

<a id="Operators_Punctuation"></a>

### 运算符与标点

所有运算符两侧各留一个空格。逗号和分号后留一个空格。反斜杠后不留空格。

<div class='goodcode'></div>

```haskell
sumSqDelta = dSumSqDelta + delta' * (val' - mean)

(rib', fib') = process updates rib

\s -> s ++ reverse s      -- note: \ is not an operator, no trailing space

quarterlyIncome `mod` 10  -- treat identifiers used as an operator the same

foldr (*) 1 list          -- treat operator in parenthesis as an identifier
```

对于运算符截段，未提供实参的一侧不要加空格。

<div class='goodcode'></div>

```haskell
map (++ " likes noodles") people
```

**例外**。对于由单字符值组成的元组和常用运算，如果有助于阅读，可以省略逗号或运算符后的空格。

<div class='goodcode'></div>

```haskell
swap (a,b) = (b,a)

foldl' (\v d -> 10*v + digitToInt d) 0

go n m (a:as) | m == a = go (n+1) m as
```

<a id="Parting_Words"></a>

## 结语

运用常识，*保持一致*。

编辑已有代码时，花几分钟看看周围代码的风格，并沿用它。

制定风格指南是为了给编程提供一套共同的表达方式，让大家能专注于你要表达的内容。这里给出通用规则，方便大家了解这套表达方式。局部风格也很重要。如果向文件中添加的代码和周围已有代码风格迥异，就会打断读者的阅读节奏。请尽量避免这种情况。

好了，关于如何写代码就说到这里。代码本身有趣得多，祝你写得开心！
