# VEED Fabric H3: Talking Photo

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_veed_fabric_h3)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_h3-1.webp" width="360" alt="VEED Fabric H3: Talking Photo api_veed_fabric_h3-1.webp">

> Turn one still photo and a speech track into a lip-synced talking video with VEED Fabric H3. An optional prompt directs gestures, object handling, emotion and camera movement, so the performance follows your script as well as the audio. The clip keeps the image's aspect ratio and runs as long as the audio, up to 14 seconds at 768p - ideal for short avatar replies, product explainers and localized spokesperson clips.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_h3.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_veed_fabric_h3.json)

## Details

| | |
|---|---|
| Name | `api_veed_fabric_h3` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | VEED |
| Tags | API, Image to Video, Lip Sync |
| Type | API |
| Date | 2026-12-01 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.1 |
| Usage | 36 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | woman_with_hawk_portrait.png |
| input | `LoadAudio` #3 | audio | hawk_portrait_narration.mp3 |
| output | `SaveVideo` #5 | video | api_veed_fabric_h3.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadAudio` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveVideo` | 1 |  |
| `VeedFabricH3Node` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Model & Workflow</summary>

# VEED Fabric H3 — Talking Photo

## Input Assets
- [woman_with_hawk_portrait.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/woman_with_hawk_portrait.png)
- [hawk_portrait_narration.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/hawk_portrait_narration.mp3)

## What it does
One still image plus one speech track, and the person in the photo says those words in a lip-synced video. VEED Fabric H3 is the VEED avatar model, built for precise lip sync: the face keeps its expression and framing while the mouth follows the audio, and a short prompt can direct the rest of the performance.

## What the model does well
- **Precise lip sync** for a single speaker, from a still photo, with no footage to shoot.
- **Prompt-directed performance**: gestures, object handling, emotion and one camera move (a push-in, a pan), for example "Lifts the mug, takes a sip, then keeps talking. Static camera." Do not write the spoken words: the audio carries them.
- **Length follows the audio**, so the timing is exactly your narration: 0.25 s to 14 s per run.
- **Keeps the image's aspect ratio**. `resolution` sets the short side: 768p is the native render, 1080p and 2k are upscaled from it.
- **One face per run**: the clearest, most front-facing face is the one that talks.

## How the graph is wired
`Load Image` (the face) and `Load Audio` (the speech) feed `VEED Fabric H3`, which also takes the prompt, a seed and the output `resolution`; the returned video goes straight into `Save Video`.

- Change the performance in the node's **prompt**; leave it empty to let the audio alone drive the shot.
- The **seed** only decides whether the node re-runs: results are non-deterministic, so a repeat is a new take, not a copy.

## How to Use
1. Load a photo with one clear, front-facing face. The video keeps the image's aspect ratio.
2. Load the speech: it sets the lip movement and the clip length.
3. Optionally describe the performance in the prompt.

## Tips
- Front-facing portraits with an unobstructed mouth lip-sync best.
- Keep the prompt to one or two actions; the audio sets the timing.
- For speech longer than 14 seconds, split the audio and run the parts separately.

## Limits
- Audio 0.25 to 14 seconds; the video is as long as the audio.
- The image must be at least 128 px on its shorter side.
- Short side: 768p native; 1080p and 2k are upscaled from that render.

</details>
