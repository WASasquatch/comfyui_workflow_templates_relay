# Wan 2.1 ID-V2V: Video Restyling

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=video_wan_idv2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan_idv2v-1.webp" width="360" alt="Wan 2.1 ID-V2V: Video Restyling video_wan_idv2v-1.webp">

> Turn a sunny coastal ride into a rainy neon night. An edited first frame sets the lighting while the source clip guides the rider’s movements.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan_idv2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_wan_idv2v.json)

## Details

| | |
|---|---|
| Name | `video_wan_idv2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Wan 2.1 ID-V2V |
| Tags | Style Transfer, Video to Video, Int8 |
| Type | open source |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Download size | 27.2 GB |
| Min ComfyUI version | 0.38.0 |
| Usage | 0 |
| Nodes | 25 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #8 | image | wan_rider_midnight.png |
| input | `LoadVideo` #12 | video | wan_coastal_rider_source.mp4 |
| output | `SaveVideo` #22 | video | video_wan_idv2v.mp4 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `clip_vision_h.safetensors` | `clip_vision` | [link](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/clip_vision/clip_vision_h.safetensors) |
| `wan_2.1_idv2v_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Kijai/Wan_ID_V2V_comfy/resolve/main/wan_2.1_idv2v_int8_convrot.safetensors) |
| `lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors` | `loras` | [link](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors) |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors) |
| `Wan2_1_VAE_bf16.safetensors` | `vae` | [link](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_1_VAE_bf16.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `PrimitiveInt` | 3 |  |
| `CLIPTextEncode` | 2 | comfy-core |
| `MarkdownNote` | 2 |  |
| `BasicScheduler` | 1 | comfy-core |
| `CLIPLoader` | 1 | comfy-core |
| `CLIPVisionEncode` | 1 | comfy-core |
| `CLIPVisionLoader` | 1 | comfy-core |
| `CreateVideo` | 1 | comfy-core |
| `GetVideoComponents` | 1 | comfy-core |
| `KSamplerSelect` | 1 | comfy-core |
| `LoadImage` | 1 | comfy-core |
| `LoadVideo` | 1 | comfy-core |
| `LoraLoaderModelOnly` | 1 | comfy-core |
| `ModelSamplingSD3` | 1 | comfy-core |
| `SamplerCustom` | 1 | comfy-core |
| `SaveVideo` | 1 | comfy-core |
| `UNETLoader` | 1 | comfy-core |
| `VAEDecode` | 1 | comfy-core |
| `VAELoader` | 1 | comfy-core |
| `WanImageToVideo` | 1 | comfy-core |
| `WanVaceToVideo` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>Note</summary>

# Wan 2.1 ID-V2V · Video restyling

## Input Assets
- [Source clip](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/wan_coastal_rider_source.mp4)
- [Edited first frame](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/wan_rider_midnight.png)

## How to use
1. Load a short video. Edit its first frame to change the setting, lighting or style. Keep the subject in the same pose and position.
2. Load that edit in **Load Image**. Describe the new scene in the positive prompt.
3. Run the workflow. Compare the movement in the saved video with the original clip.

The same edit feeds two inputs. `start_image` sets the opening frame. `ref_pad_image` fills the remaining conditioning frames with the edit to help keep the look consistent while the subject moves.

Set **Width**, **Height** and **Length** once in group 3 for both Wan nodes. Use multiples of 16 for dimensions and 4n + 1 frames. The clip supplies the frame rate. Output is silent.

</details>

<details><summary>Note</summary>

## Model Links

[Kijai/Wan_ID_V2V_comfy](https://huggingface.co/Kijai/Wan_ID_V2V_comfy) · [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) · [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy)

- [wan_2.1_idv2v_int8_convrot.safetensors](https://huggingface.co/Kijai/Wan_ID_V2V_comfy/resolve/main/wan_2.1_idv2v_int8_convrot.safetensors) (20.21 GB)
- [umt5_xxl_fp8_e4m3fn_scaled.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors) (6.74 GB)
- [Wan2_1_VAE_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_1_VAE_bf16.safetensors) (253.8 MB)
- [clip_vision_h.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/clip_vision/clip_vision_h.safetensors) (1.26 GB)
- [lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Lightx2v/lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors) (738.0 MB)

## Model Storage Location

```
📂 ComfyUI/
└── 📂 models/
    ├── 📂 diffusion_models/
    │   └── wan_2.1_idv2v_int8_convrot.safetensors
    ├── 📂 text_encoders/
    │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    ├── 📂 vae/
    │   └── Wan2_1_VAE_bf16.safetensors
    ├── 📂 clip_vision/
    │   └── clip_vision_h.safetensors
    └── 📂 loras/
        └── lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors
```

## Report Issue

[Workflow templates](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
