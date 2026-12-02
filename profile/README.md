# Bitumland

Curated U.S. outlet deals for shoppers in Georgia — pairing a **retro-arcade storefront** ([bitumland.com](https://bitumland.com)) with a **multi-agent LangGraph deal intelligence engine** built for a no-return, cross-border mediator model.

---

## Repositories

| Repository | Role | Tech Stack |
| --- | --- | --- |
| **[`bitumland-app`](https://github.com/bitumland/bitumland-app)** | Retro-arcade GE/EN storefront, search, AuthSheet OTP/OAuth flow, exact-size price alerts, Bitum Coins loyalty ledger, cart, and bank-transfer checkout. | React 19, TanStack Start, Tailwind CSS 4, Redis 8 (AOF), PostgreSQL 19, NATS JetStream, Nginx |
| **[`bitum-agent`](https://github.com/bitumland/bitum-agent)** | Standalone 5-agent LangGraph deal engine: true-to-size fit analysis, fake-MSRP detection, quality checks, live NBG FX + 300 GEL customs scoring, isolated verdict cache, and zero-LLM hourly stock rechecks. | Python 3.15, LangGraph, LangChain, Gemini 4 Hydrogen, Pydantic v2, PostgreSQL verdict cache, Docker |

---

## Key Customer Features

- **Bitum Coins:** Loyalty system backed by an immutable PostgreSQL `coin_ledger`. New accounts receive a **+50 Coin** welcome bonus, confirmed orders earn **1 Coin per $1 spent**, and **250 Coins** redeem a **0% service fee pass** (up to $15 off) at checkout.
- **Exact-Size Price Alerts:** Shoppers can watch specific products and sizes and get notified automatically via SMTP when prices drop or target stock appears.
- **Georgia Landed-Cost & Customs Transparency:** Every deal factors in live National Bank of Georgia (NBG) USD/GEL rates, U.S.-to-Georgia air-freight estimates, and flags the **300 GEL** Georgian customs duty threshold before checkout.
- **Streamlined Auth & Checkout:** Modal/drawer `AuthSheet` sign-in with 6-digit email OTP, optional Google/Facebook OAuth, U.S. forwarding address validation, and bank-transfer checkout with frozen USD/GEL quotes.

---

## Platform Architecture

```mermaid
flowchart LR
    subgraph Outlets["US Outlets & FX"]
        Shopify["Shopify Outlets\n(Shoe Palace, WSS, Hat Club,\nVera Bradley, BaubleBar, ...)"]
        NBG["National Bank of Georgia\nOfficial USD/GEL Rate"]
    end

    subgraph Agent["bitum-agent (Python 3.15 · LangGraph · Docker)"]
        Discover["discover (every 6h)\n5-Agent Parallel Graph\n+ Gemini 4 Hydrogen"]
        FX["fx.py\nNBG FX Sync (15m TTL)"]
        Recheck["recheck (hourly)\nZero-LLM Stock & Price Refresh"]
        Cache[("PostgreSQL\nIsolated Verdict Cache\n& Price History")]
        Discover <--> Cache
        FX --> Discover
    end

    subgraph App["bitumland-app (TanStack Start · Docker Compose)"]
        FeedsAPI["GET /api/catalog-feeds\n(Bearer token)"]
        Importer["scripts/catalog-import.ts\n(Zod catalogInputSchema)"]
        Redis[("Redis 8 (AOF)\nCatalog · Insights · Search · Cart")]
        PG[("PostgreSQL 19\nUsers · Orders · Coin Ledger · Feeds · Shipping")]
        NATS["NATS JetStream\nCart Cleanup & Price-Alert Workers"]
        SMTP["SMTP Email\nOTP · Price Alerts"]
        Web["Nginx + SSR Storefront\n(GE / EN · bitumland.com)"]
    end

    Telegram["Telegram\n(S-Tier Deal Drops + Agent Run Summaries)"]

    PG --> FeedsAPI
    FeedsAPI -->|"Active feed rules + FX"| Discover
    NBG --> FX
    NBG --> Web
    Shopify -->|"/products.json"| Discover
    Shopify -->|"/products/*.json"| Recheck
    Discover -->|"CatalogSnapshot NDJSON\n(with fit & customs insights)"| Importer
    Recheck -->|"Updated stock & prices"| Importer
    Importer --> Redis
    Redis --> Web
    PG --> Web
    NATS --> Web
    Web --> SMTP
    Discover --> Telegram
    Recheck --> Telegram
```

### Customer & Order Lifecycle

```mermaid
sequenceDiagram
    participant Shopper as Shopper (GE / EN)
    participant App as bitumland-app (SSR + Redis + PG)
    participant NBG as NBG FX Rate
    participant Ops as Operator + bitum-agent

    Shopper->>App: Browse catalog, filter & pick exact size
    Shopper->>App: Sign in via AuthSheet (6-digit OTP or OAuth)
    Shopper->>App: Select U.S. forwarding address & toggle Bitum Coins
    App->>NBG: Fetch official USD/GEL rate
    App-->>Shopper: Freeze USD/GEL quote & bank-transfer instructions
    Ops->>Ops: Run `bitum-agent verify-sku` (<2s, 0 LLM tokens)
    Shopper->>Ops: Complete bank transfer for exact total
```

### 5-Agent Deal Pipeline vs. Storefront Workers

- **`bitum-agent` (Ingestion & Evaluation):** Runs five specialized LangGraph agents covering **fit predictability**, **real-discount / fake-MSRP verification**, **quality & defect screening**, **300 GEL Georgia customs & air-freight estimation**, and **Georgian/English merchandising**, gated by a deterministic `GatePolicy`. It communicates with `bitumland-app` via HTTP (`GET /api/catalog-feeds`) and `CatalogSnapshot` NDJSON piped into `scripts/catalog-import.ts` (plus a shared PostgreSQL verdict cache).
- **NATS JetStream (Storefront Background Jobs):** Used inside `bitumland-app` for asynchronous storefront workers (`checkout:notifications` for cart cleanup/expired drafts and `price:alerts` for watched SKU price drops), keeping deal discovery decoupled from order and alert processing.

---

## How to Run Both Repositories Together (Option A — Same VPS)

The two repositories stay completely decoupled and communicate over two narrow contracts:
1. **Feed Pull:** `bitum-agent` fetches active US store rules from `bitumland-app`'s `GET /api/catalog-feeds` using a shared `BITUMLAND_CONFIG_TOKEN`.
2. **NDJSON Pipe:** `bitum-agent` emits `CatalogSnapshot` NDJSON (including structured `insights` for Coin-Gold trust badges and Georgian/English fit tips) and pipes it into `bitumland-app`'s `scripts/catalog-import.ts`.

### 1. Start the Storefront (`bitumland-app`)

```sh
git clone https://github.com/bitumland/bitumland-app.git /srv/bitumland-app
cd /srv/bitumland-app
# Configure .env.production (including BITUMLAND_CONFIG_TOKEN >= 32 chars and SMTP_HOST)
docker compose --env-file .env.production -f docker-compose.prod.yaml up -d --build
```

### 2. Set Up the Deal Engine (`bitum-agent`)

```sh
git clone https://github.com/bitumland/bitum-agent.git /srv/bitum-agent
cd /srv/bitum-agent
cp .env.example .env
# Set GOOGLE_API_KEY, DATABASE_URL, BITUMLAND_CONFIG_TOKEN, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID
```

Run with **Docker** or **`uv`**:

```sh
# Option 1: Docker
docker compose build
docker compose run --rm bitum-agent eval
docker compose run --rm bitum-agent discover https://bitumland.com/api/catalog-feeds \
  | docker compose --env-file /srv/bitumland-app/.env.production \
      -f /srv/bitumland-app/docker-compose.prod.yaml \
      run --rm -T migrate node --import tsx scripts/catalog-import.ts

# Option 2: Host uv + automated systemd timers (6h discover + 1h zero-LLM recheck)
uv sync && uv run pytest && uv run bitum-agent eval
chmod +x deploy/sync-deals.sh deploy/recheck-deals.sh
sudo cp deploy/systemd/bitum-agent-*.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bitum-agent-discover.timer bitum-agent-recheck.timer
```

---

## Shared Configuration Between Both Repos

| Variable | Where Used | Purpose |
| --- | --- | --- |
| `BITUMLAND_CONFIG_TOKEN` | Both (`.env.production` & `.env`) | Shared 32+ char bearer token authorizing `bitum-agent` to read `/api/catalog-feeds`. |
| `DATABASE_URL` | Both | PostgreSQL connection (storefront orders/feeds + `bitum-agent` 14-day model verdict cache & price history). |

---

## Roadmap

- **Deal Intelligence (`bitum-agent`):** Expand U.S. outlet coverage, refine multi-agent fit and real-discount scoring, and automate freight-forwarder rate syncing.
- **Checkout & Operations (`bitumland-app`):** Streamline bank-transfer payment verification and warehouse shipping-rule management to reduce manual ops overhead as order volume grows.
- **Customer Experience:** Deepen Bitum Coins perks, improve exact-size alert responsiveness, and expand Georgian/English product insights.
