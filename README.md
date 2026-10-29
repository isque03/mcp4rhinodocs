# MCP4Rhino docs

End-user Mintlify documentation for [MCP4Rhino](https://github.com/isque03/mcp4rhino).

## Local preview

```bash
npx mintlify dev
```

## Deploy

Push to `main`. Mintlify auto-deploys when this GitHub repo is connected in the Mintlify dashboard.

## Structure (Diataxis)

| Path | Quadrant |
|------|----------|
| `index.mdx`, `quickstart.mdx` | Intro + tutorial |
| `howto/*` | Connect, troubleshoot, report issues |
| `reference/*` | Commands, config, MCP tools |
| `grasshopper/*` | Overview, getting started, array tutorial, and tool reference |

Contributor playbooks stay in the product repo, not this site.

## Grasshopper documentation

Grasshopper 1 support ships in MCP4Rhino **0.7** and later.

- [Capabilities and limits](grasshopper/overview.mdx)
- [Get started with Grasshopper](grasshopper/getting-started.mdx)
- [Build your first parametric array](grasshopper/first-definition.mdx)
- [Grasshopper tool reference](grasshopper/tools.mdx)
