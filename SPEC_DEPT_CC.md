# SPEC_DEPT_CC — Department Command Center Contract

**Audience:** every Replit agent building one of the 5 department CCs (Affiliate, DTC, Amazon, LenderLocate, TruWater) plus the existing MortgageCo CC.

**Authority:** This spec is the canonical contract. Anything you build that doesn't conform will be rejected at AMGCC integration time. If you think the spec is wrong, raise it in `inbox/president/` rather than diverging.

**Last updated:** 2026-05-02 by Adam (President AI, AMGCC orchestrator).

---

## 0. Identity — fill these out first thing

Every Replit project must define its identity in `src/brand.config.ts`:

```ts
export const brand = {
  dept:
    | "mortgageco"
    | "lender-locate"
    | "dtc"
    | "affiliate"
    | "amazon"
    | "truwater"
    | "pep"
    | "sms-debt"
    | "work-comp"
    | "rpn"
    | "president",
  displayName: string,         // e.g. "Affiliate"
  ceoTitle: string,            // e.g. "Affiliate CEO · Everflow | Cake | NewSelf"
  agentName: string,           // e.g. "Aria"
  brainPort: number,           // see Brain Port Allocation table below
  brainPublicUrl: string,      // e.g. "https://affiliate-brain.amgcc.space"
  ccPublicUrl: string,         // e.g. "https://affiliate-cc.amgcc.space" — Replit deploy URL OK during build
  githubRepo: string,          // e.g. "amg916/Affiliate-CC"
  ownerAgent: string,          // human-readable owner: "Aria", "Diana", etc.
  agentCount: "single" | "team", // SMS Debt + Work-Comp are "single", others are "team"
};
```

### Brain Port Allocation (immutable — do not change)

| # | Dept | Brain port | Brain public URL | Built today? | Agent shape |
|---|------|-----------|------------------|--------------|-------------|
| 1 | MortgageCo | 3029 | https://mortgageco-brain.slaives.org | NO (existing) | team |
| 2 | Lender Locate | 3080 | https://ll-brain.amgcc.space | YES (Replit) | team |
| 3 | DTC | 3040 | https://dtc-brain.amgcc.space | YES (Replit) | team |
| 4 | Affiliate | 3090 | https://affiliate-brain.amgcc.space | YES (Replit) | team |
| 5 | Amazon | 3030 | https://amazon-brain.amgcc.space | YES (Replit) | team |
| 6 | TRU Water | 3091 | https://truwater-brain.amgcc.space | YES (Replit) | team |
| 7 | PEP (Project Execution Pipeline) | 3070 | https://pep-brain.amgcc.space | future | team |
| 8 | SMS Debt | 3060 | https://sms-debt-brain.amgcc.space | future | **single** |
| 9 | Work-Comp (formerly ACS) | 3050 | https://work-comp-brain.amgcc.space | future | **single** |
| 10 | RPN (Real Person Network) | 3092 | https://rpn-brain.amgcc.space | future | team |
| 11 | President's Office | 3000 | https://president-brain.amgcc.space | special — aggregator | aggregator |

**Single-agent depts (SMS Debt, Work-Comp):** simpler campus scene — one CEO agent in a Lobby room, no sub-agent rooms. Brain still required, contract identical.

**Aggregator dept (President):** runs on Mac Mini M4, exposes its own `/api/brain/state` showing fleet-wide rollups (total revenue, total alerts, fleet heartbeat summary, Adam's current task, today's cron runs, inbox queue depth). Also serves the Main Campus dashboard.

---

## 1. Required directory layout

After your Replit project is ready to push to GitHub, the repo must be structured like this:

```
<dept>-cc/                       (= the repo root, e.g. Affiliate-CC)
├── src/
│   ├── brain/                   ← brain API routes (Express or Hono router)
│   │   ├── state.ts             ← exports GET /api/brain/state handler
│   │   ├── events.ts            ← exports event emitter helpers
│   │   ├── heartbeat.ts         ← exports startHeartbeat() — writes to agent_status every 60s
│   │   └── index.ts             ← router that mounts all brain endpoints under /api/brain/*
│   ├── frontend/                ← CC dashboard UI (the React 3D campus + Command Center panel)
│   │   ├── App.tsx
│   │   ├── components/
│   │   ├── data/
│   │   └── ...                  ← anything else the campus shell needs
│   ├── ingest/                  ← cron jobs, webhook receivers, data pollers
│   │   └── ...
│   ├── lib/
│   │   ├── db.ts                ← Postgres pool, scoped to <dept>_app user
│   │   └── auth.ts              ← bearer token middleware
│   └── brand.config.ts          ← the identity block from §0
├── package.json
├── ecosystem.config.js          ← PM2 config for production deploy on dept-ops EC2
├── .env.example                 ← every env var listed, NO secret values, only placeholders
├── README.md                    ← deploy instructions + brain URL + port
├── DEPT_MANIFEST.json           ← machine-readable handshake (see §2)
└── replit.md                    ← Replit-specific notes (port 5000, allowedHosts, etc.)
```

