# ComfyUI-Crystools · 接线图册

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

```mermaid
flowchart LR
    N["Show any to JSON"]
    B["any_value · *"] -->|可选| N
    N -->|输出| Z["string · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `any_value` | `*` | 通配类型 |
| 输出 1 | `string` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-2"></a>

### 🪛 Show any value to console/display

工作流标识 `Show any [Crystools]`　·　菜单 `crystools 🪛/Debugger`

```mermaid
flowchart LR
    N["Show any value to console/display"]
    B["any_value · *<br/>console · BOOLEAN<br/>display · BOOLEAN<br/>prefix · STRING"] -->|可选| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Get resolution"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

可作为工作流执行终点。

<a name="node-4"></a>

### 🪛 Load image with metadata

工作流标识 `Load image with metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

```mermaid
flowchart LR
    N["Load image with metadata"]
    A["image · COMBO"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK<br/>prompt · JSON<br/>Metadata RAW · METADATA_RAW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Preview from image"]
    B["image · IMAGE"] -->|可选| N
    N -->|输出| Z["Metadata RAW · METADATA_RAW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-6"></a>

### 🪛 Preview from metadata

工作流标识 `Preview from metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

```mermaid
flowchart LR
    N["Preview from metadata"]
    B["metadata_raw · METADATA_RAW"] -->|可选| N
    N -->|输出| Z["Metadata RAW · METADATA_RAW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `metadata_raw` | `METADATA_RAW` | 接线输入 |
| 输出 1 | `Metadata RAW` | `METADATA_RAW` | — |

可作为工作流执行终点。

<a name="node-7"></a>

### 🪛 Save image with extra metadata

工作流标识 `Save image with extra metadata [Crystools]`　·　菜单 `crystools 🪛/Image`

```mermaid
flowchart LR
    N["Save image with extra metadata"]
    A["filename_prefix · STRING<br/>image · IMAGE<br/>with_workflow · BOOLEAN"] -->|必填| N
    B["metadata_extra · STRING"] -->|可选| N
    N -->|输出| Z["Metadata RAW · METADATA_RAW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["List of any"]
    B["any_1 · *<br/>any_2 · *<br/>any_3 · *<br/>any_4 · *<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["any_list · COMBO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["List of strings"]
    B["delimiter · STRING<br/>string_1 · STRING<br/>string_2 · STRING<br/>string_3 · STRING<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["concatenated · STRING<br/>list_string · ListString"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Metadata comparator"]
    A["metadata_raw_new · METADATA_RAW<br/>metadata_raw_old · METADATA_RAW<br/>what · COMBO"] -->|必填| N
    N -->|输出| Z["diff · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `metadata_raw_new` | `METADATA_RAW` | 接线输入 |
| 必填 | `metadata_raw_old` | `METADATA_RAW` | 接线输入 |
| 必填 | `what` | `COMBO` | 下拉选项 |
| 输出 1 | `diff` | `JSON` | — |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
