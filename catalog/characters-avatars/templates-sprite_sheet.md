# Sprite Sheet Generator

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=templates-sprite_sheet)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/templates-sprite_sheet-1.webp" width="360" alt="Sprite Sheet Generator templates-sprite_sheet-1.webp">

> Upload an image of your sprite and receive individual frames of idle, attack, walk and jump animations.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/templates-sprite_sheet.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/templates-sprite_sheet.json)

## Details

| | |
|---|---|
| Name | `templates-sprite_sheet` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | Google, Nano Banana Pro |
| Tags | API, Image Edit, Video |
| Type | API |
| Date | 2026-02-05 |
| Author | hellorob |
| Min ComfyUI version | 0.15.0 |
| Usage | 39 |
| Nodes | 607 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | input-sprite-1.png |
| input | `LoadImage` #76 | image | 2x2_grid_image.png |
| output | `SaveImage` #37 | image | ComfyUI-walk_sheet.png |
| output | `SaveImage` #42 | image | ComfyUI-idle_sheet.png |
| output | `SaveVideo` #496 | video | video/ComfyUI-attack_animation.png |
| output | `SaveImage` #503 | image | ComfyUI-jump-1.png |
| output | `SaveImage` #504 | image | ComfyUI-jump-2.png |
| output | `SaveImage` #505 | image | ComfyUI-jump-3.png |
| output | `SaveImage` #507 | image | ComfyUI-jump-4.png |
| output | `SaveImage` #492 | image | ComfyUI-attack-1.png |
| output | `SaveImage` #493 | image | ComfyUI-attack-2.png |
| output | `SaveImage` #494 | image | ComfyUI-attack-3.png |
| output | `SaveImage` #495 | image | ComfyUI-attack-4.png |
| output | `SaveImage` #491 | image | ComfyUI-attack_sheet.png |
| output | `SaveImage` #480 | image | ComfyUI-jump_sheet.png |
| output | `SaveImage` #515 | image | ComfyUI-idle-1.png |
| output | `SaveImage` #516 | image | ComfyUI-idle-2.png |
| output | `SaveImage` #517 | image | ComfyUI-idle-3.png |
| output | `SaveImage` #518 | image | ComfyUI-idle-4.png |
| output | `SaveVideo` #519 | video | video/ComfyUI-idle_animation.png |
| output | `SaveImage` #526 | image | ComfyUI-walk-1.png |
| output | `SaveImage` #527 | image | ComfyUI-walk-2.png |
| output | `SaveImage` #528 | image | ComfyUI-walk-3.png |
| output | `SaveImage` #529 | image | ComfyUI-walk-4.png |
| output | `SaveVideo` #530 | video | video/ComfyUI-walk_animation.png |
| output | `SaveVideo` #506 | video | video/ComfyUI-jump_animation.png |

## Custom nodes required

- [comfyui-kjnodes](https://registry.comfy.org/nodes/comfyui-kjnodes)
- [comfyui_essentials](https://registry.comfy.org/nodes/comfyui_essentials)
- [comfyui_layerstyle](https://registry.comfy.org/nodes/comfyui_layerstyle)

## Subgraphs

- **Create Animation** (6 nodes)
- **Crop Images** (32 nodes)
- **Create Composites** (4 nodes)
- **Crop+Composite** (25 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Create Animation** (6 nodes)
- **Crop Images** (32 nodes)
- **Create Composites** (4 nodes)
- **Crop+Composite** (25 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Create Animation** (6 nodes)
- **Crop Images** (32 nodes)
- **Create Composites** (4 nodes)
- **Crop+Composite** (25 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Create Animation** (6 nodes)
- **Crop Images** (32 nodes)
- **Create Composites** (4 nodes)
- **Crop+Composite** (25 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)
- **Crop+Composite** (26 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `PreviewImage` | 116 | comfy-core |
| `GetImageSize` | 64 | comfy-core |
| `SimpleMath+` | 64 | comfyui_essentials |
| `ImageCompositeMasked` | 32 | comfy-core |
| `ImageCropV2` | 32 | comfy-core |
| `MaskPreview+` | 32 | comfyui_essentials |
| `PrimitiveBoundingBox` | 32 |  |
| `ImageResizeKJv2` | 20 | comfyui-kjnodes |
| `SaveImage` | 20 | comfy-core |
| `ColorToMask` | 16 | comfyui-kjnodes |
| `CropMask` | 16 | comfy-core |
| `ImageFromBatch` | 16 | comfy-core |
| `ImagePadForOutpaintMasked` | 16 | comfyui-kjnodes |
| `InvertMask` | 16 | comfy-core |
| `LayerUtility: ColorImage V2` | 16 | comfyui_layerstyle |
| `MaskBoundingBox+` | 16 | comfyui_essentials |
| `RepeatImageBatch` | 16 | comfy-core |
| `Reroute` | 16 |  |
| `SplitImageWithAlpha` | 16 | comfy-core |
| `PrimitiveNode` | 8 |  |
| `BatchImagesNode` | 5 | comfy-core |
| `CreateVideo` | 4 | comfy-core |
| `GeminiImage2Node` | 4 | comfy-core |
| `ImageBatchMulti` | 4 | comfyui-kjnodes |
| `PrimitiveInt` | 4 | comfy-core |
| `SaveVideo` | 4 | comfy-core |
| `LoadImage` | 2 | comfy-core |