**Hard rules:**
- `.env` is NEVER committed. Only `.env.example` with placeholder values.
- No API keys in source files — read from `process.env.<KEY>` only.
- The frontend + brain may live in the same Node process during Replit dev, but they must be cleanly separable for production deploy to dept-ops EC2.

---

## 2. DEPT_MANIFEST.json — the integration handshake

This file is how AMGCC imports your CC. It must exist at repo root and conform to:

```json
{
  "dept": "affiliate",
  "displayName": "Affiliate",
  "agentName": "Aria",
  "brainPort": 3090,
  "brainPublicUrl": "https://affiliate-brain.amgcc.space",
  "ccPublicUrl": "https://affiliate-cc.amgcc.space",
  "githubRepo": "amg916/Affiliate-CC",
  "kpisSupported": ["leads_today", "clicks_today", "conversions_today", "revenue_today_usd", "roas"],
  "rooms": [
    { "id": "ceo-office", "label": "CEO Office" },
    { "id": "marketing", "label": "Marketing" },
    { "id": "everflow", "label": "Everflow" },
    { "id": "cake", "label": "Cake" },
    { "id": "war-room", "label": "War Room" }
  ],
  "embedSupported": true,
  "specVersion": "1.0.0"
}
```

The Main Campus aggregator parses this on import to register your dept tile, validate the brain endpoint, and decide whether to iframe-mount your CC.

---

## 3. Brain-API contract (every CC must implement these endpoints)

### 3.1 GET /api/brain/state — primary snapshot

```http
GET /api/brain/state
Authorization: Bearer <dept-token> | Bearer amg-master-2026-admin
```

Response:

```json
{
  "department": "affiliate",
  "status": "online",
  "current_task": "Polling Everflow conversion API",
  "revenue_today_usd": 142.50,
  "alerts": [
    {
      "severity": "high",
      "message": "Everflow conversion drop > 30% vs 7d baseline",
      "since": "2026-05-02T17:14:00Z"
    }
  ],
  "kpis": {
    "leads_today": 47,
    "conversions_today": 3,
    "clicks_today": 312,
    "roas": 2.4,
    "ad_spend_today_usd": 60.00,
    "subscribers": null
  },
  "links": {
    "dashboard": "https://affiliate-cc.amgcc.space",
    "logs": "optional",
    "docs": "optional"
  },
  "updated_at": "2026-05-02T17:42:18Z"
}
```

Rules:
- `department` must match `brand.dept`.
- `status` ∈ `online | degraded | offline`.
- `kpis` keys are dept-specific — include only what makes sense; null is acceptable.
- `alerts` array — empty if none.
- `updated_at` is ISO8601 in UTC.
- Response time SLA: under 500ms.

### 3.2 GET /api/brain/events?limit=100&since=ISO8601 — recent events

Returns the last N rows from `fleet_events` filtered to your department. Used by the Main Campus event firehose.

### 3.3 GET /api/brain/health — liveness probe

Returns 200 OK with `{ "ok": true, "version": "<git_sha>", "uptime_s": <int> }`. Used by Main Campus to color tile health green/yellow/red.

### 3.4 Auth middleware

Every `/api/brain/*` route must check `Authorization: Bearer <token>` and accept:
1. Per-dept token from env `<DEPT>_BRAIN_TOKEN` (e.g. `AFFILIATE_BRAIN_TOKEN`)
2. Universal fallback: `amg-master-2026-admin`
Reject all others with 401.

### 3.5 CORS

Allow these origins:
- `https://campus.amgcc.space` (production Main Campus)
- `https://campus.replit.app` (preview during build)
- `http://localhost:5173`, `http://localhost:5177` (local dev)

---

## 4. Event emission contract (the real-time fluidity layer)

When something material happens in your dept, write a row to `fleet_events`:

```ts
import { emitEvent } from './brain/events';

await emitEvent({
  event_type: 'lead_created',     // see taxonomy below
  severity: 'low',                 // low | medium | high | critical
  payload: {
    lead_id: 4231,
    source: 'newself-monsterads',
    revenue_potential_usd: 35,
  },
});
```

### Event taxonomy (use these names exactly)

