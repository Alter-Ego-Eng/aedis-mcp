# How to connect

Server address: `https://mcp.aego.ai/mcp`

## Claude (web, desktop, mobile)

1. Open **Settings → Connectors**.
2. Click **Add custom connector** and paste the address.
3. Sign in with your e-mail when asked.

## Claude Code

```
claude mcp add --transport http aedis https://mcp.aego.ai/mcp
```

The first call opens a sign-in page in your browser.

## Other MCP clients

Add a remote server:

- transport: streamable HTTP
- address: `https://mcp.aego.ai/mcp`
- authentication: OAuth (the client opens the sign-in page)

## First steps

1. Ask your assistant to call `aedis_about`.
2. Describe what you need to check: country, element, materials, loads.
3. Read the calculation trail in the answer. Every result is a **DRAFT** for a qualified
   engineer to check and sign.

## Your files

Each account has its own private folder on the server (`workspace_*` tools). Nobody else
can read it: the storage key of each request opens only your folder.

## Limits

- A daily number of calls per account, reset at 00:00 UTC.
- Uploaded files up to 25 MB (for example a price list).
