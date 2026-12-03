# Pruna P-Video-2 Pro Avatar: Portrait to Talking Video

[← Characters & Avatars](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_pruna_p_video_2_pro_avatar)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_avatar-1.webp" width="360" alt="Pruna P-Video-2 Pro Avatar: Portrait to Talking Video api_pruna_p_video_2_pro_avatar-1.webp">

> Turn one portrait into a talking clip with Pruna P-Video-2 Pro Avatar. Your own line of script is spoken by text-to-speech in one of 30 voices and 10 languages, or connect an audio clip and the person lip-syncs it while the clip's length sets the render length. The portrait keeps its framing and scene, 768p is generated and 1080p, 2k or 4k upscale it. Ideal for spokesperson clips, product explainers and character dialogue without a local GPU.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_pruna_p_video_2_pro_avatar.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_pruna_p_video_2_pro_avatar.json)

## Details

| | |
|---|---|
| Name | `api_pruna_p_video_2_pro_avatar` |
| Category | Applied › Characters & Avatars |
| Output | video |
| Models | P-Video-2 |
| Tags | API, Image to Video |
| Type | API |
| Date | 2026-09-16 |
| Author | ComfyUI |
| Min ComfyUI version | 0.36.0 |
| Usage | 0 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #1 | image | api_pruna_p_video_2_pro_avatar_input_female_warrior.png |
| output | `SaveVideo` #3 | video | api_pruna_p_video_2_pro_avatar.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PrunaAvatarNode` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Pruna P-Video-2 Pro Avatar

## Input Asset
- [api_pruna_p_video_2_pro_avatar_input_female_warrior.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/api_pruna_p_video_2_pro_avatar_input_female_warrior.png)

One portrait plus one line of speech becomes a talking video. The portrait sets the identity and the
scene; the speech is either spoken by text-to-speech or supplied as your own audio.

### How to use

1. Sign in with your ComfyUI account. This is an API node, it bills per second of rendered video.
2. Load a head-and-shoulders portrait with the hands free and the face unobstructed. The video keeps
   the portrait's aspect ratio between 1:2 and 4:1; anything wider is cropped to 16:9 or 9:16.
3. `speech` = `script` (default): type the words, then choose `voice` and `language`. `voice_prompt`
   directs tone and pacing and is never spoken itself. `speech` = `audio`: connect a LoadAudio clip
   instead and its length becomes the render length.
4. `prompt` describes what the video shows: motion, camera, light. `resolution` at 1080p, 2k or 4k
   upscales the 768p render. 2k is limited to 150 seconds of speech and 4k to 60 seconds.
5. `seed` reproduces a result exactly only when `enhance_prompt` is off.

## Report Issue

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)

</details>
