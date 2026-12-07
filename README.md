<p align="center"><img src="icon.png" width="128" alt="Aedis icon"></p>

# Aedis — engineering checks for AI assistants

Aedis is a hosted [MCP](https://modelcontextprotocol.io) server. It gives AI assistants
(Claude, and other MCP clients) about 200 tools for structural and energy checks:
steel, concrete, masonry, timber, geotechnics, seismic, fire, energy and costs.

Every result comes with a full calculation trail: each step, its value and the code
clause it comes from.

This repository holds the **documentation and the issue tracker**. It holds no code.

## Results are drafts

Results are **DRAFTS**. Alter Ego Engineering takes no responsibility for them, anywhere
in the world. You must make sure every calculation is correct and follows the laws in
force. A qualified engineer checks and signs. Using Aedis means accepting the
[Terms](https://mcp.aego.ai/terms).

## Connect

Server address: **`https://mcp.aego.ai/mcp`** (streamable HTTP, sign-in with your e-mail).

| Client | How |
|---|---|
| Claude (web, desktop, mobile) | Settings → Connectors → Add custom connector → paste the address → sign in |
| Claude Code | `claude mcp add --transport http aedis https://mcp.aego.ai/mcp` |
| Other MCP clients | Add a remote server (streamable HTTP) with OAuth sign-in |

Then ask your assistant to call `aedis_about`, and describe the check you need: country,
element, loads.

Each account has a daily number of calls, reset at 00:00 UTC.

More: [how to connect](docs/connect.md) · [what the tools cover](docs/tools.md) ·
[online documentation](https://mcp.aego.ai/docs) · [privacy](https://mcp.aego.ai/privacy)

## Report a problem or ask for a feature

- [Open an issue](https://github.com/Alter-Ego-Eng/aedis-mcp/issues/new/choose): wrong result, error, missing code or country.
- Or ask your assistant to send it with the `aedis_feedback` tool.
- Or write to contact@aego.ai.

Do not post confidential project data in issues: they are public.

---

© Alter Ego Engineering. All rights reserved.
