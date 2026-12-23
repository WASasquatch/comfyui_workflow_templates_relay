# Lip Sync: Pruna P-Video-2 Pro Lipsync

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pruna_p_video_2_pro_lipsync)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_lipsync-1.webp" width="360" alt="Lip Sync: Pruna P-Video-2 Pro Lipsync api_pruna_p_video_2_pro_lipsync-1.webp">

> Pruna P-Video-2 Pro Lipsync matches one speaker’s lip movements to a new recording for dubbing or revised dialogue. The recording replaces the soundtrack, and the shorter input determines the final duration.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_lipsync.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pruna_p_video_2_pro_lipsync.json)

## Details

| | |
|---|---|
| Name | `api_pruna_p_video_2_pro_lipsync` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | P-Video-2 |
| Tags | API, Lip Sync, Video Edit |
| Type | API |
| Date | 2026-12-23 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.1 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | pruna_radio_host.mp4 |
| input | `LoadAudio` #2 | audio | pruna_radio_line.mp3 |
| output | `SaveVideo` #4 | video | api_pruna_p_video_2_pro_lipsync.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadAudio` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PrunaLipsyncNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Pruna P-Video-2 Pro Lipsync

Match one visible face to a new speech recording. The recording replaces the original soundtrack. Output runs at 24 fps, up to 1080p.

### Inputs
- Use a clear view of the speaker’s mouth. If several faces appear, only one is synced. The video must fit within 200 MB as H.264 MP4.
- Both clips must be at least one second long. At least one must be 60 seconds or shorter.

### Timing
- The shorter clip sets the output length. Trim leading silence and match the durations to keep the full line and shot.
- Keep the seed fixed to repeat the result.

### Example files
- [pruna_radio_host.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pruna_radio_host.mp4)
- [pruna_radio_line.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/pruna_radio_line.mp3)

Sign in to ComfyUI to run this partner node. Billing is per second.

</details>
