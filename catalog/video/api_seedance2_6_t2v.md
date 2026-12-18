# Seedance 2.6: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_t2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_t2v-1.webp" width="360" alt="Seedance 2.6: Text to Video api_seedance2_6_t2v-1.webp">

> Turn a timed prompt into an eight-second stop-motion comedy about a hamster chef.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_t2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_t2v.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_t2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.6 |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-18 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 1100 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #4 | video | api_seedance2_6_t2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDance2TextToVideoNode` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## About this workflow
Turn a timed prompt into an eight-second stop-motion comedy about a hamster chef.

Seedance 2.6 runs through the Comfy API and uses credits. The default resolution is 720p. Adjust the prompt and duration before running.

## Report Issue
[Report a workflow issue](https://github.com/Comfy-Org/workflow_templates/issues/new)

</details>
