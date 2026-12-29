# Google JSON 风格指南

修订版 0.9

<!-- mdformat off -->
* TOC
{:toc}
<!-- mdformat on -->

<a id="Introduction"></a>

## 引言

本指南记录 Google 设计 JSON API 时采用的准则和建议。一般来说，JSON API 应遵循 [JSON.org](https://www.json.org) 上的规范。本指南对具体情况作进一步说明和统一规定，使 Google 的 JSON API 具有一致的外观和使用体验。这些规则适用于基于 RPC 和基于 REST 的 API 中的 JSON 请求和响应。

<a id="Definitions"></a>

## 定义

本指南使用以下术语。

*   **属性**是 JSON 对象中的名称与值的组合。
*   **属性名**是属性的名称（或键）部分。
*   **属性值**是属性的值部分。

<!-- end list -->

```json
{
  // The name/value pair together is a "property".
  "propertyName": "propertyValue"
}
```

JavaScript 的 `number` 类型涵盖所有浮点数，范围很广。本指南用 `number` 表示 JavaScript 的 `number` 类型，用 `integer` 表示整数。

<a id="General_Guidelines"></a>

## 通用准则

<a id="Comments"></a>

### 注释

JSON 对象中不要写注释。

JSON 对象中不应包含注释。本指南的一些示例含有注释，仅用于解释示例。

<div class='badcode'></div>

```json
{
  // You may see comments in the examples below,
  // But don't include comments in your JSON.
  "propertyName": "propertyValue"
}
```

<a id="Double_Quotes"></a>

### 双引号

使用双引号。

属性需要引号时必须使用双引号。所有属性名都必须用双引号括起来。字符串类型的属性值也必须用双引号括起来。其他类型的值（如布尔值或数值）不应加双引号。

<a id="Flattened_data_vs_Structured_Hierarchy"></a>

### 扁平数据与层次结构

不应为了方便而随意给数据分组。

在 JSON 表示中，数据元素应尽量扁平化。不要为了方便而随意分组。

在某些情况下，例如一组属性共同表示一个结构时，保留层次结构可能更合理。应仔细考虑，只在语义合适时采用。例如，地址可以有以下两种表示方式，对开发者来说，结构化的方式可能更自然。

扁平化的地址

```json
{
  "company": "Google",
  "website": "https://www.google.com/",
  "addressLine1": "111 8th Ave",
  "addressLine2": "4th Floor",
  "state": "NY",
  "city": "New York",
  "zip": "10011"
}
```

结构化的地址

```json
{
  "company": "Google",
  "website": "https://www.google.com/",
  "address": {
    "line1": "111 8th Ave",
    "line2": "4th Floor",
    "state": "NY",
    "city": "New York",
    "zip": "10011"
  }
}
```

<a id="Property_Name_Guidelines"></a>

## 属性名准则

<a id="Property_Name_Format"></a>

### 属性名格式

选择有意义的属性名。

属性名必须遵循以下准则。

*   属性名应有意义，语义明确。
*   属性名必须是采用[小驼峰命名法](https://en.wikipedia.org/wiki/Camel_case)的 ASCII 字符串。
*   首字符必须是字母、下划线（`_`）或美元符号（`$`）。
*   后续字符可以是字母、数字、下划线或美元符号。
*   应避开 JavaScript 保留关键字（列表见下文）。

这些规则与 JavaScript 标识符的命名准则一致，方便 JavaScript 客户端使用点号访问属性（如 `result.thisIsAnInstanceVariable`）。以下是一个只含一个属性的对象。

```json
{
  "thisPropertyIsAnIdentifier": "identifier value"
}
```

<a id="Key_Names_in_JSON_Maps"></a>

### JSON 映射中的键名

JSON 映射的键名可以使用任意 Unicode 字符。

当 JSON 对象用作映射时，属性命名规则不适用。映射也称关联数组，是由任意键值对组成、通过键访问相应值的数据类型。JSON 对象与 JSON 映射在运行时看起来相同，区别在于 API 设计。API 文档应注明哪些 JSON 对象用作映射。

映射的键无须遵守属性命名准则，可以包含任意 Unicode 字符。客户端可以用映射常见的方括号语法（如 `result.thumbnails["72"]`）访问这些属性。

```json
{
  // The "address" property is a sub-object
  // holding the parts of an address.
  "address": {
    "addressLine1": "123 Anystreet",
    "city": "Anytown",
    "state": "XX",
    "zip": "00000"
  },
  // The "thumbnails" property is a map that maps
  // a pixel size to the thumbnail url of that size.
  "thumbnails": {
    "72": "https://url.to.72px.thumbnail",
    "144": "https://url.to.144px.thumbnail"
  }
}
```

<a id="Reserved_Property_Names"></a>

### 保留属性名

某些属性名专门保留，供不同服务统一使用。

本指南后文给出了完整的保留属性名列表和详细说明。服务应避免将这些名称用于规定语义以外的用途。

<a id="Singular_vs_Plural_Property_Names"></a>

### 属性名的单复数

数组类型的属性名应使用复数，其他属性名一律使用单数。

数组通常包含多个条目，复数属性名能体现这一点。以下文的保留名称为例，`items` 表示由条目对象组成的数组，因此采用复数。其他大多数字段都用单数。

这条规则也可能有例外，尤其是属性值为数值时。例如保留名称中的 `totalItems` 比 `totalItem` 更合理。不过严格来说，这并不违反指南，因为可以把 `totalItems` 理解为 `totalOfItems`，其中 `total` 是符合指南的单数，而 `OfItems` 用来限定总数的含义。也可以把字段改名为 `itemCount`，使其看起来是单数。

```json
{
  // Singular
  "author": "lisa",
  // An array of siblings, plural
  "siblings": ["bart", "maggie"],
  // "totalItem" doesn't sound right
  "totalItems": 10,
  // But maybe "itemCount" is better
  "itemCount": 10
}
```

<a id="Naming_Conflicts"></a>

### 命名冲突

通过更换属性名或为 API 划分版本来避免命名冲突。

将来可能会新增保留属性。JSON 没有命名空间的概念。发生冲突时，通常可以更换属性名或划分版本。例如，假设最初有以下 JSON 对象。

```json
{
  "apiVersion": "1.0",
  "data": {
    "recipeName": "pizza",
    "ingredients": ["tomatoes", "cheese", "sausage"]
  }
}
```

如果以后想将 `ingredients` 设为保留字，有两种做法。

1\) 另选一个名称。

```json
{
  "apiVersion": "1.0",
  "data": {
    "recipeName": "pizza",
    "ingredientsData": "Some new property",
    "ingredients": ["tomatoes", "cheese", "sausage"]
  }
}
```

2\) 在发布新的主版本时更改属性名。

