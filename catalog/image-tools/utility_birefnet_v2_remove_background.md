# Remove Background: BiRefNet v2

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=utility_birefnet_v2_remove_background)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background-1.webp" width="360" alt="Remove Background: BiRefNet v2 utility_birefnet_v2_remove_background-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background-2.webp" width="360" alt="Remove Background: BiRefNet v2 utility_birefnet_v2_remove_background-2.webp">

> Remove any background with BiRefNet v2 and keep fine structure in the cutout, down to single hair strands, wires and thin edges. Returns an RGBA cutout plus the raw mask.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_birefnet_v2_remove_background.json)

## Details

| | |
|---|---|
| Name | `utility_birefnet_v2_remove_background` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | BiRefNet v2 |
| Tags | Remove Background |
| Type | open source |
| Date | 2026-12-06 |
| Author | ComfyUI |
| Download size | 614.4 MB |
| Min ComfyUI version | 0.48.0 |
| Usage | 76 |
| Nodes | 10 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #17 | image | snowboarder_airborne.png |
| output | `SaveImage` #22 | image | utility_birefnet_v2_remove_background.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `birefnet_v2_dis5k_bf16.safetensors` | `background_removal` | [link](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) |

## Subgraphs

- **Remove Background (BiRefNet v2)** (5 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GrowMask` | 1 |  |
| `ImageCompare` | 1 |  |
| `InvertMask` | 1 |  |
| `JoinImageWithAlpha` | 1 |  |
| `LoadBackgroundRemovalModel` | 1 |  |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `MaskPreview` | 1 |  |
| `RemoveBackground` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: BiRefNet v2</summary>

## Remove Background: BiRefNet v2

BiRefNet v2 returns an RGBA cutout plus the raw matte, and keeps thin structure — hair strands, wires, mesh — in the matte.

**bg_removal_name** picks the checkpoint. **expand** grows (positive) or shrinks (negative) the mask edge; `0` keeps the matte exactly as the model produced it.

| Checkpoint | Use it for |
| --- | --- |
| `birefnet_v2_dis5k_bf16` (default, 596 MB) | General cutouts with fine detail |
| `birefnet_v2_lite_dis5k_bf16` (67.6 MB) | Same task, about 2x faster, slightly less precise |
| `birefnet_v2_hrsod_bf16` (596 MB) | Large photos — raise **resolution** inside the subgraph to 2048+ |
| `birefnet_v2_cod_bf16` (596 MB) | Subjects that blend into their surroundings |

These are the paper's benchmark checkpoints; the author still points to BiRefNet v1 for matting. Replace the sample photo in **Load Image**.

## Model Links

- [Hugging Face: Comfy-Org/BiRefNet-v2](https://huggingface.co/Comfy-Org/BiRefNet-v2)

### Alternative Repos

- [ModelScope: Comfy-Org/BiRefNet-v2](https://modelscope.cn/models/Comfy-Org/BiRefNet-v2)

**background_removal**

- [birefnet_v2_dis5k_bf16.safetensors](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) (596 MB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   └── 📂 background_removal/
│       └── birefnet_v2_dis5k_bf16.safetensors
```

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
