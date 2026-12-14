# Crystools · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🪛 Show any to JSON](#node-1) | `Show any to JSON [Crystools]` | 0 / 1 | `STRING` |
| [🪛 Show any value to console/display](#node-2) | `Show any [Crystools]` | 0 / 4 | 执行终点 |
| [🪛 Get resolution](#node-3) | `Get resolution [Crystools]` | 1 / 0 | `INT` |
| [🪛 Load image with metadata](#node-4) | `Load image with metadata [Crystools]` | 1 / 0 | `IMAGE` · `MASK` · `JSON` … |
| [🪛 Preview from image](#node-5) | `Preview from image [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Preview from metadata](#node-6) | `Preview from metadata [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Save image with extra metadata](#node-7) | `Save image with extra metadata [Crystools]` | 3 / 1 | `METADATA_RAW` |
| [🪛 List of any](#node-8) | `List of any [Crystools]` | 0 / 8 | `COMBO` |
| [🪛 List of strings](#node-9) | `List of strings [Crystools]` | 0 / 9 | `STRING` · `ListString` |
| [🪛 Metadata comparator](#node-10) | `Metadata comparator [Crystools]` | 3 / 0 | `JSON` |

<a name="node-1"></a>

### 🪛 Show any to JSON

工作流标识 `Show any to JSON [Crystools]`　·　菜单 `crystools 🪛/Debugger`

![🪛 Show any to JSON · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `any_value` | `*` | 通配类型 |
| 输出 1 | `string` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-2"></a>

### 🪛 Show any value to console/display

工作流标识 `Show any [Crystools]`　·　菜单 `crystools 🪛/Debugger`

![🪛 Show any value to console/display · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `any_value` | `*` | 通配类型 |
| 可选 | `console` | `BOOLEAN` | 布尔值 |
| 可选 | `display` | `BOOLEAN` | 布尔值 |
| 可选 | `prefix` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-3"></a>

### 🪛 Get resolution

工作流标识 `Get resolution [Crystools]`　·　菜单 `crystools 🪛/Image`

![🪛 Get resolution · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-4"></a>

### 🪛 Load image with metadata

工作流标识 `Load image with metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

![🪛 Load image with metadata · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |
| 输出 3 | `prompt` | `JSON` | — |
| 输出 4 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-5"></a>

### 🪛 Preview from image

工作流标识 `Preview from image [Crystools]`　·　菜单 `crystools 🪛/Image`

![🪛 Preview from image · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-6"></a>

### 🪛 Preview from metadata

工作流标识 `Preview from metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

![🪛 Preview from metadata · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `metadata_raw` | `METADATA_RAW` | 接线输入 |
| 输出 1 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-7"></a>

### 🪛 Save image with extra metadata

工作流标识 `Save image with extra metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

![🪛 Save image with extra metadata · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `with_workflow` | `BOOLEAN` | 布尔值 |
| 可选 | `metadata_extra` | `STRING` | 文本 |
| 输出 1 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-8"></a>

### 🪛 List of any

工作流标识 `List of any [Crystools]`　·　菜单 `crystools 🪛/List`

![🪛 List of any · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `any_1` | `*` | 通配类型 |
| 可选 | `any_2` | `*` | 通配类型 |
| 可选 | `any_3` | `*` | 通配类型 |
| 可选 | `any_4` | `*` | 通配类型 |
| 可选 | `any_5` | `*` | 通配类型 |
| 可选 | `any_6` | `*` | 通配类型 |
| 可选 | `any_7` | `*` | 通配类型 |
| 可选 | `any_8` | `*` | 通配类型 |
| 输出 1 | `any_list` | `COMBO` | 列表 |

<a name="node-9"></a>

### 🪛 List of strings

工作流标识 `List of strings [Crystools]`　·　菜单 `crystools 🪛/List`

![🪛 List of strings · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `delimiter` | `STRING` | 文本 |
| 可选 | `string_1` | `STRING` | 文本 |
| 可选 | `string_2` | `STRING` | 文本 |
| 可选 | `string_3` | `STRING` | 文本 |
| 可选 | `string_4` | `STRING` | 文本 |
| 可选 | `string_5` | `STRING` | 文本 |
| 可选 | `string_6` | `STRING` | 文本 |
| 可选 | `string_7` | `STRING` | 文本 |
| 可选 | `string_8` | `STRING` | 文本 |
| 输出 1 | `concatenated` | `STRING` | 文本 |
| 输出 2 | `list_string` | `ListString` | 列表 |

<a name="node-10"></a>

### 🪛 Metadata comparator

工作流标识 `Metadata comparator [Crystools]`　·　菜单 `crystools 🪛/Metadata`

![🪛 Metadata comparator · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `metadata_raw_new` | `METADATA_RAW` | 接线输入 |
| 必填 | `metadata_raw_old` | `METADATA_RAW` | 接线输入 |
| 必填 | `what` | `COMBO` | 下拉选项 |
| 输出 1 | `diff` | `JSON` | — |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