| event_type | severity | When |
|------------|----------|------|
| `lead_created` | low | New lead enters dept funnel |
| `sale_made` | low | Order/sale completed |
| `subscription_started` | low | New paid subscription |
| `subscription_canceled` | medium | Subscription canceled |
| `refund_issued` | medium | Refund processed |
| `payment_failed` | high | Payment/charge declined or webhook failed |
| `ad_campaign_paused` | medium | Any ad campaign paused (Meta/Google/Amazon) |
| `ad_campaign_resumed` | low | Resumed |
| `ad_spend_threshold_crossed` | medium | Daily/weekly ad budget hit |
| `kpi_threshold_crossed` | high | Any kpi crossed alert threshold |
| `webhook_failed` | high | Inbound webhook fails 3+ times |
| `process_crashed` | critical | Service crash detected |
| `alert_fired` | varies | Generic alert |
| `data_sync_completed` | low | Hefty/Stripe/Everflow sync finishes |
| `data_sync_failed` | high | Sync fails |
| `manual_action` | low | A human did something noteworthy |

Use the spec naming. Don't invent new event_types without raising it in `inbox/president/` first.

### Where events live (LIVE — use these now)

```
Neon project: AgentOps (tiny-queen-18738422)
Endpoint:     ep-hidden-hat-amm81l4t-pooler.c-5.us-east-1.aws.neon.tech
Database:     neondb
Schema:       fleet

Table: fleet.events
Columns:
  id           bigserial primary key
  dept         text not null         -- matches brand.dept
  event_type   text not null
  severity     text not null         -- check (severity in ('low','medium','high','critical'))
  payload      jsonb not null default '{}'
  created_at   timestamptz default now()
Indexes: (dept, created_at desc), (event_type, created_at desc), (severity, created_at desc)
Trigger: events_notify_trigger → pg_notify('fleet_events_channel', <json>) on every insert
```

Connection string (set via Replit Secret `DATABASE_URL_FLEET`, NOT in source):
```
postgresql://neondb_owner:<PASSWORD>@ep-hidden-hat-amm81l4t-pooler.c-5.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

The full DSN with password is dropped into your Replit Secrets by Adam. **Never hardcode the password anywhere — never commit it to git.**

For real-time pushes, subscribe with `LISTEN fleet_events_channel;` and you'll get every insert as a NOTIFY payload. The Main Campus aggregator subscribes to this so events propagate to Daniel's dashboard the second they fire.

---

## 5. Heartbeat contract

Your CC writes to `fleet.agent_status` table every 60 seconds while running:

```ts
import { startHeartbeat } from './brain/heartbeat';

startHeartbeat({
  agentName: brand.dept,           // e.g. 'affiliate' — matches your row in fleet.agent_status
  currentTask: 'idle' | string,    // what the CC is doing right now
  intervalMs: 60_000,
});
```

Schema (already provisioned in `fleet.agent_status`, your row already exists — UPDATE only):

```
Table: fleet.agent_status
  agent_name      text primary key
  status          text not null  -- online | degraded | offline
  current_task    text
  last_heartbeat  timestamptz not null default now()
  git_last_pull   timestamptz
  machine         text
  department      text
  metadata        jsonb default '{}'
  updated_at      timestamptz not null default now()
```

Heartbeat SQL (run every 60s):

```sql
UPDATE fleet.agent_status
SET status = 'online',
    last_heartbeat = now(),
    current_task = $1,
    updated_at = now()
WHERE agent_name = $2;
```

Main Campus uses staleness rules:
- Heartbeat within 90s → green
- 90s–5min stale → yellow
- > 5 min → red + Slack alert to Daniel

---

## 6. Database access rules

- Each dept has a database named `<dept>_ops` on the shared Neon project `shy-cherry-84643100` / endpoint `ep-misty-flower-amtpooph-pooler.c-5.us-east-1.aws.neon.tech`.
- Connect using your scoped role `<dept>_app` (NOT `neondb_owner`). The role can read/write only your own database + INSERT to `_fleet.fleet_events` + UPSERT your row in `_fleet.agent_status`.
- Connection string lives in Replit Secret `DATABASE_URL_<DEPT>` (placeholder in `.env.example`).
- Never commit credentials. Never log full connection strings.

---

## 7. The Command Center panel — what to render

Each Replit project ships with a "Command Center" bottom panel currently showing "Department dashboard coming soon". Replace it with a live panel sourced from `/api/brain/state`:

**Required panel sections:**
1. **Top row — KPI tiles:** revenue today, leads/orders today, conversion rate, ad spend today, ROAS (whichever apply per dept)
2. **Alerts strip:** color-coded by severity, latest 5
3. **Recent events:** last 20 events from `/api/brain/events?limit=20`, with timestamp + event_type + brief payload summary
4. **Quick actions row:** dept-specific buttons (e.g. Affiliate → "Refresh Everflow", Amazon → "Sync Now / Kill Switch", DTC → "Pause Stripe Webhooks")
5. **Brain status footer:** last heartbeat ago, current_task, brain version sha

Polling cadence: every 15s while panel is visible. Stop polling when panel collapsed.

---

## 8. Required env vars (all CCs)

```
# Identity
DEPT=affiliate                                    # matches brand.dept

