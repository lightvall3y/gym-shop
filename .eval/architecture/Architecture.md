# Architecture

Gym Shop is a web storefront backed by an ASP.NET Core API. The Next.js frontend provides browsing, cart and authentication flows, checkout and order history, and an AI support chat; its API routes proxy requests to the backend and manage authentication cookies. The backend handles business logic, PostgreSQL persistence, admin and defect-flag controls, and chatbot streaming with tool execution. Standalone Node.js scripts provide API smoke tests and a mock Anthropic Messages API for local or test chatbot runs.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `apps/web` | Next.js storefront, client state providers, API proxy and authentication routes, and streaming AI chat UI. | [AI] |
| `backend/src` | ASP.NET Core API for authentication, catalog, carts, orders, PostgreSQL persistence, admin controls, and AI chat. | [AI] |
| `scripts` | Node.js utilities for end-to-end API smoke testing and mocking the Anthropic Messages API. | [AI] |

## Module dependencies

```mermaid
graph LR
  m0["apps/web"] --> m1["backend/src"]
  m2["scripts"] --> m1["backend/src"]
  m1["backend/src"] --> m2["scripts"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
