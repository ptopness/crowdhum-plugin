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

Helps the user choose the right CrowdHum visualization (six modes) and author a poll that
reads well on a projector and gets clean audience input. Then creates it with
`create_poll` (new session) or `add_poll_to_session` (into an existing event).

## Visualization modes (pick by intent)

`list_visualizations` returns the live catalog (best use, ideal choice count, example
questions, anti-patterns). This is the decision guide:

| Mode | Use it for | Choices? |
|---|---|---|
| `word-cloud` | Open-ended one-word / short answers, sentiment, themes ("one word for this team") | No, the audience types |
| `rising-bubbles` | A handful of fixed options where you want a light, playful tally | Yes, 2 to 6 |
| `column-drift` | One clear question with a few fixed options; the flagship reveal where votes drift into columns | Yes, 2 to 6 (optional `categories` group them) |
| `grid-2x2` | Self-positioning on two dimensions at once; each voter plots themselves as a point | No, needs `axisLabels` |
| `ranking` | Asking the room to rank or prioritize options | Yes, 3 to 6 |
| `qa` | Collecting and surfacing audience questions to answer live | No, the audience types |

Rules of thumb:
- "In one word..." / feelings / open text: **word-cloud**.
- 2 to 6 concrete options to compare: **rising-bubbles** (simple) or **column-drift** (dramatic reveal).
- "Where does the room sit on X and Y?": **grid-2x2**.
- "What should we tackle first?": **ranking**.
- "Ask me anything" / gather questions: **qa**.

## Authoring good choices

- Keep labels **short** (1 to 4 words); they render on a projector.
- Make options **mutually distinct**; overlap splits the vote.
- 2 to 6 choices is the sweet spot for bubble and column modes. More than about 6 gets noisy.
- For `word-cloud`, `grid-2x2` and `qa`, do not supply choices.

## Arguments that differ by mode

`title`, `choices`, `axisLabels`, `categories` and `qaSettings` are top-level arguments.
`visualization` holds only `mode` (and optional `settings`).

- **grid-2x2** needs `axisLabels`, the four edge labels:
  `{ "xPos": "AI-fluent", "xNeg": "New to AI", "yPos": "AI-ready", "yNeg": "Not yet ready" }`
  Use it when the story is where the room clusters, not option counts.
- **column-drift** may take `categories`: `[{ "id": 0, "label": "Empower People" }]`, with each choice
  pointing at a category through `category`.
- **qa** may take `qaSettings`: `{ "moderation": "auto" | "pending", "upvoting": "on" | "off" }`
  (defaults: auto moderation, upvoting on).

There is no reveal argument. The presenter triggers the reveal on the presenter screen, so
never say a poll reveals itself.

## Workflow

1. Establish the **goal** (compare options? gather open input? rank? plot on two axes? Q&A?).
2. Pick the **mode** from the table (offer one recommendation, not a menu).
3. Draft the **title** (the question) and, for choice modes, 2 to 6 **choices**.
   Offer to tighten wording.
4. Create it:
   - New standalone poll/event: `create_poll`.
   - Into an existing session the user already has: `add_poll_to_session`
     (find the session with `list_my_sessions` if needed).
5. Hand off to the **run-a-live-poll** skill for sharing the room link and running it.

## Examples

```json
{ "title": "How are you feeling about our AI roadmap?", "visualization": { "mode": "word-cloud" } }
```

```json
{
  "title": "Where should we invest next?",
  "visualization": { "mode": "column-drift" },
  "choices": [ {"id":1,"label":"Onboarding"}, {"id":2,"label":"Mobile"}, {"id":3,"label":"Reporting"} ]
}
```

```json
{
  "title": "Where do you sit on AI?",
  "visualization": { "mode": "grid-2x2" },
  "axisLabels": { "xPos": "AI-fluent", "xNeg": "New to AI", "yPos": "AI-ready", "yNeg": "Not yet ready" }
}
```

## Guardrails

- One strong recommendation beats a wall of options; the user came for a decision.
- The reveal is the presenter's dramatic moment; never imply results appear on their own.
- CrowdHum Pro account required (the MCP server is Pro-gated).

## Related skills

- `run-a-live-poll` — sharing the room links, running the poll, reading results.
- `session-recap` — the post-event AI recap.
