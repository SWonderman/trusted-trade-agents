<div align="center">

<img src="saint-elmo-frontend/static/art/erasmus-roundel-192.webp" width="96" alt="Saint Elmo roundel" />

# Saint Elmo

**Let AI agents do the purchasing, without losing control of them.**

A gateway that lets a buyer's AI agents find, compare and order wholesale food products on their own,<br/>
within a mandate a person sets, with every decision on the record.

[![Junction 2026](https://img.shields.io/badge/Junction_2026-Valio_Aimo_challenge-1f2a44)](CHALLENGE_OUTLINE.md)
[![MCP](https://img.shields.io/badge/MCP-streamable_HTTP-8a5a19)](saint-elmo-mcp)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](saint-elmo-backend)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](saint-elmo-backend)
[![SvelteKit](https://img.shields.io/badge/SvelteKit-Svelte_5-FF3E00?logo=svelte&logoColor=white)](saint-elmo-frontend)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](compose.yml)
[![Tests](https://img.shields.io/badge/tests-701_passing-2e7d32)](#engineering)

[How it works](#one-order-start-to-finish) · [Screens](#the-console) · [Architecture](#architecture) · [Run it](#run-it-locally) · [Design decisions](docs/adr)

<br/>

<img src="docs/images/approval.png" alt="An order an agent placed, waiting in the console with the policy's reasons, the buyer's words and the agent's rationale" width="100%" />

<sub>An agent asked for 1,500 L of lactose-free milk. The order is €15 over what the agent may approve alone, so it waits for a person, with the reasons, the buyer's words and the agent's rationale beside it.</sub>

</div>

---

## Why this exists

Valio Aimo, a Finnish foodservice wholesaler, supplies more than 20,000 professional kitchens. Today a chef clicks through a webshop. Soon, many of those orders will be placed by AI agents: _"I need 1,000 litres of lactose-free milk by Monday"_ goes in, and an order comes out.

That's convenient, and risky. An agent can be wrong, over-eager or prompt-injected. Three questions follow that a webshop was never built to answer:

| The question                       | Saint Elmo's answer                                                                                                                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What may an agent see and do?**  | Agents get a signed, expiring, scoped token and reach the wholesaler only through a narrow API. They never get the keys to the backend.                                                     |
| **What may it decide alone?**      | A person writes the agent's **mandate**: spend limits, categories, required claims, excluded allergens, substitution rules. Deterministic code, not a model, judges every order against it. |
| **Who can explain what happened?** | Every quote, order, approval and change of authority goes into an append-only audit trail, in plain language.                                                                               |

Saint Elmo was built in 48 hours at **Junction 2026** for the Valio Aimo challenge, on open standards (MCP, OpenAPI, GS1, JWT/JWKS) rather than a single platform's black box.

> _Saint Erasmus, called Saint Elmo, is the patron of sailors. Blue fire on the mast in a storm was taken as his sign that the ship was being watched over. Saint Elmo keeps that watch over agents that buy on your behalf._

## One order, start to finish

A chef at a hotel chain tells Claude: _"I need 1,500 litres of lactose-free milk by Monday."_ Here's what happens.

```mermaid
sequenceDiagram
    autonumber
    actor Chef
    participant Agent as AI agent<br/>(Claude, any MCP client)
    participant SE as Saint Elmo
    participant VA as Valio Aimo API
    actor Admin as Buyer admin

    Chef->>Agent: "1,500 L of lactose-free milk by Monday"
    Agent->>SE: get_my_mandate
    SE-->>Agent: lactose-free only, alone ≤ €1,500, ≤ €5,000 / week
    Agent->>SE: search_products (FREE_FROM_LACTOSE)
    Agent->>SE: get_offers (shortlist)
    SE->>VA: live price & stock, batched and cached
    SE-->>Agent: 1,500 L → 1,500 × 1 L units, €1.01 each, in stock
    Agent->>SE: create_quote + buyer's words + rationale
    SE-->>Agent: NEEDS_HUMAN: OVER_AUTO_APPROVE_LIMIT, OVER_PERIOD_CAP
    Agent->>SE: place_order
    SE-->>Admin: Waiting in Approvals, with reasons
    Admin->>SE: Approve
    SE->>VA: re-check price, stock, closing time
    SE-->>Agent: PLACED
    Agent->>SE: get_order_trail
    Agent-->>Chef: what was ordered, and who decided what
```

1. **The agent reads its rules.** It can see its whole mandate and what's left of this week's budget. It can never change it.
2. **It searches 17,500 products by what they declare**: claims, diets, allergens, categories. A product with no allergen data is `UNKNOWN`, never "free from".
3. **It asks for live offers on a shortlist only.** Saint Elmo converts litres and kilos into the units Valio Aimo actually sells, shows its working, and labels every figure with where it came from and how long it holds.
4. **It creates a quote.** The policy returns `AUTO_APPROVE`, `NEEDS_HUMAN` or `REJECT`, with machine-readable reasons. Here: €15 over the auto-approve limit and €605.50 over the weekly budget.
5. **It places the order, which waits for a person.** There is no approve tool: an agent can never approve its own orders, whatever it's told.
6. **A person approves in the console**, which re-checks live price, stock and closing time before anything is ordered.
7. **The agent explains the outcome** by reading the order's audit trail back to the chef.

When the exact request can't be met (partial stock, late delivery, a sales block), `find_substitutes` ranks alternatives as `BEST` / `BETTER` / `GOOD`, with their trade-offs (price per kg, date, reliability, CO₂, claims kept or lost) and a preview of what the policy will say. Substitutes are held to the same mandate, so a hospital kitchen's milk-free, gluten-free rules still hold under pressure.

## The console

Where people stay in charge: write mandates, issue and revoke agent tokens, approve orders and read the trail.

<p align="center">
  <img src="docs/images/console-demo.gif" alt="A walk through the console: agents, a mandate, an approval and the audit trail" width="90%" />
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/mandate.png" alt="A mandate written as plain sentences" /></td>
    <td width="50%"><img src="docs/images/substitute.png" alt="A substitute order from a hospital kitchen agent, with its reasoning" /></td>
  </tr>
  <tr>
    <td><b>Mandates read like sentences.</b> "It may order up to €1,500 on its own, and never more than €2,000 at once." The agent reads the same rules through <code>get_my_mandate</code>.</td>
    <td><b>Substitutes are explained.</b> The muesli the hospital asked for was out of stock; the agent found the only granola that keeps its milk-free and gluten-free rules, and said what it gives up.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/agents.png" alt="Agents and mandates as a node graph" /></td>
    <td width="50%"><img src="docs/images/audit-trail.png" alt="The append-only audit trail" /></td>
  </tr>
  <tr>
    <td><b>Every agent, its budget and its path.</b> Each agent works on one task under one mandate; every call passes through Saint Elmo before it reaches Valio Aimo.</td>
    <td><b>An append-only audit trail.</b> Every quote, order, policy decision, approval and token change, in plain language, filterable and exportable as JSON.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/catalog.png" alt="The catalog with allergen and claim filters" /></td>
    <td width="50%"><img src="docs/images/landing.jpg" alt="The Saint Elmo landing page" /></td>
  </tr>
  <tr>
    <td><b>17,546 products with GS1 data.</b> The claims and allergens a mandate can require or rule out. Missing data is shown as unknown, never as free-from.</td>
    <td><b>The landing page</b>, with a detail from Grünewald's <i>The Meeting of Saint Erasmus and Saint Maurice</i> (c. 1520–24).</td>
  </tr>
</table>

## What makes it trustworthy

- **A person sets the mandate; the agent can only read it.** Agent tokens name the mandate but never carry its limits, so the server always applies the current mandate, and revoking a token takes effect on the very next request ([ADR 0003](docs/adr/0003-agent-tokens-reference-server-mandate.md)).
- **Code judges, not a model.** No LLM runs in the backend. The same quote and mandate always give the same outcome and reason codes (about 30 of them, from `OVER_AUTO_APPROVE_LIMIT` to `MAY_CONTAIN_EXCLUDED_ALLERGEN`), so any decision can be replayed. The agent interprets and chooses; the backend converts, checks and enforces ([ADR 0002](docs/adr/0002-agent-backend-division-of-decisions.md)).
- **One door, one set of rules.** MCP, REST and the console all go through the same backend API, so an agent can't skip a check by picking a different entrance ([ADR 0001](docs/adr/0001-mcp-server-is-a-thin-stateless-adapter.md)).
- **Re-checked at commitment.** Placing and approving both re-check live price, stock, closing time and the current mandate. If anything changed, the order says what instead of silently going through.
- **Unknown is not safe.** Supplier-shipped stock is marked unknown, not plentiful. Missing allergen data is shown as missing. Carbon figures are labelled as product-group averages.
- **Gentle on the wholesaler's systems.** Search runs on the static catalog; only shortlists reach the live API, batched and cached within each price's validity window.

## Architecture

```mermaid
flowchart LR
    A["🤖 Buyer's agents<br/><sub>untrusted, one token each</sub>"]
    M["MCP server<br/><sub>thin, stateless adapter</sub>"]
    B["Backend<br/><sub>catalog · policy · quotes<br/>orders · audit · Postgres</sub>"]
    V["Valio Aimo API<br/><sub>price · availability</sub>"]
    C["🧑‍💼 Console<br/><sub>agents · mandates · tokens<br/>approvals · audit trail</sub>"]

    A -- MCP --> M -- REST --> B
    A -- REST --> B
    C -- REST --> B
    B -- REST --> V
```

| Part                                          | Built with                                                                   | Role                                                                                                                                                                                                   |
| --------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`saint-elmo-backend/`](saint-elmo-backend)   | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic, PostgreSQL | The only part that holds state, enforces the mandate or talks to Valio Aimo. Domain modules for catalog, offers, substitutes, quotes, orders, policy, mandates, agents, audit. OpenAPI 3.1 at `/docs`. |
| [`saint-elmo-mcp/`](saint-elmo-mcp)           | Official MCP Python SDK, streamable HTTP                                     | 13 tools, each calling one backend endpoint with the agent's token. Imports no backend code and holds no rules.                                                                                        |
| [`saint-elmo-frontend/`](saint-elmo-frontend) | SvelteKit (Svelte 5), Tailwind CSS 4, shadcn-svelte                          | The console, run as a backend-for-frontend: the browser only talks to SvelteKit.                                                                                                                       |
| [`demo/buyer-agent/`](demo/buyer-agent)       | Claude Code                                                                  | A ready-made purchasing agent with a buyer's persona and none of this repo in its context.                                                                                                             |

**Open standards:** MCP for agents · REST described in OpenAPI 3.1 with JSON Schema · GS1 code lists for allergens, claims, diets, labels and packaging · EdDSA-signed JWT agent tokens with a published JWKS.

<a id="engineering"></a>
**Engineering:** 701 automated tests (550 backend, 151 MCP server), four [architecture decision records](docs/adr), a shared [domain glossary](GLOSSARY.md) and a written [design doc](design.md).

## Run it locally

You need Docker, the challenge data set in `data/` and a filled-in `saint-elmo-backend/.env` (copy `.env.example`, generate the keys, and add the Valio Aimo API settings).

```sh
docker compose up --build      # or: just up
```

The first start migrates and seeds its own database, which takes a few minutes.

| What             | Where                      |
| ---------------- | -------------------------- |
| Console          | http://localhost:3000      |
| MCP server       | http://localhost:8001/mcp  |
| Backend API docs | http://localhost:8000/docs |

Sign in with one of the two seeded buyer organisations (password `saint-elmo-demo`):

| Organisation              | Buyer admin                             | Agent and its mandate                                                                                                                                                        |
| ------------------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aurora Hotels             | `buyer.admin@aurora-hotels.example`     | `dairy-restock`: lactose-free only; alone up to €1,500, never above €2,000 per order or €5,000 a week; substitutes at most 10% dearer.                                       |
| Kuusikko Hospital Kitchen | `buyer.admin@kuusikko-hospital.example` | `ward-kitchen`: nothing containing milk or gluten, declared free only; alone up to €1,000, never above €3,000 per order or €12,000 a month; every substitute needs approval. |

### Connect an agent

In the console, open **Agents → an agent → Agent tokens → Issue**, run the `claude mcp add …` command it shows, then start `claude` and ask it to buy something. For a cleaner demo, start `claude` in [`demo/buyer-agent/`](demo/buyer-agent), which gives it a purchasing-agent persona. Try:

- _"We need 1,000 litres of lactose-free milk by Monday."_ (as `dairy-restock`)
- _"Order 40 kilos of oat flakes for porridge on the wards by Thursday."_ (as `ward-kitchen`)
- _"Why did that order need approval?"_

Orders that need a person show up in the console's **Approvals** within seconds.

<details>
<summary><b>More setup details</b></summary>

- Ports are loopback only. Move them with `BACKEND_PORT`, `MCP_PORT` and `FRONTEND_PORT`.
- `OFFERS_IGNORE_CLOSING_TIME` defaults to `true` in this stack, because the challenge mock answers with closing times that have already passed. Set it to `false` to see those rejections.
- Without the console, `just compose-token dairy-restock buyer.admin@aurora-hotels.example` issues a token from the running stack.
- `docker compose down` stops everything and keeps the data; `docker compose down -v` deletes the database too.
- The live price and availability API was a mock provided for the hackathon. Without it, the catalog, console, mandates and audit trail still work, but new offers and quotes can't be priced.
- The Valio Aimo API is described in [`openapi.json`](openapi.json). It answers price and availability only, which is why Saint Elmo builds quotes, orders and approvals itself.

</details>

<details>
<summary><b>Develop</b></summary>

Each part has its own README with setup, tests and details: [backend](saint-elmo-backend/README.md), [MCP server](saint-elmo-mcp/README.md), [frontend](saint-elmo-frontend/README.md). For day-to-day work, run only the database in Docker and the three services on the host with hot reload.

| Recipe                                               | Does                                                                             |
| ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| `just setup`                                         | Installs the Python dependencies and the git pre-commit hook                     |
| `just mcp`                                           | Starts the MCP server on http://127.0.0.1:8001/mcp (the backend must be running) |
| `just issue-agent-token <agent> <buyer admin email>` | Issues an Agent token for a seeded agent against the dev database                |
| `just up`                                            | Builds and starts the whole stack in Docker                                      |
| `just compose-token <agent> <buyer admin email>`     | Issues an Agent token from the running Docker stack                              |

</details>

<details>
<summary><b>Repository map</b></summary>

| Path                                                 | What it is                                                                                                        |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [`saint-elmo-backend/`](saint-elmo-backend)          | FastAPI backend: catalog, offers, substitutes, quotes, orders, policy, mandates, agents, accounts, audit          |
| [`saint-elmo-mcp/`](saint-elmo-mcp)                  | The MCP server; its README lists every tool                                                                       |
| [`saint-elmo-frontend/`](saint-elmo-frontend)        | The SvelteKit console                                                                                             |
| [`demo/buyer-agent/`](demo/buyer-agent)              | A ready-made Claude Code purchasing agent                                                                         |
| [`data/`](data)                                      | The challenge data set (17,546 products with GS1 Synkka data, delivery reliability, CO₂ averages). Not committed. |
| [`docs/adr/`](docs/adr)                              | Architecture decision records                                                                                     |
| [`GLOSSARY.md`](GLOSSARY.md)                         | The domain language: mandate, quote, offer, shortfall, policy outcome, reason code                                |
| [`design.md`](design.md)                             | The MVP architecture: components, auth, quote and order lifecycle, deployment                                     |
| [`CHALLENGE_OUTLINE.md`](CHALLENGE_OUTLINE.md)       | The challenge, the judging criteria and what the data and mock API provide                                        |
| [`openapi.json`](openapi.json)                       | Valio Aimo's mock API, as given by the challenge                                                                  |
| [`compose.yml`](compose.yml), [`justfile`](justfile) | The whole stack in Docker, and shortcuts for common tasks                                                         |

</details>

## What's next

- The MCP specification's OAuth 2.1 flow issuing the same agent token, so Claude Desktop and claude.ai can connect.
- Row-level security per buyer organisation.
- A live cross-customer audit view for Valio Aimo, and signed offers.
- Connecting `place_order` to a real order endpoint.

## Team

Built at Junction 2026 by [Szymon Witt](https://github.com/SWonderman) and [ShashSunkum](https://github.com/ShashSunkum).

<sub>All product data and the Valio Aimo API used here are synthetic challenge mocks. Valio Aimo's name and logo belong to Valio Aimo and are used only to show the challenge context.</sub>
