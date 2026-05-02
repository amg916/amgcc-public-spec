# Agent Rosters — Locked per Daniel 2026-05-02

This is the canonical agent + room layout for every dept CC. Replit agents must conform their `src/data/<dept>Data.ts` (or equivalent campus data file) to these rosters exactly.

**Hard rule:** every dept also has an invisible "Brain" data service that owns `/api/brain/*`, the heartbeat, and the LISTEN/NOTIFY plumbing. Brain is NOT a tile in the campus scene — it lives in infra. Every visible tile below is a campus room with one or more agent personas inside.

---

## 1. MortgageCo — DO NOT TOUCH

Already built and stable outside Replit. Listed here for completeness only. No changes allowed without Daniel's explicit instruction.

---

## 2. Lender Locate (5 rooms) — Luna

Simplified from prior 14-agent layout. Each room has a single tile in the campus scene unless noted.

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Luna (CEO) | Single agent. The agent Daniel chats with. |
| **Marketing** | SMS Marketing, Email Marketing, Meta Marketing | 3 agents in one room. Meta is FROZEN — render greyed-out with "FROZEN" badge. |
| **Phone** | Phone Agent (clone of MortgageCo's Amy) | Calls Debt leads. **Requires its own dashboard** showing live + historical call activity (call count today, talk time, conversion rate, recordings list, transcripts, current status: dialing/connected/idle). Treat this as the most data-rich panel inside LL. |
| **Accounting (reporting-only)** | Stripe Accountant, ACH-Pro Accountant, Lead-Router Accountant, Core-Network Accountant | 4 read-only agents, each connected to one source: Stripe API, ACH-Pro internal, Lead Router DB, Core Network postback URL. Show revenue + flow per source. No write actions from this room. |
| **Ops Room** | Lead Router | Routes leads to the right downstream agent/buyer. |

---

## 3. DTC (6 rooms) — Diana

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Diana (CEO) | |
| **Marketing** | Meta Agent (FROZEN — greyed) | Single agent. No other marketing channels in scope right now. |
| **Accounting** | Stripe Agent (Revenue), Fulfillment-Expenses Agent, Meta-Expenses Agent | 3 agents. Stripe = revenue side. Fulfillment + Meta = expense side. Net = revenue − expenses. |
| **CRM** | trymalibumd.com Agent | Connected to the trymalibumd.com CRM (KartActive). |
| **Customer Service** | allcustomerservice.com Agent | Connected to ACS (allcustomerservice.com). |
| **Ops Room** | Data Processor | Reads leads from CRM, sends them out (lead distribution / sale to buyers / hand-off). |

---

## 4. Affiliate (6 rooms) — Aria

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Aria (CEO) | |
| **B2B** | B2B Outreach Agent | Cold outbound to businesses. |
| **Email** | Email Marketing Agent | Standard email send + nurture. |
| **SMS** | SMS Marketing Agent | SMS broadcast + drip. |
| **Affiliate Tracker CRM** | Affiliate Tracker | A stripped-down clone of Hefty.cc — tracks affiliate clicks, conversions, payouts. Lives inside Affiliate dept (not the standalone Hefty service). |
| **Accounting** | Affiliate Accountant | Reports revenue, ad spend, payouts to affiliates, net margin. |

---

## 5. Amazon (4 rooms) — Alexa

Simplified from prior 12-agent layout. Single super-brain replaces the granular ad/inventory/listing decomposition.

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Alexa (CEO) | |
| **Amazon Dash CC Super Brain** | Super Brain | One omnipotent agent — does ads, inventory, listings, FBA, brands, kill switch, everything. The "Amazon-Dash" CC. |
| **Content Studio** | Content Agent | Listing copy, A+ content, image briefs, video scripts. |
| **Accounting** | Amazon Accountant | Revenue, ad spend, FBA fees, profit margin. |

---

## 6. TRU Water (7 rooms) — Tara

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Tara (CEO) | |
| **Meta Marketing** | Meta Agent (FROZEN — greyed) | |
| **SMS Marketing** | SMS Agent | |
| **GHL CRM** | GHL CRM Agent | Connected to GoHighLevel. Owns leads + contacts + pipelines. |
| **Customer Service** | CS Agent | |
| **Fulfillment** | Fulfillment Agent | Order tracking, shipping, returns. |
| **Accounting** | TRU Water Accountant | Revenue, ad spend, fulfillment cost, refunds, margin. |

---

## 7. PEP — Project Execution Pipeline (5 rooms) — TBD CEO

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | PEP CEO | |
| **Brainstorm** | Brainstorm Engine (Claude Opus) | Idea generation. |
| **Analysis** | Analysis Engine (GPT-5.2 — market), Technical Feasibility (Gemini) | 2 agents in one room, multi-model. |
| **Plan** | Plan Builder, Risk/Contrarian (Grok) | Planning + adversarial review. |
| **Dept Packager** | Dept Packager | Hands off finished initiative to a dept CEO for execution. |

---

## 8. SMS Debt (single, 1 room) — TBD CEO

| Room | Agents |
|------|--------|
| **Lobby** | SMS Debt CEO (chats with Daniel, surfaces revenue + cost projections) |

---

## 9. Work-Comp (single, 1 room) — TBD CEO

| Room | Agents |
|------|--------|
| **Lobby** | Work-Comp CEO (chats with Daniel, surfaces revenue + cost projections) |

---

## 10. RPN — Real Person Network (2 rooms) — TBD CEO

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | RPN CEO | |
| **RPN CRM** | RPN CRM Agent | Owns the network graph + identity resolution. |

---

## 11. President's Office (3 rooms, 5 agents) — Adam

| Room | Agents | Notes |
|------|--------|-------|
| **CEO Office** | Daniel/President + Adam (Chief of Staff) | The pair Daniel speaks through. |
| **Communications** | Comms Director, Sam (Inbox Manager), Amy (Personal Assistant) | 3 agents in one room. |
| **Finance** | Roberto (Finance Manager) | Feeds every dept's accountant. Single source of truth for AMG financial state. |

---

## Cross-cutting rules

1. **The Brain** (data service per dept) is invisible in the campus scene but visible in `/api/brain/state` — it answers all KPI/alert/event queries. Don't render it as a tile.
2. **FROZEN agents** (any Meta agent) render as greyed tiles with a "FROZEN" badge per `META_FREEZE.md`. Do not remove — preserve topology.
3. **Reporting-only agents** (LL Accounting, DTC Accounting, all per-source accountants) only READ from external sources. They expose dashboards but no write actions.
4. **The Phone Agent** (LL only) is the most data-rich agent in any dept — give it a dedicated dashboard (call list, current state, recordings, transcripts, conversion). Use MortgageCo's Amy as the architectural reference.
5. **The Super Brain** (Amazon only) is permitted to do everything — ads, inventory, listings, kill switches. It's the exception to the "single-responsibility per agent" rule.
6. **Cross-dept references** (e.g. DTC's Accounting Stripe agent feeds Roberto in President's Office) happen via `fleet.events` + brain-API rollup — not via duplicated tiles in multiple campuses.

---

## Implementation note for Replit agents

Conform `src/data/<dept>Data.ts` (or the campus data module your Replit project uses) to the table above. Each room becomes a `Room` entity with `roomId`, `label`, and an array of `agents`. Each agent has `agentId`, `name`, `role`, `frozen?: boolean` flag.

Schema:

```ts
export const rooms: Room[] = [
  {
    roomId: "ceo-office",
    label: "CEO Office",
    agents: [{ agentId: "ceo", name: "Luna", role: "CEO" }]
  },
  {
    roomId: "marketing",
    label: "Marketing",
    agents: [
      { agentId: "sms-marketing", name: "SMS Marketing", role: "marketing-sms" },
      { agentId: "email-marketing", name: "Email Marketing", role: "marketing-email" },
      { agentId: "meta-marketing", name: "Meta Marketing", role: "marketing-meta", frozen: true }
    ]
  },
  // ... rest
];
```

When this CC's brain reports `agents_total` and per-room breakdown in `/api/brain/state`, the numbers must match this roster exactly.

---

## Locked: 2026-05-02 by Daniel

---

## Locked update 2026-05-02 — CEO = Brain (one tile, one role)

Per Daniel: collapse the CEO and the Brain into a single role per dept. The CEO agent IS the brain — owns `/api/brain/state`, owns the heartbeat, owns fleet.events emission, AND is the chat interface for Daniel. No separate invisible Brain process. This:

- Reduces 1 abstraction layer
- Means clicking the CEO tile shows: Daniel-chat AND the dept's full brain rollup (KPI tiles + alerts + recent events + agents[] roster + Quick actions for the whole dept)
- Per-agent panels still exist (one per non-CEO room) and write events into the same fleet.events that the CEO/Brain reads

Implementation note for Replit agents: server-side, the brain endpoints stay where they are (`/api/brain/state`, `/events`, `/health`). Client-side, the CEO Office tile's panel becomes the canonical dept dashboard (chat + KPIs + alerts + agents roster + activity feed). The "old Brain" infra-only tile concept is dropped — there's no separate Brain entity.
