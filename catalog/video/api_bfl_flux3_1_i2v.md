# FLUX 3.1 Video: Image to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bfl_flux3_1_i2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_i2v-1.webp" width="360" alt="FLUX 3.1 Video: Image to Video api_bfl_flux3_1_i2v-1.webp">

> Animate a still with FLUX 3.1 Video: the connected image becomes the opening frame and the prompt directs what moves, how the camera behaves and what the clip sounds like. Pick 'quality' for the best result or 'fast' for iteration, then set the aspect ratio, length (5 to 20 seconds) and resolution up to 2160p. Use it to bring posters, product shots and character stills to life with matching audio.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bfl_flux3_1_i2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bfl_flux3_1_i2v.json)

## Details

| | |
|---|---|
| Name | `api_bfl_flux3_1_i2v` |
| Category | Foundation › Video |
| Output | video |
| Models | FLUX 3.1 Video |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-12-10 |
| Author | ComfyUI |
| Min ComfyUI version | 0.48.2 |
| Usage | 278 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | opera_box_dog_reader.png |
| output | `SaveVideo` #3 | video | api_bfl_flux3_1_i2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `Flux31ImageToVideoNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [opera_box_dog_reader.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/opera_box_dog_reader.png)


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