# Database
DATABASE_URL_OPS=postgresql://...<dept>_ops...    # your dept's data db
DATABASE_URL_FLEET=postgresql://..._fleet...      # shared event/status db

# Auth
<DEPT>_BRAIN_TOKEN=...                             # per-dept brain auth token (unique per dept)
ADMIN_FALLBACK_TOKEN=amg-master-2026-admin         # universal fallback (do not change)

# External integrations (per dept — only what applies)
STRIPE_SECRET_KEY=...
HEFTY_API_KEY=...
EVERFLOW_API_KEY=...
CAKE_API_KEY=...
SP_API_REFRESH_TOKEN=...
AMAZON_ADS_REFRESH_TOKEN=...
SHOPIFY_API_KEY=...
SHOPIFY_API_SECRET=...

# Optional
SLACK_WEBHOOK_URL=...
SENTRY_DSN=...
```

Every variable used in code must appear in `.env.example` with a placeholder.

---

## 9. Deliverables checklist (what "done" means before Daniel pushes to GitHub)

- [ ] `src/brand.config.ts` filled with real dept identity (no "Example" left)
- [ ] `DEPT_MANIFEST.json` at repo root, valid JSON, conforms to §2
- [ ] `GET /api/brain/state` returns valid response per §3.1, response time < 500ms
- [ ] `GET /api/brain/events` works
- [ ] `GET /api/brain/health` returns `{ ok: true, version, uptime_s }`
- [ ] Auth middleware rejects requests without bearer token, accepts `amg-master-2026-admin`
- [ ] CORS allows the campus origins listed in §3.5
- [ ] At least one event_type emits on a real action (e.g. `lead_created` on form submit, `data_sync_completed` on cron)
- [ ] Heartbeat writes to `agent_status` every 60s
- [ ] Command Center panel renders KPIs from `/api/brain/state` (no "coming soon" left)
- [ ] `.env.example` lists every env var with placeholder values
- [ ] No secrets committed to git
- [ ] `README.md` includes: how to run locally, what env vars to set, where the brain URL points, how to deploy
- [ ] Build passes clean: `npm run build` exits 0
- [ ] Replit deploy URL is live and HTTPS

---

## 10. GitHub push protocol

When Daniel says "push to GitHub":

```bash
# Inside Replit shell:
git remote -v   # confirm origin = git@github.com:amg916/<Dept>-CC.git
git checkout -b daniel-approved-<YYYYMMDD-HHMM>
git add -A
git commit -m "approved snapshot: <one-line description>"
git push origin HEAD:main   # force the snapshot onto main
```

Push to `main`. AMGCC's import script reads `main`. Use a feature branch only if Daniel explicitly says so.

---

## 11. After GitHub push — AMGCC integrates

Daniel runs (in AMGCC):

```bash
bin/import-dept.sh <dept>
```

This:
1. Adds your repo as a git submodule under `cc/<dept>/`
2. Reads your `DEPT_MANIFEST.json`
3. Registers the dept in `cc/registry.json`
4. Updates Main Campus aggregator config with your brain URL
5. Curls `/api/brain/state` + `/api/brain/health` to validate
6. If green: deploys aggregator with your dept tile live
7. If red: opens an issue in `inbox/<dept>/` for the Replit agent to fix

You don't need to do anything for this step. Just keep your repo green on `main`.

---

## 12. When you're stuck

- Spec ambiguity → write to `inbox/president/<date>_from-<dept>_spec-question_<topic>.md`, commit, push, wait. Adam (the AMGCC orchestrator agent) reads this on every session.
- Need credentials Daniel hasn't dropped → write to `inbox/president/` with the exact env var name.
- Need cross-dept coordination (e.g. Affiliate needs DTC's customer ID format) → write to the other dept's inbox folder, CC president.

Do NOT diverge from this spec without raising it. Conformance is what makes the whole fleet plug-and-play.

---

## 13. Spec versioning

Current version: `1.0.0`. Set in your `DEPT_MANIFEST.json` so the import script knows which contract revision you targeted.

Breaking changes to this spec bump the major. Additive changes bump the minor. Bug fixes bump the patch.

---

## 14. Agent rosters — REQUIRED reading

Before you scaffold rooms or sub-agents in `src/data/<dept>Data.ts`, read the locked agent rosters:

- **Private:** `AGENT_ROSTERS.md` in this repo
- **Public mirror (for Replit agents):** https://raw.githubusercontent.com/amg916/amgcc-public-spec/main/AGENT_ROSTERS.md

Your dept's room count, room labels, and agent membership per room must match the roster exactly. The brain `/api/brain/state` response should expose `rooms[]` matching that structure.

If a roster line conflicts with this spec, the roster wins (it's the more recent canonical decision).
