# The design agent contract

The content runs and the design agent share the Content Calendar and never write each other's rows. This file is the whole contract. Company-specific values (brand assets, design system, Drive folders) live in `config/company.yaml` under `design_agent`, never here.

## 1. The shape of it

The design agent **does not self-trigger and does not run on a timer.** It acts when it receives a run instruction. A cycle is:

```
weekly-plan briefs rows  →  design-run posts a RUN instruction  →  agent builds the batch
  →  agent reports  →  human approves  →  agent exports + writes a manifest
  →  design-run reconciles the manifest back into the calendar
```

Nothing about this is unattended. Something must send the instruction, and a human approves before publish.

## 2. What the agent can and cannot produce

| Output | Can it? | Notes |
| --- | --- | --- |
| Static social image, any size | Yes | PNG at exact declared dimensions, 1× or 2×. The primary output. |
| Multi-slide carousel | Yes | One PNG per slide, sequentially numbered. Max 10 slides. |
| Story / vertical | Yes | 1080×1920 etc. |
| Quote, stat, announcement cards | Yes | Template-driven. |
| Text on photo | Conditional | Needs a **real photograph** supplied via `asset_refs`. The agent cannot generate images. |
| Animated post | Partial | Authored as HTML with a real timeline. The MP4/WebM render is a human-triggered export. Treat animated rows as *authored, awaiting export*. |
| PDF, PPTX | Yes | Export is print-based; a human confirms the save dialog. |
| Figma file or push | **No** | No write access to Figma. |
| Video with audio, voiceover, music | **No** | No audio capability of any kind. |
| Photoreal or AI-generated imagery | **No** | Hand-drawn SVG is not an acceptable substitute — the agent requests a real asset instead. |
| Stock photo sourcing | **No** | The orchestrator supplies asset paths. |
| npm / Remotion / build pipelines | **No** | Browser-only, no build step. |

### Three rules the agent will not break

- **It will not invent a number.** Every metric, client result or statistic must come from the row. A row missing a metric it needs comes back `blocked`, not guessed.
- **It will not rewrite supplied copy.** Copy in the calendar is verbatim. Only formatting and emphasis belong to the agent. If the copy is wrong, fix the calendar.
- **It will not go outside the brand.** No font, colour or logo treatment beyond the configured brand assets and design system.

## 3. Rows the agent never attempts

Filter these out before the run so they never reach the agent's list. If one slips through it comes back `skipped`.

- `content_type` = `video` — anything filmed, edited or audio-bearing.
- `content_type` = `text_only` — no asset needed.
- Any row needing generated imagery, a human face, voiceover or music.

## 4. Batch size, and why it matters

**One week, up to 12 static assets per run.** A 4-slide carousel counts as 4. Larger batches degrade in quality and cost more. Two runs a week beats one run of thirty.

**Upload ceiling:** binary upload to Drive goes one file at a time and is slow at volume. Under ~15 files per run is fine. Above that the durable pattern is: the agent writes to `exports/<run-id>/` and a Drive sync moves the folder. Do not push a 40-file batch through the agent.

## 5. The run instruction

What `design-run` posts to start a batch. Everything is required except `NOTES`.

```
RUN <run-id>
CALENDAR_SOURCE: notion://<database-id>
ASSET_INPUT:     gdrive://<folder-id>
PUBLISH_TARGET:  gdrive://<folder-id>
SCOPE:           publish_date between <start> and <end>
STATUS_FILTER:   approved, ready_for_design, revise
MAX_ITEMS:       12
NOTES:           <optional>
```

Run ids are ISO weeks — `2026-W34`. All three locations come from `design_agent` in config. The agent will not guess them.

The agent replies with: rows accepted, rows skipped and why, rows blocked and what is missing, then the built designs for review.

**For a revision:** set the row's status to `revise` and put the change in `notes_to_designer`. The agent revises only the named rows and leaves the rest of the batch alone.

## 6. Status vocabulary

The design agent's vocabulary, which the calendar uses verbatim so nothing needs translating:

