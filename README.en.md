# Florence-2

[简体中文](README.md) · English

## About

Caption images, locate objects and read text with Florence-2. Reuse one loaded model across several visual tasks.

**Features**

- Caption entire images or individual regions
- Read text, locate objects and return masks
- Keep the model loaded between tasks

<details>
<summary>Supported options for common parameters</summary>

- [Florence2ModelLoader](docs-en/ports-01.md#node-3) · `precision`  
  `fp16` · `bf16` · `fp32`

</details>

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Generate an image caption</summary>

Nodes · [Florence2ModelLoader](docs-en/ports-01.md#node-3) · [Florence2Run](docs-en/ports-01.md#node-4)

![Generate an image caption (Chinese diagram)](docs-cn/art/workflow.svg)

![Florence2ModelLoader wiring diagram](docs-cn/art/node-003.svg)

</details>

## ComfyUI workflow

Start with [Florence2ModelLoader](docs-en/ports-01.md#node-3).

1. Load the vision model.
2. Connect the input image.
3. Select the captioning task.
4. Read the generated caption.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-florence2-offline@1.1.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Florence2Run`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
