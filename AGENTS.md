# Zymbio Project

## Branches

- **Zymbio (parent)**: `main`
- **zymbio-shopify (submodule)**: `develop` (default working branch)

All development happens on `develop` unless explicitly stated otherwise.

## Structure

Monorepo using **Git Submodules**. Each major component lives in its own repository.

```
Zymbio/                         branch: main
├── .gitmodules
└── shopify/
    └── zymbio-shopify/         branch: develop → github.com/Alejandro2310/zymbio-shopify.git
```

## Submodule Workflow

```bash
# Clone with submodules
git clone --recurse-submodules <repo-url>

# Update submodules after clone
git submodule update --init --recursive

# Work inside submodule (always on develop)
cd shopify/zymbio-shopify
git checkout develop
git pull origin develop

# Push submodule changes, then update parent
cd ../..
git add shopify/zymbio-shopify
git commit -m "Update zymbio-shopify submodule"
```

## shopify/zymbio-shopify

**Stack:** Remix (React Router v7) + Shopify App + Supabase

### Commands (run from `shopify/zymbio-shopify/`)

```bash
npm run dev              # Start Shopify app dev server
npm run build            # Build for production
npm run deploy           # Deploy to Shopify
npm run typecheck        # Run TypeScript checks

# Supabase (for Edge Functions)
supabase start           # Start local dev (API :54321, DB :54322, Studio :54323)
supabase stop            # Stop local dev
supabase db reset        # Reset local DB (runs migrations + seed)
supabase functions serve # Serve edge functions locally
supabase functions deploy <function-name>  # Deploy single function
```

### Project Structure

```
shopify/zymbio-shopify/
├── app/                          # Remix app (React Router v7)
│   ├── routes/                   # File-based routing
│   │   ├── app.dashboard.tsx     # Main dashboard
│   │   ├── app.deactivate.tsx    # Deactivate flow
│   │   ├── auth.$.tsx            # Auth callback
│   │   ├── webhooks.*            # Shopify webhooks handlers
│   │   └── api.proxy.$.tsx       # Proxy to Supabase
│   ├── services/
│   │   └── supabase.server.ts    # Supabase client (server-side)
│   ├── models.shpfShop.server.ts # Shop data model
│   └── shopify.server.ts         # Shopify auth/config
├── extensions/
│   └── storefront-tracking/      # Shopify theme extension
│       ├── assets/               # Tracking scripts
│       └── blocks/               # Theme blocks
├── supabase/                     # Supabase Edge Functions
│   └── functions/                # Deno edge functions
├── shopify.app.toml              # Shopify app config
└── package.json
```

### Shopify App Config

- **Client ID:** `96a25acbb0152f18f062b1388934bd56`
- **API Version:** `2026-04`
- **Scopes:** `read_orders,read_products,read_themes`
- **Webhooks:** `app/scopes_update`, `app/uninstalled`, `orders/create`

### Supabase Edge Functions

Located in `supabase/functions/`. Each function has its own `deno.json` and `.npmrc`.

| Function | JWT | Purpose |
|----------|-----|---------|
| **Session** | | |
| `session-store` | yes | Store/update Shopify session in `shopify_sessions` |
| `load-session` | no | Load session by ID |
| `delete-session` | no | Delete single session |
| `delete-sessions` | no | Delete all sessions for a shop |
| `sessions-by-shop` | no | Get all sessions for a shop |
| `update-session-scope` | no | Update session scope |
| **Shop** | | |
| `get-shop` | no | Get shop data |
| `upsert-shop` | no | Insert or update shop |
| `create-store` | yes | Create store record |
| `save-cuenta` | no | Save account info |
| `get-status` | no | Get shop status |
| **Orders** | | |
| `orders-create` | yes | Process Shopify `orders/create` webhook (idempotent) |
| `check-zt` | yes | Zymbio tracking status check |
| **Dashboard** | | |
| `dashboard-stats` | yes | Main dashboard stats |
| `dashboard-stats-dashboard` | yes | Dashboard-specific stats |
| `dashboard-stats-marketers` | yes | Marketer dashboard stats |
| `dashboard-stats-cuenta` | yes | Account stats |
| **Tracking** | | |
| `send-params` | yes | Receives tracking params (check, last_visit, ref) → inserts to Supabase |
| `magic-login` | no | Magic link authentication |
| `hello-world` | yes | Test function |

