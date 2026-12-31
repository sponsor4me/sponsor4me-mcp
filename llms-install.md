# Installing the Sponsor4Me MCP server

This is a hosted server. Do not clone or build this repository, and do not ask the user for an API key.

1. Open the client's MCP settings file.
2. Add this entry under `mcpServers`, keeping any entries already there. In Cline, use `"type": "streamableHttp"`. In clients that take only a URL, leave `type` out.

```json
{
  "sponsor4me": {
    "type": "streamableHttp",
    "url": "https://sponsor4me.app/api/mcp"
  }
}
```

3. Check it by calling `calculate_escrow_fee` with `{"deal_amount_usd": 2500}`. The answer is a platform fee of $299 and $2,201 for the creator.
