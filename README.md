# AI Vault. Amazon Skills

Custom Claude Code skills for Amazon sellers. Built for the AI Vault community by Jay (JayGPTPro).

## Skills

- **amazon-idq-pro-audit** . Production-grade Amazon listing audit across 7 dimensions: IDQ scoring, title compliance, bullet quality, mobile preview, image resolution, indexing risk, and A+ content depth.
- **amazon-landing-page** . Builds a premium landing page from any Amazon product URL using Chrome MCP.

## Install all skills in one line

```
npx skills add JayGPTPro/aivault-amazon-skills -g
```

The skills install globally and become available in every Claude Code session.

## Verify installation

**macOS / Linux**
```
ls ~/.agents/skills/ | grep amazon
```

**Windows (PowerShell)**
```
Get-ChildItem "$env:USERPROFILE\.agents\skills" | Select-String amazon
```

## License

MIT.
