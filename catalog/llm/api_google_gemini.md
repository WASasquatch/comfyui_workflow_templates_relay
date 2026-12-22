# Gemini Helium: Video and Audio Analysis

[← LLM](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_google_gemini)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini-1.webp" width="360" alt="Gemini Helium: Video and Audio Analysis api_google_gemini-1.webp">

> Gemini Helium pairs visual events and sounds with timestamps so editors can locate takes and build shot logs from long recordings.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_google_gemini.json)

## Details

| | |
|---|---|
| Name | `api_google_gemini` |
| Category | Foundation › LLM |
| Output | llm |
| Models | Google, Google Gemini |
| Tags | API, Text Generation |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 16 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #2 | video | llm_pottery.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiNodeV3` | 1 |  |
| `GetVideoComponents` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Gemini video and audio

**Input Assets**
- [llm_pottery.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/llm_pottery.mp4) — source video

Gemini receives the video and its extracted audio.

For audio only, disconnect both inputs and connect **Load Audio** to the first audio socket.

</details>
