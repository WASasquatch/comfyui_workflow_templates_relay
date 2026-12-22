# Comfy Tatami: Image to Material

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=image_tatami_i2mat)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-1.webp" width="360" alt="Comfy Tatami: Image to Material image_tatami_i2mat-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-2.webp" width="360" alt="Comfy Tatami: Image to Material image_tatami_i2mat-2.webp">

> Takes a top-down view texture image as input and generates the corresponding PBR material maps: base color, normal, height, roughness and ambient occlusion.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_tatami_i2mat.json)

## Details

| | |
|---|---|
| Name | `image_tatami_i2mat` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Comfy Tatami, Marigold v2, Qwen-Image-Edit |
| Tags | Image, Image Edit, 3D Texturing |
| Type | open source |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Download size | 27.7 GB |
| Min ComfyUI version | 0.49.0 |
| Usage | 116 |
| Nodes | 48 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #99 | image | stratified_sandstone.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `qwen_image_edit_2509_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) |
| `marigold_v2_albedo_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_albedo_conditioning.safetensors) |
| `marigold_v2_depth_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_depth_conditioning.safetensors) |
| `marigold_v2_normals_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) |
| `comfy_tatami_ao.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_ao.safetensors) |
| `comfy_tatami_basecolor.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_basecolor.safetensors) |
| `comfy_tatami_height.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_height.safetensors) |
| `comfy_tatami_normal.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_normal.safetensors) |
| `comfy_tatami_roughness.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_roughness.safetensors) |
| `marigold_v2_albedo_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_albedo_vae.safetensors) |
| `marigold_v2_depth_log_stage2_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_depth_log_stage2_vae.safetensors) |
| `marigold_v2_normals_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_normals_vae.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `BasicGuider` | 5 |  |
| `LoraLoaderModelOnly` | 5 |  |
| `SamplerCustomAdvanced` | 5 |  |
| `SaveImageAdvanced` | 5 |  |
| `VAEDecode` | 5 |  |
| `ConditioningLoader` | 3 |  |
| `MarigoldV2PostProcess` | 3 |  |
| `SeamlessTilingVAE` | 3 |  |
| `VAEEncode` | 3 |  |
| `VAELoader` | 3 |  |
| `DisableNoise` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `LoadImage` | 1 |  |
| `ManualSigmas` | 1 |  |
| `MarkdownNote` | 1 |  |
| `ModelSamplingAuraFlow` | 1 |  |
| `SeamlessTiling` | 1 |  |
| `UNETLoader` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Comfy Tatami: Image to PBR Material

**Texture image → five PBR maps.** Comfy Tatami turns one texture image into basecolor, normal, height, roughness and ambient occlusion maps. Each map has its own LoRA for Qwen-Image-Edit-2509, fine-tuned from Marigold V2, and runs locally.

## How to use it

- Load your texture in **Load Image**. Use a flat, top-down, evenly lit surface. Comfy Tatami was trained on 1024 px crops of 2048 px top-down material renders, so square textures in that range match its training best.
- The **Seamless Tiling** nodes keep the maps tileable when the input tiles. Set them to false for an image that does not tile, so its opposite edges don't blend into each other.

## Outputs

| Map | File prefix | Format |
|---|---|---|
| Basecolor | `tatami_basecolor` | 8-bit sRGB PNG |
| Height | `tatami_height` | 16-bit grayscale PNG |
| Normal | `tatami_normal` | 8-bit PNG |
| Roughness | `tatami_roughness` | 8-bit grayscale PNG |
| Ambient occlusion | `tatami_ao` | 8-bit grayscale PNG |

## Model Links

- [Hugging Face:Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)
- [ModelScope:Comfy-Org/Comfy-Tatami](https://modelscope.cn/models/Comfy-Org/Comfy-Tatami)

**diffusion_models**

- [qwen_image_edit_2509_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) (19.09 GB)

**loras**

- [comfy_tatami_ao.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_ao.safetensors) (1.59 GB)
- [comfy_tatami_basecolor.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_basecolor.safetensors) (1.59 GB)
- [comfy_tatami_height.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_height.safetensors) (1.59 GB)
- [comfy_tatami_normal.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_normal.safetensors) (1.59 GB)
- [comfy_tatami_roughness.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_roughness.safetensors) (1.59 GB)

**embeddings**

- [marigold_v2_albedo_conditioning.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_albedo_conditioning.safetensors) (2.5 MB)
- [marigold_v2_depth_conditioning.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_depth_conditioning.safetensors) (2.3 MB)
- [marigold_v2_normals_conditioning.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) (2.4 MB)

**vae**

- [marigold_v2_albedo_vae.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_albedo_vae.safetensors) (242 MB)
- [marigold_v2_depth_log_stage2_vae.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_depth_log_stage2_vae.safetensors) (242 MB)
- [marigold_v2_normals_vae.safetensors](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_normals_vae.safetensors) (242 MB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 diffusion_models/
│   │   └── qwen_image_edit_2509_int8_convrot.safetensors
│   ├── 📂 loras/
│   │   ├── comfy_tatami_ao.safetensors
│   │   ├── comfy_tatami_basecolor.safetensors
│   │   ├── comfy_tatami_height.safetensors
│   │   ├── comfy_tatami_normal.safetensors
│   │   └── comfy_tatami_roughness.safetensors
│   ├── 📂 embeddings/
│   │   ├── marigold_v2_albedo_conditioning.safetensors
│   │   ├── marigold_v2_depth_conditioning.safetensors
│   │   └── marigold_v2_normals_conditioning.safetensors
│   └── 📂 vae/
│       ├── marigold_v2_albedo_vae.safetensors
│       ├── marigold_v2_depth_log_stage2_vae.safetensors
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
