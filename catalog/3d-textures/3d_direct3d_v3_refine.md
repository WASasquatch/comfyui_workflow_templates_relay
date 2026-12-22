# Direct3D-V3: Mesh Refinement

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=3d_direct3d_v3_refine)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_direct3d_v3_refine-1.webp" width="360" alt="Direct3D-V3: Mesh Refinement 3d_direct3d_v3_refine-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_direct3d_v3_refine-2.webp" width="360" alt="Direct3D-V3: Mesh Refinement 3d_direct3d_v3_refine-2.webp">

> Refine a coarse owl mesh with front and top views. Direct3D-V3 adds sculpted eyes and layered feathers, then exports an untextured GLB.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_direct3d_v3_refine.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/3d_direct3d_v3_refine.json)

## Details

| | |
|---|---|
| Name | `3d_direct3d_v3_refine` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Direct3D-V3, BiRefNet v2 |
| Tags | 3D, Mesh Refinement, Int8 |
| Type | open source |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Download size | 5.9 GB |
| Min ComfyUI version | 0.49.0 |
| Usage | 0 |
| Nodes | 27 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | midnight_owl_front.png |
| input | `Load3DAdvanced` #4 | 3d | midnight_owl.obj |
| input | `LoadImage` #27 | image | midnight_owl_top.png |
| output | `SaveGLB` #22 | 3d | 3d/3d_direct3d_v3_refine.glb |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `birefnet_v2_dis5k_bf16.safetensors` | `background_removal` | [link](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) |
| `dino_v3_vit_h_bf16.safetensors` | `clip_vision` | [link](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/clip_vision/dino_v3_vit_h_bf16.safetensors) |
| `direct3d_v3_1024_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_1024_int8_convrot.safetensors) |
| `direct3d_v3_1536_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_1536_int8_convrot.safetensors) |
| `direct3d_v3_512_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_512_int8_convrot.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CFGOverride` | 3 |  |
| `KSampler` | 3 |  |
| `UNETLoader` | 3 |  |
| `Direct3DV3UpsampleStage` | 2 |  |
| `LoadImage` | 2 |  |
| `MarkdownNote` | 2 |  |
| `RemoveBackground` | 2 |  |
| `CLIPVisionLoader` | 1 |  |
| `DecimateMesh` | 1 |  |
| `Direct3DV3Conditioning` | 1 |  |
| `Direct3DV3Decode` | 1 |  |
| `Get3DComponents` | 1 |  |
| `Load3DAdvanced` | 1 |  |
| `LoadBackgroundRemovalModel` | 1 |  |
| `ModelAttentionBackend` | 1 |  |
| `RemeshMesh` | 1 |  |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>Mesh refinement</summary>

# Direct3D-V3 · Mesh Refinement

## Input Asset

- [midnight_owl.obj](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/midnight_owl.obj)
- [midnight_owl_front.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/midnight_owl_front.png)
- [midnight_owl_top.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/midnight_owl_top.png)

## About this workflow

Refine a rough owl mesh with two clay renders. Look for the rings around the eyes and the overlapping feathers on the chest. The GLB contains geometry without painted textures.

1. Load a coarse mesh facing +Z with Y up. Match the first image to its front.
2. For the second image, look straight down with the owl's back at the top. BiRefNet v2 finds the subject in each view automatically. JPGs and PNGs work without alpha or a separate mask.
3. Run all three stages and inspect the GLB in **Save 3D Model**. If you only have a front view, disconnect both top inputs in **Direct3D-V3 Conditioning**.

For another angle, expand the advanced inputs. The bottom view also needs the back at the top of the image.

</details>

<details><summary>Model links</summary>

## Model Links

[Comfy-Org/BiRefNet-v2](https://huggingface.co/Comfy-Org/BiRefNet-v2) · [Comfy-Org/Direct3D-V3](https://huggingface.co/Comfy-Org/Direct3D-V3)

- [birefnet_v2_dis5k_bf16.safetensors](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) (624.8 MB)
- [dino_v3_vit_h_bf16.safetensors](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/clip_vision/dino_v3_vit_h_bf16.safetensors) (1.68 GB)
- [direct3d_v3_512_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_512_int8_convrot.safetensors) (1.35 GB)
- [direct3d_v3_1024_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_1024_int8_convrot.safetensors) (1.35 GB)
- [direct3d_v3_1536_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Direct3D-V3/resolve/main/diffusion_models/direct3d_v3_1536_int8_convrot.safetensors) (1.35 GB)

## Model Storage Location

```
📂 ComfyUI/
└── 📂 models/
    ├── 📂 background_removal/
    │   └── birefnet_v2_dis5k_bf16.safetensors
    ├── 📂 clip_vision/
    │   └── dino_v3_vit_h_bf16.safetensors
    └── 📂 diffusion_models/
        ├── direct3d_v3_512_int8_convrot.safetensors
        ├── direct3d_v3_1024_int8_convrot.safetensors
        └── direct3d_v3_1536_int8_convrot.safetensors
```

Each stage uses the checkpoint matching its grid size. For a quicker test, connect the 512 or 1024 sampler directly to **Direct3D-V3 Decode**.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
