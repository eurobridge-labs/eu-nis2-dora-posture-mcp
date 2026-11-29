# EU NIS2 & DORA External Domain Posture MCP Server

Review public DNS, email policy and HTTPS posture for a domain or portfolio of suppliers.

[Open the Actor in Apify Store](https://apify.com/eurobridge-labs/eu-nis2-dora-posture-mcp) to run batch jobs or obtain the endpoint from the Server tab. Use an Apify API token to authenticate.

Streamable HTTP endpoint `https://eurobridge-labs--eu-nis2-dora-posture-mcp.apify.actor/mcp`

## Claude Code

Save this configuration in `.mcp.json`.

```json
{
  "mcpServers": {
    "eu-nis2-dora-posture-mcp": {
      "type": "http",
      "url": "https://eurobridge-labs--eu-nis2-dora-posture-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Cursor

Save this configuration in `.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "eu-nis2-dora-posture-mcp": {
      "url": "https://eurobridge-labs--eu-nis2-dora-posture-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

## VS Code

Save this configuration in `.vscode/mcp.json`.

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "apifyToken",
      "description": "Apify API token",
      "password": true
    }
  ],
  "servers": {
    "eu-nis2-dora-posture-mcp": {
      "type": "http",
      "url": "https://eurobridge-labs--eu-nis2-dora-posture-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apifyToken}"
      }
    }
  }
}
```

Set `APIFY_TOKEN` in the client environment for Claude Code and Cursor. VS Code prompts for the token.

## GitHub Actions

Copy [the example gate](examples/github-actions-gate.yml) to your repository's `.github/workflows/` directory. Add `APIFY_TOKEN` as an Actions secret and run the workflow manually.

The workflow makes a billable batch request to Apify.

## Pay per event

| Completed event | USD |
| --- | ---: |
| `dns-email-check` | $0.002 |
| `domain-posture-audit` | $0.005 |
| `vendor-portfolio-audit` | $0.05 |

Invalid input and upstream failures incur zero Actor event charges. Apify platform usage may be billed separately.
