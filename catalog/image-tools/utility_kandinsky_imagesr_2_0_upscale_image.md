# Image Upscale: Kandinsky ImageSR 2.0

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=utility_kandinsky_imagesr_2_0_upscale_image)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_kandinsky_imagesr_2_0_upscale_image-1.webp" width="360" alt="Image Upscale: Kandinsky ImageSR 2.0 utility_kandinsky_imagesr_2_0_upscale_image-1.webp">

> Upscale images up to 4x with Kandinsky ImageSR 2.0, a one-step diffusion upscaler built on Kandinsky 5. It rebuilds fine texture without a text prompt, and tiling keeps large outputs within VRAM.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_kandinsky_imagesr_2_0_upscale_image.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_kandinsky_imagesr_2_0_upscale_image.json)

## Details

| | |
|---|---|
| Name | `utility_kandinsky_imagesr_2_0_upscale_image` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | Kandinsky ImageSR 2.0 |
| Tags | Image Upscale, Int8 |
| Type | open source |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Download size | 4.0 GB |
| Min ComfyUI version | 0.50.0 |
| Usage | 0 |
| Nodes | 23 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #3 | image | blue_gold_macaw.png |
| output | `SaveImage` #20 | image | utility_kandinsky_imagesr_2_0_upscale_image.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors` | `diffusion_models` | [link](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot/resolve/main/Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors) |
| `ae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) |

## Subgraphs

- **Kandinsky ImageSR 2.0 Upscale** (18 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 2 |  |
| `BasicGuider` | 1 |  |
| `ColorTransfer` | 1 |  |
| `ComfySwitchNode` | 1 |  |
| `ConditioningEmpty` | 1 |  |
| `DisableNoise` | 1 |  |
| `GetImageSize` | 1 |  |
| `ImageCompare` | 1 |  |
| `ImageMergeTileList` | 1 |  |
| `ImageScaleBy` | 1 |  |
| `KandinskyImageSRScheduler` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `LoadImage` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `PrimitiveInt` | 1 |  |
| `SamplerCustomAdvanced` | 1 |  |
| `SaveImage` | 1 |  |
| `SplitImageToTileList` | 1 |  |
| `UNETLoader` | 1 |  |
| `VAEDecode` | 1 |  |
| `VAEEncode` | 1 |  |
| `VAELoader` | 1 |  |

## Notes embedded in the workflow

<details><summary>Kandinsky ImageSR 2.0</summary>

## Input Asset

[blue_gold_macaw.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/blue_gold_macaw.png)

## About this workflow

Kandinsky ImageSR 2.0 enhances an image without a text prompt. This template uses the smaller INT8 ConvRot weights. It first resizes the image, then uses the FLUX.1 VAE to encode it. A single diffusion step predicts fine texture. After decoding, the workflow matches the colors to the original.

## Settings and limits

- **Upscale factor** — choose 1 to enhance at the original size, 2 or 4 to enlarge. At 4×, the output has 16 times as many pixels.
- **Creativity** (0–8) — start at 4. Higher values can invent detail. Lower it for text, faces or logos and check them in **Compare Images**.
- **Enable tiling** is on for Original 4B. For large outputs, keep 1024 × 1024 px tiles with 256 px overlap so the sampler also runs per tile.
- Lower **Color match strength** to keep more of the model's colors.

Use **Enter subgraph** to inspect each step.

</details>

<details><summary>Model Links</summary>

- [kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot)

**diffusion_models**

- [Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot/resolve/main/Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors) (3.7 GB)

**vae**

- [ae.safetensors](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) (319.8 MB)

### Model storage

```
ComfyUI/models/
├── diffusion_models/
│   └── Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors
└── vae/
    └── ae.safetensors
```

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
