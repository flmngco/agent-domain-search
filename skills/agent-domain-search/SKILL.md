---
name: agent-domain-search
description: Search for available domain names and check registration status. Use when the user wants to find a domain name, check if a domain is available, or brainstorm domain ideas for a project or business.
allowed-tools: Bash(./agent-domain-search *)
---

# Domain Search

Use the `./agent-domain-search` CLI to help users find and check domain names.

## Commands

### Get domain suggestions

```bash
./agent-domain-search suggest "search query" [options]
```

Options:
- `--defaults=ZONES` - Prioritize zones like `com,net,io`
- `--keywords=WORDS` - Add relevance keywords like `food,cafe`
- `--location=CODE` - Country code for geo-relevant zones (`us`, `de`, `uk`)
- `--vendor=REGISTRAR` - Filter by registrar (`dnsimple.com`)

### Check domain availability

```bash
./agent-domain-search status example.com [--estimate]
```

Use `--estimate` for faster DNS-level checks instead of precise registry lookups.

### Search and check combined

```bash
./agent-domain-search search "query" --limit=10
```

Gets suggestions then checks availability for each. Supports all `suggest` options.

## Output Format

JSON output with `success` boolean and `data` object:

```json
{"success": true, "data": {"domain": "example.com", "status": "active"}}
```

## Status Values

- `active` - Registered/taken
- `undelegated inactive` - Likely available
- `undelegated reserved` - Reserved by registry
- `marketed priced active` - For sale on aftermarket

## Workflow

1. Start with `suggest` or `search` to brainstorm options
2. Use `status` to verify specific domains of interest
3. Present results clearly, highlighting available domains
