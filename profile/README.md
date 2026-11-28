# Bitumland

Curated U.S. outlet deals for shoppers in Georgia — pairing a **retro-arcade storefront** ([bitumland.app](https://bitumland.app)) with a **multi-agent LangGraph deal intelligence engine** built for a no-return, cross-border mediator model.

---

## Repositories

| Repository | Role | Tech Stack |
| --- | --- | --- |
| **[`bitumland-app`](https://github.com/bitumland/bitumland-app)** | Retro-arcade GE/EN storefront, search, exact-size price alerts, Bitum Coins loyalty ledger, cart, and bank-transfer checkout. | React 19, TanStack Start, Tailwind CSS 4, Redis 8 (AOF), PostgreSQL 19, NATS JetStream, Nginx |
| **[`bitum-agent`](https://github.com/bitumland/bitum-agent)** | Standalone 5-agent LangGraph deal engine: true-to-size fit analysis, fake-MSRP detection, quality checks, 300 GEL Georgia customs scoring, and zero-LLM hourly stock rechecks. | Python 3.12, LangGraph, LangChain, Gemini 4 Hydrogen, Pydantic v2, PostgreSQL verdict cache, Docker |

---

## Key Customer Features

- **Bitum Coins:** Loyalty system backed by an immutable PostgreSQL `coin_ledger`. New accounts receive a **+50 Coin** welcome bonus, confirmed orders earn **1 Coin per $1 spent**, and **250 Coins** redeem a **0% service fee pass** (up to $15 off) at checkout.
- **Exact-Size Price Alerts:** Shoppers can watch specific products and sizes and get notified automatically when prices drop or target stock appears.
- **Georgia Landed-Cost & Customs Transparency:** Every deal factors in U.S.-to-Georgia air-freight estimates and flags the **300 GEL** Georgian customs duty threshold before checkout.

---

## Platform Architecture

```mermaid
flowchart LR
    subgraph Outlets["US Outlets"]
        Shopify["Shopify Outlets\n(Shoe Palace, WSS, Hat Club,\nVera Bradley, BaubleBar, ...)"]
    end

    subgraph Agent["bitum-agent (Python · LangGraph · Docker)"]
        Discover["discover (every 6h)\n5-Agent Parallel Graph\n+ Gemini 4 Hydrogen"]
        Recheck["recheck (hourly)\nZero-LLM Stock & Price Refresh"]
        Cache[("PostgreSQL\nModel Verdict Cache")]
        Discover <--> Cache
    end

    subgraph App["bitumland-app (TanStack Start · Docker Compose)"]
        FeedsAPI["GET /api/catalog-feeds\n(Bearer token)"]
        Importer["scripts/catalog-import.ts\n(Zod catalogInputSchema)"]
        Redis[("Redis 8 (AOF)\nCatalog · Insights · Search · Cart")]
        PG[("PostgreSQL 19\nUsers · Orders · Coin Ledger · Feeds · Shipping")]
        NATS["NATS JetStream\nCheckout & Price-Alert Workers"]
        Web["Nginx + SSR Storefront\n(GE / EN · bitumland.app)"]
    end

    Ops["Telegram Ops Chat\n(Orders + Agent Run Summaries)"]

    PG --> FeedsAPI
    FeedsAPI -->|"Active feed rules"| Discover
    Shopify -->|"/products.json"| Discover
    Shopify -->|"/products/*.json"| Recheck
    Discover -->|"CatalogSnapshot NDJSON\n(with fit & customs insights)"| Importer
    Recheck -->|"Updated stock & prices"| Importer
    Importer --> Redis
    Redis --> Web
    PG --> Web
    NATS --> Ops
    Discover --> Ops
    Recheck --> Ops
```

### 5-Agent Deal Pipeline vs. Storefront Workers

- **`bitum-agent` (Ingestion & Evaluation):** Runs five specialized LangGraph agents covering **fit predictability**, **real-discount / fake-MSRP verification**, **quality & defect screening**, **300 GEL Georgia customs & air-freight estimation**, and **Georgian/English merchandising**. It communicates with `bitumland-app` strictly via HTTP (`GET /api/catalog-feeds`) and `CatalogSnapshot` NDJSON piped into `scripts/catalog-import.ts` (plus a shared PostgreSQL verdict cache).
- **NATS JetStream (Storefront Background Jobs):** Used exclusively inside `bitumland-app` for asynchronous storefront workers (`checkout:notifications` and `price:alerts`), keeping deal discovery completely decoupled from order and alert processing.

---

## How to Run Both Repositories Together (Option A — Same VPS)

The two repositories stay completely decoupled and communicate over two narrow contracts:
1. **Feed Pull:** `bitum-agent` fetches active US store rules from `bitumland-app`'s `GET /api/catalog-feeds` using a shared `BITUMLAND_CONFIG_TOKEN`.
2. **NDJSON Pipe:** `bitum-agent` emits `CatalogSnapshot` NDJSON (including structured `insights` for Coin-Gold trust badges and Georgian/English fit tips) and pipes it into `bitumland-app`'s `scripts/catalog-import.ts`.

### 1. Start the Storefront (`bitumland-app`)

```sh
git clone https://github.com/bitumland/bitumland-app.git /srv/bitumland-app
cd /srv/bitumland-app
# Configure .env.production (including BITUMLAND_CONFIG_TOKEN >= 32 chars)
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
docker compose run --rm bitum-agent discover https://bitumland.app/api/catalog-feeds \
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
| `DATABASE_URL` | Both | PostgreSQL connection (storefront orders/feeds + `bitum-agent` 14-day model verdict cache). |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Both | Sends checkout notifications from `bitumland-app` and discovery/recheck run summaries from `bitum-agent`. |

---

## Roadmap

- **Deal Intelligence (`bitum-agent`):** Expand U.S. outlet coverage, refine multi-agent fit and real-discount scoring, and automate freight-forwarder rate syncing.
- **Checkout & Operations (`bitumland-app`):** Streamline bank-transfer payment verification and warehouse shipping-rule management to reduce manual ops overhead as order volume grows.
- **Customer Experience:** Deepen Bitum Coins perks, improve exact-size alert responsiveness, and expand Georgian/English product insights.
