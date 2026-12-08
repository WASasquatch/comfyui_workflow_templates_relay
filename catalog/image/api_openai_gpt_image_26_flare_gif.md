# GPT Image 2.6 Flare: Animated GIF Loop

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_openai_gpt_image_26_flare_gif)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_gif-1.webp" width="360" alt="GPT Image 2.6 Flare: Animated GIF Loop api_openai_gpt_image_26_flare_gif-1.webp">

> One prompt returns a finished looping animation. GPT Image 2.6 Flare renders every frame in a single pass, so lighting, style and the subject stay coherent around the whole loop instead of flickering between frames. Set the frame count and per-frame timing, then save it as an animated WebP that plays anywhere a still image does.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_gif.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_openai_gpt_image_26_flare_gif.json)

## Details

| | |
|---|---|
| Name | `api_openai_gpt_image_26_flare_gif` |
| Category | Foundation › Image |
| Output | image |
| Models | GPT Image 2.6 |
| Tags | API, Image |
| Type | API |
| Date | 2026-11-29 |
| Author | ComfyUI |
| Min ComfyUI version | 0.45.0 |
| Usage | 14 |
| Nodes | 3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 1 |  |
| `OpenAIGPTImageGIFNode` | 1 |  |
| `SaveAnimatedWEBP` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# GPT Image 2.6 Flare · looping animation
Type the motion you want in the prompt; the model renders every frame of the loop in one call.
Set **frame_count** (2-16) and **frame_duration_ms** (20-2000) on the node - frames are billed in steps
(2-8, 9, 10-12, 13-16), so the price badge changes with both.
The node outputs frames plus fps, so any frame sink works. This graph saves an animated WebP; core ComfyUI
has no GIF encoder. Pick **background: transparent** and save to animated WebP, animated PNG or WebM to keep alpha.
Seed fixes whether the node re-runs - the frames themselves are non-deterministic, so a re-run will not match.

</details>
