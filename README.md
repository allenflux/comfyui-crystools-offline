# Crystools

简体中文 · [English](README.en.md)

## 简介

读取、提取和比较图像元数据及 JSON 字段，也能在保存图片时写入附加信息。

**主要功能**

- 对比两份图片元数据并输出差异
- 提取和比较 JSON 字段
- 保存图像时附加自定义元数据

<a name="catalog"></a>

[查看全部 29 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>对比两张图的采样参数</summary>

想知道两张成图为什么不同，可以分别载入带元数据的图片，逐项比较其中的采样设置。也能提取单个字段，在画布上直接预览。

相关节点　[🪛 Load image with metadata](docs-cn/ports-01.md#node-4) · [🪛 Metadata comparator](docs-cn/ports-01.md#node-10)

![对比两张图的采样参数](docs-cn/art/workflow.svg)

![🪛 Load image with metadata 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>读取图像宽度</summary>

从一张横向纯色图读取分辨率，只将宽度端口接到预览节点。

示例节点　[🪛 Get resolution](docs-cn/ports-01.md#node-3)

![读取图像宽度](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

[读取图像宽度 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/016-measure-width.json)

预览文本应包含 `96`。

[对比两张图片的元数据 · JSON](samples/metadata-comparator.json) · [沿用参考图的宽高 · JSON](samples/image-resolution.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-crystools-offline@1.27.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `🪛 Metadata comparator`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
