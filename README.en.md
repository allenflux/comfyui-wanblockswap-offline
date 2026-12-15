# Wan BlockSwap

[简体中文](README.md) · English

## About

Move selected Wan model blocks between GPU and system memory. Tune the number of swapped blocks to balance VRAM use and sampling time.

**Features**

- Model block offloading controlled by `blocks_to_swap`
- Separate offloading for image and text embeddings
- Optional nonblocking transfers with `use_non_blocking`

<a name="catalog"></a>

[View parameters and wiring diagram](#ports)

## Examples

<details>
<summary>Tune block swapping to reduce VRAM use</summary>

Nodes · [WanVideoBlockSwap (Local)](#node-1)

![Tune block swapping to reduce VRAM use (Chinese diagram)](docs-cn/art/workflow.svg)

![WanVideoBlockSwap (Local) wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Set the block swap count for Wan image-to-video</summary>

![Set the block swap count for Wan image-to-video](samples/comfy_usage.png)

</details>

## ComfyUI workflow

Start with [WanVideoBlockSwap (Local)](#node-1).

1. Load a native Wan model.
2. Set the block swap count.
3. Sample with identical settings.
4. Compare VRAM use and runtime.

[Set the block swap count for Wan image-to-video · JSON](samples/example_workflow.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-wanblockswap-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `WanVideoBlockSwap (Local)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>WanVideoBlockSwap (Local)</summary>

Workflow ID `WanBlockSwapLocal` · Menu `ComfyUI-wanBlockswap`

![WanVideoBlockSwap (Local) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `blocks_to_swap` | `INT` | 0 to 40 |
| Required | `offload_img_emb` | `BOOLEAN` | Boolean |
| Required | `offload_txt_emb` | `BOOLEAN` | Boolean |
| Required | `use_non_blocking` | `BOOLEAN` | Boolean |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
