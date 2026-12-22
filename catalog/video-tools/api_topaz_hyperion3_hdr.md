# SDR → HDR: Topaz Hyperion 3

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_topaz_hyperion3_hdr)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_hyperion3_hdr-1.webp" width="360" alt="SDR → HDR: Topaz Hyperion 3 api_topaz_hyperion3_hdr-1.webp">

> Topaz Hyperion 3 converts SDR footage to HDR at its original resolution for remastering archives and preparing HDR releases.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_hyperion3_hdr.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_topaz_hyperion3_hdr.json)

## Details

| | |
|---|---|
| Name | `api_topaz_hyperion3_hdr` |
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
| input | `LoadVideo` #1 | video | topaz_forge.mp4 |
| output | `SaveVideo` #3 | video | api_topaz_hyperion3_hdr.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `TopazVideoHyperion` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Hyperion 3 HDR

**Input Assets**
- [topaz_forge.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/topaz_forge.mp4) — source video

Hyperion converts SDR video to 10-bit HDR using PQ and BT.2020 primaries. It preserves the source resolution.

Check the saved file on an HDR display.

</details>
