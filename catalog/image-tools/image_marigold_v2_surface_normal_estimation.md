# Surface Normal Estimation: Marigold V2

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=image_marigold_v2_surface_normal_estimation)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_surface_normal_estimation-1.webp" width="360" alt="Surface Normal Estimation: Marigold V2 image_marigold_v2_surface_normal_estimation-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_surface_normal_estimation-2.webp" width="360" alt="Surface Normal Estimation: Marigold V2 image_marigold_v2_surface_normal_estimation-2.webp">

> Estimate surface normals from an input image using Marigold V2. The workflow generates a normal map representing the orientation of surfaces in the scene, useful for 3D reconstruction, relighting, and geometry-aware image processing.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_marigold_v2_surface_normal_estimation.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_marigold_v2_surface_normal_estimation.json)

## Details

| | |
|---|---|
| Name | `image_marigold_v2_surface_normal_estimation` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | Marigold v2 |
| Tags | Normal Estimation, Int8 |
| Type | open source |
| Date | 2026-09-14 |
| Author | ComfyUI |
| Download size | 20.9 GB |
| Min ComfyUI version | 0.36.0 |
| Usage | 13 |
| Nodes | 17 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #12 | image | greek_statue_orange_cloth.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `qwen_image_edit_2509_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) |
| `marigold_v2_normals_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) |
| `marigold_v2_normals.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/loras/marigold_v2_normals.safetensors) |
| `marigold_v2_normals_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/vae/marigold_v2_normals_vae.safetensors) |

## Subgraphs

- **Image Surface Normal Estimation (Marigold V2)** (13 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `BasicGuider` | 1 |  |
| `ConditioningLoader` | 1 |  |
| `DisableNoise` | 1 |  |
| `ImageCompare` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `LoadImage` | 1 |  |
| `LoraLoaderModelOnly` | 1 |  |
| `ManualSigmas` | 1 |  |
| `MarigoldV2PostProcess` | 1 |  |
| `MarkdownNote` | 1 |  |
| `ModelSamplingAuraFlow` | 1 |  |
| `SamplerCustomAdvanced` | 1 |  |
| `SaveImageAdvanced` | 1 |  |
| `UNETLoader` | 1 |  |
| `VAEDecode` | 1 |  |
| `VAEEncode` | 1 |  |
| `VAELoader` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Guide: [Subgraph](https://docs.comfy.org/interface/features/subgraph)

## Input Asset

- [greek_statue_orange_cloth.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/greek_statue_orange_cloth.png)

## Model Links

- [Hugging Face:Comfy-Org/marigold-v2-0](https://huggingface.co/Comfy-Org/marigold-v2-0)
- [ModelScope:Comfy-Org/marigold-v2-0](https://modelscope.cn/models/Comfy-Org/marigold-v2-0)

**diffusion_models**

- [qwen_image_edit_2509_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) (19.09 GB)

**loras**

- [marigold_v2_normals.safetensors](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/loras/marigold_v2_normals.safetensors) (1.59 GB)

**embeddings**

- [marigold_v2_normals_conditioning.safetensors](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) (2.4 MB)

**vae**

- [marigold_v2_normals_vae.safetensors](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/vae/marigold_v2_normals_vae.safetensors) (242 MB)


## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 diffusion_models/
│   │   └── qwen_image_edit_2509_int8_convrot.safetensors
│   ├── 📂 loras/
│   │   └── marigold_v2_normals.safetensors
│   ├── 📂 embeddings/
│   │   └── marigold_v2_normals_conditioning.safetensors
│   └── 📂 vae/
│       └── marigold_v2_normals_vae.safetensors
```

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
