# Crystools · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `Switch from any [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch from any · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `any` | `*` | Wildcard |
| Required | `boolean` | `BOOLEAN` | Boolean |
| Output 1 | `on_true` | `*` | Wildcard |
| Output 2 | `on_false` | `*` | Wildcard |

<a name="node-22"></a>

### 🪛 Switch image

Workflow ID `Switch image [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch image · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `IMAGE` | Image batch |
| Required | `on_true` | `IMAGE` | Image batch |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-23"></a>

### 🪛 Switch latent

Workflow ID `Switch latent [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch latent · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `LATENT` | Latent samples |
| Required | `on_true` | `LATENT` | Latent samples |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-24"></a>

### 🪛 Switch mask

Workflow ID `Switch mask [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch mask · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `MASK` | Mask |
| Required | `on_true` | `MASK` | Mask |
| Output 1 | `mask` | `MASK` | Mask |

<a name="node-25"></a>

### 🪛 Switch string

Workflow ID `Switch string [Crystools]` · Menu `crystools 🪛/Switch`

![🪛 Switch string · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `boolean` | `BOOLEAN` | Boolean |
| Required | `on_false` | `STRING` | Text |
| Required | `on_true` | `STRING` | Text |
| Output 1 | `string` | `STRING` | Text |

<a name="node-26"></a>

### 🪛 JSON comparator

Workflow ID `JSON comparator [Crystools]` · Menu `crystools 🪛/Utils`

![🪛 JSON comparator · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json_new` | `JSON` | Connected input |
| Required | `json_old` | `JSON` | Connected input |
| Output 1 | `json_compared` | `JSON` | — |

This node can serve as a workflow output.

<a name="node-27"></a>

### 🪛 JSON extractor (BETA)

Workflow ID `JSON extractor [Crystools]` · Menu `crystools 🪛/Utils`

![🪛 JSON extractor (BETA) · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `json` | `JSON` | Connected input |
| Optional | `default` | `STRING` | Text |
| Optional | `key` | `STRING` | Text |
| Output 1 | `any` | `*` | Wildcard |
| Output 2 | `string` | `STRING` | Text |
| Output 3 | `int` | `INT` | Integer |
| Output 4 | `float` | `FLOAT` | Float |
| Output 5 | `boolean` | `BOOLEAN` | Boolean |

<a name="node-28"></a>

### 🪛 Read JSON file (BETA)

Workflow ID `Read JSON file [Crystools]` · Menu `crystools 🪛/Utils`

![🪛 Read JSON file (BETA) · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `path_to_json` | `STRING` | Text |
| Output 1 | `json` | `JSON` | — |

<a name="node-29"></a>

### 🪛 Stats system (powered by WAS)

Workflow ID `Stats system [Crystools]` · Menu `crystools 🪛/Utils`

![🪛 Stats system (powered by WAS) · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `latent` | `LATENT` | Latent samples |
| Output 1 | `latent` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-02.md)
