# Bitumland

Curated U.S. outlet deals for shoppers in Georgia — pairing a **retro-arcade storefront** ([bitumland.com](https://bitumland.com)) with a **multi-agent LangGraph deal intelligence engine** and an automated **Telegram merchant fulfillment pipeline** built for a cross-border mediator model with no customer returns.

---

## Platform Architecture

```mermaid
flowchart TB
    subgraph Clients["Shoppers & Operators"]
        Browser["Shopper Browser\n(GE / EN Storefront)"]
        Telegram["Telegram Operator Bot\n(Private Fulfillment Chat)"]
    end

    subgraph Edge["Edge & Ingress"]
        Nginx["Nginx Reverse Proxy\n(TLS 1.3 · Gzip · Cache · Rate Limiting)"]
    end

    subgraph Platform["Bitumland Monorepo (bitumland/bitumland)"]
        Frontend["frontend (:3000)\nReact 19 · TanStack Router\nTailwind CSS 4 · Retro-Arcade UI"]
        Auth["auth (:3002)\nBetter Auth · Email OTP\nSession Validation RPC"]
        Backend["backend (:8080)\nGo 1.27 API (Chi)\nCatalog · Cart · Keepz Checkout"]
        Workers["bitumland-worker\nGo Background Workers:\n• Telegram Fulfillment\n• Price Alert Scanner\n• Checkout Recovery"]
        Agent["bitum-agent\nPython 3.15 · LangGraph · Gemini\nDeal Scout · Hourly Recheck · Forwarders"]

        subgraph Storage["State & Event Streaming"]
            Redis[("Redis 8 (AOF)\nCatalog Search · Carts\nSession Cache")]
            Postgres[("PostgreSQL 19\nUsers · Orders · Coins\nWatches · Fulfillment Jobs\nForwarders · Verdict Cache")]
            NATS[("NATS JetStream\npaid-order · price-watch-email")]
        end
    end

    subgraph External["External Services"]
        Outlets["5 US Shopify Outlets\nShopWSS · Gymshark · Hat Club\nVera Bradley Outlet · BaubleBar"]
        Keepz["Keepz Payment Gateway"]
        NBG["National Bank of Georgia\n(Live USD/GEL FX)"]
        Forwarders["Georgian Forwarders\n(Tariffs & Flights)"]
    end

    Browser -->|HTTPS| Nginx
    Nginx -->|Static Assets| Frontend
    Nginx -->|"/api/auth/*"| Auth
    Nginx -->|"/api/* · sitemap · robots"| Backend

    Backend -->|"/internal/session"| Auth
    Backend -->|Search & Cart| Redis
    Backend -->|Orders & Ledger| Postgres
    Backend -->|Publish Jobs| NATS
    Backend -->|Payment Links| Keepz

    Auth -->|Records| Postgres
    Auth -->|Session Cache| Redis

    Workers -->|Consume| NATS
    Workers -->|Job State| Postgres
    Workers -->|Bot API| Telegram

    Agent -->|Feeds & Import| Backend
    Agent -->|Verdict Cache| Postgres
    Agent -->|Catalog & Stock| Outlets
    Agent -->|Tariffs| Forwarders
    Agent -->|FX Rates| NBG
```

---

## Customer & Fulfillment Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Shopper
    participant Storefront as Storefront (React + Go API)
    participant Auth as Auth Service (Better Auth)
    participant Keepz as Keepz Gateway
    participant Worker as Fulfillment Worker
    actor Operator as Operator (Telegram)
    participant Outlet as US Outlet Store

    Note over Storefront,Outlet: Deal Intelligence: bitum-agent continuously evaluates deals and streams NDJSON to Redis Search
    
    Shopper->>Storefront: Browse verified deals & filter by exact size
    Shopper->>Auth: Sign in via 6-digit Email OTP or OAuth
    Shopper->>Storefront: Add exact variant to cart & prepare checkout
    Storefront-->>Shopper: Frozen quote in GEL (Item + Freight + Service Fee - Bitum Coins)
    
    Shopper->>Storefront: Click "Pay with Keepz"
    Storefront->>Outlet: Live pre-payment variant & price verification
    Storefront->>Keepz: Create Keepz payment link
    Shopper->>Keepz: Complete payment
    Keepz->>Storefront: Payment webhook confirmed
    
    Storefront->>Worker: Enqueue durable fulfillment job (Postgres + NATS)
    Worker->>Outlet: Verify variant & build pre-filled Shopify cart link
    Worker-->>Operator: Alert in private Telegram chat
    
    Operator->>Worker: /checkout <JOB_ID> & /address <JOB_ID>
    Operator->>Outlet: Place order with company card & customer's U.S. forwarder address
    Operator->>Worker: /confirm <JOB_ID> <RETAILER_ORDER_NO>
```

---

## Multi-Agent Deal Intelligence (`bitum-agent`)

Because returning items internationally is non-viable, every item undergoes a deterministic **No-Return-Risk Gate** before reaching shoppers:

```mermaid
flowchart LR
    Feed["5 US Warehouses\n(Collections & Feeds)"] --> Score["1. Score Offer\n• Markdown %\n• Estimated Weight\n• Landed Cost (GEL)\n• Customs Tier"]
    Score --> Evidence["2a. Evidence (Gemini)\n• Sizing predictability\n• Defect flags\n• KA/EN fit advice"]
    Score --> Compare["2b. Local Offers\n• Exact SKU match in Georgia\n• 24h validity check"]
    Evidence --> Gate["3. Publish Gate\nDeterministic Policy"]
    Compare --> Gate
    Gate -->|"Verified Fit & Deal"| Catalog["Publish to Catalog\n(deals.ndjson)"]
    Gate -->|"Competing Price / Weak %"| Watch["Track in Watch List\n(watch.ndjson)"]
    Gate -->|"Risky Fit / Defect"| Hold["Hold / Reject"]
```

- **Zero-LLM Hourly Rechecks:** Live stock and price refreshes run every hour without LLM calls, preserving token budget and generating tombstones for retired warehouses.
- **5 Curated Warehouses:** ShopWSS (footwear), Gymshark (apparel), Hat Club (fitted hats), Vera Bradley Outlet (bags), and BaubleBar (jewelry).
- **Customs Transparency:** Automatically flags items approaching or exceeding Georgia's **300 GEL** customs duty threshold.

---

## Repository Index

| Repository | Description | Documentation |
|---|---|---|
| **[`bitumland/bitumland`](https://github.com/bitumland/bitumland)** | Unified monorepo containing `frontend`, `backend` (Go), `auth` (Better Auth), `agent` (Python), `shared`, and `deploy` | [Main README](https://github.com/bitumland/bitumland/blob/main/README.md) |
| **[`bitumland/.github`](https://github.com/bitumland/bitumland/tree/main)** | Organization profile and platform overview | — |

### Monorepo Workspaces (`bitumland/bitumland`)
- **[`frontend/`](https://github.com/bitumland/bitumland/tree/main/frontend)** — React 19, Vite, TanStack Router, TanStack Query, Tailwind CSS 4.
- **[`backend/`](https://github.com/bitumland/bitumland/tree/main/backend)** — Go 1.27 Chi API, Redis Search catalog, Keepz checkout, NATS workers, and Telegram fulfillment bot.
- **[`auth/`](https://github.com/bitumland/bitumland/tree/main/auth)** — Better Auth microservice with 6-digit email OTP, PostgreSQL, and Redis session cache.
- **[`agent/`](https://github.com/bitumland/bitumland/tree/main/agent)** — Python 3.15 LangGraph deal scout, Shopify adapters, forwarder scraper, and Golden Eval suite.
- **[`shared/`](https://github.com/bitumland/bitumland/tree/main/shared)** — Shared TypeScript schemas, pricing calculators, and Georgian/English localization dictionaries.
- **[`deploy/`](https://github.com/bitumland/bitumland/tree/main/deploy)** — Production Docker Compose, Nginx TLS proxy, systemd timers, and Redis AOF persistence checks.
