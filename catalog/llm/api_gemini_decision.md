# Gemini Decision 2: Gate, Score, Classify, Pick

[← LLM](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_gemini_decision)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_decision-1.webp" width="360" alt="Gemini Decision 2: Gate, Score, Classify, Pick api_gemini_decision-1.webp">

> Gemini Decision 2 evaluates text, images, audio and video. Scores, labels and yes/no decisions can route assets through review or rank batches of candidates.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_decision.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_gemini_decision.json)

## Details

| | |
|---|---|
| Name | `api_gemini_decision` |
| Category | Foundation › LLM |
| Output | llm |
| Models | Gemini Decision 2, Google |
| Tags | API, Image, LLM |
| Type | API |
| Date | 2026-11-25 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.3 |
| Usage | 0 |
| Nodes | 29 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #2 | image | cyclist_in_rain_night_street.png |
| input | `LoadImage` #8 | image | ramen_bowl_top_view.png |
| input | `LoadImage` #9 | image | girl_red_umbrella_station.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadImage` | 6 |  |
| `PreviewAny` | 6 |  |
| `MarkdownNote` | 5 |  |
| `GeminiDecisionScore` | 2 |  |
| `PreviewImage` | 2 |  |
| `BatchImagesNode` | 1 |  |
| `ComfyMathExpression` | 1 |  |
| `ComfySwitchNode` | 1 |  |
| `GeminiDecisionChoice` | 1 |  |
| `GeminiDecisionPickImage` | 1 |  |
| `GeminiDecisionYesNo` | 1 |  |
| `ImageFromBatch` | 1 |  |
| `PrimitiveStringMultiline` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Gemini Decision 2 — four decisions in one graph

The Gemini decision nodes answer a question about text, images, audio or video and hand the answer back as a value
the graph can branch on. Each branch can run independently.

**Input assets (demo):**
- [cyclist_in_rain_night_street.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/cyclist_in_rain_night_street.png)
- [ramen_bowl_top_view.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/ramen_bowl_top_view.png)
- [girl_red_umbrella_station.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/girl_red_umbrella_station.png)

- **Case 1 · one image, one verdict** — a yes/no question plus the probability behind it.
- **Case 2 · two candidates, one winner** — score both, compare the numbers with a math rule, let a switch pass the winner downstream.
- **Case 3 · your own options** — classify into a list you write, one option per line.
- **Case 4 · pick from a batch** — pick the image that matches the prompt, then keep it with `index`.

All four cases run in one queue. These are API (partner) nodes: sign in with a Comfy account, or set an API key
(Settings → API Keys → My API Key).

## What the nodes return

| Node | Outputs |
| --- | --- |
| **Gemini Decision (Yes/No)** | `result` (BOOLEAN), `answer` ("yes"/"no"), `probability` (0–1) — flips at the threshold widget, 0.01–0.99 |
| **Gemini Decision (Choice)** | `choice` (STRING), `option_index` (INT, from 0), `confidence` (0–1) |
| **Gemini Decision (Pick Image)** | `index` (INT, from 0), `confidence` (0–1) |
| **Gemini Decision (Score)** | `result` (BOOLEAN), `score` (1–10) — true when score ≥ threshold, 1–10 |

Connect text (`text`), up to **16 images** (`image_1…image_16`), one or more audio clips (`audio_1…`) and one
video (`video_1`). Refer to each input by its socket name.

Use `result` with **If/Else Switch** or route by the zero-based `index` or `option_index`.

</details>

<details><summary>MarkdownNote</summary>

### Case 1 (Yes or no)

`probability` gives the confidence in a positive answer. The threshold defaults to 0.5. Connect the Boolean `result` to a switch to route subsequent steps.

</details>

<details><summary>MarkdownNote</summary>

### Case 2 (Compare scores)

Each image receives a score from 1 to 10. **Math Expression** compares the scores using `a > b`. **If/Else Switch** routes the selected image to the preview. Use `a - b > 1` to require a margin greater than one point.

</details>

<details><summary>MarkdownNote</summary>

### Case 3 (Classify by option)

Enter 2 to 255 choices, one per line, up to 128 characters each. Blank lines are skipped. `choice` returns the selected text and `option_index` gives its position, starting at 0.

</details>

<details><summary>MarkdownNote</summary>

### Case 4 (Select an image)

**Pick Image** accepts a batch of 2 to 64 images. The output `index` starts at 0. Connect it to **Get Image from Batch** with the same batch and a length of 1 to extract the selected image.

</details>
