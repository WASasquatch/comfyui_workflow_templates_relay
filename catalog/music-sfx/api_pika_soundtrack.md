# Pika: Video to Soundtrack

[← Music & SFX](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pika_soundtrack)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pika_soundtrack-1.webp" width="360" alt="Pika: Video to Soundtrack api_pika_soundtrack-1.webp">

> Give a silent paper boat scene a soundtrack of rippling water, fluttering wings and a soft chime. Pika replaces the audio while keeping the video and its duration.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pika_soundtrack.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pika_soundtrack.json)

## Details

| | |
|---|---|
| Name | `api_pika_soundtrack` |
| Category | Foundation › Music & SFX |
| Output | video |
| Models | Pika |
| Tags | API, Audio Editing, Video |
| Type | API |
| Date | 2026-12-21 |
| Author | ComfyUI |
| Min ComfyUI version | 0.45.0 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | paper_boat_firefly.mp4 |
| output | `SaveVideo` #3 | video | api_pika_soundtrack.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadVideo` | 1 | comfy-core |
| `MarkdownNote` | 1 |  |
| `PikaSoundtrackNode` | 1 | comfy-core |
| `SaveVideo` | 1 | comfy-core |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Pika · Video to Soundtrack

## Input Asset
- [paper_boat_firefly.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/paper_boat_firefly.mp4)

## How to use
1. Load a clip up to 10 minutes long. This example starts silent.
2. In **Pika Soundtrack**, describe the sounds in layers. Leave the instruction blank to let Pika follow the picture.
3. Run and play the saved video with sound on.

## Try a different mix
- **Ambience** — rain on leaves and water against the boat.
- **Action** — wingbeats and a bell as the firefly lands.
- **Music** — plucked strings and celesta. For ambience alone, ask for rain and water only, without music.

Pika replaces the whole audio track, including dialogue.

</details>