| Status | Set by | Means |
| --- | --- | --- |
| `not_needed` | content run | Text-only piece, no asset. |
| `ready_for_design` | content run | Briefed and buildable. This is what the agent picks up. |
| `in_design` | design agent | Picked up. |
| `needs_review` | design agent | Built, awaiting human approval. |
| `revise` | human / content run | Change requested; see `notes_to_designer`. |
| `exported` | design agent | Files written, `asset_path` set, manifest entry present. |
| `blocked` | design agent | Could not build. `reason` says why — almost always a missing metric or asset. |
| `verified` | content run | A run resolved `asset_path` against Drive and the file exists. |

**Only write your own steps.** If the design agent sets `verified`, verification becomes a claim by the party with an interest in the claim. The content run resolves the file and only then says it exists.

## 7. What the calendar must carry

Required on every row the agent reads:

| Column | Notes |
| --- | --- |
| `row_id` | Stable, unique. Used in the manifest and every filename reported back. |
| `publish_date` | Selects the batch and appears in the filename. |
| `platform` | One platform per row. Cross-posting means duplicate rows. |
| `content_type` | `static` \| `carousel` \| `story` \| `quote_card` \| `stat_card` \| `animated` \| `video` \| `text_only` |
| `headline` | Verbatim. Under ~140 characters or it will not sit well at poster size. |
| `status` | Per the table above. |

Conditionally required — **a missing one blocks the row**:

| Column | Required when |
| --- | --- |
| `body` | `stat_card`, `story`, or the headline needs support |
| `slides` | `carousel` — ordered slide texts, max 10 |
| `metric_value` / `metric_label` | `stat_card`. e.g. `60%` / `faster onboarding`. Never inferred. |
| `asset_refs` | The design needs a photograph. Paths inside `ASSET_INPUT`. |
| `duration_seconds` | `animated`. 5–30. |

Optional but useful: `kicker`, `template`, `ground` (`dark`/`light`/`accent`), `cta`, `filename_override`, `notes_to_designer`. Written back by the agent: `asset_path`.

## 8. Sizes and filenames

PNG, sRGB, 1× unless asked for `@2x`. PDF only when the row asks for a document.

| platform | content_type | px |
| --- | --- | --- |
| linkedin | static | 1200×627 |
| linkedin | carousel slide | 1080×1080 |
| instagram | static / carousel | 1080×1080 (1080×1350 portrait on request) |
| instagram | story | 1080×1920 |
| x | static | 1600×900 |
| facebook | static | 1200×630 |
| tiktok | story / cover | 1080×1920 |
| youtube | thumbnail | 1280×720 |

```
<company>_<publish_date>_<platform>_<content_type>_<slug>[_NN]_<WxH>.png
```

`publish_date` as `YYYY-MM-DD`; `slug` lowercase-hyphenated, 2–4 words from the headline; `_NN` zero-padded slide index for carousels, from `01`. `filename_override` wins when present.

## 9. The manifest

The handoff. Written to `exports/<run-id>/manifest.json`, and it is what `design-run` reads to reconcile.

```json
{
  "run_id": "2026-W34",
  "generated": "2026-08-17T00:00:00Z",
  "publish_target": "gdrive://<folder-id>",
  "items": [
    { "row_id": "CAL-0142", "platform": "instagram", "content_type": "carousel",
      "files": ["acme_2026-08-18_instagram_carousel_mvp-hypothesis_01_1080x1080.png",
                "acme_2026-08-18_instagram_carousel_mvp-hypothesis_02_1080x1080.png"],
      "status": "exported" },
    { "row_id": "CAL-0143", "platform": "linkedin", "content_type": "static",
      "files": [], "status": "blocked", "reason": "metric not supplied in row" }
  ]
}
```

Every item ends in exactly one of `exported`, `blocked` (with `reason`), or `skipped`.

## 10. What the orchestrator must not expect

- No unattended run. Something sends the instruction; a human approves before publish.
- No MP4, no audio, no generated imagery, no Figma write, no npm.
- No invented data. A missing metric blocks a row rather than producing a plausible number.
- No copy rewriting.

Every one of these is a reason a row comes back `blocked` rather than wrong. That is the design working, not failing.
