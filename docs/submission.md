# Saint Elmo

Saint Elmo’s fire was the glow sailors saw on the masthead in a storm and took as a sign of protection. Saint Elmo does that job for autonomous agents: it shows them their limits, guards the systems behind it, and calls a human when the weather turns.

**Saint Elmo is a gateway that lets a buyer's AI purchasing agents find, compare and order Valio Aimo products on their own, within a mandate a person sets, with every decision on the record.**

## The problem

Valio Aimo serves more than 20,000 professional kitchens, and their orders are about to come from AI agents instead of people clicking through a webshop. A wholesaler can't give an agent the keys to its backend: an agent can be wrong, over-eager or prompt-injected. The buyer can't let it spend without limits. And when something goes wrong, both of them need to know what the agent was asked, what it was shown and who decided.

We built the interface and operating model that make that safe, on open standards rather than one platform's black box.

## What we built

Three services, run together with a single `docker compose up`:

- **An MCP server** that any MCP client (Claude Code, Claude Desktop, or your own) connects to with an Agent token. It's a thin, stateless adapter with no rules of its own.
- **A backend** that holds all the logic: catalog search over 17,546 products, live price and availability from the Valio Aimo API, unit conversion, substitutes, quotes, orders, the policy engine and the audit trail. The same API is also served as REST, described in OpenAPI 3.1.
- **A console** where people manage agents, write mandates, issue and revoke Agent tokens, approve or reject orders, and read the audit trail.

## One order, start to finish

In our demo, a chef at a hotel chain tells Claude: *"I need 1,500 litres of lactose-free milk by Monday."*

1. **The agent reads its mandate**: lactose-free only, decides alone up to €1,500, never more than €2,000 per order or €5,000 a week.
2. **It searches by what products declare.** A product with no allergen or claim data counts as *unknown*, never as "free from".
3. **It gets live offers** for a shortlist only. Saint Elmo turns 1,500 L into the sales units Valio Aimo actually sells and shows the working, then labels each price and stock figure with where it came from and how long it holds.
4. **It creates a quote**: €1,515 for in-stock, 100%-reliable milk arriving Monday. The policy returns `NEEDS_HUMAN` with two reasons: €15 over the auto-approve limit, and €605.50 over this week's budget. The agent explains this to the chef in plain words and doesn't split the order to slip under the limits.
5. **It places the order**, which goes to `PENDING_APPROVAL`. The agent can't approve it: no tool for that exists.
6. **The buyer admin sees it in Approvals within seconds**, next to the reason codes, the chef's words, the agent's rationale and the unit conversion. Approving re-checks live price, stock and closing time, and the order is placed.
7. **The agent reads the order trail back** to the chef: every quote, check and decision, and who made it.

## Autonomy and controls

- **A person sets the mandate; the agent can only read it.** The mandate covers spend per order and per week or month, spend per category, which categories, vendors and origins are allowed, required claims, diets and labels, excluded allergens and how strictly to apply them, the substitution rules, the minimum delivery reliability, and how much the agent may approve alone.
- **Code judges, not a model.** No LLM runs in the backend. Every quote and order gets one of three outcomes, `AUTO_APPROVE`, `NEEDS_HUMAN` or `REJECT`, plus machine-readable reason codes (`OVER_AUTO_APPROVE_LIMIT`, `MAY_CONTAIN_EXCLUDED_ALLERGEN`, `SUBSTITUTE_PRICE_INCREASE`, `CLOSING_TIME_PASSED`, about 30 in total). The same input always gives the same answer, so any decision can be replayed.
- **Agent tokens name the mandate but never carry it.** Tokens are signed, expiring and scoped ("Purchasing" or "Research only"). Limits are always read from the server, so changing a mandate or revoking a token takes effect on the very next request.
- **Approving orders is human-only.** An agent can never approve its own orders, whatever it says.

## When the exact request can't be met

- **Shortfalls are answers, not errors.** Partial availability, late delivery, items that can't be delivered and sales blocks each come back as reason codes the agent can act on.
- **Ranked substitutes.** `find_substitutes` returns `BEST` / `BETTER` / `GOOD` candidates from Valio Aimo's own assortment. Each comes with its trade-offs (price per litre or kg, delivery date, reliability, CO₂, and claims kept, lost or gained) and a preview of what the policy will say. Substitutes are judged by the same mandate as the original, so a hospital kitchen's milk-free, gluten-free rules still hold under pressure.
- **Re-checked at commitment.** Placing and approving an order both re-check live price, stock, closing time and the current mandate. If something changed, the order says what (`changes`) instead of silently going through.
- **Quantities are handled precisely.** Lot sizes are enforced, buyer units are converted with a cross-check, and an uncertain conversion is flagged rather than guessed.

## Trust and explainability

- **Every figure has a provenance.** Stock from Valio Aimo's own warehouse is a real count, while stock shipped by a supplier is marked unknown. Allergen data is either declared or marked missing, and carbon figures are labelled as product-group averages.
- **An append-only audit trail** records every quote, substitute request, order, approval and change to an agent's authority, with a plain-language summary. Buyers can filter it, open one order's full trail, or export it as JSON to share with Valio Aimo.
- **The buyer's words and the agent's rationale** are kept with every quote and shown to approvers. They never influence the policy.

## Openness and path to production

- **Open standards throughout:** MCP for agents, REST with OpenAPI 3.1 and JSON Schema, GS1 code lists for allergens, claims and packaging (as in Valio Aimo's own data), and EdDSA-signed JWTs with a public JWKS at `/.well-known`.
- **One place enforces the rules.** MCP, REST and the console all call the same backend, so no door skips a check. The MCP server can be replaced or scaled on its own.
- **Respectful of Valio Aimo's systems:** search runs on the static catalog, and only shortlists reach the live API, batched and cached within each price's validity window.
- **Documented decisions:** four ADRs, a shared glossary, and 701 automated tests (550 in the backend, 151 in the MCP server), all passing.
- **Next steps:** the MCP spec's OAuth flow issuing the same Agent token, row-level security per buyer organisation, a live cross-customer audit view for Valio Aimo, signed offers, and connecting `place_order` to a real order endpoint.

**Assumptions we made visible:** the mock API is read-only, so quotes, orders and approvals live in Saint Elmo. The demo ignores the mock's past closing times (this can be switched back on). The Valio Aimo oversight screen runs on demo data.

## Tech stack

Python 3.12 · FastAPI · Pydantic v2 · SQLAlchemy 2 (async) · Alembic · PostgreSQL · official MCP Python SDK (streamable HTTP) · SvelteKit (Svelte 5) · Tailwind CSS 4 · shadcn-svelte · Docker Compose

## Try it

```sh
docker compose up --build
```

Sign in at `http://localhost:3000` as `buyer.admin@aurora-hotels.example` (password `saint-elmo-demo`). Open Agents → `dairy-restock` → Agent tokens → Issue, run the `claude mcp add …` command it shows, and ask Claude to buy some milk.
