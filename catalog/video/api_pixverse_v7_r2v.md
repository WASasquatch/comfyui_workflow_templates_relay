# PixVerse V7: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pixverse_v7_r2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_r2v-1.webp" width="360" alt="PixVerse V7: Reference to Video api_pixverse_v7_r2v-1.webp">

> Turn reference images, videos and audio into one clip up to 60 seconds at up to 2k with PixVerse V7, naming each reference in the prompt as @Image1, @Video1 or @Audio1, with native audio and aspect ratios from 16:9 to 9:16.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pixverse_v7_r2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pixverse_v7_r2v.json)

## Details

| | |
|---|---|
| Name | `api_pixverse_v7_r2v` |
| Category | Foundation › Video |
| Output | video |
| Models | PixVerse |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-15 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.1 |
| Usage | 112 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | pixverse_v7_r2v_input_image.png |
| output | `SaveVideo` #3 | video | api_pixverse_v7_r2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PixverseV7ReferenceToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# PixVerse V7: Reference to Video

## Input Asset
- [pixverse_v7_r2v_input_image.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pixverse_v7_r2v_input_image.png)

**Turn reference images, videos and audio into one clip.** Add inputs to the `images`, `videos` and `audios` slots and name them in the prompt as `@Image1`, `@Video1`, `@Audio1`.

The default prompt takes a single reference image of a boat drifting on a river of light above a neon megacity and turns it into a four-shot clip: wide establishing, an interior tea scene, a close shot of the boatman and a far wide finish.

## Parameters

- `images` / `videos` / `audios` are autogrow slots named `image1`, `video1`, `audio1` — reference them in the prompt as `@Image1`, `@Video1`, `@Audio1`.
- `aspect_ratio` offers 16:9, 4:3, 1:1, 3:4, 9:16, 2:3, 3:2, 21:9 and auto.
- `quality` offers 480p, 720p, 1080p and 2k; the exact frame size follows the aspect ratio.
- `duration_seconds` accepts 3 to 60 seconds.
- `generate_audio` adds a native audio track to the clip.
- Reference videos must be at least 3 seconds each (30 seconds total max) and are billed on top of the output.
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
