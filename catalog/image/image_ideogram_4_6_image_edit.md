# Ideogram 4.6 Dev: Image Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=image_ideogram_4_6_image_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_image_edit-1.webp" width="360" alt="Ideogram 4.6 Dev: Image Edit image_ideogram_4_6_image_edit-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_image_edit-2.webp" width="360" alt="Ideogram 4.6 Dev: Image Edit image_ideogram_4_6_image_edit-2.webp">

> Edit an existing image with Ideogram 4.6 open weights (int8) by describing the change in words. The graph re-encodes the source as a reference, runs the magic-prompt pass on your edit instruction, then a snapback step puts back every pixel the model was not asked to touch.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_image_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_image_edit.json)

## Details

| | |
|---|---|
| Name | `image_ideogram_4_6_image_edit` |
| Category | Foundation › Image |
| Output | image |
| Models | Ideogram |
| Tags | Image Edit, Int8 |
| Type | open source |
| Date | 2026-12-09 |
| Author | ComfyUI |
| Download size | 18.7 GB |
| Min ComfyUI version | 0.48.0 |
| Usage | 1372 |
| Nodes | 26 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #55 | image | portrait_young_man.png |
| output | `SaveImage` #18 | image | ideogram_4_6_image_edit.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `ideogram_4.6_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) |
| `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors` | `loras` | [link](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors) |
| `qwen3vl_8b_int8_convrot.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) |
| `flux2-vae.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 3 |  |
| `BasicGuider` | 1 |  |
| `CLIPLoader` | 1 |  |
| `CLIPTextEncode` | 1 |  |
| `ComfySwitchNode` | 1 |  |
| `GetImageSize` | 1 |  |
| `Ideogram46MagicPrompt` | 1 |  |
| `Ideogram46Snapback` | 1 |  |
| `Ideogram4Scheduler` | 1 |  |
| `ImageCompare` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `LoadImage` | 1 |  |
| `LoraLoader` | 1 |  |
| `PreviewAny` | 1 |  |
| `PrimitiveBoolean` | 1 |  |
| `PrimitiveStringMultiline` | 1 |  |
| `RandomNoise` | 1 |  |
| `ReferenceMultiLatent` | 1 |  |
| `ResizeImageMaskNode` | 1 |  |
| `SamplerCustomAdvanced` | 1 |  |
| `SaveImage` | 1 |  |
| `UNETLoader` | 1 |  |
| `VAEDecode` | 1 |  |
| `VAELoader` | 1 |  |

## Notes embedded in the workflow

<details><summary>Model links</summary>

## Input Asset

- [studio_portrait_young.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/studio_portrait_young.png)

## Model Links

- [Hugging Face:ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
- [Hugging Face:Comfy-Org/Qwen3-VL](https://huggingface.co/Comfy-Org/Qwen3-VL)
- [Hugging Face:Comfy-Org/flux2-dev](https://huggingface.co/Comfy-Org/flux2-dev)

### Alternative Repos

- [ModelScope:Comfy-Org/Qwen3-VL](https://modelscope.cn/models/Comfy-Org/Qwen3-VL)
- [ModelScope:Comfy-Org/flux2-dev](https://modelscope.cn/models/Comfy-Org/flux2-dev)

**diffusion_models**

- [ideogram_4.6_int8_convrot.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors)

**text_encoders**

- [qwen3vl_8b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) (8.71 GB)

**vae**

- [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors) (320.6 MB)

**loras**

- [qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 diffusion_models/
│   │   └── ideogram_4.6_int8_convrot.safetensors
│   ├── 📂 text_encoders/
│   │   └── qwen3vl_8b_int8_convrot.safetensors
│   ├── 📂 vae/
│   │   └── flux2-vae.safetensors
│   └── 📂 loras/
│       └── qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors
```

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>

<details><summary>Ideogram 4.6 · Image Edit</summary>

# Ideogram 4.6 · Image Edit

## Input Asset

- [studio_portrait_young.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/studio_portrait_young.png)

Edit a picture by describing the change. The source travels through the graph **three times**, always in the same order:

1. `Resize Image` → `Set Reference Multi Latent` — encodes the picture and appends its latent to the conditioning
2. `Ideogram 4.6 Magic Prompt` → `images` — the rewriter reads it while producing the caption
3. `Ideogram 4.6 Snapback` → `reference` — restores the pixels you did not ask to change

**Prompt rewriter**

- `Ideogram 4.6 Magic Prompt` runs Qwen3-VL-8B with the magic prompt LoRA
- the caption it produces is what `CLIP Text Encode (no LoRA)` sends to the sampler
- switch the `BOOL` node off to send your own text verbatim — exact copy, hex codes, JSON captions

**Sampler** — 12 steps, mu 1.25, sigma 2.25, alpha 0.25, `euler` inside `Sampler Custom Advanced`

**Snapback**

- defaults 15 / 8 / 60 with shade match on
- any pixel whose blurred mean RGB moves under 15 levels stays as it was, so skin, hair and background survive

**Prompting**

- describe the change, not the whole picture: "a forest-green wool coat, a cream scarf"
- say what must not move
- one change per run beats three

</details>

<details><summary>Multi-image reference</summary>

## Multi-image reference

**Wire every picture into both nodes, in the same order.**

| node | socket | what goes in |
|---|---|---|
| `Ideogram 4.6 Magic Prompt` | `images` | slot 1 = picture being edited, then the references |
| `Set Reference Multi Latent` | `images` | the same list, same order |
| `Ideogram 4.6 Snapback` | `reference` | the picture being edited only |

**Why both**

- the magic prompt **reads** the images and writes a caption that already knows about them
- `Set Reference Multi Latent` **encodes** them into the conditioning — this is what actually steers the render

**Gotchas**

- `Set Reference Multi Latent.vae` must be connected. Without a VAE the references are silently ignored and the image still renders, just without them.
- Snapback restores real pixels, so it takes the edit source only — never a reference.
- Run every image through `Resize Image` first: stretch to the 32 px grid, no crop.
- Refer to them by slot in the prompt ("the jacket from image 2") so text and wiring agree.

</details>
