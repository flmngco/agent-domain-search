# Domain Search

CLI tool for the Fastly Domain Research API. Designed for use by LLM agents.

## Prerequisites

- `curl` - HTTP requests
- `jq` - JSON parsing
- `FASTLY_API_KEY` environment variable

```bash
export FASTLY_API_KEY="your-api-key"
```

## Usage

### Suggest domains

```bash
./agent-domain-search suggest "coffee shop"
./agent-domain-search suggest "tech startup" --defaults=com,io --location=us
./agent-domain-search suggest "bakery" --keywords=food,bread
```

### Check availability

```bash
./agent-domain-search status example.com
./agent-domain-search status mydomain.io --estimate  # faster, less precise
```

### Search (suggest + check combined)

```bash
./agent-domain-search search "coffee shop" --limit=10
```

## Output

JSON by default:

```json
{
  "success": true,
  "data": {
    "domain": "example.com",
    "status": "active"
  }
}
```

Use `--format=table` for human-readable output.

## Status Values

| Status | Meaning |
|--------|---------|
| `active` | Registered |
| `undelegated inactive` | Likely available |
| `undelegated reserved` | Reserved by registry |
| `marketed priced active` | For sale on aftermarket |

## Exit Codes

- `0` - Success
- `1` - Error
- `2` - Partial results

## Claude Skill

Includes a Claude Code skill at `skills/agent-domain-search/`. When installed, Claude can automatically search for domains when relevant, or invoke directly with `/agent-domain-search`.
