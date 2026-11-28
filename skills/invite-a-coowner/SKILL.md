---
name: invite-a-coowner
description: |
  Invites a colleague to co-own a CrowdHum session so they can help run or edit
  it. Use when the user says "add a co-host", "let <name> help run this", "share
  this poll with my teammate", "make <email> a co-owner", or wants someone else
  to be able to present/manage a session. Handles the invite via the CrowdHum
  MCP and explains the requirements.
license: MIT
metadata:
  author: CrowdHum
  version: "0.1"
---

# Invite a Co-owner

## What this skill does

Adds another person as a **co-owner** of one of the user's CrowdHum sessions, so
they can help present, edit, or manage it. Uses the `invite_co_owner` MCP tool.

## The tools you'll use

- `invite_co_owner` — invites a person to co-own a session.
- `list_my_sessions` / `get_session` — to find the session if the user didn't say
  which one.

## Requirements (state these up front if relevant)

- **Only the owner can invite co-owners.** A co-owner cannot invite further
  co-owners. If the user isn't the owner of the session, the invite will be
  refused — tell them the owner has to do it.
- **The invitee must have a CrowdHum Pro account.** Co-ownership is a Pro
  capability for the invited person too. If the invite fails, explain that the
  invitee may need a CrowdHum Pro account first (crowdhum.com).

## Workflow

1. **Identify the session.** Use the room code or title if given; otherwise
   `list_my_sessions` and confirm which one.
2. **Get the invitee.** You need the invitee's **email address**. Ask if it is
   missing; never guess one.
3. **Confirm intent.** Co-owners can edit and run the session, so confirm the
   person and the session before inviting.
4. **Invite** with `invite_co_owner`. Report success. If it is refused, the likely causes
   are: you are not the session owner, or there is no CrowdHum Pro account for that email
   (CrowdHum gives one combined message and does not say which). Inviting someone who is
   already a co-owner succeeds with no second email.
5. **Tell them what the co-owner can now do** — help present, edit polls, and see
   results for that session.

## Guardrails

- **Never invent an email address** — ask for the exact invitee.
- **Surface the requirements honestly** on failure (owner-only, invitee needs Pro)
  rather than retrying blindly.
- **Confirm before inviting** — this grants edit/run access to a real session.
- **CrowdHum Pro required** for both the owner (the caller) and the invitee.

## Related skills

- `run-a-live-poll` / `design-a-poll` — creating and running the session.
- `find-or-reuse-a-poll` — locating the session to share.
