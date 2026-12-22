# HappyWan: Video Edit

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_happywan_video_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_video_edit-1.webp" width="360" alt="HappyWan: Video Edit api_happywan_video_edit-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_video_edit-2.webp" width="360" alt="HappyWan: Video Edit api_happywan_video_edit-2.webp">

> Swap a product inside an existing shot. Load Video is the plate, @Image1 is the product you want in frame, and the prompt keeps the hands, the motion, the camera and the light while rewriting only the object and the way the highlight travels across it.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_happywan_video_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_happywan_video_edit.json)

## Details

| | |
|---|---|
| Name | `api_happywan_video_edit` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | HappyWan |
| Tags | API, Video Edit |
| Type | API |
| Date | 2026-12-07 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.4 |
| Usage | 241 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | hw_product_source.mp4 |
| input | `LoadImage` #2 | image | product_mint_carton.png |
| output | `SaveVideo` #4 | video | api_happywan_video_edit.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `HappyWanVideoEditApi` | 1 |  |
| `LoadImage` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Assets</summary>

**Input Assets**

- [hw_product_source.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/hw_product_source.mp4)
- [product_mint_carton.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/product_mint_carton.png)

## What Video Edit does

Give it a finished clip and it re-renders that clip with your description applied — the performance, the camera move, the framing and the timing of the source are kept, and only what you describe is changed: light and time of day, weather and atmosphere, surfaces and materials, set dressing, one object, or the whole look.

Optional reference images carry the thing you want in shot — a product, a costume, a prop, a location. They are guidance for the edited subject, not a new scene: the plate still decides motion and framing.

Practical notes: the result comes back at the source length (a few frames can be lost), edits render roughly 1.5–2x slower than a fresh generation, and audio is regenerated with the picture.

## Prompt tips

- Open with the edit, then the lock list: `replace / change X` first, then "same camera, same motion, same framing, same light" — anything you leave unspecified tends to drift.
- Describe the new element the way you would art-direct a photo: shape, material, finish, and how existing light or reflections should fall on it.
- Keep the new object close to the old silhouette, or hands and contact points stop lining up.
- One change per pass reads best; chaining two edits loses fidelity faster than doing one clean edit.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)) and prepare required models. Desktop/Cloud updates follow stable releases, so some nightly-supported models may not be available yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
