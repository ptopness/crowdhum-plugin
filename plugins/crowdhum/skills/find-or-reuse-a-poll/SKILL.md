---
name: find-or-reuse-a-poll
description: |
  Finds one of the user's existing CrowdHum polls or sessions and helps reuse it.
  Use when the user asks "what's my room code for <X>", "find my poll about <Y>",
  "re-run last week's poll", "reuse the icebreaker from Monday's standup", "open
  my <event> session again", or wants to look up, resume, or clone a poll they
  already made. Locates it, returns the links, and can recreate a fresh copy.
license: MIT
metadata:
  author: CrowdHum
  version: "0.1"
---

# Find or Reuse a Poll

## What this skill does

Looks up the user's existing polls and sessions, returns the join/presenter links
so they can resume the same room, or clones a past poll's setup into a fresh one
to run again with a new audience.

## The tools you'll use

- `list_my_sessions` — the user's sessions (by title/recency).
- `list_my_polls` — the user's polls.
- `get_session` — a session's polls and details.
- `get_room_links` — the voter URL (what the QR encodes) and the presenter URL for a room.
- `create_poll` / `add_poll_to_session` — to clone a poll's config into a new run.

## Workflow

1. **Understand what they want to find.** A specific title/topic ("the AI
   readiness poll"), a time ("last week's standup"), or an event ("EPPC session").

2. **Search.** Use `list_my_sessions` / `list_my_polls` and match on title and
   recency. If several match, show a short numbered list (title + when + room
   code) and let them pick. Don't assume when it's ambiguous.

3. **Then do one of two things:**
   - **Reuse the same room** (resume where it lives): call `get_room_links` and
     return the voter URL and the presenter URL. Good for continuing an
     existing event.
   - **Clone for a new audience** (fresh results): `get_session` lists each
     poll's title, mode and vote count but not its choices. For a choice poll, read the
     option labels from `get_poll_results` (pass the 1-based `poll` number from
     `get_session`), confirm them with the user, then recreate it with `create_poll` (or
     `add_poll_to_session` into a session), keeping the question, mode and confirmed
     choices. For `grid-2x2`, also confirm the four axis labels. This
     gives a **new room code** and a clean vote count. Prefer this when the user
     wants to run it again with a different group and not mix results.
   Ask which they want if it is unclear ("same room, or a fresh copy?").

4. **Return the actionable links** (room code, voter link, presenter link) and hand off
   to `run-a-live-poll` to run it.

## Guardrails

- **Don't fabricate a poll or room code** — only return what the list/lookup
  tools actually found. If nothing matches, say so and offer to create a new one.
- **Reuse vs clone matters for the data:** reusing the same room keeps the old
  votes; cloning starts fresh. Make the choice explicit so results don't get
  unintentionally mixed.
- **Disambiguate** when multiple polls match rather than guessing.
- **CrowdHum Pro required** (the MCP server is Pro-gated).

## Related skills

- `run-a-live-poll` — running the located/cloned poll.
- `design-a-poll` — tweaking the copy before re-running.
- `session-recap` — pulling the results from a past session instead of re-running.
