# PixVerse V7: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pixverse_v7_t2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_t2v-1.webp" width="360" alt="PixVerse V7: Text to Video api_pixverse_v7_t2v-1.webp">

> Generate videos up to 60 seconds at up to 2k from a text prompt with PixVerse V7, with native audio and a native camera-move prompt. No input files required. Supports 16:9, 9:16, 1:1 and other aspect ratios — ideal for cinematic shots, social clips and short-form storytelling.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_t2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pixverse_v7_t2v.json)

## Details

| | |
|---|---|
| Name | `api_pixverse_v7_t2v` |
| Category | Foundation › Video |
| Output | video |
| Models | PixVerse |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-15 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.1 |
| Usage | 66 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #2 | video | api_pixverse_v7_t2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 1 |  |
| `PixverseV7TextToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# PixVerse V7: Text to Video

Describe the shot and PixVerse V7 renders one clip of up to 60 seconds, from 480p to 2k, with an optional native audio track and no input files required.

The default prompt is a single continuous camera move: it starts on a celadon teacup in a traditional Chinese tea room, pushes straight into the rising steam, and flies into the tea-picking hills hidden inside it.

## Parameters

- `aspect_ratio` offers 16:9, 4:3, 1:1, 3:4, 9:16, 2:3, 3:2 and 21:9.
- `quality` offers 480p, 720p, 1080p and 2k; the exact frame size follows the aspect ratio (480p is 854x480 at 16:9, 640x640 at 1:1).
- `duration_seconds` accepts 3 to 60 seconds.
- `generate_audio` adds a native audio track to the clip.
- PixVerse records the seed, but results are non-deterministic regardless of seed.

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
