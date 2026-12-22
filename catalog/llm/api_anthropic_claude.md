# Claude Opus 5.6: Image Analysis

[← LLM](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_anthropic_claude)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude-1.webp" width="360" alt="Claude Opus 5.6: Image Analysis api_anthropic_claude-1.webp">

> Claude Opus 5.6 breaks down composition, lighting and color in a reference image and suggests one practical adjustment for planning a shoot.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_anthropic_claude.json)

## Details

| | |
|---|---|
| Name | `api_anthropic_claude` |
| Category | Foundation › LLM |
| Output | llm |
| Models | Claude |
| Tags | API, Text Generation |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 14 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | llm_atrium.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ClaudeNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PreviewAny` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Claude Opus 5.6

**Input Assets**
- [llm_atrium.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/llm_atrium.png) — source image

Claude analyzes the image and returns text. **max_tokens** limits the response length.

</details>
