# Shot Edit: LTX VFX

[← Video Tools](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_ltx_video_shot_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit-1.webp" width="360" alt="Shot Edit: LTX VFX api_ltx_video_shot_edit-1.webp"> <img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit-2.webp" width="360" alt="Shot Edit: LTX VFX api_ltx_video_shot_edit-2.webp">

> Edit one detail of a finished shot with LTX VFX through the partner API. Pick a frame, repaint it in any image editor or image model, then send that frame back with the clip: the model carries the change through the whole shot while keeping the size, frame rate, frame count and audio of the input. One edited frame covers a continuous take, so a garment recolour, a removed prop, a relight or a stylised character all come back as a finished clip instead of a re-render.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_ltx_video_shot_edit.json)

## Details

| | |
|---|---|
| Name | `api_ltx_video_shot_edit` |
| Category | Foundation › Video Tools |
| Output | video |
| Models | LTX-2.5 |
| Tags | API, Video, Video Edit |
| Type | API |
| Date | 2026-12-04 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 110 |
| Nodes | 14 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #1 | video | masked_woman_desert_golden_hour.mp4 |
| output | `SaveVideo` #4 | video | api_ltx_video_shot_edit.mp4 |
| output | `SaveImageAdvanced` #106 | image | api_ltx_video_shot_edit_frame.png |

## Subgraphs

- **Exact frame from video** (4 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 4 |  |
| `ComfyMathExpression` | 1 |  |
| `GeminiImage2Node` | 1 |  |
| `GetVideoComponents` | 1 |  |
| `ImageFromBatch` | 1 |  |
| `LoadVideo` | 1 |  |
| `LtxApiVideoShotEdit` | 1 |  |
| `PreviewImage` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `SaveImageAdvanced` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>Preview extracted frame</summary>

## Preview the extracted frame without running the whole workflow

1. Update `timestamp` on the `Exact frame from video` subgraph
1. Select the `Preview Image` node first
1. Click the blue `▶` icon to use [Partial Execution](https://docs.comfy.org/interface/features/partial-execution) and run only that node
1. Preview the output

</details>

<details><summary>MarkdownNote</summary>

## LTX Video Shot Edit

Pick one frame of a finished shot, repaint it in any image editor, and LTX carries that change through the whole clip. The output keeps the size, frame rate, frame count and audio of the source, so it drops straight back into the timeline.

## Input Asset

- [masked_woman_desert_golden_hour.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/masked_woman_desert_golden_hour.mp4)

## How this workflow works

1. Upload your shot into `Load Video`. The input must be 20 to 30 fps, at most 241 frames, and at most 1920x1080 in either orientation.
2. Pick the frame to edit. Set `timestamp` on the `Exact frame from video` subgraph, in seconds. The subgraph extracts that frame and also passes the matching frame number into `stills.frame_1`, so the still and its frame number always agree.
3. Edit that frame. The extracted frame goes to the image node here, but any image editor or image model works: change a colour, remove an object, relight the scene, restyle the character. The edited image is wired into `stills.image_1`.
4. Send it back. The clip, the edited frame, the prompt and `edit_strength` go to LTX VFX together, and the edit is applied across the shot.

Prompt guidance sits in the note next to the image node. One edited frame is enough for a continuous take: add a second frame right after each cut, or wherever the camera reveals new content or the target changes scale.

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>

<details><summary>Edit the extracted frame</summary>

## Edit the extracted frame

This is the frame step 2 pulled out of the clip. Repaint it here and the edited image feeds `stills.image_1` in step 4, which carries the change through the whole shot.

1. Say what to change and what must survive in `prompt` — the wording above is the shape: the edit first, then `natural skin ... the same eyes, same expression` for everything that has to stay.
2. Select the `Save Image` node and click the blue icon to run only this part with [Partial Execution](https://docs.comfy.org/interface/features/partial-execution). The clip and the LTX pass are skipped, so a re-edit costs a single image call.
3. `seed` is fixed: the same prompt returns the same frame, so iterate by rewriting the prompt, or by moving `timestamp` in step 2 to pick another frame.
4. Any editor works — this node is only the default. Paint a region with `markup` + `markup_alpha` when those inputs are shown, use `quality: high` for lace, embroidery or filigree, or swap in your own edit and wire the result into `stills.image_1`.

</details>

<details><summary>Note:</summary>

## Writing the prompt

For the image node: describe the edit, then everything that must stay. Name the target and where it is; an unqualified "change the mask" rewrites the whole portrait, veil and background included. When the node has `markup` and `markup_alpha` inputs, paint the region to edit and write `inside the marked area ...`, because text-only constraints still drift now and then. Use `quality: high` for fine detail such as lace, embroidery or filigree; `low` turns it into a smear.

For `LTX Video Shot Edit`: describe the result, not the process. One short sentence such as `The jacket is bright green.` or `The scene is a candlelit stone corridor.` carries better than "keep everything else unchanged", which pulls the edit back toward the source.

`edit_strength`: below about 0.85 the edit fades toward the source. Keep 1.3 to 1.4 for object removal, wardrobe changes and restyles, because 1.0 is not enough for a high-contrast object such as a mask.

More frames, not more words: if the edit drops out when the shot moves closer or the target turns, pin another still at that moment, one still per frame with the same edit in each, instead of rewriting the prompt.

</details>
