# Claude Sonnet 5.6: Image to Prompt

[← LLM](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_anthropic_claude_sonnet5)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude_sonnet5-1.webp" width="360" alt="Claude Sonnet 5.6: Image to Prompt api_anthropic_claude_sonnet5-1.webp">

> Claude Sonnet 5.6 turns a reference image into a reusable generation prompt that captures its visual style for variations and coordinated image series.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_anthropic_claude_sonnet5.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_anthropic_claude_sonnet5.json)

## Details

| | |
|---|---|
| Name | `api_anthropic_claude_sonnet5` |
| Category | Foundation › LLM |
| Output | llm |
| Models | Claude |
| Tags | API, Text Generation |
| Type | API |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.50.0 |
| Usage | 30 |
| Nodes | 9 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | llm_sail.png |

## Subgraphs

- **Format Output** (3 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `StringConcatenate` | 3 |  |
| `ClaudeNode` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PreviewAny` | 1 |  |
| `PrimitiveStringMultiline` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Claude Sonnet 5.6

**Input Assets**
- [llm_sail.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/llm_sail.png) — source image

The image supplies visual context. **Save Text** writes the response to a TXT file.

</details>
