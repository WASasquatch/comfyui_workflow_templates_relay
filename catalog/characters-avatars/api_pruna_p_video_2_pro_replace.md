# Video Character Replacement: Pruna P-Video-2 Pro Replace

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pruna_p_video_2_pro_replace)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_replace-1.webp" width="360" alt="Video Character Replacement: Pruna P-Video-2 Pro Replace api_pruna_p_video_2_pro_replace-1.webp">

> Test different casting choices with Pruna P-Video-2 Pro Replace. Use one or two portraits and a prompt to choose who changes in each shot while preserving the original motion, camera work and sound.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_replace.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pruna_p_video_2_pro_replace.json)

## Details

| | |
|---|---|
| Name | `api_pruna_p_video_2_pro_replace` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | P-Video-2 |
| Tags | API, Character Replacement, Video Edit |
| Type | API |
| Date | 2026-12-23 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.1 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | pruna_harbor_walk.mp4 |
| input | `LoadImage` #2 | image | pruna_harbor_portrait.png |
| output | `SaveVideo` #4 | video | api_pruna_p_video_2_pro_replace.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PrunaReplaceNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Pruna P-Video-2 Pro Replace

Replace one or two people while retaining the source motion, camera movement and sound. Output runs at 24 fps.

### Inputs
- Load a 1–120 second video with an aspect ratio between 1:4 and 4:1.
- Connect one photo per replacement. A second photo adds a person if the clip shows only one.

### Settings
- With two people and no prompt, photos apply from left to right. For crowded scenes or cuts, identify the subject in each shot and specify who stays unchanged.
- Choose 480p for a quick check or 768p through 4K for delivery. Changing the seed triggers a new run. A fixed seed does not guarantee identical results.

### Example files
- [pruna_harbor_walk.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pruna_harbor_walk.mp4)
- [pruna_harbor_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pruna_harbor_portrait.png)

Sign in to ComfyUI to run this partner node. Billing is per second.

</details>