```json
{
  "apiVersion": "2.0",
  "data": {
    "recipeName": "pizza",
    "ingredients": "Some new property",
    "recipeIngredients": ["tomatoes", "cheese", "sausage"]
  }
}
```

<a id="Property_Value_Guidelines"></a>

## 属性值准则

<a id="Property_Value_Format"></a>

### 属性值格式

属性值必须是布尔值、数值、Unicode 字符串、对象、数组或 `null`。

[JSON.org](https://www.json.org) 上的规范明确规定了属性值允许的数据类型，包括布尔值、数值、Unicode 字符串、对象、数组和 `null`。不允许使用 JavaScript 表达式。API 应对所有值遵循该规范，并为每个属性选择最合适的数据类型（例如用数值类型表示数字）。

推荐写法

<div class='goodcode'></div>

```json
{
  "canPigsFly": null,     // null
  "areWeThereYet": false, // boolean
  "answerToLife": 42,     // number
  "name": "Bart",         // string
  "moreData": {},         // object
  "things": []            // array
}
```

错误写法

<div class='badcode'></div>

```json
{
  "aVariableName": aVariableName,         // Bad - JavaScript identifier
  "functionFoo": function() { return 1; } // Bad - JavaScript function
}
```

<a id="Empty_Null_Property_Values"></a>

### 空属性值与 null

考虑移除空值或 `null` 值。

如果某个属性是可选的，或者其值为空或 `null`，请考虑从 JSON 中省略该属性，除非它的存在有充分的语义依据。

```json
{
  "volume": 10,

  // Even though the "balance" property's value is zero, it should be left in,
  // since "0" signifies "even balance" (the value could be "-1" for left
  // balance and "+1" for right balance.
  "balance": 0

  // The "currentlyPlaying" property can be left out since it is null.
  // "currentlyPlaying": null
}
```

<a id="Enum_Values"></a>

### 枚举值

枚举值应使用字符串表示。

随着 API 发展，枚举值可能增加、删除或发生变化。用字符串表示枚举值能确保下游客户端妥善处理这些变动。

Java 代码

```java
public enum Color {
  WHITE,
  BLACK,
  RED,
  YELLOW,
  BLUE
}
```

JSON 对象

```json
{
  "color": "WHITE"
}
```

<a id="Property_Value_Data_Types"></a>

## 属性值的数据类型

如前所述，属性值的类型必须是布尔值、数值、字符串、对象、数组或 `null`。不过，在处理某些值时，定义一组标准数据类型很有用。这些类型一律用字符串表示，但采用特定格式以便解析。

<a id="Date_Property_Values"></a>

### 日期属性值

日期格式应遵循 RFC 3339 的建议。

日期应表示为符合 [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) 建议格式的字符串。

```json
{
  "lastUpdate": "2007-11-06T16:34:41.000Z"
}
```

<a id="Time_Duration_Property_Values"></a>

### 时长属性值

时长格式应遵循 ISO 8601 的建议。

时长应表示为符合 [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations) 建议格式的字符串。

```json
{
  // three years, six months, four days, twelve hours,
  // thirty minutes, and five seconds
  "duration": "P3Y6M4DT12H30M5S"
}
```

<a id="Latitude_Longitude_Property_Values"></a>

### 经纬度属性值

经纬度格式应遵循 ISO 6709 的建议。

纬度和经度应表示为符合 [ISO 6709](https://en.wikipedia.org/wiki/ISO_6709) 建议格式的字符串，优先采用以度为单位的 ±DD.DDDD±DDD.DDDD 格式。

```json
{
  // The latitude/longitude location of the statue of liberty.
  "statueOfLiberty": "+40.6894-074.0447"
}
```

<a id="JSON_Structure_and_Reserved_Property_Names"></a>

## JSON 结构与保留属性名

为使各 API 接口保持一致，JSON 对象应采用以下结构。这一结构同时适用于 JSON 请求和响应。某些属性名保留给特定用途。这些属性并非必填，每个保留属性都可以出现零次或一次。但服务需要这些属性时，建议沿用这一命名约定。以下用 [Orderly](http://orderly-json.org/) 格式描述 JSON 结构的模式，它可以进一步编译为 [JSONSchema](https://json-schema.org/)。本指南末尾给出了一些 JSON 结构示例。

```
object {
  string apiVersion?;
  string context?;
  string id?;
  string method?;
  object {
    string id?
  }* params?;
  object {
    string kind?;
    string fields?;
    string etag?;
    string id?;
    string lang?;
    string updated?; # date formatted RFC 3339
    boolean deleted?;
    integer currentItemCount?;
    integer itemsPerPage?;
    integer startIndex?;
    integer totalItems?;
    integer pageIndex?;
    integer totalPages?;
    string pageLinkTemplate /^https?:/ ?;
    object {}* next?;
    string nextLink?;
    object {}* previous?;
    string previousLink?;
    object {}* self?;
    string selfLink?;
    object {}* edit?;
    string editLink?;
    array [
      object {}*;
    ] items?;
  }* data?;
  object {
    integer code?;
    string message?;
    array [
      object {
        string domain?;
        string reason?;
        string message?;
        string location?;
        string locationType?;
        string extendedHelp?;
        string sendReport?;
      }*;
    ] errors?;
  }* error?;
}*;
```

JSON 对象先列出若干顶层属性，随后是 `data` 对象或 `error` 对象，两者不能同时出现。各属性的说明见下文。

<a id="Top-Level_Reserved_Property_Names"></a>

## 顶层保留属性名

JSON 对象的顶层可以包含以下属性。

<a id="apiVersion"></a>

### apiVersion

属性值类型为 `string` \
父级为 -

在请求中表示期望使用的服务 API 版本，在响应中表示实际提供的服务 API 版本。应始终包含 `apiVersion`。它与数据版本无关，数据版本应通过其他机制（如 ETag）管理。

示例

```json
{ "apiVersion": "2.1" }
```

<a id="context"></a>

### context

属性值类型为 `string` \
父级为 -

由客户端设置，服务器在响应中原样返回。这在 JSON-P 和批量操作中很有用，用户可以通过 `context` 将响应与请求对应起来。之所以将它设为顶层属性，是因为无论成功还是出错，响应中都应包含 `context`。`context` 与 `id` 的区别在于，`context` 由用户指定，`id` 由服务分配。

示例

请求 1

```
https://www.google.com/myapi?context=bart
```

请求 2

```
https://www.google.com/myapi?context=lisa
```

响应 1

```json
{
  "context": "bart",
  "data": {
    "items": []
  }
}
```

响应 2

```json
{
  "context": "lisa",
  "data": {
    "items": []
  }
}
```

同时处理两个响应的通用 JavaScript 代码

```js
function handleResponse(response) {
  if (response.result.context == "bart") {
    // Update the "Bart" section of the page.
  } else if (response.result.context == "lisa") {
    // Update the "Lisa" section of the page.
  }
}
```

<a id="id"></a>

### id

属性值类型为 `string` \
父级为 -

服务器为响应提供的标识符，无论响应成功还是出错都有用。它便于将服务器日志与客户端收到的各个响应对应起来。

示例

```json
{ "id": "1" }
```

<a id="method"></a>

### method

属性值类型为 `string` \
父级为 -

表示将要或已经对数据执行的操作。在 JSON 请求中，`method` 属性可指定要对数据执行的操作。在 JSON 响应中，`method` 属性可指出已经执行的操作。

例如，在 JSON-RPC 请求中，`method` 指明对 `params` 属性执行的操作。

```json
{
  "method": "people.get",
  "params": {
    "userId": "@me",
    "groupId": "@self"
  }
}
```

<a id="params"></a>

### params

属性值类型为 `object` \
父级为 -

该对象用作 RPC 请求输入参数的映射。它可与 `method` 属性配合调用 RPC 函数。如果函数无须参数，可以省略此属性。

示例

```json
{
  "method": "people.get",
  "params": {
    "userId": "@me",
    "groupId": "@self"
  }
}
```

<a id="data"></a>

### data

属性值类型为 `object` \
父级为 -

容纳响应中的全部数据。此属性本身有许多保留属性名，详见下文。服务可以自由地向该对象添加自己的数据。JSON 响应应包含 `data` 对象或 `error` 对象，两者不可兼有。如果 `data` 和 `error` 同时存在，以 `error` 对象为准。

<a id="error"></a>

### error

属性值类型为 `object` \
父级为 -

表示发生了错误，并提供错误详情。该格式允许服务返回一个或多个错误。JSON 响应应包含 `data` 对象或 `error` 对象，两者不可兼有。如果 `data` 和 `error` 同时存在，以 `error` 对象为准。

示例

```json
{
  "apiVersion": "2.0",
  "error": {
    "code": 404,
    "message": "File Not Found",
    "errors": [{
      "domain": "Calendar",
      "reason": "ResourceNotFoundException",
      "message": "File Not Found"
    }]
  }
}
```

<a id="Reserved_Property_Names_in_the_data_object"></a>

## data 对象中的保留属性名

JSON 对象的 `data` 属性可以包含以下属性。

<a id="data.kind"></a>

### data.kind

属性值类型为 `string` \
父级为 `data`

`kind` 属性说明该对象存储哪类信息。它可以出现在 `data` 层级、`items` 层级，或任何需要区分对象类型的对象中。如果有 `kind` 对象，它应是所在对象的第一个属性（详见下文[属性顺序](#Property_Ordering)一节）。

示例

```json
// "Kind" indicates an "album" in the Picasa API.
{"data": {"kind": "album"}}
```

<a id="data.fields"></a>

### data.fields

属性值类型为 `string` \
父级为 `data`

表示部分 GET 操作的响应中包含的字段，或部分 PATCH 操作的请求中包含的字段。此属性只应在部分 GET/PATCH 操作中出现，且不应为空。

示例

```json
{
  "data": {
    "kind": "user",
    "fields": "author,id",
    "id": "bart",
    "author": "Bart"
  }
}
```

<a id="data.etag"></a>

### data.etag

属性值类型为 `string` \
父级为 `data`

表示响应的 ETag。有关 GData API 中 ETag 的说明，参见以下链接。
<https://code.google.com/apis/gdata/docs/2.0/reference.html#ResourceVersioning>

示例

```json
{"data": {"etag": "W/\"C0QBRXcycSp7ImA9WxRVFUk.\""}}
```

<a id="data.id"></a>

### data.id

属性值类型为 `string` \
父级为 `data`

用于引用对象的全局唯一字符串。`id` 属性的具体细节由服务决定。

示例

```json
{"data": {"id": "12345"}}
```

<a id="data.lang"></a>

### data.lang

属性值类型为 `string` （按 BCP 47 格式） \
父级为 `data` （或任意子元素）

表示此对象中其余属性使用的语言，仿照 HTML 的 `lang` 属性和 XML 的 `xml:lang` 属性。其值应为 [BCP 47](https://www.rfc-editor.org/rfc/bcp/bcp47.txt) 定义的语言值。如果同一 JSON 对象包含多种语言的数据，服务应为 `lang` 属性选择合适的位置，并在文档中说明。

示例

```json
{"data": {
  "items": [
    { "lang": "en",
      "title": "Hello world!" },
    { "lang": "fr",
      "title": "Bonjour monde!" }
  ]}
}
```

<a id="data.updated"></a>

### data.updated

属性值类型为 `string` （按 RFC 3339 格式） \
父级为 `data`

表示由服务定义的条目最后更新日期和时间（[RFC 3339](https://www.ietf.org/rfc/rfc3339.txt)）。

示例

```json
{"data": {"updated": "2007-11-06T16:34:41.000Z"}}
```

<a id="data.deleted"></a>

### data.deleted

属性值类型为 `boolean` \
父级为 `data` （或任意子元素）

标记元素，出现时表示所在条目已删除。如果存在 `deleted`，其值必须为 `true`。使用 `false` 会造成混淆，应避免。

示例

```json
{"data": {
  "items": [
    { "title": "A deleted entry",
      "deleted": true
    }
  ]}
}
```

<a id="data.items"></a>

### data.items

属性值类型为 `array` \
父级为 `data`

保留属性名 `items` 表示条目数组（例如 Picasa 中的照片、YouTube 中的视频）。这种结构为当前结果相关的集合提供了统一的位置。例如，可以将 JSON 输出接入通用分页系统，让它对 `items` 数组分页。如果存在 `items`，它应是 `data` 对象的最后一个属性（详见下文[属性顺序](#Property_Ordering)一节）。

示例

```json
{
  "data": {
    "items": [
      { /* Object #1 */ },
      { /* Object #2 */ },
      ...
    ]
  }
}
```

<a id="Reserved_Property_Names_for_Paging"></a>

## 分页保留属性名

以下属性位于 `data` 对象中，用于对条目列表分页。部分术语和概念借鉴了 [OpenSearch 规范](https://www.opensearch.org/)。

下列属性支持多种分页方式。

*   上一页和下一页。用户可以在列表中逐页前后翻阅。这种方式使用 `nextLink` 和 `previousLink` 属性（见下文[链接保留属性名](#Reserved_Property_Names_for_Links)一节）。
*   按索引分页。用户可以直接跳到列表中的特定条目。例如，要从第 200 条起加载 10 条，开发者可以让用户访问查询字符串为 `?startIndex=200` 的网址。
*   按页码分页。用户可以直接跳到特定页。这类似于按索引分页，但省去了开发者计算新页面首条索引的步骤。例如，可以直接跳到第 20 页，无须定位到第 200 条。网址中的查询字符串可以是 `?page=1` 或 `?page=20`。这种分页方式使用 `pageIndex` 和 `totalPages` 属性。

本指南末尾有用这些属性实现分页的示例。

<a id="data.currentItemCount"></a>

### data.currentItemCount

属性值类型为 `integer` \
父级为 `data`

当前结果集中的条目数。这是一个方便取用的属性，其值应等于 `items.length`。例如，开发者请求搜索结果，每页 10 条，总共 14 条。第一页有 10 条，因此 `itemsPerPage` 和 `currentItemCount` 都等于 `10`。下一页包含剩下的 4 条，`itemsPerPage` 仍为 `10`，但 `currentItemCount` 为 `4`。

示例

```json
{
  "data": {
    // "itemsPerPage" does not necessarily match "currentItemCount"
    "itemsPerPage": 10,
    "currentItemCount": 4
  }
}
```

<a id="data.itemsPerPage"></a>

### data.itemsPerPage

属性值类型为 `integer` \
父级为 `data`

每页的条目数。不一定等于 `data.items` 数组的长度。最后一页的 `data.items` 长度可能小于 `itemsPerPage`，但 `data.items` 长度不应超过 `itemsPerPage`。

示例

```json
{
  "data": {
    "itemsPerPage": 10
  }
}
```

<a id="data.startIndex"></a>

### data.startIndex

属性值类型为 `integer` \
父级为 `data`

`data.items` 中第一个条目的索引。为保持一致，`startIndex` 应从 1 开始。例如，第一组条目中第一个条目的 `startIndex` 应为 1。如果用户请求下一组数据，`startIndex` 可能为 10。

示例

```json
{
  "data": {
    "startIndex": 1
  }
}
```

<a id="data.totalItems"></a>

### data.totalItems

属性值类型为 `integer` \
父级为 `data`

此集合中所有可用条目的总数。例如，用户有 100 篇博文，响应可能只包含 10 篇，但 `totalItems` 为 100。

示例

```json
{
  "data": {
    "totalItems": 100
  }
}
```

<a id="data.pagingLinkTemplate"></a>

### data.pagingLinkTemplate

属性值类型为 `string` \
父级为 `data`

指明如何推算后续分页链接的 URI 模板。模板还保留了一些变量名，`{index}` 表示要加载的条目序号，`{pageIndex}` 表示要加载的页码。

示例

```json
{
  "data": {
    "pagingLinkTemplate": "https://www.google.com/search/hl=en&q=chicago+style+pizza&start={index}&sa=N"
  }
}
```

<a id="data.pageIndex"></a>

### data.pageIndex

属性值类型为 `integer` \
父级为 `data`

当前页的索引。为保持一致，`pageIndex` 应从 1 开始。例如，第一页的 `pageIndex` 为 1。也可以用基于条目的分页属性来计算 `pageIndex`，公式为 `pageIndex = floor(startIndex / itemsPerPage) + 1`。

示例

```json
{
  "data": {
    "pageIndex": 1
  }
}
```

<a id="data.totalPages"></a>

### data.totalPages

属性值类型为 `integer` \
父级为 `data`

结果集的总页数。也可以用上文基于条目的分页属性计算 `totalPages`，公式为 `totalPages = ceiling(totalItems / itemsPerPage)`。

示例

```json
{
  "data": {
    "totalPages": 50
  }
}
```

<a id="Reserved_Property_Names_for_Links"></a>

## 链接保留属性名

以下属性位于 `data` 对象中，表示对其他资源的引用。链接属性有两种形式。

1.  对象，可以包含任意类型的引用，例如 JSON-RPC 对象。
2.  URI 字符串，表示资源的 URI（属性名始终以 `Link` 结尾）。

<a id="data.self"></a>

### data.self / data.selfLink

属性值类型为 `object` / `string` \
父级为 `data`

自身链接用于获取条目数据。例如，用户的 Picasa 相册列表中，`items` 数组内的每个相册对象都可以包含一个 `selfLink`，用于获取该相册的相关数据。

示例

```json
{
  "data": {
    "self": {},
    "selfLink": "https://www.google.com/feeds/album/1234"
  }
}
```

<a id="data.edit"></a>

### data.edit / data.editLink

属性值类型为 `object` / `string` \
父级为 `data`

编辑链接指明用户向哪里发送更新或删除请求。这对基于 REST 的 API 很有用。只有用户能更新或删除条目时才需要提供此链接。

示例

```json
{
  "data": {
    "edit": {},
    "editLink": "https://www.google.com/feeds/album/1234/edit"
  }
}
```

<a id="data.next"></a>

### data.next / data.nextLink

属性值类型为 `object` / `string` \
父级为 `data`

下一页链接指明如何获取更多数据，指向下一组数据的加载地址。它可配合 `itemsPerPage`、`startIndex` 和 `totalItems` 属性进行分页。

示例

```json
{
  "data": {
    "next": {},
    "nextLink": "https://www.google.com/feeds/album/1234/next"
  }
}
```

<a id="data.previous"></a>

### data.previous / data.previousLink

属性值类型为 `object` / `string` \
父级为 `data`

上一页链接指明如何获取更多数据，指向上一组数据的加载地址。它可配合 `itemsPerPage`、`startIndex` 和 `totalItems` 属性进行分页。

示例

```json
{
  "data": {
    "previous": {},
    "previousLink": "https://www.google.com/feeds/album/1234/next"
  }
}
```

<a id="Reserved_Property_Names_in_the_error_object"></a>

## error 对象中的保留属性名

JSON 对象的 `error` 属性可以包含以下属性。

<a id="error.code"></a>

### error.code

属性值类型为 `integer` \
父级为 `error`

表示错误代码，通常是 HTTP 响应码。存在多个错误时，`code` 是第一个错误的代码。

示例

```json
{
  "error": {
    "code": 404
  }
}
```

<a id="error.message"></a>

### error.message

属性值类型为 `string` \
父级为 `error`

供人阅读的消息，提供更详细的错误信息。存在多个错误时，`message` 是第一个错误的消息。

示例

```json
{
  "error": {
    "message": "File Not Found"
  }
}
```

<a id="error.errors"></a>

### error.errors

属性值类型为 `array` \
父级为 `error`

用于存放错误的补充信息。如果服务返回多个错误，`errors` 数组中的每个元素代表一个不同的错误。

示例

```json
{ "error": { "errors": [] } }
```

<a id="error.errors.domain"></a>

### error.errors\[\].domain

属性值类型为 `string` \
父级为 `error.errors`

产生错误的服务的唯一标识符。它有助于区分服务特有的错误（如向日历添加活动失败）与通用协议错误（如文件未找到）。

示例

```json
{
  "error": {
    "errors": [{"domain": "Calendar"}]
  }
}
```

<a id="error.errors.reason"></a>

### error.errors\[\].reason

属性值类型为 `string` \
父级为 `error.errors`

此错误的唯一标识符。它与 `error.code` 属性的区别在于它并非 HTTP 响应码。

示例

```json
{
  "error": {
    "errors": [{"reason": "ResourceNotFoundException"}]
  }
}
```

<a id="error.errors.message"></a>

### error.errors\[\].message

属性值类型为 `string` \
父级为 `error.errors`

供人阅读的消息，提供更详细的错误信息。如果只有一个错误，此字段与 `error.message` 一致。

示例

```json
{
  "error": {
    "code": 404,
    "message": "File Not Found",
    "errors": [{"message": "File Not Found"}]
  }
}
```

<a id="error.errors.location"></a>

### error.errors\[\].location

属性值类型为 `string` \
父级为 `error.errors`

出错的位置（其值的解释取决于 `locationType`）。

示例

```json
{
  "error": {
    "errors": [{"location": ""}]
  }
}
```

<a id="error.errors.locationType"></a>

### error.errors\[\].locationType

属性值类型为 `string` \
父级为 `error.errors`

指明如何解读 `location` 属性。

示例

```json
{
  "error": {
    "errors": [{"locationType": ""}]
  }
}
```

<a id="error.errors.extendedHelp"></a>

### error.errors\[\].extendedHelp

属性值类型为 `string` \
父级为 `error.errors`

指向帮助文本的 URI，有助于进一步了解错误。

示例

```json
{
  "error": {
    "errors": [{"extendedHelper": "https://url.to.more.details.example.com/"}]
  }
}
```

<a id="error.errors.sendReport"></a>

### error.errors\[\].sendReport

属性值类型为 `string` \
父级为 `error.errors`

指向报告表单的 URI，服务用此表单收集出错情况的数据。URI 中应预先填入描述请求的参数。

示例

```json
{
  "error": {
    "errors": [{"sendReport": "https://report.example.com/"}]
  }
}
```

<a id="Property_Ordering"></a>

## 属性顺序

JSON 对象内的属性可按任意顺序排列。不过，有时恰当的顺序能帮助解析器快速解读数据，提升性能。例如，移动环境中的拉取式解析器对性能和内存要求很高，应避免不必要的解析。

<a id="Kind_Property"></a>

### kind 属性

`kind` 应是第一个属性。

假设解析器负责将原始 JSON 流解析成特定对象，`kind` 属性能指导它实例化适当的对象。因此，该属性应放在 JSON 对象的最前面。这只适用于具有 `kind` 属性的对象（通常出现在 `data` 和 `items` 属性中）。

<a id="Items_Property"></a>

### items 属性

`items` 应是 `data` 对象的最后一个属性。

这样可以在逐条读取条目前先读完集合的所有属性。当条目很多而开发者只需要数据中的某些字段时，就能避免不必要地解析这些条目。

<a id="Property_Ordering_Example"></a>

### 属性顺序示例

```json
// The "kind" property distinguishes between an "album" and a "photo".
// "Kind" is always the first property in its parent object.
// The "items" property is the last property in the "data" object.
{
  "data": {
    "kind": "album",
    "title": "My Photo Album",
    "description": "An album in the user's account",
    "items": [
      {
        "kind": "photo",
        "title": "My First Photo"
      }
    ]
  }
}
```

<a id="Examples"></a>

## 示例

<a id="YouTube_JSON_API"></a>

### YouTube JSON API

以下是 YouTube JSON API 的响应对象示例。有关该 API 的更多信息，请参阅 <https://code.google.com/apis/youtube/2.0/developers_guide_jsonc.html>。

```json
{
  "apiVersion": "2.0",
  "data": {
    "updated": "2010-02-04T19:29:54.001Z",
    "totalItems": 6741,
    "startIndex": 1,
    "itemsPerPage": 1,
    "items": [
      {
        "id": "BGODurRfVv4",
        "uploaded": "2009-11-17T20:10:06.000Z",
        "updated": "2010-02-04T06:25:57.000Z",
        "uploader": "docchat",
        "category": "Animals",
        "title": "From service dog to SURFice dog",
        "description": "Surf dog Ricochets inspirational video ...",
        "tags": [
          "Surf dog",
          "dog surfing",
          "dog",
          "golden retriever"
        ],
        "thumbnail": {
          "default": "https://i.ytimg.com/vi/BGODurRfVv4/default.jpg",
          "hqDefault": "https://i.ytimg.com/vi/BGODurRfVv4/hqdefault.jpg"
        },
        "player": {
          "default": "https://www.youtube.com/watch?v=BGODurRfVv4&feature=youtube_gdata",
          "mobile": "https://m.youtube.com/details?v=BGODurRfVv4"
        },
        "content": {
          "1": "rtsp://v5.cache6.c.youtube.com/CiILENy73wIaGQn-Vl-0uoNjBBMYDSANFEgGUgZ2aWRlb3MM/0/0/0/video.3gp",
          "5": "https://www.youtube.com/v/BGODurRfVv4?f=videos&app=youtube_gdata",
          "6": "rtsp://v7.cache7.c.youtube.com/CiILENy73wIaGQn-Vl-0uoNjBBMYESARFEgGUgZ2aWRlb3MM/0/0/0/video.3gp"
        },
        "duration": 315,
        "rating": 4.96,
        "ratingCount": 2043,
        "viewCount": 1781691,
        "favoriteCount": 3363,
        "commentCount": 1007,
        "commentsAllowed": true
      }
    ]
  }
}
```

<a id="Paging_Example"></a>

### 分页示例

本例展示如何用 JSON 对象表示 Google 搜索结果，重点介绍分页变量。

本例仅作说明，下文的 API 实际上并不存在。

以下是 Google 搜索结果页面的示例。

![Google 搜索结果示例页面顶部](jsoncguide_example_01.png)

![Google 搜索结果示例页面底部](jsoncguide_example_02.png)

这个页面可以用下面的 JSON 表示。

```json
{
  "apiVersion": "2.1",
  "id": "1",
  "data": {
    "query": "chicago style pizza",
    "time": "0.1",
    "currentItemCount": 10,
    "itemsPerPage": 10,
    "startIndex": 11,
    "totalItems": 2700000,
    "nextLink": "https://www.google.com/search?hl=en&q=chicago+style+pizza&start=20&sa=N",
    "previousLink": "https://www.google.com/search?hl=en&q=chicago+style+pizza&start=0&sa=N",
    "pagingLinkTemplate": "https://www.google.com/search/hl=en&q=chicago+style+pizza&start={index}&sa=N",
    "items": [
      {
        "title": "Pizz'a Chicago Home Page"
        // More fields for the search results
      }
      // More search results
    ]
  }
}
```

以下是截图中各个彩色框对应的表示方式，背景色与上图一致。

*   第 <span style="background-color:rgb(180, 167, 214)">11</span> 至 20 条结果，共约 2,700,000 条 = `startIndex`
*   第 11 至 <span style="background-color:rgb(255, 217, 102)">20</span> 条结果，共约 2,700,000 条 = `startIndex + currentItemCount - 1`
*   第 11 至 20 条结果，共约
    <span style="background-color:rgb(246, 178, 107)">2,700,000</span> =
    `totalItems`
*   <span style="background-color:rgb(234, 153, 153)">搜索结果</span> = `items`（按适当格式展示）
*   <span style="background-color:rgb(182, 215, 168)">上一页/下一页</span> = `previousLink` / `nextLink`
*   <span style="background-color:rgb(159, 197, 232)">“Gooooooooooogle”中的数字链接</span>由 `pageLinkTemplate` 生成。开发者负责计算 `{index}` 的值并将其代入 `pageLinkTemplate`。`pageLinkTemplate` 中的 `{index}` 变量计算方式如下。
    *   索引 1 = `0 * itemsPerPage = 0`
    *   索引 2 = `2 * itemsPerPage = 10`
    *   索引 3 = `3 * itemsPerPage = 20`
    *   索引 N = `N * itemsPerPage`

<a id="Appendix"></a>

## 附录

<a id="Appendix_A"></a>

### 附录 A　JavaScript 保留字

以下是属性命名时应避免使用的 JavaScript 保留字。

下列词语由 JavaScript 语言保留，不能用点号语法引用。此列表依据撰写时掌握的信息整理，可能随时间或具体执行环境而有所不同。

摘自 [ECMAScript 语言规范第 5 版](https://www.ecma-international.org/publications-and-standards/standards/ecma-262/)。

<div class='badcode'></div>

```
abstract
boolean break byte
case catch char class const continue
debugger default delete do double
else enum export extends
false final finally float for function
goto
if implements import in instanceof int interface
let long
native new null
package private protected public
return
short static super switch synchronized
this throw throws transient true try typeof
var volatile void
while with
yield
```
