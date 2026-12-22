# HappyWan: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_happywan_r2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_r2v-1.webp" width="360" alt="HappyWan: Reference to Video api_happywan_r2v-1.webp">

> Build a story from four references: an environment plate, a creature or character sheet, a subject, and a storyboard that acts as the shot list. HappyWan keeps the terrain, the designs and the scale relationship across hard cuts, and generates the sound in the same pass. Up to 45 seconds at 480P, 720P or 1080P.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_r2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_happywan_r2v.json)

## Details

| | |
|---|---|
| Name | `api_happywan_r2v` |
| Category | Foundation › Video |
| Output | video |
| Models | HappyWan |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-07 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 1280 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | scene_wide.png |
| input | `LoadImage` #2 | image | monster_sheet.png |
| input | `LoadImage` #3 | image | astronaut_sheet.png |
| input | `LoadImage` #4 | image | alien_predator_storyboard.png |
| output | `SaveVideo` #6 | video | api_happywan_r2v.mp4 |
| output | `SaveImageAdvanced` #9 | image | api_happywan_r2v_last_frame.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `HappyWanReferenceToVideoApi` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveImageAdvanced` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Assets</summary>

**Input Assets**

- [scene_wide.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/scene_wide.png)
- [monster_sheet.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/monster_sheet.png)
- [astronaut_sheet.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/astronaut_sheet.png)
- [alien_predator_storyboard.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/alien_predator_storyboard.png)

## Prompt tips

`@Image1` scene, `@Image2` creature sheet, `@Image3` astronaut sheet, `@Image4` storyboard read as the shot list. Name each reference in the prompt and state the scale relationship ("small in the near foreground" vs "small at that distance").

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
