# Pose Map: SDPose-OOD

[← Image Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=utility_sdpose_ood_image_to_pose)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_ood_image_to_pose-1.webp" width="360" alt="Pose Map: SDPose-OOD utility_sdpose_ood_image_to_pose-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_ood_image_to_pose-2.webp" width="360" alt="Pose Map: SDPose-OOD utility_sdpose_ood_image_to_pose-2.webp">

> Upload an image to extract pose keypoints and generate a corresponding pose map using the SDPose-OOD model.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sdpose_ood_image_to_pose.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/utility_sdpose_ood_image_to_pose.json)

## Details

| | |
|---|---|
| Name | `utility_sdpose_ood_image_to_pose` |
| Category | Foundation › Image Tools |
| Output | image |
| Models | SDPose-OOD |
| Tags | Pose Map |
| Type | open source |
| Date | 2026-03-02 |
| Author | ComfyUI |
| Download size | 1.8 GB |
| Min ComfyUI version | 0.16.0 |
| Usage | 19 |
| Nodes | 7 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #667 | image | dancer.png |
| output | `SaveImage` #669 | image | utility_sdpose_ood_image_to_pose.png |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `sdpose_wholebody_fp16.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/SDPose/resolve/main/checkpoints/sdpose_wholebody_fp16.safetensors) |

## Subgraphs

- **Image to Pose Map (SDPose-OOD)** (4 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CheckpointLoaderSimple` | 1 | comfy-core |
| `LoadImage` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `ResizeImageMaskNode` | 1 | comfy-core |
| `SaveImage` | 1 | comfy-core |
| `SDPoseDrawKeypoints` | 1 | comfy-core |
| `SDPoseKeypointExtractor` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Model Links

- [Hugging Face:Comfy-Org/SDPose](https://huggingface.co/Comfy-Org/SDPose)
- [ModelScope:Comfy-Org/SDPose](https://modelscope.cn/models/Comfy-Org/SDPose)

**checkpoints**

- [sdpose_wholebody_fp16.safetensors](https://huggingface.co/Comfy-Org/SDPose/resolve/main/checkpoints/sdpose_wholebody_fp16.safetensors) (1.79 GB)


## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   └── 📂 checkpoints/
│       └── sdpose_wholebody_fp16.safetensors
```

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/Comfy-Org/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
