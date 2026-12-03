# Pruna P-Video-2 Pro Reference: Put a Subject in Another World

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pruna_p_video_2_pro_reference)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_reference-1.webp" width="360" alt="Pruna P-Video-2 Pro Reference: Put a Subject in Another World api_pruna_p_video_2_pro_reference-1.webp">

> Generate a clip from a prompt plus references with Pruna P-Video-2 Pro Reference to Video. Up to nine images, three videos and three audio clips are addressed as @Image1, @Video1 and @Audio1 in the prompt, so a character from one image can walk through the place in another while keeping their face, wardrobe and style. 5 to 14 seconds at 480p to 4K, with first/last frame pinning and a cost or speed mode. Ideal for consistent characters across shots without a local GPU.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_reference.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pruna_p_video_2_pro_reference.json)

## Details

| | |
|---|---|
| Name | `api_pruna_p_video_2_pro_reference` |
| Category | Foundation › Video |
| Output | video |
| Models | P-Video-2 |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-09-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.36.0 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | api_pruna_p_video_2_pro_reference_input_1_giant_robot.png |
| input | `LoadImage` #2 | image | api_pruna_p_video_2_pro_reference_input_2_porter_boy.png |
| input | `LoadImage` #6 | image | api_pruna_p_video_2_pro_reference_input_3_forest_climb_face.png |
| output | `SaveVideo` #4 | video | api_pruna_p_video_2_pro_reference.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 3 |  |
| `MarkdownNote` | 1 |  |
| `PrunaReferenceToVideoNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Pruna P-Video-2 Pro Reference to Video

## Input Assets
- [api_pruna_p_video_2_pro_reference_input_1_giant_robot.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_pruna_p_video_2_pro_reference_input_1_giant_robot.png)
- [api_pruna_p_video_2_pro_reference_input_2_porter_boy.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_pruna_p_video_2_pro_reference_input_2_porter_boy.png)
- [api_pruna_p_video_2_pro_reference_input_3_forest_climb_face.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_pruna_p_video_2_pro_reference_input_3_forest_climb_face.png)

A prompt plus references becomes a new clip that keeps the identity, wardrobe, style or soundtrack
of what you feed it.

### How to use

1. Sign in with your ComfyUI account. This is an API node, it bills per second of rendered video.
2. Connect one to nine reference images, up to three reference videos and up to three audio clips
   (12 references in total). References are addressed in the prompt by connection order:
   `@Image1`…`@Image9`, `@Video1`…`@Video3`, `@Audio1`…`@Audio3`.
3. Write the prompt with those tags, e.g. "the character from @Image1 walks through the place from
   @Image2". Keep `enhance_prompt` on `turbo` when the prompt refers to numbered references.
4. `first_frame` / `last_frame` pin the opening or closing image instead of only referencing it.
   `keep_audio` needs exactly one connected audio clip and uses it as the soundtrack.
5. `duration` is 5–14 seconds. `resolution` at 1080p, 2k or 4k upscales the 768p render, and `mode`
   trades speed for cost.

## Report Issue

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)

</details>
