# Crystools · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Show any to JSON](#node-1) | `Show any to JSON [Crystools]` | 0 / 1 | `STRING` |
| [🪛 Show any value to console/display](#node-2) | `Show any [Crystools]` | 0 / 4 | Output node |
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

Workflow ID `Show any to JSON [Crystools]` · Menu `crystools 🪛/Debugger`

![🪛 Show any to JSON · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `any_value` | `*` | Wildcard |
| Output 1 | `string` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-2"></a>

### 🪛 Show any value to console/display

Workflow ID `Show any [Crystools]` · Menu `crystools 🪛/Debugger`

![🪛 Show any value to console/display · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `any_value` | `*` | Wildcard |
| Optional | `console` | `BOOLEAN` | Boolean |
| Optional | `display` | `BOOLEAN` | Boolean |
| Optional | `prefix` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-3"></a>

### 🪛 Get resolution

Workflow ID `Get resolution [Crystools]` · Menu `crystools 🪛/Image`

![🪛 Get resolution · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

This node can serve as a workflow output.

<a name="node-4"></a>

### 🪛 Load image with metadata

Workflow ID `Load image with metadata [Crystools]` · Menu `crystools 🪛/Image`

![🪛 Load image with metadata · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |
| Output 3 | `prompt` | `JSON` | — |
| Output 4 | `Metadata RAW` | `METADATA_RAW` | — |

This node can serve as a workflow output.

<a name="node-5"></a>

### 🪛 Preview from image

Workflow ID `Preview from image [Crystools]` · Menu `crystools 🪛/Image`

![🪛 Preview from image · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image` | `IMAGE` | Image batch |
| Output 1 | `Metadata RAW` | `METADATA_RAW` | — |

This node can serve as a workflow output.

<a name="node-6"></a>

### 🪛 Preview from metadata

Workflow ID `Preview from metadata [Crystools]` · Menu `crystools 🪛/Image`

![🪛 Preview from metadata · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `metadata_raw` | `METADATA_RAW` | Connected input |
| Output 1 | `Metadata RAW` | `METADATA_RAW` | — |

This node can serve as a workflow output.

<a name="node-7"></a>

### 🪛 Save image with extra metadata

Workflow ID `Save image with extra metadata [Crystools]` · Menu `crystools 🪛/Image`

![🪛 Save image with extra metadata · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `filename_prefix` | `STRING` | Text |
| Required | `image` | `IMAGE` | Image batch |
| Required | `with_workflow` | `BOOLEAN` | Boolean |
| Optional | `metadata_extra` | `STRING` | Text |
| Output 1 | `Metadata RAW` | `METADATA_RAW` | — |

This node can serve as a workflow output.

<a name="node-8"></a>

### 🪛 List of any

Workflow ID `List of any [Crystools]` · Menu `crystools 🪛/List`

![🪛 List of any · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `any_1` | `*` | Wildcard |
| Optional | `any_2` | `*` | Wildcard |
| Optional | `any_3` | `*` | Wildcard |
| Optional | `any_4` | `*` | Wildcard |
| Optional | `any_5` | `*` | Wildcard |
| Optional | `any_6` | `*` | Wildcard |
| Optional | `any_7` | `*` | Wildcard |
| Optional | `any_8` | `*` | Wildcard |
| Output 1 | `any_list` | `COMBO` | List |

<a name="node-9"></a>

### 🪛 List of strings

Workflow ID `List of strings [Crystools]` · Menu `crystools 🪛/List`

![🪛 List of strings · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `delimiter` | `STRING` | Text |
| Optional | `string_1` | `STRING` | Text |
| Optional | `string_2` | `STRING` | Text |
| Optional | `string_3` | `STRING` | Text |
| Optional | `string_4` | `STRING` | Text |
| Optional | `string_5` | `STRING` | Text |
| Optional | `string_6` | `STRING` | Text |
| Optional | `string_7` | `STRING` | Text |
| Optional | `string_8` | `STRING` | Text |
| Output 1 | `concatenated` | `STRING` | Text |
| Output 2 | `list_string` | `ListString` | List |

<a name="node-10"></a>

### 🪛 Metadata comparator

Workflow ID `Metadata comparator [Crystools]` · Menu `crystools 🪛/Metadata`

![🪛 Metadata comparator · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `metadata_raw_new` | `METADATA_RAW` | Connected input |
| Required | `metadata_raw_old` | `METADATA_RAW` | Connected input |
| Required | `what` | `COMBO` | Dropdown |
| Output 1 | `diff` | `JSON` | — |

This node can serve as a workflow output.

[Node index](nodes.md) · [Next](ports-02.md)
