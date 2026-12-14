<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Crystools · 比对两张生成图中记录的采样参数"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/016-measure-width.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

读取、提取和比较图像元数据及 JSON 字段，也能在保存图片时写入附加信息。排查两次出图的差异时，可逐项核对参数并预览中间值。

## 使用示例

![载入两张生成图 → 读取图像元数据 → 比较两组记录 → 查看不同参数](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.27.9**　·　**29** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-crystools-offline@1.27.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **🪛 Show any to JSON**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🪛 Show any to JSON](docs-cn/ports-01.md#node-1) | `Show any to JSON [Crystools]` | 0 / 1 | `STRING` |
| [🪛 Show any value to console/display](docs-cn/ports-01.md#node-2) | `Show any [Crystools]` | 0 / 4 | 执行终点 |
| [🪛 Get resolution](docs-cn/ports-01.md#node-3) | `Get resolution [Crystools]` | 1 / 0 | `INT` |
| [🪛 Load image with metadata](docs-cn/ports-01.md#node-4) | `Load image with metadata [Crystools]` | 1 / 0 | `IMAGE` · `MASK` · `JSON` … |
| [🪛 Preview from image](docs-cn/ports-01.md#node-5) | `Preview from image [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Preview from metadata](docs-cn/ports-01.md#node-6) | `Preview from metadata [Crystools]` | 0 / 1 | `METADATA_RAW` |
| [🪛 Save image with extra metadata](docs-cn/ports-01.md#node-7) | `Save image with extra metadata [Crystools]` | 3 / 1 | `METADATA_RAW` |
| [🪛 List of any](docs-cn/ports-01.md#node-8) | `List of any [Crystools]` | 0 / 8 | `COMBO` |
| [🪛 List of strings](docs-cn/ports-01.md#node-9) | `List of strings [Crystools]` | 0 / 9 | `STRING` · `ListString` |
| [🪛 Metadata comparator](docs-cn/ports-01.md#node-10) | `Metadata comparator [Crystools]` | 3 / 0 | `JSON` |
| [🪛 Metadata extractor](docs-cn/ports-02.md#node-11) | `Metadata extractor [Crystools]` | 1 / 0 | `JSON` · `STRING` |
| [🪛 Pipe from any](docs-cn/ports-02.md#node-12) | `Pipe from any [Crystools]` | 1 / 0 | `CPipeAny` · `*` |
| [🪛 Pipe to/edit any](docs-cn/ports-02.md#node-13) | `Pipe to/edit any [Crystools]` | 0 / 7 | `CPipeAny` |
| [🪛 Primitive boolean](docs-cn/ports-02.md#node-14) | `Primitive boolean [Crystools]` | 1 / 0 | `BOOLEAN` |
| [🪛 Primitive float](docs-cn/ports-02.md#node-15) | `Primitive float [Crystools]` | 1 / 0 | `FLOAT` |
| [🪛 Primitive integer](docs-cn/ports-02.md#node-16) | `Primitive integer [Crystools]` | 1 / 0 | `INT` |
| [🪛 Primitive string](docs-cn/ports-02.md#node-17) | `Primitive string [Crystools]` | 1 / 0 | `STRING` |
| [🪛 Primitive string multiline](docs-cn/ports-02.md#node-18) | `Primitive string multiline [Crystools]` | 1 / 0 | `STRING` |
| [🪛 Switch any](docs-cn/ports-02.md#node-19) | `Switch any [Crystools]` | 3 / 0 | `*` |
| [🪛 Switch conditioning](docs-cn/ports-02.md#node-20) | `Switch conditioning [Crystools]` | 3 / 0 | `CONDITIONING` |
| [🪛 Switch from any](docs-cn/ports-03.md#node-21) | `Switch from any [Crystools]` | 2 / 0 | `*` |
| [🪛 Switch image](docs-cn/ports-03.md#node-22) | `Switch image [Crystools]` | 3 / 0 | `IMAGE` |
| [🪛 Switch latent](docs-cn/ports-03.md#node-23) | `Switch latent [Crystools]` | 3 / 0 | `LATENT` |
| [🪛 Switch mask](docs-cn/ports-03.md#node-24) | `Switch mask [Crystools]` | 3 / 0 | `MASK` |
| [🪛 Switch string](docs-cn/ports-03.md#node-25) | `Switch string [Crystools]` | 3 / 0 | `STRING` |
| [🪛 JSON comparator](docs-cn/ports-03.md#node-26) | `JSON comparator [Crystools]` | 2 / 0 | `JSON` |
| [🪛 JSON extractor (BETA)](docs-cn/ports-03.md#node-27) | `JSON extractor [Crystools]` | 1 / 2 | `*` · `STRING` · `INT` … |
| [🪛 Read JSON file (BETA)](docs-cn/ports-03.md#node-28) | `Read JSON file [Crystools]` | 0 / 1 | `JSON` |
| [🪛 Stats system (powered by WAS)](docs-cn/ports-03.md#node-29) | `Stats system [Crystools]` | 1 / 0 | `LATENT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-crystools-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Crystools](https://github.com/crystian/ComfyUI-Crystools) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`1` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
