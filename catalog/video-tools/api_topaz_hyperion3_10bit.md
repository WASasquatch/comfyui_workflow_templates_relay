# 8-bit → 10-bit SDR: Topaz Hyperion 3

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_hyperion3_10bit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_hyperion3_10bit-1.webp" width="360" alt="8-bit → 10-bit SDR: Topaz Hyperion 3 api_topaz_hyperion3_10bit-1.webp">

> Topaz Hyperion 3 converts 8-bit SDR video to 10-bit SDR and reduces visible bands in skies and gradients before color grading.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_hyperion3_10bit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_hyperion3_10bit.json)

## Details

| | |
|---|---|
| Name | `api_topaz_hyperion3_10bit` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | Topaz |
| Tags | API, Video to Video |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | topaz_twilight.mp4 |
| output | `SaveVideo` #3 | video | api_topaz_hyperion3_10bit.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `TopazVideoHyperion` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Hyperion 3 Bit-Depth

**Input Assets**
- [topaz_twilight.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/topaz_twilight.mp4) — source video

Adjust **banding_removal** to smooth gradients. **noise_removal** and **compression_removal** control separate artifacts.

The output is 10-bit SDR. Use a 10-bit player to check gradients.

</details>
