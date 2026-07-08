---
name: design-a-poll
description: |
  Helps design a good CrowdHum poll: picking the right visualization mode,
  writing clear choices, and configuring reveal/upvoting. Use when the user asks
  "what kind of poll should I use", "which visualization", "help me word this
  poll", "set up a word cloud / ranking / Q&A", "add a poll to my session", or
  wants poll ideas for a talk, workshop, all-hands, or class.
license: MIT
metadata:
  author: CrowdHum
  version: "0.1"
---

# Design a CrowdHum Poll

## What this skill does

Helps the user choose the right CrowdHum visualization and author a poll that
reads well on a projector and gets clean audience input. Then creates it with
`create_poll` (new session) or `add_poll_to_session` (into an existing event).

## Visualization modes (pick by intent)

Use `list_visualizations` to fetch the live catalog, but here is the decision guide:

| Mode | Use it for | Choices? |
|---|---|---|
| `word-cloud` | Open-ended one-word / short answers, sentiment, themes ("one word for this team") | No — free text |
| `rising-bubbles` | A handful of fixed options where you want a light, playful tally | Yes |
| `column-drift` | Fixed options you want sorted into a 2-axis pattern (the flagship physics viz) | Yes + axes |
| `ranking` | Asking the room to rank/prioritize options | Yes |
| `qa` | Collecting and surfacing audience questions to answer live | No |

Default rules of thumb:
- "In one word…" / feelings / open text → **word-cloud**.
- 2–6 concrete options to compare → **rising-bubbles** (simple) or **column-drift**
  (when you want the dramatic pattern reveal).
- "What should we tackle first?" → **ranking**.
- "Ask me anything" / gather questions → **qa**.

## Authoring good choices

- Keep labels **short** (1–4 words) — they render on a projector.
- Make options **mutually distinct**; avoid overlap that splits the vote.
- 2–6 choices is the sweet spot for bubble/column modes. More than ~8 gets noisy.
- For `word-cloud` and `qa`, don't supply choices — the audience types.

## column-drift pattern axes (optional but powerful)

`column-drift` can arrange dots along two labeled axes. Supply a `pattern` with
opposing labels, e.g.:

```json
{ "xPos": "AI-fluent", "xNeg": "New to AI", "yPos": "AI-ready", "yNeg": "Not yet ready" }
```

Use this when the interesting story is *where the room clusters*, not just counts.

## Reveal and upvoting settings

- **Reveal:** `pending` (manual — the presenter reveals; this is the CrowdHum
  default and the recommended one), `on` (show results immediately), or `auto`.
  Prefer **manual** unless the user explicitly wants instant results.
- **Upvoting** (`on`/`off`): for `qa`, upvoting lets the room surface the best
  questions. Default `on` for Q&A, off otherwise.

## Workflow

1. Establish the **goal** (compare options? gather open input? rank? Q&A?).
2. Pick the **mode** from the table (offer one recommendation, not a menu).
3. Draft the **title** (the question) and, for choice modes, 2–6 **choices**.
   Offer to tighten wording.
4. Create it:
   - New standalone poll/event → `create_poll`.
   - Into an existing session the user already has → `add_poll_to_session`
     (find the session with `list_my_sessions` if needed).
5. Hand off to the **run-a-live-poll** skill for sharing the QR and running it.

## Example

```json
{
  "title": "How are you feeling about our AI roadmap?",
  "visualization": { "mode": "word-cloud" },
  "revealMode": "pending"
}
```

```json
{
  "title": "Where should we invest next?",
  "visualization": { "mode": "column-drift",
    "pattern": { "xPos": "High impact", "xNeg": "Low impact", "yPos": "Quick", "yNeg": "Slow" } },
  "choices": [ {"id":1,"label":"Onboarding"}, {"id":2,"label":"Mobile"}, {"id":3,"label":"Reporting"} ],
  "revealMode": "pending"
}
```

## Guardrails

- One strong recommendation beats a wall of options — the user came for a decision.
- Default reveal to **manual**; the reveal is the presenter's dramatic moment.
- CrowdHum Pro account required (the MCP server is Pro-gated).

## Related skills

- `run-a-live-poll` — sharing the QR, running the poll, reading results.
- `session-recap` — the post-event AI recap.
