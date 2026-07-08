# CrowdHum plugin

Run live audience polls from your AI assistant. This is a portable
[Agent Skills](https://code.claude.com/docs/en/skills) + MCP plugin backed by the
CrowdHum MCP server (`https://mcp.crowdhum.com`). It works in Claude, and the same
package converts to a **Microsoft 365 Copilot / Cowork** plugin.

> Requires a **CrowdHum Pro** account. The MCP server is Pro-gated and
> authenticates via OAuth on first use — no secrets live in this plugin.

## What's inside

```
crowdhum-plugin/
├── .claude-plugin/
│   ├── plugin.json          # plugin metadata
│   └── marketplace.json     # makes this repo an installable marketplace
├── .mcp.json                # points at https://mcp.crowdhum.com (OAuth auto-negotiated)
├── color.png                # 192×192 icon
├── outline.png              # 32×32 icon
└── skills/
    ├── run-a-live-poll/     # end-to-end: create → share QR → run → results
    ├── design-a-poll/       # pick the visualization + write good choices
    ├── icebreaker-ideas/    # curated opener library, matched to the meeting
    ├── polls-from-content/  # read a deck/PDF/agenda → suggested polls
    ├── polls-from-calendar/ # read upcoming meetings → polls / icebreakers
    ├── adaptive-next-poll/  # read live results → the smart follow-up poll
    ├── session-recap/       # post-event synthesis + shareable recap
    ├── find-or-reuse-a-poll/# look up / resume / clone an existing poll
    └── invite-a-coowner/    # add a co-host to a session
```

Several skills **compose with the host agent's own tools** (reading a PowerPoint,
your calendar, drafting an email). They describe the *capability* needed, not a
specific tool, so they stay portable across hosts and degrade gracefully (they
ask for pasted content when a capability isn't available).

## Install (Claude)

```
/plugin marketplace add topness-msft/crowdhum-plugin
/plugin install crowdhum@crowdhum-plugin
```

Then just ask, e.g. "run a word cloud for my standup", "read this deck and
suggest 3 polls", or "given these results, what should I poll next?"

## Use in Microsoft 365 Copilot / Cowork

The same package converts to an M365 app package. Either run the Microsoft
conversion script (`Convert-ClaudePluginToMOS3.ps1`, https://aka.ms/copilot-cowork-plugin-conversion-script),
which reads `.mcp.json` + `skills/` and generates a `manifest.json`, or author a
manifest directly with an `agentConnectors[]` entry pointing at
`https://mcp.crowdhum.com`. Package with the M365 Agents Toolkit (`atk package`)
and sideload/upload. Because the MCP server exposes OAuth discovery metadata
(`.well-known/oauth-protected-resource`), Cowork can auto-register the OAuth
client — you can omit the `authorization` block.

## The CrowdHum MCP tools these skills use

`create_poll`, `add_poll_to_session`, `get_room_links`, `get_poll_results`,
`get_session`, `get_session_recap`, `list_my_sessions`, `list_my_polls`,
`list_visualizations`, `invite_co_owner`.

Visualization modes: `word-cloud`, `column-drift`, `rising-bubbles`, `ranking`, `qa`.

## License

MIT.
