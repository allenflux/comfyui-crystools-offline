# Crystools · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `Metadata extractor [Crystools]` · Menu `crystools 🪛/Metadata`

![🪛 Metadata extractor · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `metadata_raw` | `METADATA_RAW` | Connected input |
| Output 1 | `prompt` | `JSON` | — |
| Output 2 | `workflow` | `JSON` | — |
| Output 3 | `file info` | `JSON` | — |
| Output 4 | `raw to JSON` | `JSON` | — |
| Output 5 | `raw to property` | `STRING` | Text |
| Output 6 | `raw to csv` | `STRING` | Text |

<a name="node-12"></a>

### 🪛 Pipe from any

Workflow ID `Pipe from any [Crystools]` · Menu `crystools 🪛/Pipe`

![🪛 Pipe from any · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `CPipeAny` | `CPipeAny` | — |
| Output 1 | `CPipeAny` | `CPipeAny` | — |
| Output 2 | `any_1` | `*` | Wildcard |
| Output 3 | `any_2` | `*` | Wildcard |
| Output 4 | `any_3` | `*` | Wildcard |
| Output 5 | `any_4` | `*` | Wildcard |
| Output 6 | `any_5` | `*` | Wildcard |
| Output 7 | `any_6` | `*` | Wildcard |

<a name="node-13"></a>

### 🪛 Pipe to/edit any

Workflow ID `Pipe to/edit any [Crystools]` · Menu `crystools 🪛/Pipe`

![🪛 Pipe to/edit any · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `CPipeAny` | `CPipeAny` | — |
| Optional | `any_1` | `*` | Wildcard |
| Optional | `any_2` | `*` | Wildcard |
| Optional | `any_3` | `*` | Wildcard |
| Optional | `any_4` | `*` | Wildcard |
| Optional | `any_5` | `*` | Wildcard |
| Optional | `any_6` | `*` | Wildcard |
| Output 1 | `CPipeAny` | `CPipeAny` | — |

<a name="node-14"></a>

### 🪛 Primitive boolean

Workflow ID `Primitive boolean [Crystools]` · Menu `crystools 🪛/Primitive`

![🪛 Primitive boolean · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Output 1 | `boolean` | `BOOLEAN` | Boolean |

<a name="node-15"></a>

### 🪛 Primitive float

Workflow ID `Primitive float [Crystools]` · Menu `crystools 🪛/Primitive`

![🪛 Primitive float · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `float` | `FLOAT` | Float |
| Output 1 | `float` | `FLOAT` | Float |

<a name="node-16"></a>

### 🪛 Primitive integer

Workflow ID `Primitive integer [Crystools]` · Menu `crystools 🪛/Primitive`

![🪛 Primitive integer · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `int` | `INT` | Integer |
| Output 1 | `int` | `INT` | Integer |

<a name="node-17"></a>

### 🪛 Primitive string

Workflow ID `Primitive string [Crystools]` · Menu `crystools 🪛/Primitive`

![🪛 Primitive string · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Output 1 | `string` | `STRING` | Text |

<a name="node-18"></a>

### 🪛 Primitive string multiline

Workflow ID `Primitive string multiline [Crystools]` · Menu `crystools 🪛/Primitive`

![🪛 Primitive string multiline · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `string` | `STRING` | Text |
| Output 1 | `string` | `STRING` | Text |

<a name="node-19"></a>

### 🪛 Switch any

Workflow ID `Switch any [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch any · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `*` | Wildcard |
| Required | `on_true` | `*` | Wildcard |
| Output 1 | `*` | `*` | Wildcard |

<a name="node-20"></a>

### 🪛 Switch conditioning

Workflow ID `Switch conditioning [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch conditioning · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `CONDITIONING` | Conditioning |
| Required | `on_true` | `CONDITIONING` | Conditioning |
| Output 1 | `conditioning` | `CONDITIONING` | Conditioning |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
