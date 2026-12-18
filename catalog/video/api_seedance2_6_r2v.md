# Seedance 2.6: Reference to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_seedance2_6_r2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_r2v-1.webp" width="360" alt="Seedance 2.6: Reference to Video api_seedance2_6_r2v-1.webp">

> Use four images to guide a pilot through debris from a crashing spacecraft.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_seedance2_6_r2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_seedance2_6_r2v.json)

## Details

| | |
|---|---|
| Name | `api_seedance2_6_r2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Seedance 2.6 |
| Tags | API, Reference to Video |
| Type | API |
| Date | 2026-12-18 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 5050 |
| Nodes | 7 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #21 | image | masked_pilot.png |
| input | `LoadImage` #22 | image | twin_engine_interceptor.png |
| input | `LoadImage` #23 | image | ring_spaceship.png |
| input | `LoadImage` #24 | image | volcanic_canyon.png |
| output | `SaveVideo` #26 | video | api_seedance2_6_r2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 4 |  |
| `ByteDance2ReferenceNodeV2` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset
- [masked_pilot.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/masked_pilot.png)
- [twin_engine_interceptor.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/twin_engine_interceptor.png)
- [ring_spaceship.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/ring_spaceship.png)
- [volcanic_canyon.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/volcanic_canyon.png)

## About this workflow
Use four images to guide a pilot through debris from a crashing spacecraft.

Seedance 2.6 runs through the Comfy API and uses credits. The default resolution is 720p. Adjust the prompt and duration before running.

## Report Issue
[Report a workflow issue](https://github.com/Comfy-Org/workflow_templates/issues/new)

</details>
