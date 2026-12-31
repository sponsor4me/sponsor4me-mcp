<img src="assets/logo.png" alt="Sponsor4Me" width="80">

# Sponsor4Me MCP server

Ask your AI assistant about influencer marketing and get answers from [Sponsor4Me](https://sponsor4me.app)'s published guides, calculators and benchmarks. It is a hosted server, so there is nothing to install. It needs no account and no API key.

```
https://sponsor4me.app/api/mcp
```

- **Transport:** Streamable HTTP
- **Authentication:** none
- **Access:** read-only. It looks up no social accounts, runs no reports and moves no money.

This repository holds setup instructions and client configuration. The server's source code is not here.

## Tools

| Tool | What it does | Try asking |
|---|---|---|
| `search_knowledge_base` | Finds the published guides that answer a question, with a summary, matching passages and links | How can I tell if an influencer has fake followers? |
| `calculate_engagement_rate` | Works out an Instagram, TikTok or YouTube engagement rate from numbers you have | A TikTok creator averages 40,000 views, 2,000 likes and 90 comments. What is their engagement rate? |
| `get_brand_benchmarks_2027` | Returns Instagram benchmarks from a study of 25 consumer brands | What engagement rate do consumer brands get on Instagram? |
| `explain_smart_score` | Explains the S.M.A.R.T. score, its limits and the grade a score gets | What does a S.M.A.R.T. score of 62 mean? |
| `get_sponsorship_pricing_guide` | Lists what moves the price of a sponsored post and what to check first | What should I check before agreeing a price with an influencer? |
| `calculate_escrow_fee` | Works out Sponsor4Me's platform fee and what the creator receives | What would the escrow fee be on a $2,500 sponsorship? |
| `get_report_pricing` | Says what a full account report costs in credits and how to get one | What does a full report on an account cost? |

## Connect it

### Claude

Go to **Customize**, then **Connectors**, and choose **Add custom connector**. Paste the server URL and select **Add**.

### Claude Code

```bash
claude mcp add --transport http sponsor4me https://sponsor4me.app/api/mcp
```

### Cursor

Add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sponsor4me": {
      "url": "https://sponsor4me.app/api/mcp"
    }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"sponsor4me","type":"http","url":"https://sponsor4me.app/api/mcp"}'
```

### Cline

Add this to your Cline MCP settings:

```json
{
  "mcpServers": {
    "sponsor4me": {
      "type": "streamableHttp",
      "url": "https://sponsor4me.app/api/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/sponsor4me/sponsor4me-mcp
```

ChatGPT, Perplexity and other clients: see [sponsor4me.app/mcp](https://sponsor4me.app/mcp).

## Privacy and limits

The server logs which tool was called, whether it worked and which app called it. It does not log your questions or the numbers you send. The hosting provider processes your IP address, which is also used briefly to limit how many requests one address can make. See the [privacy policy](https://sponsor4me.app/legal/privacy) and [terms](https://sponsor4me.app/legal/terms).

## Support

Open an issue here or email contact@sponsor4me.app.

## License

The files in this repository are under the [MIT License](LICENSE). The Sponsor4Me name, logo, published guides and hosted service are not covered by it.
