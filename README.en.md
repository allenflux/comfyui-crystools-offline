# Crystools

[简体中文](README.md) · English

## About

Inspect and compare image metadata or individual JSON fields to trace differences between generated images.

**Features**

- Compare image metadata and return the differences
- Extract and compare JSON fields
- Include custom metadata when saving images

<a name="catalog"></a>

[Browse all 29 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Compare sampling settings across two images</summary>

1. Load two generated images.
2. Read their metadata.
3. Compare the two records.
4. Inspect the differing parameters.

Nodes · [🪛 Load image with metadata](docs-en/ports-01.md#node-4) · [🪛 Metadata comparator](docs-en/ports-01.md#node-10)

![Compare sampling settings across two images (Chinese diagram)](docs-cn/art/workflow.svg)

![🪛 Load image with metadata wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Image width</summary>

The workflow reads a landscape image’s dimensions and previews only the width output.

Example node · [🪛 Get resolution](docs-en/ports-01.md#node-3)

![Image width](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

[Image width · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/016-measure-width.json)

The preview should contain `96`.

[Compare metadata across two images · JSON](samples/metadata-comparator.json) · [Match the dimensions of a reference image · JSON](samples/image-resolution.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-crystools-offline@1.27.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `🪛 Metadata comparator`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
