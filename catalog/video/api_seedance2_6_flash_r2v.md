# Seedance 2.6 Flash: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_flash_r2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_r2v-1.webp" width="360" alt="Seedance 2.6 Flash: Reference to Video api_seedance2_6_flash_r2v-1.webp">

> Seedance 2.6 Flash combines visual references for characters, props and locations with motion described in a prompt. It suits brand campaigns and narrative sequences that feature the same subjects across different shots.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_flash_r2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_flash_r2v.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_flash_r2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.6 Flash |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.4 |
| Usage | 0 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #21 | image | mouse_gym_turnaround.png |
| input | `LoadImage` #22 | image | mouse_gym_den.png |
| input | `LoadImage` #23 | image | mouse_gym_kitchen_floor.png |
| input | `LoadImage` #24 | image | mouse_gym_prop.png |
| input | `LoadImage` #27 | image | mouse_gym_beats.png |
| output | `SaveVideo` #26 | video | api_seedance2_6_flash_r2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 5 |  |
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Seedance 2.6 Flash references

**Input Assets**
- @image1 [mouse_gym_turnaround.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mouse_gym_turnaround.png) — character
- @image2 [mouse_gym_den.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mouse_gym_den.png) — environment 1
- @image3 [mouse_gym_kitchen_floor.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mouse_gym_kitchen_floor.png) — environment 2
- @image4 [mouse_gym_prop.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mouse_gym_prop.png) — prop
- @image5 [mouse_gym_beats.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/mouse_gym_beats.png) — storyboard

In **reference** mode, image numbers follow the input connections. Keep each reference on its assigned input when replacing files.

Defaults are 720p, 16:9, 8 seconds and audio on.

</details>
