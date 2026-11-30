---
name: icebreaker-ideas
description: |
  Suggests a great icebreaker or opener for a meeting and can spin it up as a
  CrowdHum poll. Use when the user asks for "an icebreaker", "a warm-up question",
  "an opener for my <meeting type>", "something to break the ice", "a fun poll to
  start", or wants to energize a room at the start of a standup, retro, kickoff,
  all-hands, workshop, training, or offsite. Pulls from a curated prompt library
  and recommends the right visualization.
license: MIT
metadata:
  author: CrowdHum
  version: "0.1"
---

# Icebreaker Ideas

## What this skill does

Recommends a proven icebreaker matched to the meeting type and audience, and (on
the user's OK) creates it as a CrowdHum poll to run. Draws from a curated library
of prompts so suggestions are consistently good, not generic.

## The tools you'll use

- `create_poll` — to spin the chosen icebreaker into a live poll.
- `add_poll_to_session` — if adding it to the front of an existing session.

## Workflow

1. **Identify the meeting type and size.** Standup, retro, kickoff, all-hands,
   training, workshop, offsite, external/mixed. If unknown, ask one quick
   question or default to a safe all-purpose opener.

2. **Pick from the library.** See `references/icebreaker-library.md` for curated
   prompts grouped by meeting type, each with a recommended visualization. Offer
   **one strong suggestion** (plus a lighter and a more substantive alternative
   if useful) rather than a long list.

3. **Recommend the visualization.** Most icebreakers are open `word-cloud`
   prompts (one word / short phrase). Some work as `rising-bubbles` (pick one of
   a few fun options) or `ranking`. Keep it a 2-tap experience for the room.

4. **On confirmation, create it** with `create_poll` (or `add_poll_to_session`
   to prepend it to an event). Hand off to `run-a-live-poll` for the room links and
   running it.

## Guidelines

- **Read the room.** Keep it inclusive and low-risk for work settings — nothing
  that puts people on the spot or assumes personal details. Prefer prompts anyone
  can answer in one word.
- **Shorter is better.** Icebreakers should take seconds, not minutes.
- **Match energy to the meeting** — playful for a kickoff/offsite, reflective for
  a retro, focused for a training.
- **The presenter controls the reveal** and triggers it when ready.

## Additional resources

- **`references/icebreaker-library.md`** — the full curated prompt library,
  grouped by meeting type, with the recommended visualization for each.

## Related skills

- `polls-from-calendar` — proposes icebreakers across your upcoming meetings.
- `design-a-poll` — the visualization mechanics.
- `run-a-live-poll` — running the icebreaker.
