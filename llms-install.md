# Installing Vamo (for AI agents)

These steps are for an AI agent setting up Vamo for the person it works with. Vamo finds software
engineers by what they have built on GitHub. There is nothing to build and no package to install.

## 1. Add the MCP server

- Name: `vamo`
- Transport: streamable HTTP
- URL: `https://mcp.vamotalent.ai/mcp/search`
- Authentication: OAuth. The first tool call opens a browser sign-in to Vamo. There is no API key
  to paste and nothing to put in headers or environment variables.

A JSON config that takes an `mcpServers` map:

```json
{
  "mcpServers": {
    "vamo": {
      "type": "http",
      "url": "https://mcp.vamotalent.ai/mcp/search"
    }
  }
}
```

Some clients drop `type` and read the transport from `url`.

## 2. Add the skills (optional, recommended)

The skills under `skills/` teach the method: how to phrase a search, which filters to use, and how
to check a result before presenting it. Copy those folders into the client's skills directory, or
run `npx skills add vamo-ai/vamo-skills`. Clients that read no skills can read
`skills/vamo-search/SKILL.md` from
`https://raw.githubusercontent.com/vamo-ai/vamo-skills/main/skills/vamo-search/SKILL.md` when needed.

## 3. Check it works

Restart the client or start a new session so it loads the server. Call `search` with:

```json
{"filters":["And",[["is_bot","Eq",false],["is_org_account","Eq",false]]],"sort":"devrank","limit":3}
```

Three people back means it works. A sign-in prompt means the person has to follow the link and sign
in, then the same call runs. Anything else: follow `skills/vamo-troubleshooting/SKILL.md`.

## What it connects to

Only `https://mcp.vamotalent.ai` (the MCP server) and, for code that calls the API directly,
`https://api.vamotalent.ai`. A Vamo account is needed: https://vamotalent.com/pricing.
