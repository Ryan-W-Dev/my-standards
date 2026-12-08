---
description: Documents the CLIs available for agent use in this environment and when to use them instead of their MCP equivalents. Use when about to call an MCP server for a service that also has a CLI listed here, such as Vercel deployment status, project management, or environment variables.
---

# External Tools

Some services are reachable both through an MCP server and through a CLI installed in this environment. When a CLI is listed here and you already know which operation you need, run the CLI instead of the MCP tool.

Each CLI has its own section below. A service with no section here has no CLI preference: use its MCP server as usual.

## Vercel

Use the Vercel CLI (`vercel`) for deployment status, project management, and environment variable configuration.

**When to use it:** in any session where you already know what operation you need, use the CLI instead of the Vercel MCP.

| Task | Command |
|---|---|
| Deployment status | `vercel ls` |
| Environment variables | `vercel env ls` |

<!-- Add a section per CLI as it is installed: what it is for, when to use it instead of the MCP, and a task-to-command table. -->