Shared code: `supabase/functions/_shared/`
- `supabaseBBDD.ts` — `insertIntoSupabase()`, `checkMatch()` helpers
- `cors.ts` — CORS utilities (`handleOptions()`, `json()`)

### Environment Variables (Supabase secrets)

Required: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`

Set via: `supabase secrets set KEY=value`

### Current DB Tables (v1)

- `shopify_sessions` — Shopify OAuth session storage
- `tiendas` — Store records
- `marketers` — Affiliate/marketer records
- `relations` — Maps ref codes to affiliates/campaigns
- `conversiones` — Matched orders (commissions)
- `orders_shopify` — Raw Shopify orders
- `incoming_requests` — Tracking events (ref captures)
- `visits_control` — Visit tracking
- `zt_check_status` — Check status logs

### Architecture (v2 - Multi-tenant, in progress)

See `supabase/migrations/zymbio-arquitectura-v2.md` for full design.

Key domains in v2:
1. **Identity** — `merchant_account`, `affiliate_program`, `commission_rate_history`
2. **Marketers** — `marketer_profile`
3. **Affiliations (M:N)** — `affiliation` (with composite FKs for multi-tenant integrity)
4. **Hot path** — `tracking_event` (partitioned, async validation)
5. **Cold path** — `order_event`, `commission_ledger` (composite FKs)
6. **Marts** — `daily_merchant_stats`, `daily_marketer_stats`, `monthly_marketer_totals`
7. **Infra** — `shopify.session`, `shopify.webhook_log`, `pending_change`, `notification`, `mart_refresh_queue`

### Key Patterns

- `insertIntoSupabase(table, record)` — generic insert in `_shared/supabaseBBDD.ts`
- `checkMatch(body)` — matches orders to refs via cart attribute or browser fingerprint
- `handleOptions(req)` / `json(data, status)` — CORS helpers in `_shared/cors.ts`
- Idempotency via `external_id` / `ON CONFLICT` in critical functions
- All edge functions use `SUPABASE_SERVICE_ROLE_KEY` (bypass RLS)

### Testing

```bash
# Use test.http with REST Client extension in VS Code
# Or curl directly:
curl -X POST http://127.0.0.1:54321/functions/v1/hello-world \
  -H "Authorization: Bearer <anon_key>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test"}'
```

### Project Reference

- **Supabase Project ID:** fqcvvqfpoeemflbcsprm
- **Repo:** github.com/Alejandro2310/zymbio-shopify

## MCP Configuration

Supabase MCP is configured in `opencode.json` for database access and management.

### Remote (Production)
```json
{
  "mcp": {
    "supabase": {
      "type": "remote",
      "url": "https://mcp.supabase.com/mcp?project_ref=fqcvvqfpoeemflbcsprm"
    }
  }
}
```

### Local (Development)
When running `supabase start`, add to `opencode.json`:
```json
{
  "mcp": {
    "supabase-local": {
      "type": "remote",
      "url": "http://localhost:54321/mcp",
      "enabled": false
    }
  }
}
```

First use requires OAuth authentication via browser.

### Available Tools
- `list_tables` — List all tables in the database
- `execute_sql` — Run raw SQL queries
- `apply_migration` — Apply SQL migrations
- `list_extensions` — List Postgres extensions
- `generate_types` — Generate TypeScript types from schema

## Agent Skills

Supabase skills installed in `.agents/skills/`:

- **supabase** — Core Supabase patterns, edge functions, auth, storage
- **supabase-postgres-best-practices** — Schema design, indexing, RLS, performance

Use these skills when working with Supabase features.
