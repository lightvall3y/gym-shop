# Architecture

Gym Shop is split into a customer-facing Next.js frontend, an ASP.NET Core API and AI support backend, and scripts for local development and integration testing. The frontend proxies API traffic and presents streamed chat responses; the backend owns commerce, authentication, persistence, and chatbot tool execution; scripts exercise the API and provide a deterministic mock of the Anthropic streaming interface.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `apps/web` | Next.js storefront for browsing, cart and checkout, authentication, order management, and streamed Gia chat; also proxies browser API requests. | [AI] |
| `backend/src` | ASP.NET Core REST API with PostgreSQL persistence for store operations and an Anthropic-backed, tool-using support chatbot. | [AI] |
| `scripts` | Local development and testing utilities, including a mock Anthropic streaming server and an end-to-end API smoke test. | [AI] |

## Module dependencies

```mermaid
graph LR
  m0["apps/web"] --> m1["backend/src"]
  m2["scripts"] --> m1["backend/src"]
  m1["backend/src"] --> m2["scripts"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
