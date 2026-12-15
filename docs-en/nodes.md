# Crystools · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [crystools 🪛/Debugger](#group-1) (2)
- [crystools 🪛/Image](#group-2) (5)
- [crystools 🪛/List](#group-3) (2)
- [crystools 🪛/Metadata](#group-4) (2)
- [crystools 🪛/Pipe](#group-5) (2)
- [crystools 🪛/Primitive](#group-6) (5)
- [crystools 🪛/Switch](#group-7) (7)
- [crystools 🪛/Utils](#group-8) (4)

</details>

<a name="group-1"></a>

### crystools 🪛/Debugger

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Show any to JSON](ports-01.md#node-1) | `Show any to JSON [Crystools]` | 0 / 1 | `STRING` |
| [🪛 Show any value to console/display](ports-01.md#node-2) | `Show any [Crystools]` | 0 / 4 | Output node |

<a name="group-2"></a>

### crystools 🪛/Image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Get resolution](ports-01.md#node-3) | `Get resolution [Crystools]` | 1 / 0 | `INT` |
| [🪛 Load image with metadata](ports-01.md#node-4) | `Load image with metadata [Crystools]` | 1 / 0 | `IMAGE` · `MASK` · `JSON` … |
| [🪛 Preview from image](ports-01.md#node-5) | `Preview from image [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Preview from metadata](ports-01.md#node-6) | `Preview from metadata [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Save image with extra metadata](ports-01.md#node-7) | `Save image with extra metadata [Crystools]` | 3 / 1 | `METADATA_RAW` |

<a name="group-3"></a>

### crystools 🪛/List

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 List of any](ports-01.md#node-8) | `List of any [Crystools]` | 0 / 8 | `COMBO` |
| [🪛 List of strings](ports-01.md#node-9) | `List of strings [Crystools]` | 0 / 9 | `STRING` · `ListString` |

<a name="group-4"></a>

### crystools 🪛/Metadata

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Metadata comparator](ports-01.md#node-10) | `Metadata comparator [Crystools]` | 3 / 0 | `JSON` |
| [🪛 Metadata extractor](ports-02.md#node-11) | `Metadata extractor [Crystools]` | 1 / 0 | `JSON` · `STRING` |

<a name="group-5"></a>

### crystools 🪛/Pipe

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Pipe from any](ports-02.md#node-12) | `Pipe from any [Crystools]` | 1 / 0 | `CPipeAny` · `*` |
| [🪛 Pipe to/edit any](ports-02.md#node-13) | `Pipe to/edit any [Crystools]` | 0 / 7 | `CPipeAny` |

<a name="group-6"></a>

### crystools 🪛/Primitive

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Primitive boolean](ports-02.md#node-14) | `Primitive boolean [Crystools]` | 1 / 0 | `BOOLEAN` |
| [🪛 Primitive float](ports-02.md#node-15) | `Primitive float [Crystools]` | 1 / 0 | `FLOAT` |
| [🪛 Primitive integer](ports-02.md#node-16) | `Primitive integer [Crystools]` | 1 / 0 | `INT` |
| [🪛 Primitive string](ports-02.md#node-17) | `Primitive string [Crystools]` | 1 / 0 | `STRING` |
| [🪛 Primitive string multiline](ports-02.md#node-18) | `Primitive string multiline [Crystools]` | 1 / 0 | `STRING` |

<a name="group-7"></a>

### crystools 🪛/Switch

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 Switch any](ports-02.md#node-19) | `Switch any [Crystools]` | 3 / 0 | `*` |
| [🪛 Switch conditioning](ports-02.md#node-20) | `Switch conditioning [Crystools]` | 3 / 0 | `CONDITIONING` |
| [🪛 Switch from any](ports-03.md#node-21) | `Switch from any [Crystools]` | 2 / 0 | `*` |
| [🪛 Switch image](ports-03.md#node-22) | `Switch image [Crystools]` | 3 / 0 | `IMAGE` |
| [🪛 Switch latent](ports-03.md#node-23) | `Switch latent [Crystools]` | 3 / 0 | `LATENT` |
| [🪛 Switch mask](ports-03.md#node-24) | `Switch mask [Crystools]` | 3 / 0 | `MASK` |
| [🪛 Switch string](ports-03.md#node-25) | `Switch string [Crystools]` | 3 / 0 | `STRING` |

<a name="group-8"></a>

### crystools 🪛/Utils

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🪛 JSON comparator](ports-03.md#node-26) | `JSON comparator [Crystools]` | 2 / 0 | `JSON` |
| [🪛 JSON extractor (BETA)](ports-03.md#node-27) | `JSON extractor [Crystools]` | 1 / 2 | `*` · `STRING` · `INT` … |
| [🪛 Read JSON file (BETA)](ports-03.md#node-28) | `Read JSON file [Crystools]` | 0 / 1 | `JSON` |
| [🪛 Stats system (powered by WAS)](ports-03.md#node-29) | `Stats system [Crystools]` | 1 / 0 | `LATENT` |
