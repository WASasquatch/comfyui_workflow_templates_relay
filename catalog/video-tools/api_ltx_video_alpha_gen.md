# AlphaGen: LTX VFX

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_ltx_video_alpha_gen)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_alpha_gen-1.webp" width="360" alt="AlphaGen: LTX VFX api_ltx_video_alpha_gen-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_alpha_gen-2.webp" width="360" alt="AlphaGen: LTX VFX api_ltx_video_alpha_gen-2.webp">

> Extract a frame-for-frame alpha matte from a clip with LTX VFX through the partner API. A rough mask drawn on a frame, or built by a segmentation model from a text prompt, tells the model which subject to keep when the shot holds more than one. Ideal for background replacement, compositing and cutouts.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_alpha_gen.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_ltx_video_alpha_gen.json)

## Details

| | |
|---|---|
| Name | `api_ltx_video_alpha_gen` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | LTX-2.5 |
| Tags | API, Video |
| Type | API |
| Date | 2026-12-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.2 |
| Usage | 37 |
| Nodes | 17 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #3 | video | woman_holding_lilies.mp4 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `wevisone_vl_2b_int8_convrot.safetensors` | `text_encoders` | [link](https://huggingface.co/Comfy-Org/WeVisOne-VL/resolve/main/text_encoders/wevisone_vl_2b_int8_convrot.safetensors) |

## Subgraphs

- **WeVisOne-VL Segment** (5 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 3 |  |
| `JoinImageWithAlpha` | 2 |  |
| `CLIPLoader` | 1 |  |
| `ComfyMathExpression` | 1 |  |
| `GetVideoComponents` | 1 |  |
| `ImageFromBatch` | 1 |  |
| `InvertMask` | 1 |  |
| `LoadVideo` | 1 |  |
| `LtxApiVideoAlphaGen` | 1 |  |
| `MaskPreview` | 1 |  |
| `PreviewImage` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `SaveVideo` | 1 |  |
| `WeVisOneDetect` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# LTX Video AlphaGen — Matte from a Masked Subject

## Input Asset
- [woman_holding_lilies.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/woman_holding_lilies.mp4)

## What it does
Extract a grayscale alpha matte from a clip with LTX Video AlphaGen. The mask comes from a frame of the video: here WeVisOne-VL Segment picks the women and flowers on the first frame (`batch_index`), and that rough mask tells AlphaGen which subject to keep. The matte lines up with the source frame for frame; the audio is not kept.

## How it works
`Get Video Components` splits the clip into frames; `time_stamp` × `fps` picks frame 0 for `ImageFromBatch`, which the `WeVisOne-VL Segment` subgraph turns into a `MASK`. That mask feeds `mask_1` on AlphaGen (`mask_count` = 1, `mask_1` frame = 0). The matte output goes to `Save Video`.

- Raise `mask_count` to send up to 5 masks spread over the clip when the subject moves or the shot cuts.
- `time_stamp` × `fps` gives the frame index: raise `time_stamp` to take the mask from another moment in the clip.
- `seed` only decides whether the node re-runs: results are non-deterministic.

## Limits
- Video up to 3072 frames at 1080p, 2800 at 1440p, 720 at 4K; short side at least 480.
- Masks must be pure white (keep) and black (rest).

## Models

- [Hugging Face:Comfy-Org/WeVisOne-VL](https://huggingface.co/Comfy-Org/WeVisOne-VL)

**ModelScope mirrors** (alternative repo location)

- [ModelScope:Comfy-Org/WeVisOne-VL](https://modelscope.cn/models/Comfy-Org/WeVisOne-VL)

**text_encoders**

- [wevisone_vl_2b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/WeVisOne-VL/resolve/main/text_encoders/wevisone_vl_2b_int8_convrot.safetensors) (2.69 GB)

## Model storage

```
📂 ComfyUI/
└── 📂 models/
    └── 📂 text_encoders/
        └── wevisone_vl_2b_int8_convrot.safetensors
```

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>

<details><summary>MarkdownNote</summary>

Select **Preview Image** and use [Partial Execution](https://docs.comfy.org/interface/features/partial-execution) to preview the extracted frame first.

</details>

<details><summary>MarkdownNote</summary>

Update `query` on this subgraph node to the object you want to mask, then check the mask preview: the matte only comes out right after the subgraph inputs match what you want.

</details>
