# Comfy Tatami: Text to Material

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=image_tatami_t2mat)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-1.webp" width="360" alt="Comfy Tatami: Text to Material image_tatami_t2mat-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-2.webp" width="360" alt="Comfy Tatami: Text to Material image_tatami_t2mat-2.webp">

> Takes a text prompt as input and generates the corresponding PBR material maps: base color, normal, height, roughness and ambient occlusion.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_tatami_t2mat.json)

## Details

| | |
|---|---|
| Name | `image_tatami_t2mat` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Comfy Tatami, Marigold v2, Qwen-Image-Edit, MiniMax H3 Image |
| Tags | Image, Text to Image, 3D Texturing |
| Type | open source |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Download size | 73.6 GB |
| Min ComfyUI version | 0.49.0 |
| Usage | 213 |
| Nodes | 58 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `minimax_h3_image_pruned_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors) |
| `qwen_image_edit_2509_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) |
| `marigold_v2_albedo_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_albedo_conditioning.safetensors) |
| `marigold_v2_depth_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_depth_conditioning.safetensors) |
| `marigold_v2_normals_conditioning.safetensors` | `embeddings` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) |
| `comfy_tatami_ao.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_ao.safetensors) |
| `comfy_tatami_basecolor.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_basecolor.safetensors) |
| `comfy_tatami_height.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_height.safetensors) |
| `comfy_tatami_normal.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_normal.safetensors) |
| `comfy_tatami_roughness.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_roughness.safetensors) |
| `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) |
| `marigold_v2_albedo_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_albedo_vae.safetensors) |
| `marigold_v2_depth_log_stage2_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_depth_log_stage2_vae.safetensors) |
| `marigold_v2_normals_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/vae/marigold_v2_normals_vae.safetensors) |
| `minimax_h3_image_vae_fp16.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `VAEDecode` | 6 |  |
| `BasicGuider` | 5 |  |
| `LoraLoaderModelOnly` | 5 |  |
| `SamplerCustomAdvanced` | 5 |  |
| `SaveImageAdvanced` | 5 |  |
| `SeamlessTilingVAE` | 4 |  |
| `VAELoader` | 4 |  |
| `ConditioningLoader` | 3 |  |
| `MarigoldV2PostProcess` | 3 |  |
| `VAEEncode` | 3 |  |
| `SeamlessTiling` | 2 |  |
| `UNETLoader` | 2 |  |
| `CLIPLoader` | 1 |  |
| `ConditioningZeroOut` | 1 |  |
| `DisableNoise` | 1 |  |
| `ImageOffset` | 1 |  |
| `KSampler` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `ManualSigmas` | 1 |  |
| `MarkdownNote` | 1 |  |
| `MiniMaxH3ImageConditioning` | 1 |  |
| `ModelSamplingAuraFlow` | 1 |  |
| `SaveImage` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Comfy Tatami: Text to PBR Material

**Text prompt → seamless texture → five PBR maps.** MiniMax H3 Image generates a 2048 px seamless texture from your prompt, then Comfy Tatami turns it into basecolor, normal, height, roughness and ambient occlusion maps. Each map has its own LoRA for Qwen-Image-Edit-2509, fine-tuned from Marigold V2, and runs locally.

## How to use it

- Describe your material in the **MiniMax H3 Image Conditioning** prompt. Describe a surface seen from a top-down view. Like the example prompt, start with "Seamless tileable texture, flat top-down orthographic view of [...] even soft lighting, no vignette, no perspective".
- The seed in **KSampler** is fixed. Change it to get another variation of the same prompt.
- **Offset Image** shifts the texture image by half its width and height to place its borders in the center. This is just to check the image is seamless tiling. The node is optional.

## Outputs

| Output | File prefix | Format |
|---|---|---|
| Texture | `texture_image` | PNG |
| Basecolor | `tatami_basecolor` | 8-bit sRGB PNG |
| Height | `tatami_height` | 16-bit grayscale PNG |
| Normal | `tatami_normal` | 8-bit PNG |
| Roughness | `tatami_roughness` | 8-bit grayscale PNG |
| Ambient occlusion | `tatami_ao` | 8-bit grayscale PNG |

## Model Links

- [Hugging Face:Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami)
- [ModelScope:Comfy-Org/Comfy-Tatami](https://modelscope.cn/models/Comfy-Org/Comfy-Tatami)
- [Hugging Face:Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image)
- [ModelScope:Comfy-Org/MiniMax-H3-Image](https://modelscope.cn/models/Comfy-Org/MiniMax-H3-Image)
- [Hugging Face:Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)
- [ModelScope:Comfy-Org/MiniMax-H3](https://modelscope.cn/models/Comfy-Org/MiniMax-H3)

**text_encoders**

- [qwen3vl_32b_minimax_h3_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors) (25.28 GB)

**diffusion_models**

- [minimax_h3_image_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors) (19.54 GB)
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
- [minimax_h3_image_vae_fp16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors) (1.09 GB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 text_encoders/
│   │   └── qwen3vl_32b_minimax_h3_int8_convrot.safetensors
│   ├── 📂 diffusion_models/
│   │   ├── minimax_h3_image_pruned_int8_convrot.safetensors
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
│       ├── marigold_v2_normals_vae.safetensors
│       └── minimax_h3_image_vae_fp16.safetensors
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
