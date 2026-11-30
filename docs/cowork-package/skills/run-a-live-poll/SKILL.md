---
name: run-a-live-poll
description: |
  End-to-end workflow for running a live CrowdHum audience poll from start to finish.
  Use when the user asks to "run a poll", "start a live poll", "poll the room",
  "get audience feedback", "set up a poll for my talk/meeting", "spin up a word
  cloud", or wants a QR code the audience can scan to vote. Guides creating the
  poll, sharing the room links, controlling the reveal, and reading results.
license: MIT
metadata:
  author: CrowdHum
  version: "0.1"
---

# Run a Live CrowdHum Poll

## What this skill does

Takes the user from "I want to poll my audience" to a running poll with
shareable room links, live votes, and results, using the CrowdHum MCP tools. CrowdHum
shows each vote as a glowing animated sphere on the presenter's screen; the
audience just scans a QR and taps a choice on their phone. No app, no login for
voters.

## The tools you'll use

- `create_poll` — creates a poll (and a fresh session + room code) in one call.
- `get_room_links` — returns the voter URL and the presenter URL for a room. The voter URL is what the QR encodes; the QR image itself is drawn on the presenter screen, not returned.
- `get_poll_results` — returns current tallies for a poll.
- `list_visualizations` — lists the visualization modes if the user is unsure which to pick.

## Workflow

1. **Clarify the question and format (briefly).** You need a `title` (the
   question) and a visualization `mode`. If the user hasn't said, infer a sensible
   mode from intent (see the design-a-poll skill for the full guide):
   - Open-ended "one word" / sentiment / themes → `word-cloud`
   - A fixed set of choices to compare → `rising-bubbles` or `column-drift`
   - Where the room sits on two dimensions → `grid-2x2` (needs `axisLabels`)
   - Rank options → `ranking`
   - Collect and surface questions → `qa`
   Don't over-interrogate. One good default beats three clarifying questions.

2. **Create the poll** with `create_poll`. Provide `title`, `visualization.mode`,
   and `choices[]` (for choice-based modes; word-cloud, grid-2x2 and qa need no choices; grid-2x2 takes `axisLabels` instead). This
   returns a **room code**, the voter link, and the presenter link.

3. **Share the join link.** Call `get_room_links` (or use what `create_poll`
   returned) and give the user:
   - the **voter URL** (hum.vote/r/CODE), which the QR on the presenter screen encodes, and
   - the **presenter URL** (crowdhum.com/p/CODE) to open on the projector.
   Tell them to open the presenter link on the screen the room can see.

4. **Let votes come in.** The presenter page animates each vote live. You can call
   `get_poll_results` to report the running count if the user asks.

5. **The reveal is the presenter's moment, never automatic.** CrowdHum
   deliberately hides the tallied breakdown until the presenter triggers it, for
   dramatic timing. There is no reveal argument on the tools. Do **not** tell the
   user the poll auto-reveals; prompt them to hit the reveal button on the
   presenter screen when they are ready.

6. **Report results** with `get_poll_results` when they ask, or after the reveal.

## Guardrails

- **Voter path is zero-friction.** Never suggest anything that adds an app
  install, login, or more than "scan QR, tap, done" for the audience.
- **Presenter controls the reveal.** Default to manual reveal; never imply the
  result pops up on its own.
- **CrowdHum Pro required.** The MCP server is Pro-gated; if a call returns an
  auth/entitlement error, tell the user they need a CrowdHum Pro account
  (crowdhum.com) and that the plugin authenticates via OAuth on first use.

## Output format

After creating a poll, give the user a compact block they can act on:

- **Question:** <title>  ·  **Type:** <mode>
- **Audience scans:** <voter URL>  (the QR code appears on the presenter screen)
- **You open on screen:** <presenter URL>
- **Reveal:** manual — hit the reveal button when ready.

## Related skills

- `design-a-poll` — choosing the right visualization and crafting choices/axes.
- `session-recap` — pulling results and the AI recap after the event.
