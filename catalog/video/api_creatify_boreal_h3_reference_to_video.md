# Creatify Boreal-H3: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_creatify_boreal_h3_reference_to_video)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_reference_to_video-1.webp" width="360" alt="Creatify Boreal-H3: Reference to Video api_creatify_boreal_h3_reference_to_video-1.webp">

> Combine a felt lighthouse keeper and a lantern room from two images in a stop-motion scene.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_creatify_boreal_h3_reference_to_video.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_creatify_boreal_h3_reference_to_video.json)

## Details

| | |
|---|---|
| Name | `api_creatify_boreal_h3_reference_to_video` |
| Category | Foundation › Video |
| Output | video |
| Models | Creatify Boreal-H3 |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.0 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | boreal_keeper.png |
| input | `LoadImage` #5 | image | boreal_lens.png |
| output | `SaveVideo` #3 | video | api_creatify_boreal_h3_reference_to_video.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 2 |  |
| `CreatifyBorealH3ReferenceVideoNode` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Input Asset</summary>

## Input Asset

[boreal_keeper.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/boreal_keeper.png)  
[boreal_lens.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/boreal_lens.png)  

## Reference To Video

**@Image1** supplies the keeper and **@Image2** supplies the room. These guide the scene without fixing its first or last frame. Match the numbers in the prompt to the connection order.

Connect up to 9 images, 3 videos and 3 audio clips, with 12 references total. Include at least one image or video. Use **@Video1** for motion or **@Audio1** for sound. Videos must be at least one second long.

## Generation settings

Start at **768p** for 5 seconds. Duration ranges from 1 to 15 seconds, or up to 14 at 2k. **none** uses your prompt as written. Try **general** for a rewrite. **auto** and **ads** can add spoken lines.

Sign in to ComfyUI to run this paid API. Check the estimated cost before running. Save Video writes an MP4 to the output folder.

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
