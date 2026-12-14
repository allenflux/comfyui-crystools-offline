# ComfyUI-Crystools · 接线图册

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

```mermaid
flowchart LR
    N["Metadata extractor"]
    A["metadata_raw · METADATA_RAW"] -->|必填| N
    N -->|输出| Z["prompt · JSON<br/>workflow · JSON<br/>file info · JSON<br/>raw to JSON · JSON<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Pipe from any"]
    A["CPipeAny"] -->|必填| N
    N -->|输出| Z["CPipeAny<br/>any_1 · *<br/>any_2 · *<br/>any_3 · *<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Pipe to/edit any"]
    B["CPipeAny<br/>any_1 · *<br/>any_2 · *<br/>any_3 · *<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["CPipeAny"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Primitive boolean"]
    A["boolean · BOOLEAN"] -->|必填| N
    N -->|输出| Z["boolean · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `boolean` | `BOOLEAN` | 布尔值 |

<a name="node-15"></a>

### 🪛 Primitive float

工作流标识 `Primitive float [Crystools]`　·　菜单 `crystools 🪛/Primitive`

```mermaid
flowchart LR
    N["Primitive float"]
    A["float · FLOAT"] -->|必填| N
    N -->|输出| Z["float · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `float` | `FLOAT` | 浮点数 |
| 输出 1 | `float` | `FLOAT` | 浮点数 |

<a name="node-16"></a>

### 🪛 Primitive integer

工作流标识 `Primitive integer [Crystools]`　·　菜单 `crystools 🪛/Primitive`

```mermaid
flowchart LR
    N["Primitive integer"]
    A["int · INT"] -->|必填| N
    N -->|输出| Z["int · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `int` | `INT` | 整数 |
| 输出 1 | `int` | `INT` | 整数 |

<a name="node-17"></a>

### 🪛 Primitive string

工作流标识 `Primitive string [Crystools]`　·　菜单 `crystools 🪛/Primitive`

```mermaid
flowchart LR
    N["Primitive string"]
    A["string · STRING"] -->|必填| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-18"></a>

### 🪛 Primitive string multiline

工作流标识 `Primitive string multiline [Crystools]`　·　菜单 `crystools 🪛/Primitive`

```mermaid
flowchart LR
    N["Primitive string multiline"]
    A["string · STRING"] -->|必填| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `string` | `STRING` | 文本 |

<a name="node-19"></a>

### 🪛 Switch any

工作流标识 `Switch any [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch any"]
    A["boolean · BOOLEAN<br/>on_false · *<br/>on_true · *"] -->|必填| N
    N -->|输出| Z["*"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `*` | 通配类型 |
| 必填 | `on_true` | `*` | 通配类型 |
| 输出 1 | `*` | `*` | 通配类型 |

<a name="node-20"></a>

### 🪛 Switch conditioning

工作流标识 `Switch conditioning [Crystools]`　·　菜单 `crystools 🪛/Switch`

```mermaid
flowchart LR
    N["Switch conditioning"]
    A["boolean · BOOLEAN<br/>on_false · CONDITIONING<br/>on_true · CONDITIONING"] -->|必填| N
    N -->|输出| Z["conditioning · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 必填 | `on_false` | `CONDITIONING` | 条件数据 |
| 必填 | `on_true` | `CONDITIONING` | 条件数据 |
| 输出 1 | `conditioning` | `CONDITIONING` | 条件数据 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
