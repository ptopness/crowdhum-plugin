# CrowdHum — Copilot Cowork package

A Microsoft 365 app package (Copilot Cowork plugin) generated from the same
skills + MCP connector as the Claude plugin in `../plugins/crowdhum`. Build it whenever
the skills change so the two hosts stay in sync.

## Contents

```
cowork-package/
├── manifest.json     # M365 Unified App Manifest v1.28 (9 agentSkills + 1 agentConnector)
├── color.png         # 192×192 icon
├── outline.png       # 32×32 icon  (REPLACE with a true monochrome outline before store submission)
├── skills/           # copied from ../plugins/crowdhum/skills — the 9 SKILL.md workflows
└── crowdhum-cowork.zip  # the packaged, sideloadable app
```

## Auth: OAuth 2.0 (OAuthPluginVault) — REQUIRED, not DCR

**The Cowork quickstart's "omit auth and DCR auto-registers" guidance does NOT
work for MCP plugins.** Per the authoritative auth doc
(learn.microsoft.com/microsoft-365/copilot/extensibility/plugin-authentication),
MCP plugins support only OAuth 2.0 (auth-code), Entra SSO, or None. Omitting the
`authorization` block = **anonymous (None)** → Cowork never prompts sign-in →
the connection sits "not active" and every call 401s. (Observed 2026-07-08.)

So the manifest MUST carry an `authorization` block with a `referenceId` from a
registered OAuth client:

```json
"authorization": { "type": "OAuthPluginVault", "referenceId": "<registration id>" }
```

`manifest.json` currently has a PLACEHOLDER referenceId
(`REPLACE_WITH_TEAMS_OAUTH_CLIENT_REGISTRATION_ID`). The shipped zip is NOT
rebuilt with it — do the two registrations below, drop the real ID in, then
repackage.

### Step 1 — Stytch (prod tenant): register a static OAuth client

Prod AS: `https://excessive-bayberry-7488.customers.stytch.com`. In the Stytch
dashboard, create/confirm an OAuth (Connected App) client and:
- add redirect URI `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`
- copy the **client_id** + **client_secret**

### Step 2 — Teams Developer Portal → OAuth client registration

dev.teams.microsoft.com/tools → **OAuth client registration** → Register client:

| Field | Value |
|---|---|
| Base URL | `https://mcp.crowdhum.com` |
| Restrict usage by org | **Any Microsoft 365 organization** (cross-tenant, for speakers/customers) |
| Restrict usage by app | Any Teams app (dev), later bind to app id `f84e489b-3725-565d-b488-4669c0b11b3d` |
| Client ID / secret | from Stytch (step 1) |
| Authorization endpoint | `https://crowdhum.com/mcp/authorize` |
| Token endpoint | `https://excessive-bayberry-7488.customers.stytch.com/v1/oauth2/token` |
| Refresh endpoint | `https://excessive-bayberry-7488.customers.stytch.com/v1/oauth2/token` |
| Scope | `polls:read polls:write offline_access` |
| Enable PKCE | **Yes** (Stytch is S256) |

Save → copy the generated **OAuth client registration ID**.

### Step 3 — wire it + repackage

Put the registration ID in `manifest.json` `authorization.referenceId`, then
repackage (see Rebuild below) and re-upload. First tool call now shows a
CrowdHum sign-in card; after consent the token lands in the Microsoft Enterprise
Token Store, per-user + Pro-gated.

### Server-side check

The MCP verifier expects `aud` = the Stytch project id and a `firebase_uid`
claim. The token Cowork obtains comes from the same Stytch AS the web app uses,
so no server change is expected.

## Rebuild

The skills are copied from `../plugins/crowdhum/skills`. After changing a skill or the auth
referenceId, refresh + repackage (include the tool file):

```powershell
Copy-Item ..\plugins\crowdhum\skills . -Recurse -Force
Compress-Archive -Path manifest.json, color.png, outline.png, crowdhum-tools.json, skills -DestinationPath crowdhum-cowork.zip -Force
```

Rebuild the static tool file after any server tool change:

```powershell
cd <votepulse>/mcp ; npm run build ; node scripts/dump-tools-list.mjs > <plugin>/cowork-package/crowdhum-tools.json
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
