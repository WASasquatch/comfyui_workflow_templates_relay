# MiniMax H3: Video Character Swap

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=video_minimax_h3_character_swap)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_minimax_h3_character_swap-1.webp" width="360" alt="MiniMax H3: Video Character Swap video_minimax_h3_character_swap-1.webp">

> MiniMax H3 (Character Swap V1.5 LoRA) replaces a performer from a portrait reference while retaining the original gestures and expressions. New audio accompanies each take for casting tests and ad variations.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_minimax_h3_character_swap.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_minimax_h3_character_swap.json)

## Details

| | |
|---|---|
| Name | `video_minimax_h3_character_swap` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | MiniMax H3 |
| Tags | Video to Video, Character Replacement, Video Edit, Int8 |
| Type | open source |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Download size | 39.9 GB |
| Min ComfyUI version | 0.48.0 |
| Usage | 0 |
| Nodes | 43 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #137 | image | h3_copper_pilot.png |
| input | `LoadVideo` #139 | video | h3_dune_turn.mp4 |
| output | `SaveVideo` #92 | video | video_minimax_h3_character_swap.mp4 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `diffusion_models` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| `minimax_h3_latent_upscaler_3d_v1_bf16.safetensors` | `latent_upscale_models` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) |
| `h3_character_swap_v1.5.safetensors` | `loras` | [link](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_v1.5.safetensors) |
| `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors` | `loras` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |
| `minimax_h3_audio_vae_fp32.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |
| `minimax_h3_video_vae_int8_convrot.safetensors` | `vae` | [link](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ComfyMathExpression` | 4 | comfy-core |
| `ComfySwitchNode` | 4 | comfy-core |
| `PrimitiveBoolean` | 3 | comfy-core |
| `LoraLoaderModelOnly` | 2 | comfy-core |
| `MarkdownNote` | 2 |  |
| `PrimitiveFloat` | 2 | comfy-core |
| `PrimitiveInt` | 2 | comfy-core |
| `SamplerCustomAdvanced` | 2 | comfy-core |
| `VAELoader` | 2 | comfy-core |
| `BasicGuider` | 1 | comfy-core |
| `BasicScheduler` | 1 | comfy-core |
| `CLIPLoader` | 1 | comfy-core |
| `CreateVideo` | 1 | comfy-core |
| `GetVideoComponents` | 1 | comfy-core |
| `KSamplerSelect` | 1 | comfy-core |
| `LatentUpscaleModelLoader` | 1 | comfy-core |
| `LoadImage` | 1 | comfy-core |
| `LoadVideo` | 1 | comfy-core |
| `MiniMaxH3ContextWindows` | 1 | comfy-core |
| `MiniMaxH3LatentUpscaleWithModel` | 1 | comfy-core |
| `MiniMaxH3ReferenceToVideo` | 1 | comfy-core |
| `PrimitiveStringMultiline` | 1 | comfy-core |
| `RandomNoise` | 1 | comfy-core |
| `ResolutionSelector` | 1 | comfy-core |
| `SaveVideo` | 1 | comfy-core |
| `SplitSigmas` | 1 | comfy-core |
| `UNETLoader` | 1 | comfy-core |
| `VAEDecode` | 1 | comfy-core |
| `VAEDecodeAudio` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>MiniMax H3 Character Swap</summary>

## MiniMax H3 · [Character Swap](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA)

Match **Size** and **Duration** to the 24 fps source.

| Input | What to use |
| --- | --- |
| `<Video 1>` | One continuous shot for motion and timing |
| `<Picture 1>` | A clear portrait of the replacement character |
| Prompt | Identify the person to replace. |

Choose one clothing source, either `<Video 1>` or `<Picture 1>`.

### Quick start

H3 supports **4–15 seconds at 24 fps** and generates new stereo audio.

Leave **Character Swap** at 1.0. Set Turbo, context windows and upscale in **feature flags**.

| Goal | Settings |
| --- | --- |
| First preview | 5 s · Windows off · Upscale off |
| Faster preview | **Turbo mode** on · 4 steps instead of 20 |
| Limited VRAM | Windows on · Upscale off |
| Final detail | Keep duration · Upscale on at 1.5× |

### Context windows

Use **enable context windows** to save VRAM. Set clip length with **duration**.

| Parameter | Start | How to tune |
| --- | --- | --- |
| `context_length` | 124 | Try 107 to save VRAM |
| `context_overlap` | 39 | Try 56 to smooth seams |
| `fuse_method` | pyramid | Blends overlapping frames |
| `sequential_steps` | 0 | Try 1 for continuous motion |
| `carry_frames` | 5 | Used with sequential steps |

Adjust length and overlap in steps of 17. Keep overlap below length.

### Latent upscale

1. Once motion looks right, turn on **enable latent upscale**.
2. Select the H3 model in **Load Latent Upscale Model**.
3. Set **upscale factor** to **1.5×** (640 × 640 → 960 × 960).

H3 enlarges the video latent and refines it in a second pass. Audio stays unchanged. Higher scales (1–2×) need more VRAM.

## Input Assets

- [Source video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/h3_dune_turn.mp4)
- [Character reference](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/h3_copper_pilot.png)

</details>

<details><summary>Note: Model Links</summary>

## Model Links

- [Hugging Face:Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3)

### Alternative Repos

- [ModelScope:Comfy-Org/MiniMax-H3](https://modelscope.cn/models/Comfy-Org/MiniMax-H3)

**vae**

- [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) (2.62 GB)
- [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) (577.2 MB)

**diffusion_models**

- [minimax_h3_ref2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) (19.53 GB)

**text_encoders**

- [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) (14.61 GB)

**loras**

- [h3_character_swap_v1.5.safetensors](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_v1.5.safetensors) (155 MB)

- 4 steps: [minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors) (1.82 GB)

**latent_upscale_models** (required even when upscaling is off)

- [minimax_h3_latent_upscaler_3d_v1_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/latent_upscale_models/minimax_h3_latent_upscaler_3d_v1_bf16.safetensors) (691 MB)

**embeddings**

- [10 style embeddings](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/embeddings) (`minimaxh3_*.safetensors`), for example `minimaxh3_art_is_explosion`

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 vae/
│   │   ├── minimax_h3_video_vae_int8_convrot.safetensors
│   │   └── minimax_h3_audio_vae_fp32.safetensors
│   ├── 📂 diffusion_models/
│   │   └── minimax_h3_ref2va_pruned_int8_convrot.safetensors
│   ├── 📂 text_encoders/
│   │   └── qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors
│   ├── 📂 loras/
│   │   ├── h3_character_swap_v1.5.safetensors
│   │   └── minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors
│   ├── 📂 latent_upscale_models/
│   │   └── minimax_h3_latent_upscaler_3d_v1_bf16.safetensors
│   └── 📂 embeddings/
│       └── minimaxh3_art_is_explosion.safetensors
```

## Using Prompt Embeddings

Prompt embeddings (supported since [ComfyUI#15697](https://github.com/Comfy-Org/ComfyUI/pull/15697)) add reusable style tokens to your prompt. Download one or more embeddings from the folder above into `ComfyUI/models/embeddings/`, then reference one in the prompt text with the `embedding:` prefix and the filename without its extension, for example:

`embedding:minimaxh3_art_is_explosion`

Using an embedding is optional and the template runs fine without one.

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
