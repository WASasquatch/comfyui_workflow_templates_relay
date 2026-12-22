# PixVerse V7: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pixverse_v7_i2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_i2v-1.webp" width="360" alt="PixVerse V7: Image to Video api_pixverse_v7_i2v-1.webp">

> Animate one image into a clip up to 60 seconds at up to 2k with PixVerse V7, keeping the image's aspect ratio, with prompt-driven camera moves and cuts, native audio, and four quality levels from 480p to 2k.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_i2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pixverse_v7_i2v.json)

## Details

| | |
|---|---|
| Name | `api_pixverse_v7_i2v` |
| Category | Foundation › Video |
| Output | video |
| Models | PixVerse |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-15 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.1 |
| Usage | 127 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | pixverse_v7_i2v_input_image.png |
| output | `SaveVideo` #3 | video | api_pixverse_v7_i2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PixverseV7ImageToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# PixVerse V7: Image to Video

## Input Asset
- [pixverse_v7_i2v_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pixverse_v7_i2v_input_image.png)

**Animate one image into a clip of up to 60 seconds.** The output keeps the aspect ratio of the input image; the aspect ratio has no separate widget.

The default prompt takes the portrait above and makes a three-shot fashion music video with hard cuts inside one clip: a slow push-in close-up, a side-profile turn and a wider tracking shot.

## Parameters

- `prompt` describes the motion and shot list; timestamps such as `[0s-3s]` place actions and cuts on the timeline.
- `quality` offers 480p, 720p, 1080p and 2k; the exact frame size follows the input image's aspect ratio.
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
