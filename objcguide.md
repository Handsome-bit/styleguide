# Google Objective-C 风格指南

> Objective-C 是对 C 语言的扩展，支持动态、面向对象的编程。它的设计目标是易用、易读，同时支持复杂的面向对象设计。它是 Apple 平台应用程序的主要开发语言之一。
>
> Apple 已经为 Objective-C 编写了一份出色且广受认可的 [Cocoa 编码指南](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)。阅读本指南时，请一并阅读该文档。
>
> 本文旨在介绍 Objective-C（以及 Objective-C++）的编码规范和实践。这些规范在其他项目和团队中长期演进，经过了实践检验。Google 开发的开源项目遵守本指南的要求。
>
> 注意，本指南并非 Objective-C 教程。我们假定读者熟悉这门语言。如果你刚开始学习 Objective-C 或需要复习，请阅读[使用 Objective-C 编程](https://developer.apple.com/library/mac/#documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html)。

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

## 原则

### 优先考虑读者的体验

代码库的生命周期往往很长，阅读代码花费的时间也多于编写代码的时间。我们明确选择优先改善普通软件工程师阅读、维护和调试代码库中代码的体验，编写时是否方便则居其次。例如，一段代码中如果出现令人意外或不寻常的行为，为读者留下文字提示就很有价值。

### 保持一致

当风格指南允许多种选择时，最好选定一种，避免混用。在整个代码库中始终采用同一种风格，让工程师可以专注于其他更重要的问题。一致性也有助于自动化，因为代码一致时，格式化或重构工具的开发和运行都会更高效。在很多情况下，出于“保持一致”而制定的规则归根结底就是“选一种，别再纠结”。在这些问题上，留出灵活性的潜在价值抵不过人们为此争论的成本。

### 与 Apple SDK 保持一致

与 Apple SDK 的 Objective-C 用法保持一致，和在自己的代码库中保持一致同样重要。如果某项 Objective-C 特性能解决问题，就有理由使用它。不过，有些语言特性和惯用法存在缺陷，或在设计时基于并不普遍成立的假设。此时，限制或禁止这些特性或惯用法是适当的。

### 每条风格规则都应值得遵守

一条风格规则必须有足够大的好处，才值得要求工程师记住它。衡量好处的基准是没有这条规则时的代码库。因此，即使某种做法危害很大，如果本就很少有人这样做，禁止它的收益仍然可能很小。这条原则主要解释了为什么没有制定某些规则。例如，goto 违反下文的多项原则，但因为极少出现，这里没有讨论它。

<a id="Example"></a>

## 示例

常言道，一个例子胜过千言万语。先看一个例子，感受一下这里的风格、间距和命名等约定。

以下头文件示例展示了 `@interface` 声明的正确注释和间距。

<div class='goodcode'></div>

```objectivec
#import <Foundation/Foundation.h>

#import "path/to/Bar.h"

/**
 * A sample class demonstrating good Objective-C style. All interfaces,
 * categories, and protocols (read: all non-trivial top-level declarations
 * in a header) MUST be commented. Comments must also be adjacent to the
 * object they're documenting.
 */
@interface Foo : NSObject

/** The retained Bar. */
@property(nonatomic) Bar *bar;

/** The current drawing attributes. */
@property(nonatomic, copy) NSDictionary<NSString *, NSNumber *> *attributes;

/**
 * Convenience creation method.
 * See -initWithBar: for details about @c bar.
 *
 * @param bar The Bar instance for fooing.
 * @return An instance of Foo.
 */
+ (instancetype)fooWithBar:(Bar *)bar;

/**
 * Initializes and returns a Foo object using the provided Bar instance.
 *
 * @param bar A Bar instance that represents a thing that does a thing.
 */
- (instancetype)initWithBar:(Bar *)bar NS_DESIGNATED_INITIALIZER;

/**
 * Does some work with @c blah.
 *
 * @param blah
 * @return YES if the work was completed; NO otherwise.
 */
- (BOOL)doWorkWithBlah:(NSString *)blah;

@end
```

以下源文件示例展示了接口的 `@implementation` 部分的正确注释和间距。

<div class='goodcode'></div>

```objectivec
#import "Shared/Util/Foo.h"

@implementation Foo {
  /** The string used for displaying "hi". */
  NSString *_string;
}

+ (instancetype)fooWithBar:(Bar *)bar {
  return [[self alloc] initWithBar:bar];
}

- (instancetype)init {
  // Classes with a custom designated initializer should always override
  // the superclass's designated initializer.
  return [self initWithBar:nil];
}

- (instancetype)initWithBar:(Bar *)bar {
  self = [super init];
  if (self) {
    _bar = [bar copy];
    _string = [[NSString alloc] initWithFormat:@"hi %d", 3];
    _attributes = @{
      @"color" : UIColor.blueColor,
      @"hidden" : @NO
    };
  }
  return self;
}

- (BOOL)doWorkWithBlah:(NSString *)blah {
  // Work should be done here.
  return NO;
}

@end
```

<a id="Naming"></a>

## 命名

在合理范围内，名称应尽量具有描述性。遵循标准 [Objective-C 命名规则](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)。

避免使用非标准缩写（包括非标准的首字母缩略词和首字母缩写）。不必为节省横向空间费心，让初读代码的人能立即理解代码更为重要。例如：

<div class='goodcode'></div>

```objectivec
// Good names.
int numberOfErrors = 0;
int completedConnectionsCount = 0;
tickets = [[NSMutableArray alloc] init];
userInfo = [someObject object];
port = [network port];
NSDate *gAppLaunchDate;
```

<div class='badcode'></div>

```objectivec
// Names to avoid.
int w;
int nerr;
int nCompConns;
tix = [[NSMutableArray alloc] init];
obj = [someObject object];
p = [network port];
```

任何类、分类、方法、函数或变量名中的首字母缩略词和[首字母缩写](https://en.wikipedia.org/wiki/Initialism)都应全部大写，即使位于名称开头也一样。这遵循了 Apple 的标准，即名称中的 URL、ID、TIFF、EXIF 等缩略词均使用全大写。

C 函数名和 typedef 名称应根据周围代码适当使用大写和驼峰命名法。

<a id="Inclusive_Language"></a>

### 包容性语言

所有代码，包括命名和注释，都应使用包容性语言。避免使用可能让其他程序员感到不受尊重或被冒犯的词语（如“master”和“slave”、“blacklist”和“whitelist”或“redline”），即使它们表面上也有中性含义。同样，除非在指代特定的人并使用本人的代词，否则应使用性别中立的语言。例如，对性别未指明的人使用“they”/“them”/“their”（即使是单数），对非人的事物使用“it”/“its”。

<a id="File_Names"></a>

### 文件名

文件名应反映其中实现的类名，大小写也要一致。

遵循所在项目的约定。

文件扩展名应符合下表的规定。

扩展名    | 类型
--------- | ---------------------------------
.h        | C/C++/Objective-C 头文件
.m        | Objective-C 实现文件
.mm       | Objective-C++ 实现文件
.cc       | 纯 C++ 实现文件
.c        | C 实现文件

如果文件中的代码可能跨项目共享或用于大型项目，应为文件选用不易重名的名称，通常包含项目或类的[前缀](#prefixes)。

分类的文件名应包含所扩展的类名，例如 GTMNSString+Utils.h 或 NSTextView+GTMAutocomplete.h。

<a id="prefixes"></a>

### 前缀

Objective-C 通常需要前缀，以免在全局命名空间中发生命名冲突。类、协议、全局函数和全局常量的名称一般应带前缀。前缀以一个大写字母开头，后跟一个或多个大写字母或数字。

警告：Apple 保留了双字母前缀，参见[《使用 Objective-C 编程》中的约定](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Conventions/Conventions.html)，因此最佳实践是使用至少三个字符的前缀。

<div class='goodcode'></div>

```objectivec
/** An example error domain. */
GTM_EXTERN NSString *GTMExampleErrorDomain;

/** Gets the default time zone. */
GTM_EXTERN NSTimeZone *GTMGetDefaultTimeZone();

/** An example delegate. */
@protocol GTMExampleDelegate <NSObject>
@end

/** An example class. */
@interface GTMExample : NSObject
@end

```

<a id="Class_Names"></a>

### 类名

类名（以及分类名和协议名）应以大写字母开头，使用大小写混排来区分单词。

多个应用共享的代码中，类和协议必须有合适的[前缀](#prefixes)（如 GTMSendMessage）。其他类和协议也建议加前缀，但不强制。

<a id="Category_Names"></a>

### 分类命名

分类名应以合适的[前缀](#prefixes)开头，表明该分类属于某个项目，或可供所有项目使用。

分类的源文件名应以被扩展的类名开头，后接加号和分类名，例如 `NSString+GTMParsing.h`。分类中的方法名应以分类名前缀的小写形式加下划线开头（如 `gtm_myCategoryMethodOnAString:`），以防在 Objective-C 的全局命名空间中产生冲突。

类名与分类的左圆括号之间应有一个空格。

<div class='goodcode'></div>

```objectivec
// UIViewController+GTMCrashReporting.h

/** A category that adds metadata to include in crash reports to UIViewController. */
@interface UIViewController (GTMCrashReporting)

/** A unique identifier to represent the view controller in crash reports. */
@property(nonatomic, setter=gtm_setUniqueIdentifier:) int gtm_uniqueIdentifier;

/** Returns an encoded representation of the view controller's current state. */
- (nullable NSData *)gtm_encodedState;

@end
```

如果某个类不与其他项目共享，扩展它的分类可以省略分类名前缀和方法名前缀。

<div class='goodcode'></div>

```objectivec
/** This category extends a class that is not shared with other projects. */
@interface XYZDataObject (Storage)
- (NSString *)storageIdentifier;
@end
```

<a id="Objective-C_Method_Names"></a>

### Objective-C 方法名

方法名和参数名通常以小写字母开头，随后使用大小写混排。

名称中各部分的大小写都要正确，开头也不例外。

<div class='goodcode'></div>

```objectivec
+ (NSURL *)URLWithString:(NSString *)URLString;
```

方法名应尽可能读起来像一句话，因此应选择与方法名连起来通顺的参数名。Objective-C 方法名往往很长，但好处是整段代码几乎可以当作文章来读，许多实现注释也就没有必要了。

从第二个参数名开始，只有在确实需要澄清方法含义或行为时，才使用“with”“from”“to”等介词和连词。

<div class='goodcode'></div>

```objectivec
- (void)addTarget:(id)target action:(SEL)action;                          // GOOD; no conjunction needed
- (CGPoint)convertPoint:(CGPoint)point fromView:(UIView *)view;           // GOOD; conjunction clarifies parameter
- (void)replaceCharactersInRange:(NSRange)aRange
            withAttributedString:(NSAttributedString *)attributedString;  // GOOD.
```

如果方法返回接收者的某个属性，就以该属性命名方法。

<div class='goodcode'></div>

```objectivec
/** Returns this instance's sandwich. */
- (Sandwich *)sandwich;      // GOOD.

- (CGFloat)height;           // GOOD.

// GOOD; Returned value is not an attribute.
- (UIBackgroundTaskIdentifier)beginBackgroundTask;
```

<div class='badcode'></div>

```objectivec
- (CGFloat)calculateHeight;  // AVOID.
- (id)theDelegate;           // AVOID.
```

访问器方法应与获取的对象同名，但不应加上 `get` 前缀。例如：

<div class='goodcode'></div>

```objectivec
- (id)delegate;     // GOOD.
```

<div class='badcode'></div>

```objectivec
- (id)getDelegate;  // AVOID.
```

若布尔值访问器采用形容词命名，其方法名以 `is` 开头，但对应的属性名省略 `is`。

点语法只用于属性名，不用于方法名。

<div class='goodcode'></div>

```objectivec
@property(nonatomic, getter=isGlorious) BOOL glorious;
// The method for the getter of the property above is:
// - (BOOL)isGlorious;

BOOL isGood = object.glorious;      // GOOD.
BOOL isGood = [object isGlorious];  // GOOD.
```

<div class='badcode'></div>

```objectivec
BOOL isGood = object.isGlorious;    // AVOID.
```

<div class='goodcode'></div>

```objectivec
NSArray<Frog *> *frogs = [NSArray<Frog *> arrayWithObject:frog];
NSEnumerator *enumerator = [frogs reverseObjectEnumerator];  // GOOD.
```

<div class='badcode'></div>

```objectivec
NSEnumerator *enumerator = frogs.reverseObjectEnumerator;    // AVOID.
```

有关 Objective-C 命名的更多细节，参见 [Apple 的方法命名指南](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/Articles/NamingMethods.html#//apple_ref/doc/uid/20001282-BCIGIJJF)。

这些规则仅适用于 Objective-C 方法。C++ 方法名继续遵循 C++ 风格指南中的规定。

<a id="Function_Names"></a>

### 函数名

函数名应以大写字母开头，每个新单词的首字母都大写（也称“[驼峰命名法](https://en.wikipedia.org/wiki/Camel_case)”或“帕斯卡命名法”）。

<div class='goodcode'></div>

```objectivec
static void AddTableEntry(NSString *tableEntry);
static BOOL DeleteFile(const char *filename);
```

由于 Objective-C 不提供命名空间，未声明为 static 的函数应带有[前缀](#prefixes)，尽可能降低命名冲突的概率。

<div class='goodcode'></div>

```objectivec
GTM_EXTERN NSTimeZone *GTMGetDefaultTimeZone();
GTM_EXTERN NSString *GTMGetURLScheme(NSURL *URL);
```

<a id="Variable_Names"></a>

### 变量名

变量名通常以小写字母开头，使用大小写混排来区分单词。

实例变量以下划线开头。文件作用域变量或全局变量带有 `g` 前缀。例如 `myLocalVariable`、`_myInstanceVariable`、`gMyGlobalVariable`。

<a id="Common_Variable_Names"></a>

#### 通用变量名

读者应能从名称推断出变量类型，但不要用匈牙利命名法标记语法属性，如变量的静态类型（int 或指针）。

应尽量少在方法或函数作用域之外声明文件作用域变量或全局变量（这里不包括常量）。这类变量应带有 `g` 前缀。

<div class='goodcode'></div>

```objectivec
static int gGlobalCounter;
```

<a id="Instance_Variables"></a>

#### 实例变量

实例变量名采用大小写混排，并应以下划线开头，如 `_usernameTextField`。

注意：Google 以前约定 Objective-C 实例变量以下划线结尾。为保持项目代码库内部一致，已有项目可以选择在新代码中继续使用尾随下划线。每个类内部都应统一采用前导下划线或尾随下划线。

<a id="Constants"></a>

#### 常量

常量符号（用 const 声明的全局变量和 static 变量，以及用 #define 创建的常量）应采用大小写混排来区分单词。

全局常量和文件作用域常量应带有合适的[前缀](#prefixes)。

<div class='goodcode'></div>

```objectivec
/** The domain for GTL service errors. */
GTL_EXTERN NSString *const GTLServiceErrorDomain;

/** An enumeration of GTL service error codes. */
typedef NS_ENUM(int32_t, GTLServiceError) {
  /** An error code indicating that a query result was missing. */
  GTLServiceErrorQueryResultMissing = -3000,
  /** An error code indicating that the query timed out. */
  GTLServiceErrorQueryTimedOut      = -3001,
};
```

由于 Objective-C 不提供命名空间，具有外部链接性的常量应带有可尽量减少命名冲突的前缀，典型形式如 `ClassNameConstantName` 或 `ClassNameEnumName`。

为了与 Swift 代码互操作，枚举值名称应在 typedef 名称的基础上扩展。

<div class='goodcode'></div>

```objectivec
/** An enumeration of supported display tinges. */
typedef NS_ENUM(int32_t, DisplayTinge) {
  DisplayTingeGreen = 1,
  DisplayTingeBlue = 2,
};
```

在实现文件中声明的静态存储期常量，可以单独用小写 k 作为前缀。

<div class='goodcode'></div>

```objectivec
static const int kFileCount = 12;
static NSString *const kUserKey = @"kUserKey";
```

注意：以前的约定是公开常量名以小写 k 开头，后接项目专属的[前缀](#prefixes)。现在不再推荐这种做法。

<a id="Types_and_Declarations"></a>

## 类型与声明

<a id="Forward_Declarations"></a>

### 避免前向声明

避免对类型使用前向声明，除非必须借此消除同一模块内类型之间的循环依赖。

前向声明有以下问题。

*   将头文件导入 Swift 时会引发问题。
*   可能掩盖类型重命名时出现的问题。

<div class='goodcode'></div>

```objectivec
#import "Path/To/Foo.h"

void CallWithAFoo(Foo *);  // GOOD.
...
```

<div class='goodcode'></div>

```objectivec
@class Foo;  // GOOD to break circular dependency

@protocol FooDelegate
- (void)handleACallFromAFoo:(Foo *)foo;
@end

@interface Foo : NSObject
@property(weak) FooDelegate *delegate;
@end
...
```

<div class='badcode'></div>

```objectivec
@class Foo;  // AVOID.

void CallWithAFoo(Foo *foo);
...
```

<a id="Method_Declarations"></a>

### 方法声明

如[示例](#Example)所示，在 `@interface` 声明中，建议依次声明属性、类方法、初始化方法，最后声明实例方法。类方法部分应先列出便捷构造方法。

<a id="Local_Variables"></a>

### 局部变量

将变量声明在切实可行的最小作用域内，靠近使用处，并在声明时初始化。

<div class='goodcode'></div>

```objectivec
CLLocation *location = [self lastKnownLocation];
for (int meters = 1; meters < 10; meters++) {
  reportFrogsWithinRadius(location, meters);
}
```

有时出于效率考虑，在使用变量的作用域之外声明它会更合适。下面的例子将 meters 的声明和初始化分开，而且每次循环都无谓地发送 lastKnownLocation 消息。

<div class='badcode'></div>

```objectivec
int meters;                                         // AVOID.
for (meters = 1; meters < 10; meters++) {
  CLLocation *location = [self lastKnownLocation];  // AVOID.
  reportFrogsWithinRadius(location, meters);
}
```

启用自动引用计数时，指向 Objective-C 对象的强指针和弱指针都会自动初始化为 `nil`，因此这些常见情形无须显式初始化为 `nil`。不过，许多 Objective-C 指针类型*不会*自动初始化，包括用 `__unsafe_unretained` 所有权限定符声明的对象指针和 CoreFoundation 对象指针类型。如有疑问，优先初始化所有 Objective-C 局部变量。

### 静态变量

实现文件中的文件作用域变量或常量如果无须在文件外部引用，就将其声明为 static（Objective-C++ 中也可放在匿名命名空间里）。不要在 .h 文件中声明具有静态存储期的文件作用域变量或常量（Objective-C++ 中也不要在匿名命名空间里声明）。

<div class='goodcode'></div>

```objectivec
// file: Foo.m
static const int FOORequestLimit = 5;
```

<div class='badcode'></div>

```objectivec
// file: Foo.h
static const int FOORequestLimit = 5;  // AVOID.
```

<a id="Unsigned_Integers"></a>

### 无符号整数

除非要匹配系统接口使用的类型，否则避免使用无符号整数。

使用无符号整数进行数学运算或向下计数至零时，容易出现隐蔽的错误。除非要匹配系统接口中的 NSUInteger，否则数学表达式只使用有符号整数。

<div class='goodcode'></div>

```objectivec
NSUInteger numberOfObjects = array.count;
for (NSInteger counter = numberOfObjects - 1; counter >= 0; --counter)
```

<div class='badcode'></div>

```objectivec
for (NSUInteger counter = numberOfObjects - 1; counter >= 0; --counter)  // AVOID.
```

标志和位掩码可以使用无符号整数，不过 NS_OPTIONS 或 NS_ENUM 往往更合适。

<a id="Types_with_Inconsistent_Sizes"></a>

### 大小因平台而异的类型

注意，long、NSInteger、NSUInteger 和 CGFloat 在 32 位和 64 位构建中的大小不同。需要匹配系统接口时可以使用这些类型，但对于要求精确大小的 API（如 proto API）则应避免使用。

<div class='goodcode'></div>

```objectivec
int32_t scalar1 = proto.intValue;

int64_t scalar2 = proto.longValue;

NSUInteger numberOfObjects = array.count;

CGFloat offset = view.bounds.origin.x;
```

<div class='badcode'></div>

```objectivec
NSInteger scalar2 = proto.longValue;  // AVOID.
```

文件和缓冲区的大小经常超出 32 位的限制，因此应使用 `int64_t` 声明，不用 `long`、`NSInteger` 或 `NSUInteger`。

<a id="Floating_Point_Constants"></a>

#### 浮点常量

定义 `CGFloat` 常量时，请注意以下几点。

过去，面向 32 位平台的项目可能需要使用 `float` 字面量（带 `f` 后缀的数字），以避免类型转换警告。

现在 Google 的所有 iOS 项目都只面向 64 位运行时，因此 `CGFloat` 常量可以省略后缀（使用 `double` 值）。不过，为与旧代码保持一致，团队可以选择继续使用 `float` 数字，直到最终全面迁移到 `double` 值。避免在同一段代码中混用 `float` 和 `double` 值。

<div class='goodcode'></div>

```objectivec
// Good since CGFloat is double
static const CGFloat kHorizontalMargin = 8.0;
static const CGFloat kVerticalMargin = 12.0;

// This is OK as long as all values for CGFloat constants in your project are float
static const CGFloat kHorizontalMargin = 8.0f;
static const CGFloat kVerticalMargin = 12.0f;
```

<div class='badcode'></div>

```objectivec
// Avoid a mixture of float and double constants
static const CGFloat kHorizontalMargin = 8.0f;
static const CGFloat kVerticalMargin = 12.0;
```

<a id="Comments"></a>

## 注释

注释对保持代码可读性至关重要。以下规则说明哪些内容应当加注释，以及注释应该写在哪里。不过请记住，虽然注释很重要，最好的代码本身就能说明意图。为类型和变量取合理的名称，远胜于先用晦涩的名称再设法用注释解释。

注意标点、拼写和语法。文笔流畅的注释比写得糟糕的注释更易读。

注释应像叙述性文章一样易读，大小写和标点都要正确。很多时候，完整句子比片段更易读。较短的注释（如代码行尾的注释）有时可以不那么正式，但应保持风格一致。

写注释时，想想你的读者，也就是下一个需要理解你代码的贡献者。别吝惜笔墨，下一个人说不定就是你！

<a id="File_Comments"></a>

### 文件注释

文件可以在开头介绍其内容。

每个文件可以依次包含以下内容。

*   必要时加入标准许可声明。根据项目所用的许可证选择适当的模板。
*   必要时简要描述文件内容。

如果大幅修改了带作者署名行的文件，可以考虑删除署名行，因为版本历史已经提供了更详细准确的作者记录。

<a id="Declaration_Comments"></a>

### 声明注释

每个有一定复杂度的接口，无论公开还是私有，都应配有注释，说明其用途以及在整体设计中的作用。

应使用注释记录类、属性、实例变量、函数、分类、协议声明和枚举。

<div class='goodcode'></div>

```objectivec
/**
 * A delegate for NSApplication to handle notifications about app
 * launch and shutdown. Owned by the main app controller.
 */
@interface MyAppDelegate : NSObject {
  /**
   * The background task in progress, if any. This is initialized
   * to the value UIBackgroundTaskInvalid.
   */
  UIBackgroundTaskIdentifier _backgroundTaskID;
}

/** The factory that creates and manages fetchers for the app. */
@property(nonatomic) GTMSessionFetcherService *fetcherService;

@end
```

鼓励为接口使用 [Doxygen](https://doxygen.nl) 风格的注释，因为 Xcode 会解析它们并显示格式化的文档。[Doxygen 命令](https://www.doxygen.nl/manual/commands.html)种类繁多，同一项目内的用法要一致。

如果已经在文件顶部的注释中详细介绍了某个接口，可以只写一句“完整说明见文件顶部注释”，但务必有一条注释。

此外，每个方法都应有注释，说明其功能、参数、返回值、对线程或队列的假设以及任何副作用。公开方法的文档注释应放在头文件中，有一定复杂度的私有方法则应将文档注释紧放在方法之前。

方法和函数注释使用描述式（“Opens the file”），避免祈使式（“Open the file”）。注释描述函数的功能，无须命令函数做什么。

如果类、属性或方法对线程的使用有任何假设，请记录下来。如果多个线程可以访问同一个类实例，更要仔细记录多线程使用时的规则和不变量。

属性和实例变量的任何哨兵值，如 `nullptr` 或 `-1`，都应写入注释。

声明注释解释方法或函数的用法。解释方法或函数如何实现的注释应与实现放在一起，不要写在声明处。

如果注释无法提供方法名之外的额外信息，可以省略测试用例类和测试方法的声明注释。测试中的工具方法或测试专用类（如辅助类）应加注释。

<a id="Implementation_Comments"></a>

### 实现注释

为棘手、微妙或复杂的代码段提供解释性注释。

<div class='goodcode'></div>

```objectivec
// Set the property to nil before invoking the completion handler to
// avoid the risk of reentrancy leading to the callback being
// invoked again.
CompletionHandler handler = self.completionHandler;
self.completionHandler = nil;
handler();
```

有帮助时，也要用注释说明曾经考虑或放弃的实现方案。

行尾注释与代码之间应至少留 2 个空格。如果连续多行都有注释，将它们对齐通常更易读。

<div class='goodcode'></div>

```objectivec
[self doSomethingWithALongName];  // Two spaces before the comment.
[self doSomethingShort];          // More spacing to align the comment.
```

<a id="Disambiguating_Symbols"></a>

### 消除符号歧义

如果需要避免歧义，优先用反引号或竖线括起注释中的变量名和符号，少用引号或直接将符号写进句子里。

在 Doxygen 风格的注释中，优先使用等宽文本命令标明符号，如 [`@c`](https://www.doxygen.nl/manual/commands.html#cmdc)。

当符号恰好是常用词，可能使句子读起来像有语病时，加上定界符有助于读者理解。常见的例子是符号 `count`：

<div class='goodcode'></div>

```objectivec
// Sometimes `count` will be less than zero.
```

引用本身已经含有引号的内容时也是如此。

<div class='goodcode'></div>

```objectivec
// Remember to call `StringWithoutSpaces("foo bar baz")`
```

如果一眼就能看出某个名称是符号，则不需要反引号或竖线。

<div class='goodcode'></div>

```objectivec
// This class serves as a delegate to GTMDepthCharge.
```

Doxygen 格式也适合标明符号。

<div class='goodcode'></div>

```objectivec
/** @param maximum The highest value for @c count. */
```

<a id="Object_Ownership"></a>

### 对象所有权

对于不受 ARC 管理的对象，如果指针所有权模型不符合最常见的 Objective-C 惯用法，请尽量明确说明。

<a id="Manual_Reference_Counting"></a>

#### 手动引用计数

指向 NSObject 派生对象的实例变量默认视为持有对象。如果实例变量不持有对象，应在注释中注明为弱引用，或用 `__weak` 生命周期限定符声明。

一个例外是 Mac 软件中标为 `@IBOutlets` 的实例变量，默认视为不持有对象。

如果实例变量是指向 Core Foundation、C++ 等非 Objective-C 对象的指针，声明时始终应通过 strong 和 weak 注释表明哪些指针持有对象，哪些不持有。即使构建时启用了自动引用计数，Core Foundation 和其他非 Objective-C 对象的指针也需要显式管理内存。

强引用和弱引用声明示例：

<div class='goodcode'></div>

```objectivec
@interface MyDelegate : NSObject

@property(nonatomic) NSString *doohickey;
@property(nonatomic, weak) NSString *parent;

@end


@implementation MyDelegate {
  IBOutlet NSButton *_okButton;  // Normal NSControl; implicitly weak on Mac only

  AnObjcObject *_doohickey;  // My doohickey
  __weak MyObjcParent *_parent;  // To send messages back (owns this instance)

  // non-NSObject pointers...
  CWackyCPPClass *_wacky;  // Strong, some cross-platform object
  CFDictionaryRef *_dict;  // Strong
}
@end
```

<a id="Automatic_Reference_Counting"></a>

#### 自动引用计数

使用 ARC 时，对象所有权和生命周期都很明确，因此自动持有的对象无须额外注释。

<a id="C_Language_Features"></a>

## C 语言特性

<a id="Macros"></a>

### 宏

避免使用宏，尤其是在可以用 `const` 变量、枚举、Xcode 代码片段或 C 函数替代时。

宏会使你看到的代码和编译器看到的代码不同。现代 C 已无须按传统方式用宏定义常量和工具函数。只有在没有其他解决方案时才应使用宏。

需要宏时，请使用唯一的名称，避免编译单元内出现符号冲突。可行时，在使用后取消宏定义（`#undefining`），限制其作用范围。

宏名应采用 `SHOUTY_SNAKE_CASE`，即字母全部大写，单词间用下划线分隔。函数式宏可以采用 C 函数的命名惯例。不要定义看起来像 C 或 Objective-C 关键字的宏。

<div class='goodcode'></div>

```objectivec
#define GTM_EXPERIMENTAL_BUILD ...      // GOOD

// Assert unless X > Y
#define GTM_ASSERT_GT(X, Y) ...         // GOOD, macro style.

// Assert unless X > Y
#define GTMAssertGreaterThan(X, Y) ...  // GOOD, function style.
```

<div class='badcode'></div>

```objectivec
#define kIsExperimentalBuild ...        // AVOID

#define unless(X) if(!(X))              // AVOID
```

避免使用展开后形成不完整或不配对的 C 或 Objective-C 结构的宏。避免使用引入作用域或可能使块捕获值的行为不明显的宏。

避免在头文件中用宏生成供公开 API 使用的类、属性或方法定义。这样只会让代码难懂，语言本身已经有更好的做法。

避免使用生成方法实现的宏，也避免使用声明变量供宏外后续代码使用的宏。宏不应通过隐藏变量声明的位置和方式使代码难以理解。

<div class='badcode'></div>

```objectivec
#define ARRAY_ADDER(CLASS) \
  -(void)add ## CLASS ## :(CLASS *)obj toArray:(NSMutableArray *)array

ARRAY_ADDER(NSString) {
  if (array.count > 5) {              // AVOID -- where is 'array' defined?
    ...
  }
}
```

可接受的宏用法包括按构建设置有条件地编译断言宏和调试日志宏，这些宏通常不会编入发布版本。

### `nullptr` 和 `NULL`

尽可能优先使用 [`nullptr`](https://en.cppreference.com/c/language/nullptr)，少用 `NULL`。

除 Objective-C 对象指针和 Objective-C 类指针外，一般对所有指针类型都优先使用 `nullptr` 作为空指针常量。不支持 C23 时，应用 `NULL` 代替 `nullptr`。

<a id="Nonstandard_Extensions"></a>

### 非标准扩展

除非另有说明，不得使用 C/Objective-C 的非标准扩展。

编译器支持多种不属于标准 C 的扩展，例如复合语句表达式（如 `foo = ({ int x; Bar(&x); x })`）。

#### `__typeof__` 关键字

如果写出类型无助于读者理解，允许使用 `__typeof__` 关键字。与其他类似关键字（如 `typeof` 关键字）相比，鼓励使用 `__typeof__` 关键字，因为所有语言变体都支持它。

<div class='goodcode'></div>

```objectivec
  __weak __typeof__(self) weakSelf = self;
```

<div class='badcode'></div>

```objectivec
  __typeof__(data) copiedData = [data copy];  // AVOID.
  __weak typeof(self) weakSelf = self;        // AVOID.
```

#### `__auto_type` 关键字与类型推导

只有块指针或函数指针类型的局部变量才能使用 `__auto_type` 关键字推导类型。如果已有表示相应块或指针类型的 typedef，请避免类型推导。

<div class='goodcode'></div>

```objectivec
__auto_type block = ^(NSString *arg1, int arg2) { ... };
__auto_type functionPointer = &MyFunction;

typedef void(^SignInCallback)(Identity *, NSError *);
SignInCallback signInCallback = ^(Identity *identity, NSError *error) { ... };
```

<div class='badcode'></div>

```objectivec
__auto_type button = [self createButtonForInfo:info];
__auto_type viewController = [[MyCustomViewControllerClass alloc] initWith...];

typedef void(^SignInCallback)(Identity *, NSError *);
__auto_type signInCallback = ^(Identity *identity, NSError *error) { ... };
```

#### 获准使用的非标准扩展

*   允许使用 `__attribute__` 关键字，因为 Apple 的 API 声明中使用了它。
*   允许使用条件运算符的二元形式 `A ?: B`。

<a id="Cocoa_and_Objective-C_Features"></a>

## Cocoa 和 Objective-C 特性

<a id="Identify_Designated_Initializer"></a>

### 标明指定初始化方法

明确标明类的一个或多个指定初始化方法。

明确标明类的指定初始化方法对派生子类很重要。这样，子类就可以重写一部分初始化方法，用来初始化子类状态或调用子类提供的新指定初始化方法。明确标明指定初始化方法也便于跟踪和调试初始化代码。

优先用指定初始化方法的特性标注（如 `NS_DESIGNATED_INITIALIZER`）来标明指定初始化方法。无法使用这类特性时，在注释中注明。除非有充分理由或明确要求需要多个指定初始化方法，否则优先只提供一个。

通过[重写父类的指定初始化方法](#Override_Designated_Initializer)支持从父类继承的初始化方法，确保所有继承的方法最终都经过子类的指定初始化方法。如果有充分理由或明确要求不支持某个继承来的初始化方法，可以添加可用性特性标注（如 `NS_UNAVAILABLE`），不鼓励使用。请注意，仅靠可用性特性并不能完全防止无效初始化。

<a id="Override_Designated_Initializer"></a>

### 重写指定初始化方法

编写需要新指定初始化方法的子类时，务必重写父类的所有指定初始化方法。

在类上声明指定初始化方法时，请记住，除非另有声明，父类中所有原本被视为指定初始化方法的方法，到了子类中都会变成便捷初始化方法。未重写父类的指定初始化方法，可能导致通过父类初始化方法进行无效初始化，引发错误。为避免无效初始化，确保便捷初始化方法最终调用指定初始化方法。

<a id="Overridden_NSObject_Method_Placement"></a>

### 重写的 NSObject 方法的放置位置

将重写的 NSObject 方法放在 `@implementation` 的开头。

这通常适用于 `init...`、`copyWithZone:` 和 `dealloc` 等方法，但不限于这些。`init...` 方法应放在一起，包括那些没有重写 `NSObject` 方法的 `init...` 方法，之后再放其他典型的 `NSObject` 方法，如 `description`、`isEqual:` 和 `hash`。

用于创建实例的便捷类工厂方法可以放在 `NSObject` 方法之前。

<a id="Initialization"></a>

### 初始化

不要在 `init` 方法中将实例变量初始化为 `0` 或 `nil`，这样做是多余的。

对象刚分配好内存时，所有实例变量（isa 除外）都已[初始化为](https://developer.apple.com/library/mac/documentation/General/Conceptual/CocoaEncyclopedia/ObjectAllocation/ObjectAllocation.html) `0`，因此不要在 init 方法中再次将变量初始化为 `0` 或 `nil`，徒增冗余。

<a id="Instance_Variables_In_Headers_Should_Be_@protected_or_@private"></a>

### 头文件中的实例变量应为 @protected 或 @private

实例变量通常应在实现文件中声明，或由属性自动合成。如果在头文件中声明实例变量，应标记为 `@protected` 或 `@private`。

<div class='goodcode'></div>

```objectivec
@interface MyClass : NSObject {
 @protected
  id _myInstanceVariable;
}
@end
```

<a id="Avoid_+new"></a>

### 不要使用 +new

不要调用 `NSObject` 的类方法 `new`，也不要在子类中重写该方法。`+new` 很少使用，其用法与初始化方法差异很大。请使用 `+alloc` 和 `-init` 方法创建由调用方持有的对象。

<a id="Keep_the_Public_API_Simple"></a>

### 保持公开 API 简单

让类保持简单，避免包罗万象的 API。如果方法无须公开，就不要将其放入公开接口。

与 C++ 不同，Objective-C 不区分公开和私有方法，可以向对象发送任意消息。因此，除非确实预计类的使用者会用到某个方法，否则避免将它放入公开 API。这样可以降低该方法在你意料之外被调用的可能性。这也适用于重写父类的方法。

由于内部方法并非真正私有，很容易意外重写父类的“私有”方法，从而制造极难排查的错误。一般来说，私有方法的名称应当足够独特，防止子类无意中重写它们。

<a id="#import_and_#include"></a>

### #import 和 #include

Objective-C 和 Objective-C++ 头文件用 `#import`，C/C++ 头文件用 `#include`。

C/C++ 头文件用 `#include` 包含其他 C/C++ 头文件。对 C/C++ 头文件使用 `#import` 会阻止之后再通过 `#include` 包含它，可能导致意外的编译行为。

C/C++ 头文件应自行使用 `#define` [防止重复包含](cppguide.md#The__define_Guard)。

<a id="Order_of_Includes"></a>

### 头文件的包含顺序

标准顺序是相关头文件、操作系统头文件、语言库头文件，最后是分组排列的其他依赖项头文件。

相关头文件排在其他头文件之前，以确保它没有隐藏依赖。对于实现文件，相关头文件就是对应的头文件。对于测试文件，相关头文件是包含被测接口的头文件。

各非空头文件组之间留一个空行。组内应按字母顺序排列。

导入头文件时，使用相对于项目源代码目录的路径。

<div class='goodcode'></div>

```objectivec
// The related header.
#import "ProjectX/BazViewController.h"

// Operating system headers.
#import <Foundation/Foundation.h>

// Language library headers.
#include <unistd.h>
#include <vector>

// Groups of headers for other dependencies.
#include "base/basictypes.h"
#include "base/integral_types.h"
#import "base/mac/FOOComplexNumberSupport.h"
#include "util/math/mathutil.h"

#import "ProjectX/BazModel.h"
#import "Shared/Util/Foo.h"
```

<a id="Use_Umbrella_Headers_for_System_Frameworks"></a>

### 系统框架使用总括头文件

对于系统框架和系统库，导入总括头文件，避免逐个包含文件。

虽然从 Cocoa 或 Foundation 等框架中单独包含系统头文件看起来很有吸引力，但实际上，包含顶层根框架能减少编译器的工作量。根框架通常已经预编译，加载速度快得多。另外请记住，Objective-C 框架使用 `@import` 或 `#import`，不用 `#include`。

<div class='goodcode'></div>

```objectivec
@import UIKit;     // GOOD.
#import <Foundation/Foundation.h>     // GOOD.
```

<div class='badcode'></div>

```objectivec
#import <Foundation/NSArray.h>        // AVOID.
#import <Foundation/NSString.h>
...
```

### 避免在初始化方法和 `-dealloc` 中向当前对象发送消息

初始化方法和 `-dealloc` 中的代码应尽可能避免调用实例方法。

父类的初始化先于子类完成。在所有类都获得初始化自身实例状态的机会之前，对 self 的任何方法调用都可能导致子类操作尚未初始化的实例状态。

`-dealloc` 也有类似问题，其中的方法调用可能使某个类操作已被释放的状态。

有一种不太明显的情况是属性访问器。它们像其他任何选择子一样，都可以被重写。只要可行，在初始化方法和 `-dealloc` 中就直接给实例变量赋值或释放它们，避免依赖访问器。

<div class='goodcode'></div>

```objectivec
- (instancetype)init {
  self = [super init];
  if (self) {
    _bar = 23;  // GOOD.
  }
  return self;
}
```

将通用初始化代码提取为辅助方法时，应注意以下问题。

-   子类可以有意重写这些方法，也可能因命名冲突而意外重写它们。
-   编辑辅助方法时，可能不容易看出这段代码会在初始化方法中执行。

<div class='badcode'></div>

```objectivec
- (instancetype)init {
  self = [super init];
  if (self) {
    self.bar = 23;  // AVOID.
    [self sharedMethod];  // AVOID. Fragile to subclassing or future extension.
  }
  return self;
}
```

<div class='goodcode'></div>

```objectivec
- (void)dealloc {
  [_notifier removeObserver:self];  // GOOD.
}
```

<div class='badcode'></div>

```objectivec
- (void)dealloc {
  [self removeNotifications];  // AVOID.
}
```

有些常见情况下，类在初始化时可能需要使用父类提供的属性和方法。这在派生自 UIKit、AppKit 等基类的类中很常见。决定是否破例时，请结合自己的判断和对常见实践的了解。

### 避免重复访问属性

代码应避免重复访问属性。如果预计属性值不会改变，又需要多次使用，优先将该值赋给局部变量。

<div class='goodcode'></div>

```objc
UIView *view = self.view;
UIScrollView *scrollView = self.scrollView;
[scrollView.leadingAnchor constraintEqualToAnchor:view.leadingAnchor].active = YES;
[scrollView.trailingAnchor constraintEqualToAnchor:view.trailingAnchor].active = YES;
```

<div class='badcode'></div>

```objc
[self.scrollView.leadingAnchor constraintEqualToAnchor:self.view.leadingAnchor].active = YES;
[self.scrollView.trailingAnchor constraintEqualToAnchor:self.view.trailingAnchor].active = YES;
```

反复引用链式属性调用时，优先将重复表达式的结果保存到局部变量。

<div class='badcode'></div>

```objc
foo.bar.baz.field1 = 10;
foo.bar.baz.field2 = @"Hello";
foo.bar.baz.field3 = 2.71828183;
```

<div class='goodcode'></div>

```objc
Baz *baz = foo.bar.baz;
baz.field1 = 10;
baz.field2 = @"Hello";
baz.field3 = 2.71828183;
```

重复访问相同属性会多次分派消息以获取同一个值。在 ARC 下还需要持有和释放每次返回的对象。编译器无法优化掉这些多余操作，导致执行速度变慢，二进制文件体积明显增大。

<a id="Mutables_Copies_Ownership"></a>

### 可变对象、复制与所有权

在 [Foundation 及其他同时含有不可变子类和可变子类的层次结构](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html)中，只要遵守不可变类型的约定，就可以用可变子类替代不可变类型。

这种替代最常见于所有权转移，尤其是返回值的所有权转移。这时无须额外复制，直接返回可变子类的实例效率更高。[调用方应按声明的类型对待返回值](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW67)，因此之后会将该返回值视为不可变对象。

<div class='goodcode'></div>

```objectivec
- (NSArray *)listOfThings {
  NSMutableArray *generatedList = [NSMutableArray array];
  for (NSInteger i = 0; i < _someLimit; i++) {
    [generatedList addObject:[self thingForIndex:i]];
  }
  // Copy not necessary, ownership of generatedList is transferred.
  return generatedList;
}
```

如果某个类只有可变版本，只要所有权转移明确，这条规则同样适用。proto 就是常见的例子。

<div class='goodcode'></div>

```objectivec
- (SomeProtoMessage *)someMessageForValue:(BOOL)value {
  SomeProtoMessage *message = [SomeProtoMessage message];
  message.someValue = value;
  return message;
}
```

只要可变实参在方法调用期间不发生变化，就无须为了匹配被调用方法的签名而创建局部不可变副本。被调用的方法应按声明的类型对待参数，如果打算在调用结束后继续持有这些参数，就要进行[防御性复制](#Defensive_Copies)（[Apple 称之为“快照”](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW68)）。

<div class='badcode'></div>

```objectivec
NSMutableArray *updatedThings = [NSMutableArray array];
[updatedThings addObject:newThing];
[_otherManager updateWithCurrentThings:[updatedThings copy]];  // AVOID
```

<a id="Defensive_Copies"></a>
<a id="Setters_copy_NSStrings"></a>

### 复制可能发生变化的对象

代码接收并持有集合或其他有[可变版本](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html)的类型时，应考虑传入对象可能是可变的，因此应持有其不可变或可变副本，避免持有原对象。尤其是初始化方法和设值器，[对于类型存在可变版本的对象，应复制而非直接持有](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW68)。

自动合成的访问器应使用 `copy` 关键字，以确保生成的代码符合上述预期。

注意：[属性关键字 `copy` 只影响自动合成的设值器，不影响取值器](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjectiveC/Chapters/ocProperties.html#//apple_ref/doc/uid/TP30001163-CH17-SW27)。由于属性关键字不影响对实例变量的直接访问，自定义访问器必须自行实现相同的复制语义。

<div class='goodcode'></div>

```objectivec
@property(nonatomic, copy) NSString *name;
@property(nonatomic, copy) NSSet<FilterThing *> *filters;

- (instancetype)initWithName:(NSString *)name
                     filters:(NSSet<FilterThing *> *)filters {
  self = [super init];
  if (self) {
    _name = [name copy];
    _filters = [filters copy];
  }
  return self;
}

- (void)setFilters:(NSSet<FilterThing *> *)filters {
  // Ensure that we retain an immutable collection.
  _filters = [filters copy];
}
```

同样，取值器返回的类型必须符合其所声明返回的不可变类型的约定。

<div class='goodcode'></div>

```objectivec

@implementation Foo {
  NSMutableArray<ContentThing *> *_currentContent;
}

- (NSArray<ContentThing *> *)currentContent {
  return [_currentContent copy];
}

```

所有 Objective-C proto 都是可变的。[除非明确转移所有权](#Mutables_Copies_Ownership)，通常都应复制，避免直接持有。

<div class='goodcode'></div>

```objectivec
- (void)setFooMessage:(FooMessage *)fooMessage {
  // Copy proto to ensure no other retainer can mutate our value.
  _fooMessage = [fooMessage copy];
}

- (FooMessage *)fooMessage {
  // Copy proto to return so that caller cannot mutate our value.
  return [_fooMessage copy];
}
```

异步代码应在分派任务前复制可能发生变化的对象。块捕获对象时会持有对象，但不会复制它们。

<div class='goodcode'></div>

```objectivec
- (void)doSomethingWithThings:(NSArray<Thing *> *)things {
  NSArray<Thing *> *thingsToWorkOn = [things copy];
  dispatch_async(_workQueue, ^{
    for (id<Thing> thing in thingsToWorkOn) {
      ...
    }
  });
}
```

注意：没有可变版本的对象无须复制，例如 `NSURL`、`NSNumber`、`NSDate`、`UIColor` 等。

<a id="Use_Lightweight_Generics_to_Document_Contained_Types"></a>

### 使用轻量级泛型说明容器内的类型

所有使用 Xcode 7 或更新版本编译的项目，都应通过 Objective-C 轻量级泛型语法标注容器中对象的类型。

每个 `NSArray`、`NSDictionary` 或 `NSSet` 引用都应使用轻量级泛型声明，以提高类型安全性并明确说明用法。

<div class='goodcode'></div>

```objectivec
@property(nonatomic, copy) NSArray<Location *> *locations;
@property(nonatomic, copy, readonly) NSSet<NSString *> *identifiers;

NSMutableArray<MyLocation *> *mutableLocations = [otherObject.locations mutableCopy];
```

如果完整标注后的类型过于复杂，可以考虑使用 typedef 保持可读性。

<div class='goodcode'></div>

```objectivec
typedef NSSet<NSDictionary<NSString *, NSDate *> *> TimeZoneMappingSet;
TimeZoneMappingSet *timeZoneMappings = [TimeZoneMappingSet setWithObjects:...];
```

使用可用的、最具描述性的共同父类或协议。最通用的情况是没有其他已知信息，此时使用 id 将集合明确声明为异构集合。

<div class='goodcode'></div>

```objectivec
@property(nonatomic, copy) NSArray<id> *unknowns;
```

<a id="Avoid_Throwing_Exceptions"></a>

### 避免抛出异常

不要用 `@throw` 抛出 Objective-C 异常，但应准备好捕获第三方或操作系统调用抛出的异常。

这遵循了 [Apple 的《Cocoa 异常编程专题简介》](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/Exceptions/Exceptions.html)中使用错误对象传递错误的建议。

我们编译时确实使用 `-fobjc-exceptions`（主要是为了能使用 `@synchronized`），但不使用 `@throw`。为正确使用第三方代码或库而确有需要时，允许使用 `@try`、`@catch` 和 `@finally`。如果使用它们，请准确记录预计哪些方法会抛出异常。

<a id="nil_Checks"></a>

### `nil` 检查

避免仅为防止向 `nil` 发送消息而检查 `nil` 指针。向 `nil` 发送消息时，[返回结果是确定的](http://www.sealiesoftware.com/blog/archive/2012/2/29/objc_explain_return_value_of_message_to_nil.html)：指针返回 `nil`，整数或浮点数返回零，结构体初始化为 `0`，`_Complex` 值等于 `{0, 0}`。

<div class='badcode'></div>

```objectivec
if (dataSource) {  // AVOID.
  [dataSource moveItemAtIndex:1 toIndex:0];
}
```

<div class='goodcode'></div>

```objectivec
[dataSource moveItemAtIndex:1 toIndex:0];  // GOOD.
```

注意，这适用于作为消息接收者的 `nil`。作为参数值时，各个方法未必都能安全处理 `nil`。

还要注意，这与检查 C/C++ 指针和块指针是否为 `nullptr` 不同。运行时不会处理这些空指针，解引用会导致应用崩溃。仍须确保不解引用 `nullptr`。

### 可空性

可以为接口添加可空性标注，说明接口的用法和行为。使用可空性区域（如 `NS_ASSUME_NONNULL_BEGIN` 和 `NS_ASSUME_NONNULL_END`）和显式可空性标注均可。优先使用 `_Nullable` 和 `_Nonnull` 关键字，少用 `__nullable` 和 `__nonnull` 关键字。对于 Objective-C 方法和属性，优先使用依赖上下文且不带下划线的关键字，如 `nonnull` 和 `nullable`。

<div class='goodcode'></div>

```objectivec
/** A class representing an owned book. */
@interface GTMBook : NSObject

/** The title of the book. */
@property(nonatomic, readonly, copy, nonnull) NSString *title;

/** The author of the book, if one exists. */
@property(nonatomic, readonly, copy, nullable) NSString *author;

/** The owner of the book. Setting nil resets to the default owner. */
@property(nonatomic, copy, null_resettable) NSString *owner;

/** Initializes a book with a title and an optional author. */
- (nonnull instancetype)initWithTitle:(nonnull NSString *)title
                               author:(nullable NSString *)author
    NS_DESIGNATED_INITIALIZER;

/** Returns nil because a book is expected to have a title. */
- (nullable instancetype)init;

@end

/** Loads books from the file specified by the given path. */
NSArray<GTMBook *> *_Nullable GTMLoadBooksFromFile(NSString *_Nonnull path);
```

<div class='badcode'></div>

```objectivec
NSArray<GTMBook *> *__nullable GTMLoadBooksFromTitle(NSString *__nonnull path);
```

不要仅凭 nonnull 限定符就假定指针非空，因为编译器只检查其中一部分情况，并不保证指针非空。避免有意违反函数、方法和属性声明的可空性语义。

<a id="BOOL_Pitfalls"></a>

### BOOL 的常见陷阱

<a id="BOOL_Expressions_Conversions"></a>

#### BOOL 表达式和转换

将一般整数值转成 `BOOL` 时要小心。避免直接与 `YES` 比较，也避免使用比较运算符比较多个 `BOOL` 值。

在某些 Apple 平台上（特别是 Intel macOS、watchOS 和 32 位 iOS），`BOOL` 定义为有符号的 `char`，所以它可以取 `YES`（`1`）和 `NO`（`0`）之外的值。不要将一般整数值直接强制转换或隐式转换为 `BOOL`。

常见错误包括将数组大小、指针值或按位逻辑运算的结果强制转换或隐式转换为 `BOOL`。这些操作的结果可能取决于整数值的最后一个字节，从而产生意外的 `NO` 值。涉及 NS_OPTIONS 值和标志掩码的操作尤其容易出错。

将一般整数值转换为 `BOOL` 时，使用条件运算符返回 `YES` 或 `NO` 值。

`BOOL`、`_Bool` 和 `bool` 可以安全互换和转换（见 C++ 标准 4.7.4、4.12 和 C99 标准 6.3.1.2）。Objective-C 方法签名使用 `BOOL`。

对 `BOOL` 使用逻辑运算符（`&&`、`||` 和 `!`）也有效，所得值无须条件运算符即可安全转换为 `BOOL`。

<div class='badcode'></div>

```objectivec
- (BOOL)isBold {
  return [self fontTraits] & NSFontBoldTrait;  // AVOID.
}
- (BOOL)isValid {
  return [self stringValue];  // AVOID.
}
- (BOOL)isLongEnough {
  return (BOOL)([self stringValue].count);  // AVOID.
}
```

<div class='goodcode'></div>

```objectivec
- (BOOL)isBold {
  return ([self fontTraits] & NSFontBoldTrait) ? YES : NO;
}
- (BOOL)isValid {
  return [self stringValue] != nil;
}
- (BOOL)isLongEnough {
  return [self stringValue].count > 0;
}
- (BOOL)isEnabled {
  return [self isValid] && [self isBold];
}
```

不要直接将 `BOOL` 变量与 `YES` 比较。这种写法让熟悉 C 的人更难阅读，而且如上文第一点所示，返回值未必总符合预期。

<div class='badcode'></div>

```objectivec
BOOL great = [foo isGreat];
if (great == YES) {  // AVOID.
  // ...be great!
}
```

<div class='goodcode'></div>

```objectivec
BOOL great = [foo isGreat];
if (great) {         // GOOD.
  // ...be great!
}
```

不要使用比较运算符直接比较 `BOOL` 值。两个都为真的 `BOOL` 值未必相等。对 `BOOL` 值使用逻辑运算符，避免按位比较。

<div class='badcode'></div>

```objectivec
if (oldBoolValue != newBoolValue) {  // AVOID.
  // ... code that should only run when the value changes.
}
```

<div class='goodcode'></div>

```objectivec
if ((!oldBoolValue && newBoolValue) || (oldBoolValue && !newBoolValue)) {  // GOOD.
  // ... code that should only run when the value changes.
}

// GOOD, the results of logical operators on BOOLs are safe to compare.
if (!oldBoolValue != !newBoolValue) {
  // ... code that should only run when the value changes.
}
```

#### BOOL 字面量

[表示 BOOL 的 NSNumber 字面量](https://clang.llvm.org/docs/ObjectiveCLiterals.html#nsnumber-literals)为 `@YES` 和 `@NO`，它们等价于 `[NSNumber numberWithBool:...]`。

避免通过[装箱表达式](https://clang.llvm.org/docs/ObjectiveCLiterals.html#boxed-expressions)创建 BOOL 值，包括 `@(YES)` 这样的简单表达式。装箱表达式存在[与其他 BOOL 表达式相同的陷阱](#BOOL_Expressions_Conversions)，因为对一般整数值装箱可能产生表示真或假却不等于 `@YES` 和 `@NO` 的 `NSNumbers`。

将一般整数值转换为 BOOL 字面量时，用条件运算符将其转换为 `@YES` 或 `@NO`。不要在装箱表达式中嵌入条件运算符，因为即使运算结果是 BOOL，这样做也等价于对一般整数值装箱。

<div class='badcode'></div>

```objectivec
[_boolArray addValue:@(YES)];  // AVOID boxing even in simple cases.
NSNumber *isBold = @(self.fontTraits & NSFontBoldTrait);  // AVOID.
NSNumber *hasContent = @([self stringValue].length);  // AVOID.
NSNumber *isValid = @([self stringValue]);  // AVOID.
NSNumber *isStringNotNil = @([self stringValue] ? YES : NO);  // AVOID.
```

<div class='goodcode'></div>

```objectivec
[_boolArray addValue:@YES];  // GOOD.
NSNumber *isBold = self.fontTraits & NSFontBoldTrait ? @YES : @NO;  // GOOD.
NSNumber *hasContent = [self stringValue].length ? @YES : @NO;  // GOOD.
NSNumber *isValid = [self stringValue] ? @YES : @NO;  // GOOD.
NSNumber *isStringNotNil = [self stringValue] ? @YES : @NO;  // GOOD.
```

<a id="Interfaces_Without_Instance_Variables"></a>
<a id="interfaces-without-instance-variables"></a>

### 没有实例变量的容器

如果接口、类扩展和实现没有声明任何实例变量，就省略空花括号。

<div class='goodcode'></div>

```objectivec
@interface MyClass : NSObject
// Does a lot of stuff.
- (void)fooBarBam;
@end

@interface MyClass ()
- (void)classExtensionMethod;
@end

@implementation MyClass
// Actual implementation.
@end
```

<div class='badcode'></div>

```objectivec
@interface MyClass : NSObject {
}
// Does a lot of stuff.
- (void)fooBarBam;
@end

@interface MyClass () {
}
- (void)classExtensionMethod;
@end

@implementation MyClass {
}
// Actual implementation.
@end
```

<a id="Cocoa_Patterns"></a>

## Cocoa 模式

<a id="Delegate_Pattern"></a>

### 委托模式

如果持有委托、目标对象或块指针会造成循环引用，就不应持有它们。

为避免循环引用，一旦确定无须再向委托或目标对象发送消息，就应尽快释放相应的指针。

如果无法明确何时不再需要委托或目标指针，就只应保留弱引用。

块指针不能弱持有。为避免在客户端代码中引起循环引用，只有在调用后或不再需要时能显式释放块指针的情况下，才应将块指针用于回调。否则，应使用弱引用的委托或目标指针进行回调。

<a id="Objective-C++"></a>

## Objective-C++

<a id="Style_Matches_the_Language"></a>

### 风格与语言保持一致

在 Objective-C++ 源文件中，遵循正在实现的函数或方法所用语言的风格。混用 Cocoa/Objective-C 和 C++ 时，为尽量减少不同命名风格之间的冲突，请遵循当前所实现方法的风格。

`@implementation` 块内的代码使用 Objective-C 命名规则。C++ 类的方法中的代码使用 C++ 命名规则。

对于 Objective-C++ 文件中位于类实现之外的代码，保持文件内部一致。

<div class='goodcode'></div>

```objectivec++
// file: cross_platform_header.h

class CrossPlatformAPI {
 public:
  ...
  int DoSomethingPlatformSpecific();  // impl on each platform
 private:
  int an_instance_var_;
};

// file: mac_implementation.mm
#include "cross_platform_header.h"

/** A typical Objective-C class, using Objective-C naming. */
@interface MyDelegate : NSObject {
 @private
  int _instanceVar;
  CrossPlatformAPI* _backEndObject;
}

- (void)respondToSomething:(id)something;

@end

@implementation MyDelegate

- (void)respondToSomething:(id)something {
  // bridge from Cocoa through our C++ backend
  _instanceVar = _backEndObject->DoSomethingPlatformSpecific();
  NSString* tempString = [NSString stringWithFormat:@"%d", _instanceVar];
  NSLog(@"%@", tempString);
}

@end

/** The platform-specific implementation of the C++ class, using C++ naming. */
int CrossPlatformAPI::DoSomethingPlatformSpecific() {
  NSString* temp_string = [NSString stringWithFormat:@"%d", an_instance_var_];
  NSLog(@"%@", temp_string);
  return [temp_string intValue];
}
```

项目可以选择将行长限制为 80 列，以便与 Google 的 C++ 风格指南保持一致。

<a id="Spacing_and_Formatting"></a>

## 间距与格式

<a id="Spaces_vs._Tabs"></a>

### 空格与制表符

只用空格，每级缩进 2 个空格。我们用空格缩进，代码中不要使用制表符。

应设置编辑器，使其在按 Tab 键时插入空格，并删除行尾空格。

<a id="Line_Length"></a>

### 行长

Objective-C 文件每行最多 100 列。

<a id="Method_Declarations_and_Definitions"></a>

### 方法声明和定义

`-` 或 `+` 与返回值类型之间应留一个空格。通常参数列表中仅在参数之间留空格。

方法应采用以下形式。

<div class='goodcode'></div>

```objectivec
- (void)doSomethingWithString:(NSString *)theString {
  ...
}
```

星号前的空格可选。添加新代码时，与所在文件周围代码的风格保持一致。

如果方法声明无法写在一行内，让每个参数独占一行。除首行外，其余各行应至少缩进 4 个空格。各行参数前的冒号应对齐。如果方法声明首行参数前的冒号位置会导致对齐后某个续行缩进不足 4 个空格，则只要求首行以外的各行冒号对齐。如果方法声明或定义中 `:` 后声明的参数会导致行长超限，请将相应内容移到下一行并至少缩进 4 个空格。

<div class='goodcode'></div>

```objectivec
- (void)doSomethingWithFoo:(GTMFoo *)theFoo
                      rect:(NSRect)theRect
                  interval:(float)theInterval {
  ...
}

- (void)shortKeyword:(GTMFoo *)theFoo
            longerKeyword:(NSRect)theRect
    someEvenLongerKeyword:(float)theInterval
                    error:(NSError **)theError {
  ...
}

- (id<UIAdaptivePresentationControllerDelegate>)
    adaptivePresentationControllerDelegateForViewController:(UIViewController *)viewController;

- (void)presentWithAdaptivePresentationControllerDelegate:
    (id<UIAdaptivePresentationControllerDelegate>)delegate;

- (void)updateContentHeaderViewForExpansionToContentOffset:(CGPoint)contentOffset
                                            withController:
                                                (GTMCollectionExpansionController *)controller;

```

### 函数声明和定义

优先将返回值类型与函数名放在同一行。如果空间足够，将所有参数也追加在同一行。无法写在一行内的参数列表，按[函数调用](#Function_Calls)中实参的折行方式处理。

<div class='goodcode'></div>

```objectivec
NSString *GTMVersionString(int majorVersion, int minorVersion) {
  ...
}

void GTMSerializeDictionaryToFileOnDispatchQueue(
    NSDictionary<NSString *, NSString *> *dictionary,
    NSString *filename,
    dispatch_queue_t queue) {
  ...
}
```

函数声明和定义还应满足以下条件。

*   左圆括号始终与函数名位于同一行。
*   如果一行容不下返回值类型和函数名，就在两者之间换行，函数名不缩进。
*   左圆括号前绝不加空格。
*   函数的圆括号与参数之间绝不加空格。
*   左花括号始终位于函数声明最后一行的末尾，不放在下一行开头。
*   右花括号要么单独放在最后一行，要么与左花括号放在同一行。
*   右圆括号与左花括号之间应留一个空格。
*   尽可能对齐所有参数。
*   函数作用域内缩进 2 个空格。
*   折行后的参数应缩进 4 个空格。

<a id="Conditionals"></a>

### 条件语句

在 `if`、`while`、`for` 和 `switch` 之后以及比较运算符两侧各留一个空格。

<div class='goodcode'></div>

```objectivec
for (int i = 0; i < 5; ++i) {
}

while (test) {}
```

循环体或条件语句能写在一行内时，可以省略花括号。

<div class='goodcode'></div>

```objectivec
if (hasSillyName) LaughOutLoud();

for (int i = 0; i < 10; i++) {
  BlowTheHorn();
}
```

<div class='badcode'></div>

```objectivec
if (hasSillyName)
  LaughOutLoud();               // AVOID.

for (int i = 0; i < 10; i++)
  BlowTheHorn();                // AVOID.
```

如果 `if` 子句有对应的 `else` 子句，两个子句都应使用花括号。

<div class='goodcode'></div>

```objectivec
if (hasBaz) {
  foo();
} else {  // The else goes on the same line as the closing brace.
  bar();
}
```

<div class='badcode'></div>

```objectivec
if (hasBaz) foo();
else bar();        // AVOID.

if (hasBaz) {
  foo();
} else bar();      // AVOID.
```

有意贯穿执行到下一个 case 时，应加注释说明，除非当前 case 与下一个 case 之间没有代码。

<div class='goodcode'></div>

```objectivec
switch (i) {
  case 1:
    ...
    break;
  case 2:
    j++;
    // Falls through.
  case 3: {
    int k;
    ...
    break;
  }
  case 4:
  case 5:
  case 6: break;
}
```

<a id="Expressions"></a>

### 表达式

二元运算符和赋值运算符两侧各留一个空格。一元运算符旁不留空格。圆括号内侧不加空格。

<div class='goodcode'></div>

```objectivec
x = 0;
v = w * x + y / z;
v = -y * (x + z);
```

表达式中的因子之间可以省略空格。

<div class='goodcode'></div>

```objectivec
v = w*x + y/z;
```

<a id="Method_Invocations"></a>

### 方法调用

方法调用的格式应与方法声明大致相同。

有多种格式可选时，遵循当前源文件已有的约定。调用时，应将所有实参写在同一行：

<div class='goodcode'></div>

```objectivec
[myObject doFooWith:arg1 name:arg2 error:arg3];
```

或者每行一个实参，冒号对齐：

<div class='goodcode'></div>

```objectivec
[myObject doFooWith:arg1
               name:arg2
              error:arg3];
```

不要使用以下任何一种风格：

<div class='badcode'></div>

```objectivec
[myObject doFooWith:arg1 name:arg2  // some lines with >1 arg
              error:arg3];

[myObject doFooWith:arg1
               name:arg2 error:arg3];

[myObject doFooWith:arg1
          name:arg2  // aligning keywords instead of colons
          error:arg3];
```

与声明和定义一样，当第一个关键字比其余关键字短时，将后续行至少缩进 4 个空格，并保持冒号对齐。

<div class='goodcode'></div>

```objectivec
[myObj short:arg1
          longKeyword:arg2
    evenLongerKeyword:arg3
                error:arg4];
```

如果调用包含多个内联块，可以将各参数名缩进 4 个空格后左对齐。

<a id="Function_Calls"></a>

### 函数调用

函数调用的每行应尽可能多地放入参数，除非为保证清晰或说明参数而需要较短的行。

函数参数的续行可以缩进到与左圆括号对齐，也可以缩进 4 个空格。

<div class='goodcode'></div>

```objectivec
CFArrayRef array = CFArrayCreate(kCFAllocatorDefault, objects, numberOfObjects,
                                 &kCFTypeArrayCallBacks);

NSString *string = NSLocalizedStringWithDefaultValue(@"FEET", @"DistanceTable",
    resourceBundle, @"%@ feet", @"Distance for multiple feet");

UpdateTally(scores[x] * y + bases[x],  // Score heuristic.
            x, y, z);

TransformImage(image,
               x1, x2, x3,
               y1, y2, y3,
               z1, z2, z3);
```

使用名称具有描述性的局部变量，缩短函数调用并减少调用嵌套。

<div class='goodcode'></div>

```objectivec
double scoreHeuristic = scores[x] * y + bases[x];
UpdateTally(scoreHeuristic, x, y, z);
```

<a id="Exceptions"></a>

### 异常

异常处理中的 `@catch` 和 `@finally` 标签与前面的 `}` 写在同一行。`@` 标签与左花括号（`{`）之间，以及 `@catch` 与捕获对象的声明之间，各加一个空格。如果必须使用 Objective-C 异常，请按以下形式排版。不过，关于为什么不应使用异常，请参见[避免抛出异常](#Avoid_Throwing_Exceptions)。

<div class='goodcode'></div>

```objectivec
@try {
  foo();
} @catch (NSException *ex) {
  bar(ex);
} @finally {
  baz();
}
```

<a id="Function_Length"></a>

### 函数长度

优先编写短小且职责集中的函数。

长函数和长方法有时是合适的，因此不对函数长度作硬性限制。如果函数超过约 40 行，请考虑能否在不破坏程序结构的前提下拆分。

即使你的长函数现在运行得很完美，几个月后修改它的人也可能加入新行为，导致难以发现的错误。保持函数简短简单，让其他人更容易阅读和修改你的代码。

更新旧代码时，也请考虑将长函数拆成更小、更易管理的部分。

<a id="Vertical_Whitespace"></a>

### 垂直空白

谨慎使用垂直空白。

为便于在一个屏幕上查看更多代码，避免在紧挨函数花括号的内侧留空行。

函数之间以及代码逻辑组之间的空行应限制为一到两行。

<a id="Objective-C_Style_Exceptions"></a>

## Objective-C 风格的例外情况

<a id="Indicating_style_exceptions"></a>

### 注明风格例外

对于无须遵守这些风格建议的代码行，需要在行尾添加 `// NOLINT`，或在上一行末尾添加 `// NOLINTNEXTLINE`。有时 Objective-C 的部分代码必须忽略这些风格建议（例如代码由机器生成，或其结构使得无法按规定排版）。

在该行添加 `// NOLINT` 注释或在上一行添加 `// NOLINTNEXTLINE`，可以告诉读者代码是有意忽略风格指南的。此外，代码检查器等自动化工具也能识别这些标注并正确处理代码。注意，`//` 和 `NOLINT*` 之间只有一个空格。
