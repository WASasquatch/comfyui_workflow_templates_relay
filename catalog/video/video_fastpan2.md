# FastPAN2: World Model

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=video_fastpan2)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_fastpan2-1.webp" width="360" alt="FastPAN2: World Model video_fastpan2-1.webp">

> A world model that simulates how a scene plays out: describe the scene and the action, and it renders the outcome as continuous video

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_fastpan2.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_fastpan2.json)

## Details

| | |
|---|---|
| Name | `video_fastpan2` |
| Category | Foundation › Video |
| Output | video |
| Models | PAN2 |
| Tags | Image to Video, Video, Text to Video |
| Type | open source |
| Date | 2026-12-09 |
| Author | ComfyUI |
| Download size | 54.0 GB |
| Min ComfyUI version | 0.48.0 |
| Usage | 362 |
| Nodes | 28 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #5 | image | architectural_rendering_modern.png |
| output | `SaveVideo` #20 | video | video_fastpan2.mp4 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `fastpan2_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/PAN2/resolve/main/diffusion_models/fastpan2_int8_convrot.safetensors) |
| `qwen3.5_9b_int8_convrot.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/PAN2/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) |
| `qwen3.8_27b_w4a8.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/Qwen3.8-27B/resolve/main/text_encoders/qwen3.8_27b_w4a8.safetensors) |
| `wan2.2_vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/PAN2/resolve/main/vae/wan2.2_vae.safetensors) |

## Subgraphs

- **Extract Caption JSON** (4 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 3 |  |
| `RegexReplace` | 3 |  |
| `CLIPLoader` | 2 |  |
| `CLIPTextEncode` | 2 |  |
| `PrimitiveStringMultiline` | 2 |  |
| `StringFormat` | 2 |  |
| `BlockSparseAttention` | 1 |  |
| `ComfyMathExpression` | 1 |  |
| `CreateVideo` | 1 |  |
| `KSampler` | 1 |  |
| `LoadImage` | 1 |  |
| `PreviewAny` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `RegexExtract` | 1 |  |
| `SaveVideo` | 1 |  |
| `TextGenerateV2` | 1 |  |
| `UNETLoader` | 1 |  |
| `VAEDecode` | 1 |  |
| `VAELoader` | 1 |  |
| `Wan22ImageToVideoLatent` | 1 |  |

## Notes embedded in the workflow

<details><summary>Debug note:</summary>

# Empty "Generated caption"

Empty caption = the rewriter returned nothing usable; the video comes out
as noise.

1. Another seed
2. Raise max_length: 8192 -> 12288.
3. Shorter request: one subject, 2-3 actions, <= 10 s.

## Still empty? Use a stronger LLM
The local Qwen3.8-27B is the weak link. Swap it for a partner node --
OpenAI ChatGPT, Anthropic Claude, Google Gemini or OpenRouter LLM -- with the same request and policy.

</details>

<details><summary>MarkdownNote</summary>

`Select` and press `Ctrl-B` to bypass the `Load Image` node to turn this workflow into a `text-to-video` workflow

</details>

<details><summary>MarkdownNote</summary>

## Input Asset

- [architectural_rendering_modern.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/architectural_rendering_modern.png)

## Model Links

- [Hugging Face:Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2)
- [Hugging Face:Comfy-Org/Qwen3.8-27B](https://huggingface.co/Comfy-Org/Qwen3.8-27B)

### Alternative Repos

- [ModelScope:Comfy-Org/PAN2](https://modelscope.cn/models/Comfy-Org/PAN2)
- [ModelScope:Comfy-Org/Qwen3.8-27B](https://modelscope.cn/models/Comfy-Org/Qwen3.8-27B)

**diffusion_models**

- [fastpan2_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/PAN2/resolve/main/diffusion_models/fastpan2_int8_convrot.safetensors)

**text_encoders**

- [qwen3.5_9b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/PAN2/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) (9.08 GB)
- [qwen3.8_27b_w4a8.safetensors](https://huggingface.co/Comfy-Org/Qwen3.8-27B/resolve/main/text_encoders/qwen3.8_27b_w4a8.safetensors) (16.1 GB)

**vae**

- [wan2.2_vae.safetensors](https://huggingface.co/Comfy-Org/PAN2/resolve/main/vae/wan2.2_vae.safetensors) (1.31 GB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 diffusion_models/
│   │   └── fastpan2_int8_convrot.safetensors
│   ├── 📂 text_encoders/
│   │   ├── qwen3.5_9b_int8_convrot.safetensors
│   │   └── qwen3.8_27b_w4a8.safetensors
│   └── 📂 vae/
│       └── wan2.2_vae.safetensors
```

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
