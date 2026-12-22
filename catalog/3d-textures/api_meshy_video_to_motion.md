# Meshy: Video to Motion

[← 3D & Textures](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_meshy_video_to_motion)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_video_to_motion-1.webp" width="360" alt="Meshy: Video to Motion api_meshy_video_to_motion-1.webp">

> Record one person's motion from a video as a reusable motion clip with Meshy, then play it on a rigged character. Film one person, whole body in frame, 2 to 60 seconds. The character branch turns a photo into a textured model, rigs it as biped and animates it with the clip; the clip itself also saves as a GLB.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_video_to_motion.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_meshy_video_to_motion.json)

## Details

| | |
|---|---|
| Name | `api_meshy_video_to_motion` |
| Category | Foundation › 3D & Textures |
| Output | 3d |
| Models | Meshy |
| Tags | 3D, API, Motion Control |
| Type | API |
| Date | 2026-12-20 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.0 |
| Usage | 0 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | streetwear.png |
| input | `LoadVideo` #6 | video | street_dancer.mp4 |
| output | `SaveGLB` #5 | 3d | 3d/api_meshy_video_to_motion.glb |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 | comfy-core |
| `LoadVideo` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `MeshyAnimateModelNode` | 1 | comfy-core |
| `MeshyImageToModelNode` | 1 | comfy-core |
| `MeshyRigModelNode` | 1 | comfy-core |
| `MeshyVideoToMotionNode` | 1 | comfy-core |
| `SaveGLB` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Video to Motion</summary>

# Meshy: Video to Motion

## Input Assets
- [street_dancer.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/street_dancer.mp4)
- [streetwear.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/streetwear.png)

## About this workflow
Transfers a street dancer’s movements to a character in a gray hoodie. The upper branch turns the photo into a textured mesh, rigs it as `biped` and animates it from the clip; on its own, `Meshy: Video to Motion` also returns the clip as a GLB.

## How to use
- Film one person, whole body in frame, 2-60 seconds, camera steady, 300-4096 px per side.
- The rig must be `biped`; `motion_task_id` replaces the library `action_id`.
- Use the clip within 3 days of creating it, and only videos you have the rights to.

</details>
