# Architecture

Gym Shop is organized around a Next.js storefront and API gateway, with utility scripts for local AI-chat simulation and API smoke testing. The web app serves customer-facing shopping and account experiences, manages authentication and cart state, and proxies API traffic to the upstream C# API. The scripts support development and validation, including a mock Anthropic Messages API and end-to-end checks. Both modules have AI-related touchpoints.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `apps/web` | Next.js storefront and API gateway for catalog browsing, cart and checkout, account management, authentication, and streamed AI chat support. | [AI] |
| `scripts` | Local-development and CI utilities, including an Anthropic Messages SSE/tool-calling mock and an end-to-end API smoke-test suite. | [AI] |

## Module dependencies

```mermaid
graph LR
  m0["(no edges)"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
