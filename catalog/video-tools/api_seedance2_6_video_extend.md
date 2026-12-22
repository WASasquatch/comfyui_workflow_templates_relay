# Seedance 2.6: Video Extend

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_video_extend)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_video_extend-1.webp" width="360" alt="Seedance 2.6: Video Extend api_seedance2_6_video_extend-1.webp">

> Seedance 2.6 continues a shot from its closing frames, carrying the motion and framing into a new clip. Editors can use the extra footage to finish an action, smooth a cut or hold a shot through a musical cue.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_video_extend.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_video_extend.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_video_extend` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Seedance 2.6 |
| Tags | API, Video Extend |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 0 |
| Nodes | 25 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #35 | video | kangaroo_handbag.mp4 |
| output | `SaveVideo` #16 | video | api_seedance2_6_video_extend.mp4 |
| output | `SaveVideo` #40 | video | api_seedance2_6_video_extend_merged.mp4 |

## Subgraphs

- **Merge Videos** (19 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `EmptyAudio` | 3 | comfy-core |
| `AudioMerge` | 2 | comfy-core |
| `ComfyMathExpression` | 2 | comfy-core |
| `ComfySwitchNode` | 2 | comfy-core |
| `GetImageSize` | 2 | comfy-core |
| `GetVideoComponents` | 2 | comfy-core |
| `PrimitiveBoolean` | 2 | comfy-core |
| `SaveVideo` | 2 |  |
| `AudioConcat` | 1 |  |
| `BatchImagesNode` | 1 | comfy-core |
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `CreateVideo` | 1 | comfy-core |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `ResizeAndPadImage` | 1 | comfy-core |
| `Video Slice` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Video Extend</summary>

## Seedance 2.6 extension

**Input Assets**
- @video1 [kangaroo_handbag.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/kangaroo_handbag.mp4) — source video

In **extend** mode, the last 5 seconds of the source provide context. **Duration** controls the new segment. The aspect ratio follows the source.

The first **Save Video** saves the extension. The second saves the full video with the extension appended. For backward extension, use the start of the source and reverse both the audio and video joins.

Defaults are 720p, 5 seconds and audio on.

</details>
