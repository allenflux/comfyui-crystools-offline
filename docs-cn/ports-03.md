# ComfyUI-Crystools · 接线图册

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

```mermaid
flowchart LR
    N["Switch from any"]
    A["any · *<br/>boolean · BOOLEAN"] -->|必填| N
    N -->|输出| Z["on_true · *<br/>on_false · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `any` | `*` | 通配类型 |
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `on_true` | `*` | 通配类型 |
| 输出 2 | `on_false` | `*` | 通配类型 |

<a name="node-22"></a>

### 🪛 Switch image

工作流标识 `Switch image [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch image"]
    A["boolean · BOOLEAN<br/>on_false · IMAGE<br/>on_true · IMAGE"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `IMAGE` | 图像批次 |
| 必填 | `on_true` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-23"></a>

### 🪛 Switch latent

工作流标识 `Switch latent [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch latent"]
    A["boolean · BOOLEAN<br/>on_false · LATENT<br/>on_true · LATENT"] -->|必填| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `LATENT` | 潜空间样本 |
| 必填 | `on_true` | `LATENT` | 潜空间样本 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-24"></a>

### 🪛 Switch mask

工作流标识 `Switch mask [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch mask"]
    A["boolean · BOOLEAN<br/>on_false · MASK<br/>on_true · MASK"] -->|必填| N
    N -->|输出| Z["mask · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `MASK` | 遮罩 |
| 必填 | `on_true` | `MASK` | 遮罩 |
| 输出 1 | `mask` | `MASK` | 遮罩 |

<a name="node-25"></a>

### 🪛 Switch string

工作流标识 `Switch string [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch string"]
    A["boolean · BOOLEAN<br/>on_false · STRING<br/>on_true · STRING"] -->|必填| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `STRING` | 文本 |
| 必填 | `on_true` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-26"></a>

### 🪛 JSON comparator

工作流标识 `JSON comparator [Crystools]`　·　菜单 `crystools 🪛/Utils`

```mermaid
flowchart LR
    N["JSON comparator"]
    A["json_new · JSON<br/>json_old · JSON"] -->|必填| N
    N -->|输出| Z["json_compared · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `json_new` | `JSON` | 接线输入 |
| 必填 | `json_old` | `JSON` | 接线输入 |
| 输出 1 | `json_compared` | `JSON` | — |

可作为工作流执行终点。

<a name="node-27"></a>

### 🪛 JSON extractor (BETA)

工作流标识 `JSON extractor [Crystools]`　·　菜单 `crystools 🪛/Utils`

```mermaid
flowchart LR
    N["JSON extractor (BETA)"]
    A["json · JSON"] -->|必填| N
    B["default · STRING<br/>key · STRING"] -->|可选| N
    N -->|输出| Z["any · *<br/>string · STRING<br/>int · INT<br/>float · FLOAT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Read JSON file (BETA)"]
    B["path_to_json · STRING"] -->|可选| N
    N -->|输出| Z["json · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `path_to_json` | `STRING` | 文本 |
| 输出 1 | `json` | `JSON` | — |

<a name="node-29"></a>

### 🪛 Stats system (powered by WAS)

工作流标识 `Stats system [Crystools]`　·　菜单 `crystools 🪛/Utils`

```mermaid
flowchart LR
    N["Stats system (powered by WAS)"]
    A["latent · LATENT"] -->|必填| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
