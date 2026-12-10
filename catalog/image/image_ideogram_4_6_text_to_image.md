# Ideogram 4.6 Dev: Text to Image

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=image_ideogram_4_6_text_to_image)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_text_to_image-1.webp" width="360" alt="Ideogram 4.6 Dev: Text to Image image_ideogram_4_6_text_to_image-1.webp">

> Generate an image from a text prompt with Ideogram 4.6 open weights (int8). A magic-prompt pass rewrites your caption before sampling, and the model renders long, well-kerned typography, so posters, covers and layout-driven graphics come back with the copy spelled correctly.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ideogram_4_6_text_to_image.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_ideogram_4_6_text_to_image.json)

## Details

| | |
|---|---|
| Name | `image_ideogram_4_6_text_to_image` |
| Category | Foundation › Image |
| Output | image |
| Models | Ideogram |
| Tags | Text to Image, Int8 |
| Type | open source |
| Date | 2026-12-09 |
| Author | ComfyUI |
| Download size | 18.7 GB |
| Min ComfyUI version | 0.48.0 |
| Usage | 9500 |
| Nodes | 21 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveImage` #18 | image | image_ideogram_4_6_text_to_image.png |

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
| `MarkdownNote` | 2 |  |
| `BasicGuider` | 1 |  |
| `CLIPLoader` | 1 |  |
| `CLIPTextEncode` | 1 |  |
| `ComfySwitchNode` | 1 |  |
| `EmptyFlux2LatentImage` | 1 |  |
| `Ideogram46MagicPrompt` | 1 |  |
| `Ideogram4Scheduler` | 1 |  |
| `KSamplerSelect` | 1 |  |
| `LoraLoader` | 1 |  |
| `PreviewAny` | 1 |  |
| `PrimitiveBoolean` | 1 |  |
| `PrimitiveStringMultiline` | 1 |  |
| `RandomNoise` | 1 |  |
| `ResolutionSelector` | 1 |  |
| `SamplerCustomAdvanced` | 1 |  |
| `SaveImage` | 1 |  |
| `UNETLoader` | 1 |  |
| `VAEDecode` | 1 |  |
| `VAELoader` | 1 |  |

## Notes embedded in the workflow

<details><summary>Model links</summary>

## Model links

All four files live in one Hugging Face repo — **[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)**. It stays private while 4.6 is in preview and opens up with the release, so a 401 before launch only means "not public yet"; the paths below are final.

**diffusion_models**

- [ideogram_4.6_int8_convrot.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) (8.9 GB)
- [ideogram_4.6_bf16.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_bf16.safetensors) (17.3 GB)

**text_encoders**

- [qwen3vl_8b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) (8.7 GB)
- [qwen3vl_8b_bf16.safetensors](https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_8b_bf16.safetensors) (16.3 GB)

**loras**

- [qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors) (0.8 GB)

**vae**

- [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors) (0.3 GB)

### Model storage

```
ComfyUI/models/
├── diffusion_models/
│   └── ideogram_4.6_int8_convrot.safetensors
├── text_encoders/
│   └── qwen3vl_8b_int8_convrot.safetensors
├── loras/
│   └── qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors
└── vae/
    └── flux2-vae.safetensors
```

**Pairs**

- `int8` diffusion + `int8` text encoder — 24 GB card, the default here
- `bf16` pair — 80 GB card, slightly cleaner output

**Two notes**

- File names must match exactly: the release uses **underscores** (`ideogram_4.6_…`), not hyphens.
- The magic prompt LoRA loads through the same `CLIP Loader` with `strength_model` 0 and `strength_clip` 1.

</details>

<details><summary>MarkdownNote</summary>

# Ideogram 4.6 · Text to Image

`Ideogram 4.6 Magic Prompt` runs Qwen3-VL-8B with the magic prompt LoRA and rewrites your prompt into the caption the model expects. The `CLIP Text Encode (no LoRA)` branch next to it holds the wording that actually gets sampled — flip the `BOOL` node off to send your text verbatim, which is what you want for exact copy, hex codes and JSON captions.

`Resolution Selector` drives the empty latent, the scheduler and the magic prompt from one place: 2:3 at 2 MP is the default, and 4 MP still keeps type crisp. `Ideogram 4 Scheduler` carries the 4.6 profile — 12 steps, mu 1.25, sigma 2.25, alpha 0.25 — sampled with `euler` through `SamplerCustomAdvanced`.

**Prompting** — put the words you want printed in quotes and say where they sit; give hex codes instead of colour names; two to four huge words over a short standfirst is where this model lands hardest.

</details>
