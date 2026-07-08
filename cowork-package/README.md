# CrowdHum — Copilot Cowork package

A Microsoft 365 app package (Copilot Cowork plugin) generated from the same
skills + MCP connector as the Claude plugin one directory up. Build it whenever
the skills change so the two hosts stay in sync.

## Contents

```
cowork-package/
├── manifest.json     # M365 Unified App Manifest v1.28 (9 agentSkills + 1 agentConnector)
├── color.png         # 192×192 icon
├── outline.png       # 32×32 icon  (REPLACE with a true monochrome outline before store submission)
├── skills/           # copied from ../skills — the 9 SKILL.md workflows
└── crowdhum-cowork.zip  # the packaged, sideloadable app
```

## Auth: Dynamic Client Registration (no secret in the package)

The connector points at `https://mcp.crowdhum.com` with **no `authorization`
block**. The prod CrowdHum authorization server (Stytch,
`excessive-bayberry-7488.customers.stytch.com`) advertises a
`registration_endpoint` (RFC 8414 DCR) and PKCE S256, so Cowork auto-registers
its own OAuth client. Each user signs in once via the browser consent screen;
tokens are per-user and Pro-gated server-side. Nothing sensitive lives in the
manifest.

If DCR is ever disabled, pre-register an OAuth client with the M365 Agents
Toolkit and add `"authorization": { "type": "OAuthPluginVault", "referenceId": "<id>" }`
to the connector's `remoteMcpServer`.

## Rebuild

The skills are copied from `../skills`. After changing a skill, refresh + repackage:

```powershell
Copy-Item ..\skills . -Recurse -Force
Compress-Archive -Path manifest.json, color.png, outline.png, skills -DestinationPath crowdhum-cowork.zip -Force
```

Bump `version` in `manifest.json` on any change you distribute.

## Test (sideload)

```bash
npm install -g @microsoft/m365agentstoolkit-cli
atk auth login
atk install --file-path "cowork-package/crowdhum-cowork.zip" --scope Personal
```

Then open **Cowork > Sources & Skills > Plugins** — CrowdHum appears under
Discover. Or upload via **M365 admin center > Manage apps > Upload custom app**
to publish to your tenant.

## Notes

- `id` is a deterministic UUIDv5 of `https://mcp.crowdhum.com/cowork-plugin`
  (`f84e489b-3725-565d-b488-4669c0b11b3d`) so rebuilds keep the same app identity.
- `manifest.json`, `color.png`, `outline.png` sit at the **zip root** (required).
- Before public store submission: replace `outline.png` with a real single-color
  outline icon (the current one is a downscale of the color logo).
