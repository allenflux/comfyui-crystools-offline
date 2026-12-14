# Crystools · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🪛 Metadata extractor](#node-11) | `Metadata extractor [Crystools]` | 1 / 0 | `JSON` · `STRING` |
| [🪛 Pipe from any](#node-12) | `Pipe from any [Crystools]` | 1 / 0 | `CPipeAny` · `*` |
| [🪛 Pipe to/edit any](#node-13) | `Pipe to/edit any [Crystools]` | 0 / 7 | `CPipeAny` |
| [🪛 Primitive boolean](#node-14) | `Primitive boolean [Crystools]` | 1 / 0 | `BOOLEAN` |
| [🪛 Primitive float](#node-15) | `Primitive float [Crystools]` | 1 / 0 | `FLOAT` |
| [🪛 Primitive integer](#node-16) | `Primitive integer [Crystools]` | 1 / 0 | `INT` |
| [🪛 Primitive string](#node-17) | `Primitive string [Crystools]` | 1 / 0 | `STRING` |
| [🪛 Primitive string multiline](#node-18) | `Primitive string multiline [Crystools]` | 1 / 0 | `STRING` |
| [🪛 Switch any](#node-19) | `Switch any [Crystools]` | 3 / 0 | `*` |
| [🪛 Switch conditioning](#node-20) | `Switch conditioning [Crystools]` | 3 / 0 | `CONDITIONING` |

<a name="node-11"></a>

### 🪛 Metadata extractor

工作流标识 `Metadata extractor [Crystools]`　·　菜单 `crystools 🪛/Metadata`

![🪛 Metadata extractor · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `metadata_raw` | `METADATA_RAW` | 接线输入 |
| 输出 1 | `prompt` | `JSON` | — |
| 输出 2 | `workflow` | `JSON` | — |
| 输出 3 | `file info` | `JSON` | — |
| 输出 4 | `raw to JSON` | `JSON` | — |
| 输出 5 | `raw to property` | `STRING` | 文本 |
| 输出 6 | `raw to csv` | `STRING` | 文本 |

<a name="node-12"></a>

### 🪛 Pipe from any

工作流标识 `Pipe from any [Crystools]`　·　菜单 `crystools 🪛/Pipe`

![🪛 Pipe from any · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `CPipeAny` | `CPipeAny` | — |
| 输出 1 | `CPipeAny` | `CPipeAny` | — |
| 输出 2 | `any_1` | `*` | 通配类型 |
| 输出 3 | `any_2` | `*` | 通配类型 |
| 输出 4 | `any_3` | `*` | 通配类型 |
| 输出 5 | `any_4` | `*` | 通配类型 |
| 输出 6 | `any_5` | `*` | 通配类型 |
| 输出 7 | `any_6` | `*` | 通配类型 |

<a name="node-13"></a>

### 🪛 Pipe to/edit any

工作流标识 `Pipe to/edit any [Crystools]`　·　菜单 `crystools 🪛/Pipe`

![🪛 Pipe to/edit any · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `CPipeAny` | `CPipeAny` | — |
| 可选 | `any_1` | `*` | 通配类型 |
| 可选 | `any_2` | `*` | 通配类型 |
| 可选 | `any_3` | `*` | 通配类型 |
| 可选 | `any_4` | `*` | 通配类型 |
| 可选 | `any_5` | `*` | 通配类型 |
| 可选 | `any_6` | `*` | 通配类型 |
| 输出 1 | `CPipeAny` | `CPipeAny` | — |

<a name="node-14"></a>

### 🪛 Primitive boolean

工作流标识 `Primitive boolean [Crystools]`　·　菜单 `crystools 🪛/Primitive`

![🪛 Primitive boolean · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `boolean` | `BOOLEAN` | 布尔值 |

<a name="node-15"></a>

### 🪛 Primitive float

工作流标识 `Primitive float [Crystools]`　·　菜单 `crystools 🪛/Primitive`

![🪛 Primitive float · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float` | `FLOAT` | 浮点数 |
| 输出 1 | `float` | `FLOAT` | 浮点数 |

<a name="node-16"></a>

### 🪛 Primitive integer

工作流标识 `Primitive integer [Crystools]`　·　菜单 `crystools 🪛/Primitive`

![🪛 Primitive integer · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int` | `INT` | 整数 |
| 输出 1 | `int` | `INT` | 整数 |

<a name="node-17"></a>

### 🪛 Primitive string

工作流标识 `Primitive string [Crystools]`　·　菜单 `crystools 🪛/Primitive`

![🪛 Primitive string · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-18"></a>

### 🪛 Primitive string multiline

工作流标识 `Primitive string multiline [Crystools]`　·　菜单 `crystools 🪛/Primitive`

![🪛 Primitive string multiline · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-19"></a>

### 🪛 Switch any

工作流标识 `Switch any [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch any · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `*` | 通配类型 |
| 必填 | `on_true` | `*` | 通配类型 |
| 输出 1 | `*` | `*` | 通配类型 |

<a name="node-20"></a>

### 🪛 Switch conditioning

工作流标识 `Switch conditioning [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch conditioning · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `CONDITIONING` | 条件数据 |
| 必填 | `on_true` | `CONDITIONING` | 条件数据 |
| 输出 1 | `conditioning` | `CONDITIONING` | 条件数据 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
