# Crystools · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🪛 Switch from any](#node-21) | `Switch from any [Crystools]` | 2 / 0 | `*` |
| [🪛 Switch image](#node-22) | `Switch image [Crystools]` | 3 / 0 | `IMAGE` |
| [🪛 Switch latent](#node-23) | `Switch latent [Crystools]` | 3 / 0 | `LATENT` |
| [🪛 Switch mask](#node-24) | `Switch mask [Crystools]` | 3 / 0 | `MASK` |
| [🪛 Switch string](#node-25) | `Switch string [Crystools]` | 3 / 0 | `STRING` |
| [🪛 JSON comparator](#node-26) | `JSON comparator [Crystools]` | 2 / 0 | `JSON` |
| [🪛 JSON extractor (BETA)](#node-27) | `JSON extractor [Crystools]` | 1 / 2 | `*` · `STRING` · `INT` … |
| [🪛 Read JSON file (BETA)](#node-28) | `Read JSON file [Crystools]` | 0 / 1 | `JSON` |
| [🪛 Stats system (powered by WAS)](#node-29) | `Stats system [Crystools]` | 1 / 0 | `LATENT` |

<a name="node-21"></a>

### 🪛 Switch from any

工作流标识 `Switch from any [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch from any · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `any` | `*` | 通配类型 |
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `on_true` | `*` | 通配类型 |
| 输出 2 | `on_false` | `*` | 通配类型 |

<a name="node-22"></a>

### 🪛 Switch image

工作流标识 `Switch image [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch image · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `IMAGE` | 图像批次 |
| 必填 | `on_true` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-23"></a>

### 🪛 Switch latent

工作流标识 `Switch latent [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch latent · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `LATENT` | 潜空间样本 |
| 必填 | `on_true` | `LATENT` | 潜空间样本 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-24"></a>

### 🪛 Switch mask

工作流标识 `Switch mask [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch mask · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `MASK` | 遮罩 |
| 必填 | `on_true` | `MASK` | 遮罩 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-25"></a>

### 🪛 Switch string

工作流标识 `Switch string [Crystools]`　·　菜单 `crystools 🪛/Switch`

![🪛 Switch string · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `STRING` | 文本 |
| 必填 | `on_true` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-26"></a>

### 🪛 JSON comparator

工作流标识 `JSON comparator [Crystools]`　·　菜单 `crystools 🪛/Utils`

![🪛 JSON comparator · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json_new` | `JSON` | 接线输入 |
| 必填 | `json_old` | `JSON` | 接线输入 |
| 输出 1 | `json_compared` | `JSON` | — |

可作为工作流执行终点。

<a name="node-27"></a>

### 🪛 JSON extractor (BETA)

工作流标识 `JSON extractor [Crystools]`　·　菜单 `crystools 🪛/Utils`

![🪛 JSON extractor (BETA) · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json` | `JSON` | 接线输入 |
| 可选 | `default` | `STRING` | 文本 |
| 可选 | `key` | `STRING` | 文本 |
| 输出 1 | `any` | `*` | 通配类型 |
| 输出 2 | `string` | `STRING` | 文本 |
| 输出 3 | `int` | `INT` | 整数 |
| 输出 4 | `float` | `FLOAT` | 浮点数 |
| 输出 5 | `boolean` | `BOOLEAN` | 布尔值 |

<a name="node-28"></a>

### 🪛 Read JSON file (BETA)

工作流标识 `Read JSON file [Crystools]`　·　菜单 `crystools 🪛/Utils`

![🪛 Read JSON file (BETA) · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `path_to_json` | `STRING` | 文本 |
| 输出 1 | `json` | `JSON` | — |

<a name="node-29"></a>

### 🪛 Stats system (powered by WAS)

工作流标识 `Stats system [Crystools]`　·　菜单 `crystools 🪛/Utils`

![🪛 Stats system (powered by WAS) · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
