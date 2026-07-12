# YeNo (Alphax Market) — System Architecture

**Document scope:** End-to-end architecture of the current backend (`yeno-market-view`) and frontend (`yeno-market-fe`).
**Last updated:** July 2026

This document provides a system-level view of the YeNo platform. For package-level detail, refer to the following companion documents:

- Backend: [`yeno-market-view/docs/BACKEND_ARCHITECTURE.md`](../yeno-market-view/docs/BACKEND_ARCHITECTURE.md)
- Frontend: [`yeno-market-fe/docs/FRONTEND_ARCHITECTURE.md`](../yeno-market-fe/docs/FRONTEND_ARCHITECTURE.md)
- Trade flows: [`yeno-market-view/docs/TRADE_FLOWS.md`](../yeno-market-view/docs/TRADE_FLOWS.md)
- Polymarket order flow: [`yeno-market-view/docs/polymarket-market-order-flow.md`](../yeno-market-view/docs/polymarket-market-order-flow.md)

---

## Table of Contents

1. [System overview](#1-system-overview)
2. [Repository layout](#2-repository-layout)
3. [High-level architecture](#3-high-level-architecture)
4. [Backend — yeno-market-view](#4-backend--yeno-market-view)
5. [Frontend — yeno-market-fe](#5-frontend--yeno-market-fe)
6. [Core domain flows](#6-core-domain-flows)
7. [Data model](#7-data-model)
8. [Realtime](#8-realtime)
9. [Authentication and wallets](#9-authentication-and-wallets)
10. [Environments and deployment](#10-environments-and-deployment)
11. [Supporting services](#11-supporting-services)
12. [Code reference index](#12-code-reference-index)

---

## 1. System overview

YeNo is a prediction-market product composed of the following surfaces:

| Surface | Role |
|---------|------|
| **Native YeNo markets** | Solana Anchor program responsible for placing, matching, and settling orders on-chain |
| **Polymarket markets** | Mirrored Polymarket CLOB markets (Polygon) traded within the application |
| **Promo trading** | Promotion-funded Polymarket legs executed via the platform wallet and an internal ledger |
| **Rewards / referrals / affiliate** | Tasks, Knockout, invite bonuses, and partner dashboards |
| **Admin** | The same frontend application served from `admin.yeno.trade` |

The repository root does not define a monorepo workspace; each package is an independent Node/npm (or Bun) project. The live product consists of two primary applications and an on-chain program:

```
Browser (yeno.trade / admin.yeno.trade)
        │  REST + WebSocket
        ▼
yeno-market-view  (Express API + workers + WS)
        │
        ├── PostgreSQL (Prisma)
        ├── Redis (cache / pub-sub / intents)
        ├── Solana RPC + yeno-program
        ├── Polymarket CLOB / Gamma / Data API
        ├── Privy, Helius, Chainlink, Meld, and other integrations
        └── Optional HK promo CLOB relay
```

### Environments

| Environment | Frontend | API |
|-------------|----------|-----|
| Production | `https://yeno.trade` | `https://api.yeno.trade` |
| Staging | `https://staging.yeno.trade` | `https://api-staging.yeno.trade` |
| Admin | `https://admin.yeno.trade` | Same API as production |
| Local | Vite `:5173` | Express `:3001` |

---

## 2. Repository layout

| Path | Purpose |
|------|---------|
| **`yeno-market-view/`** | Primary backend — Express API, WebSockets, Prisma, and background workers |
| **`yeno-market-fe/`** | Primary frontend — Vite + React application (user app and admin UI) |
| **`yeno-program/`** | Solana Anchor program providing on-chain matching and settlement |
| **`polymarket-dashboard/`** | Internal Vercel-hosted builder fee and trade dashboard (operations use only) |
| **`yeno-market-fe-pnl-source/`** | Frontend snapshot retained as a historical PnL reference |
| **`yeno-market-view-pr-fifo/`** | Backend snapshot preserving the FIFO PR lineage |
| **`docs/`** | Cross-cutting operational notes, including this architecture document |
| `userguide-push/`, `screens/`, static HTML | Marketing and design assets |

---

## 3. High-level architecture

```mermaid
flowchart TB
  subgraph Clients
    WEB[yeno-market-fe<br/>yeno.trade]
    ADM[Admin UI<br/>admin.yeno.trade]
  end

  subgraph Backend["yeno-market-view"]
    API[Express REST]
    WS[WebSocket server]
    WORK[In-process workers]
    RELAY[promoClobRelayStandalone<br/>optional HK]
  end

  subgraph Data
    PG[(PostgreSQL)]
    RD[(Redis)]
  end

  subgraph Chains
    SOL[Solana + yeno-program]
    POLY[Polygon / Polymarket CLOB]
  end

  subgraph External
    PRIVY[Privy]
    HELIUS[Helius]
    CL[Chainlink / Binance]
    MELD[Meld]
    SM[SportsMonks]
  end

  WEB --> API
  WEB --> WS
  ADM --> API
  API --> PG
  API --> RD
  WS --> RD
  WORK --> PG
  WORK --> POLY
  WORK --> SOL
  API --> SOL
  API --> POLY
  API --> RELAY
  RELAY --> POLY
  API --> PRIVY
  API --> HELIUS
  API --> CL
  API --> MELD
  API --> SM
  WEB -->|sign Solana txs| SOL
  WEB -->|EIP-712 / Polygon| POLY
```

### Dual market model

The platform operates two market classes, plus a promotion-funded variant, each with a distinct execution path and portfolio treatment:

| Kind | Chain | Order path | Portfolio |
|------|-------|------------|-----------|
| Native YeNo | Solana | Build transaction → user signs → submit → match and settle | `Trade` / `Position` (on-chain and in the database) |
| Polymarket | Polygon | Browser CLOB client and/or platform CLOB → backend registration and synchronization | `Trade` with `source=POLYMARKET`; inventory synchronized |
| Promo (Polymarket) | Polygon | Debit `UserPromoBalance` → platform CLOB order | `isPromo` / `PolyPromoTrade`; excluded from FIFO PnL |

---

## 4. Backend — yeno-market-view

### 4.1 Technology stack

| Layer | Choice |
|-------|--------|
| Runtime | Node.js, TypeScript (ESM, NodeNext) |
| HTTP | Express 5 |
| ORM / Database | Prisma 5 → PostgreSQL |
| Cache / pub-sub | Redis (`ioredis`); setting `REDIS_DISABLED=1` substitutes a no-op client |
| Realtime | `ws`, mounted on the same HTTP server |
| Authentication | Privy (`@privy-io/node`), application JWT, and admin JWT with wallet whitelist |
| Validation | Zod |
| Solana | `@solana/web3.js`, `@solana/spl-token`, `@coral-xyz/anchor` |
| Polymarket | `@polymarket/clob-client-v2`, builder signing/relayer SDKs, `viem` |
| Configuration (production) | AWS SSM Parameter Store and Secrets Manager (RDS) |
| Jobs | In-process `setInterval` loops (no Bull or SQS dependency) |

### 4.2 Boot and entry points

| Entry | Command / file | Role |
|-------|----------------|------|
| Main API | `npm run dev` → `src/index.ts` | REST, WebSocket, and workers |
| Production start | `node --import ./dist/bootstrapDatabaseUrl.js ./dist/index.js` | Resolves `DATABASE_URL` from SSM/Secrets Manager, then starts the API |
| Indexer | `npm run indexer:poll` or `INDEXER_POLLER_ENABLED` | Applies on-chain match events |
| Promo relay | `src/promoClobRelayStandalone.ts` | Hong Kong–only CLOB relay (runs without database or workers) |

**Boot sequence (`src/index.ts`):**

1. Load `config` (`.env` locally; SSM in production)
2. Create the Express application, HTTP server, and WebSocketServer
3. Register middleware: request ID → CORS → helmet → morgan → JSON body parsing → rate limiter
4. Mount routers under `/api/*`, along with webhook and share routes
5. Start environment-gated workers (Polymarket sync, Up/Down, rewards cron, and others)
6. `listen(config.port)` — default port **3001**
7. On SIGTERM: stop workers, disconnect Prisma and Redis, and close the server

### 4.3 Directory structure

```
yeno-market-view/
├── src/
│   ├── index.ts                 # Express + WS + workers
│   ├── config.ts                # Typed env (single source of truth)
│   ├── bootstrapDatabaseUrl.ts  # Prod DB URL from Secrets Manager
│   ├── promoClobRelayStandalone.ts
│   ├── routes/                  # HTTP routers (handlers live here)
│   ├── middleware/              # Auth, CORS, rate limit, errors, idempotency
│   ├── lib/                     # Domain logic (matching, promo, referral, settlement)
│   ├── services/                # Integrations (Chainlink, SportsMonks, rewards, deposits)
│   ├── polymarket/              # CLOB trading, sync, promo, bridge, portfolio
│   ├── solana/                  # Anchor client, PDAs, IDL, place-order helpers
│   ├── indexer/                 # Helius / poller for MatchOrderResult
│   ├── knockout/                # Rewards Hub Knockout
│   └── websocket/               # Subscriptions + Redis fan-out
├── prisma/                      # schema.prisma + migrations + seeds
├── scripts/                     # Deploy, backfills, pipelines, SSM helpers
└── docs/                        # Architecture, security, trade runbooks
```

There is intentionally no separate controllers layer; route handlers invoke `lib/`, `services/`, and `polymarket/` modules directly.

### 4.4 API surface

The following routers are mounted in `src/index.ts`:

| Prefix | Router | Domain |
|--------|--------|--------|
| `/api/markets` | `routes/markets.ts` | Discovery, charts, live scores, market detail |
| `/api/crypto` | `routes/crypto.ts` | BTC/ETH price history |
| `/api/comments` | `routes/comments.ts` | Market comments |
| `/api/users` | `routes/users.ts` | Authentication sync, portfolio, referral/affiliate, withdrawals |
| `/api/trades` | `routes/trades.ts` | Native Solana orders, order book, and matching |
| `/api/trades/polymarket` | `routes/polymarketTrades.ts` | Polymarket CLOB, promo, bridge, redemption |
| `/api/admin` | `routes/admin.ts` + admin submodules | Operations console APIs |
| `/api/fraud` | `routes/fraud.ts` | Device fingerprints and fraud events |
| `/api/sports` | `routes/sports.ts` | Sports helpers |
| `/api/deposit` | `routes/deposit.ts` | Swap, cross-chain, and notification endpoints |
| `/api/withdraw` | `routes/withdraw.ts` | Withdrawal notification |
| `/api/transfer` | `routes/transfer.ts` | Transfer notification |
| `/api/meld` | `routes/meld.ts` | Fiat on-ramp and off-ramp |
| `/api/rewards` | `routes/rewards.ts` | Rewards Hub |
| `/api/knockout` | `routes/knockout.ts` | Knockout and X engagement |
| `/api/events` | `routes/events.ts` | Trading events and prizes |
| `/api/banners` | `routes/banners.ts` | Home banners and feed taxonomy |
| `/api/internal/promo-clob` | `routes/promoClobRelay.ts` | Service-to-service CLOB relay |
| `/api/share-trade`, `/share`, `/s/:code` | `routes/share.ts` | Open Graph and trade share cards |
| `/webhook` | `routes/webhook.ts` | Helius |
| `/webhook/privy` | `routes/privyWebhook.ts` | Privy user webhooks |
| `/ok`, `/health` | `index.ts` | Load balancer and deep health checks |

**Admin submodules** (mounted under `/api/admin`): affiliates, invites, events, banners, rewards hub, rewards leaderboards, and promo.

### 4.5 Request flow

```
Client
  → Load balancer
  → Express
       1. requestIdMiddleware
       2. CORS + helmet + morgan
       3. express.json (Privy webhook keeps rawBody)
       4. rateLimiter
       5. Router
            → authMiddleware | optionalAuth | adminAuth
            → idempotency / market rate limits (mutating trades)
            → Zod validation
            → Handler (routes/*)
                 → lib/* | services/* | polymarket/* | solana/*
                 → Prisma / Redis / external APIs / chain RPCs
            → { success: true, data } | throw AppError
       6. errorHandler → { success: false, error: { message, code, requestId } }
```

**Convention:** Feature code imports the typed `config` module rather than reading `process.env` directly.

### 4.6 Core backend modules

#### Polymarket

| Area | Path |
|------|------|
| Trading / CLOB clients | `src/polymarket/trading/` |
| Sync (markets, prices, fills, portfolio) | `src/polymarket/sync/` |
| Gamma / Data API helpers | `src/polymarket/api/` |
| Bridge deposit/withdraw | `src/polymarket/bridge/` |
| Background worker | `src/polymarket/worker.ts` |
| Promo trade lifecycle | `src/polymarket/promo/polyPromoTrade.ts` |
| Platform CLOB + HK relay client | `src/polymarket/promo/promoPlatformClob.ts` |
| Promo resolution PUSD payout | `src/polymarket/promo/transferPusdFromPlatformWallet.ts` |

The synchronization worker follows a dual-cadence pattern: a **fast** loop (approximately 2 seconds) refreshes order books and prices, while a **slow** loop (approximately 30 seconds) handles metadata, fills, portfolio synchronization, and promo reconciliation.

#### Native Solana trading

| Area | Path |
|------|------|
| HTTP | `routes/trades.ts` |
| Matching queue / planner | `lib/matchingQueue.ts`, `lib/matchPlanner.ts` |
| Settlement | `lib/settleForUser.ts`, `lib/onchainSettlement.ts` |
| Anchor / PDAs | `src/solana/` |
| Indexer | `src/indexer/poller.ts` + Helius webhook |

#### Promo, rewards, and referral

| Area | Path |
|------|------|
| Promo USD ledger | `lib/promoService.ts`, `lib/promoBalance.ts` |
| Invite friend bonus | `lib/inviteFriendBonus.ts` |
| Referrer milestones | `lib/inviteReferralRewards.ts` |
| Affiliate settings/stats | `lib/affiliateProgramSettings.ts`, `lib/affiliatePartnerStats.ts` |
| Rewards Hub | `services/rewards.service.ts`, `routes/rewards.ts` |
| Knockout | `src/knockout/` |

#### Portfolio

| Area | Path |
|------|------|
| User portfolio APIs | `routes/users.ts` (`/me/positions`, activity, and related endpoints) |
| Inventory / FIFO / PnL | `lib/tradeOpenInventory.ts`, `lib/portfolioShares.ts`, `lib/userLifetimePnl.ts` |
| Polymarket portfolio sync | `polymarket/portfolio.ts`, `polymarket/sync/portfolioInventory.ts` |

Promo trades are flagged with `isPromo` and excluded from standard FIFO aggregation.

### 4.7 Background workers

The following workers are started from `src/index.ts`. Unless otherwise noted, each is gated behind an environment variable:

| Worker | Notes |
|--------|-------|
| Polymarket sync | Enabled via `POLYMARKET_ENABLED` |
| Chainlink + Binance price relays | Supplies Up/Down pricing and charts |
| BTC/crypto Up/Down creation and maintenance | Creation cycle of approximately 2 seconds |
| Data archiver | Enabled via `ARCHIVAL_ENABLED` |
| Indexer poller | Enabled via `INDEXER_POLLER_ENABLED`, or run as a separate process |
| Privy reconcile | Repairs null wallet and email fields |
| Top holders snapshot | Enabled by default |
| Market yes-price 5m | Environment-gated |
| Auto-close position PDAs / auto-cancel orders | Environment-gated |
| Sponsor balance monitor | Emits a Slack alert when configured |
| Rewards Hub cron | Expires tasks; processes streaks, referrals, and period prizes |
| Leaderboard hourly refresh | Recomputes lifetime and Rewards Hub PnL and volume |

### 4.8 External integrations

| Integration | Use |
|-------------|-----|
| Polymarket CLOB / Gamma / Data API | Orders, order books, fills, and market metadata |
| Polymarket builder / relayer | Builder signing and attributed fees |
| Solana RPC + Anchor `yeno-program` | Native place, match, and settle operations |
| Helius | Program webhooks and optional RPC |
| Privy | Login, embedded wallets, and webhooks |
| Meld | Fiat on-ramp and off-ramp |
| Chainlink Data Streams | Live cryptocurrency ticks for Up/Down markets |
| Binance | Chart and settlement-aligned price streams |
| SportsMonks | Live scores and fixtures |
| Twitter/X | Knockout engagement |
| AWS SSM / Secrets Manager / RDS / S3 | Configuration, database credential rotation, and uploads |
| Kana / Alchemy / Xyralabs | Deposit swaps and balances |
| Google Translate | Admin market translation |
| Slack | Sponsor wallet low-balance alerts |

---

## 5. Frontend — yeno-market-fe

### 5.1 Technology stack

| Layer | Choice |
|-------|--------|
| UI | React 18 |
| Bundler | Vite 7 + `@vitejs/plugin-react-swc` |
| Language | TypeScript 5 |
| Routing | React Router v6 (`createBrowserRouter`) |
| Server state | TanStack Query v5 |
| Client state | React Context (`WalletContext`, `SessionContext`); no Redux or Zustand |
| Component library | shadcn/ui (Radix) + Tailwind CSS 3 + lucide-react |
| Authentication | Privy (`@privy-io/react-auth`) |
| Solana | `@solana/web3.js`, `@solana/spl-token`, `@solana/kit` |
| EVM | `viem` (deposits and Polymarket EIP-712 signing) |
| Polymarket | `@polymarket/clob-client-v2`, builder-relayer |
| Internationalization | i18next |
| Analytics | Mixpanel |
| Device / fraud | FingerprintJS |
| Package manager | Bun preferred (`bun.lockb`); CI typically uses `npm ci` |

### 5.2 Boot and provider stack

```
index.html
  → src/polyfills.ts          # Buffer shim (must be first)
  → src/main.tsx              # ThemeProvider + App
  → src/App.tsx
        PrivyProvider
          QueryClientProvider
            I18nQuerySync, MarketsRealtimeSync
            WalletProvider
              SessionProvider
                PortfolioWarmup, RewardsWarmup
                RouterProvider
                PostSignupReferralPrompt, ReferralBonusClaimPrompt
```

`App.tsx` implements two special short-circuits:

- On-ramp and off-ramp return paths bypass the full provider stack.
- When served from the dedicated admin hostname, `/` redirects to `/admin`.

### 5.3 Directory structure

```
yeno-market-fe/src/
├── App.tsx, main.tsx
├── pages/                 # Route screens (Portfolio, MarketDetail, Admin, and others)
├── components/            # Layout, feed, market, portfolio, admin, rewards, ui/
├── contexts/              # WalletContext, SessionContext
├── hooks/                 # Data/UX hooks (~48)
├── lib/                   # api.ts (API client), deposit/withdraw, analytics
├── features/
│   ├── polymarket/        # In-app CLOB, fund/withdraw, promo exits
│   ├── trading/           # usePlaceTrade (native)
│   ├── portfolio/
│   └── market-detail/
├── shared/                # Query keys, invalidation, realtime, signers
├── config/                # Country / features / languages
├── i18n/, locales/
└── assets/
```

### 5.4 Routes (user and admin)

| Route | Page | Notes |
|-------|------|-------|
| `/` | `Index` | Home feed (`StoryFeed` with market modal) |
| `/market/:id` | `MarketDetail` | Charts, order book, YeNo and Polymarket trading |
| `/portfolio` | `Portfolio` | Positions, open orders, activity, and promo — **authentication required** |
| `/updown` | `UpDown` | Short-window crypto Up/Down markets |
| `/live` | `Live` | Live sports |
| `/search`, `/saved` | Search / bookmarks | |
| `/rewards`, `/leaderboard` | Rewards Hub | |
| `/referrals` | Referrals | Invite program |
| `/affiliate` | Affiliate partner dashboard | |
| `/events/:slug` | Event landing | |
| `/profile` | Profile / settings | |
| `/admin/*` | Admin shell and tabs | Hostname-gated (`admin.yeno.trade`) |
| Legal | `/about`, `/privacy`, `/terms`, and related pages | |

Feature flags (Vite environment variables):

- `VITE_POLYMARKET_TRADING_ENABLED` — enables the Polymarket trading UI
- `VITE_POLY_PROMO_ENABLED` / `VITE_USE_POLY_PROMO` — enables promo-funded legs

### 5.5 State management and API client

```
Privy login
  → WalletContext.syncUser
  → POST /users/sync → YeNo JWT (sessionStorage: api_token)
  → apiClient (Bearer + Privy headers on mutating calls)
  → TanStack Query cache (shared/query/keys.ts)
  → WebSocket → invalidate / patch UI
```

**API base URL**

```ts
// src/lib/api.ts
const API_BASE_URL = import.meta.env.VITE_API_URL || "https://api.yeno.trade/api";
```

In local development, Vite proxies `/api` to `http://localhost:3001` (or the value of `VITE_API_PROXY_TARGET`).

**Request headers**

| Header | When applied |
|--------|--------------|
| `Authorization: Bearer <api_token>` | Authenticated requests |
| `X-Privy-Access-Token` | Non-GET requests, when set |
| `X-Privy-Identity-Token` | Non-GET requests, when set |
| `X-Request-Id` | All requests |
| `Idempotency-Key` | State-changing requests, when provided |
| `X-Language` | Current i18n language |

Response contract: `{ success, data }`; error responses are surfaced as `ApiRequestError`.

### 5.6 Key frontend modules

| Module | Role |
|--------|------|
| `lib/api.ts` | Central API client (large surface area) |
| `contexts/WalletContext.tsx` | Authentication, wallets, and balances |
| `features/trading/hooks/usePlaceTrade.ts` | Native Solana order placement flow |
| `features/polymarket/` | CLOB client, panels, fund/withdraw, redemption, and promo |
| `components/market/*` | TradingWidget, OrderBook, PriceChart, and related components |
| `pages/Portfolio.tsx` | Positions, open orders, and activity |
| `pages/Admin*.tsx` + `components/admin/*` | Operations UI |
| `hooks/useWebSocket.ts` | Shared WebSocket connection |

### 5.7 Frontend, backend, and chain interaction

```mermaid
flowchart LR
  UI[Pages / Components]
  QC[TanStack Query]
  API[apiClient]
  WC[WalletContext / Privy]
  PM[Polymarket feature]
  BE[yeno-market-view]
  SOL[Solana]
  POLY[Polygon CLOB]

  UI --> QC --> API --> BE
  UI --> WC
  UI --> PM
  WC -->|sign native trades / withdraws| SOL
  WC -->|EVM deposit + EIP-712| POLY
  PM -->|browser CLOB| POLY
  PM --> API
  BE --> SOL
  BE --> POLY
```

**Wallet model**

- **Embedded Solana wallet** — the canonical YeNo trading and USDC holding wallet
- **Embedded Ethereum wallet** — owner of the Polymarket deposit wallet and signer for EIP-712 CLOB orders
- **Login wallet** (Phantom, MetaMask, and similar) — serves exclusively as a deposit source; it is not the trading wallet

**Configuration invariant:** `VITE_COLLATERAL_MINT` must match the backend `COLLATERAL_MINT` value.

---

## 6. Core domain flows

### 6.1 Authentication

1. The user logs in via Privy (Google, wallet, Twitter, or email).
2. The frontend calls `POST /api/users/sync` with the Privy tokens.
3. The backend upserts the `User` record and returns a YeNo JWT.
4. The frontend stores the JWT in `sessionStorage`; subsequent calls use Bearer authentication.
5. An optional Privy webhook and a reconcile worker keep wallet and email fields consistent.

### 6.2 Native Solana trade

1. The frontend invokes `usePlaceTrade` → `POST /api/trades/build-place-order-tx`.
2. The backend builds an unsigned transaction and stores the intent in Redis.
3. The user signs the transaction with the embedded Solana wallet.
4. The frontend calls `POST /api/trades/submit-tx`, and the backend broadcasts the transaction.
5. A `Trade` record is created in the PENDING state; the matching queue, indexer, and Helius apply fills.
6. Settlement and position updates flow through the on-chain program and the database.

### 6.3 Polymarket trade

1. The user provisions a Polymarket wallet and eligibility via the `/api/trades/polymarket/*` endpoints.
2. The frontend places orders via the browser CLOB client (user-signed) and/or the platform path.
3. The backend registers the order and synchronizes fills and positions via the Polymarket worker.
4. Portfolio inventory is reconciled into the `Trade` and positions APIs.

### 6.4 Promo Polymarket trade

1. An authenticated user holds a promo balance (`UserPromoBalance`).
2. `POST /api/trades/polymarket/order` (promo path) reserves and debits promo USD.
3. A platform CLOB order is placed via `promoPlatformClob` (or through the HK relay when `POLY_PROMO_CLOB_RELAY_URL` is set).
4. The worker reconciles fills into `PolyPromoTrade` records and associated fills.
5. On market resolution, PUSD may be transferred from the platform wallet and the promo ledger is updated.
6. Promo legs are excluded from standard FIFO portfolio PnL.

### 6.5 Deposit and withdrawal

- **Same-chain Solana** — SPL transfer with notification
- **Cross-chain / aggregator** — backend-generated quotes (Kana-backed) signed by the frontend
- **Fiat** — Meld sessions (`/api/meld`) with on-ramp and off-ramp return pages
- **Polymarket bridge** — pUSD deposit and withdrawal under the Polymarket routes

### 6.6 Referral and rewards

- Invite attribution occurs at signup (the URL is captured before the OAuth redirect).
- The friend welcome bonus is gated on matched volume (`inviteFriendBonus`).
- Referrer starter and pro milestones are handled by `inviteReferralRewards`.
- The Rewards Hub encompasses tasks, streaks, Knockout, and leaderboard prizes.
- The affiliate partner dashboard operates independently of user invites.

---

## 7. Data model

The source of truth is `yeno-market-view/prisma/schema.prisma` (approximately 116 migrations).

| Domain | Key models |
|--------|------------|
| Identity | `User` (Privy ID; Solana, EVM, and Polymarket wallets; referral fields; PnL columns) |
| Markets | `Market`, `MarketOutcomeLabel`, price snapshots, yes-price-5m, top holders, auto-market configurations |
| Trading | `Trade`, `TradeFill`, `Order`, `OrderGroup`, `TradeMatch`, `MatchingLog`, `Position` |
| Promo | `UserPromoBalance`, `UserPromoClaimHistory`, `PolyPromoTrade`, `PolyPromoTradeFill` |
| Money movement | `DepositAttempt`, `WithdrawAttempt`, `Transfer`, `OnrampAttempt`, `OfframpAttempt` |
| Affiliate / invite | `AffiliatePartner*`, `UserAffiliateAttribution`, `AffiliateProgramSettings`, `UserInviteReferrerStats`, `UserInviteReferralProgress`, `UserInviteReferralMarketVolume` |
| Rewards | `RewardTask`, `UserRewardProgress`, `TradingEvent`, prize tiers, `RewardsHub*`, Knockout, engagement submissions |
| Operations / fraud | `AdminWalletWhitelist`, `AdminActivityLog`, `DeviceFingerprint`, `FraudEvent`, `IndexerTxApplied` |
| Content | `Comment*`, `HomeBanner`, home feed ranks/categories, `TradeShare` |

The fields `Trade.source`, `isPromo`, and `placedViaPlatform` distinguish native, Polymarket, and promo trades.

---

## 8. Realtime

| Path | Mechanism |
|------|-----------|
| Server | `src/websocket/`, served on the same HTTP port as REST |
| Multi-instance | Redis pub/sub fan-out |
| Client | Module-level shared WebSocket (`useWebSocket` + `MarketsRealtimeSync`) |
| Channels | Market books and prices (`market:*`) plus user-scoped updates |
| Feeds | Chainlink and Binance ticks relayed into the WebSocket for Up/Down markets |

WebSocket URL: `VITE_WS_URL`, defaulting to `ws://localhost:3001` locally and `wss://api.yeno.trade` in production.

---

## 9. Authentication and wallets

```mermaid
sequenceDiagram
  participant U as User
  participant FE as yeno-market-fe
  participant P as Privy
  participant BE as yeno-market-view

  U->>FE: Login
  FE->>P: Auth (OAuth / wallet / email)
  P-->>FE: Privy tokens + embedded wallets
  FE->>BE: POST /api/users/sync
  BE->>BE: Upsert User
  BE-->>FE: YeNo JWT
  FE->>FE: sessionStorage api_token
  FE->>BE: Authenticated API (Bearer)
```

| Actor | Authentication mechanism |
|-------|--------------------------|
| End user | Privy → JWT (`authMiddleware`) |
| Admin | Admin login JWT plus wallet whitelist (`adminAuthMiddleware`) |
| Promo CLOB relay | Internal service authentication on `/api/internal/promo-clob` |
| Webhooks | Helius and Privy (Svix) signature verification |

---

## 10. Environments and deployment

### Frontend (`yeno-market-fe`)

| Script | Action |
|--------|--------|
| `npm run dev` / `bun dev` | Vite development server on `:5173` |
| `npm run build` | Vite build with prerendering |
| CI | GitHub Actions → S3 + CloudFront |

| Branch | Deploy target |
|--------|---------------|
| `staging` | `staging.yeno.trade` → `api-staging.yeno.trade` |
| `main` | `yeno.trade` → `api.yeno.trade` |

### Backend (`yeno-market-view`)

| Script | Action |
|--------|--------|
| `npm run dev` | nodemon + tsx |
| `npm run build` | prisma generate + tsc + assets/IDL copy |
| `npm start` | Bootstraps the database URL, then runs `dist/index.js` |

Production configuration is stored in AWS SSM under `YENO_SSM_PREFIX` (for example `/yeno/api/`; staging uses `/yeno/staging/`). Explicitly set environment variables take precedence over SSM values. For offline operation, set `YENO_DISABLE_SSM=1`.

### Local development pairing

1. Start PostgreSQL and, optionally, Redis.
2. In `yeno-market-view`, configure `.env` with `DATABASE_URL`, `JWT_SECRET`, and Solana keys; set `REDIS_DISABLED=1` if Redis is not running.
3. In `yeno-market-fe`, configure `.env` with `VITE_PRIVY_APP_ID` and `VITE_API_URL`, or proxy to `:3001`.

---

## 11. Supporting services

### `yeno-program`

A Rust + Anchor program located under `programs/yeno-program/`. The backend consumes its IDL from `yeno-market-view/src/solana/idl/yeno_program.json`. It handles on-chain place, match, and settle operations for native markets.

### Promo CLOB relay (Hong Kong)

`yeno-market-view/src/promoClobRelayStandalone.ts` is a minimal process that mounts only `/api/internal/promo-clob`. It is deployed when the platform CLOB must operate from a specific region, activated via `POLY_PROMO_CLOB_RELAY_URL`.

### `polymarket-dashboard`

A separate Vercel deployment (static frontend plus serverless APIs) for builder fee and trade reporting. It is not part of the user trading path.

---

## 12. Code reference index

| Question | Starting point |
|----------|----------------|
| How does the API boot? | `yeno-market-view/src/index.ts` |
| Environment and feature flags (backend) | `yeno-market-view/src/config.ts` |
| Native trade HTTP | `yeno-market-view/src/routes/trades.ts` |
| Polymarket and promo HTTP | `yeno-market-view/src/routes/polymarketTrades.ts` |
| Promo trade engine | `yeno-market-view/src/polymarket/promo/polyPromoTrade.ts` |
| User, portfolio, and invite APIs | `yeno-market-view/src/routes/users.ts` |
| Schema | `yeno-market-view/prisma/schema.prisma` |
| Frontend routing and providers | `yeno-market-fe/src/App.tsx` |
| Frontend API client | `yeno-market-fe/src/lib/api.ts` |
| Frontend wallets and auth | `yeno-market-fe/src/contexts/WalletContext.tsx` |
| Frontend Polymarket UI | `yeno-market-fe/src/features/polymarket/` |
| Frontend native trade placement | `yeno-market-fe/src/features/trading/hooks/usePlaceTrade.ts` |
| Security guardrails | `yeno-market-view/docs/SECURITY.md` |

---

## Appendix — Logical component map

```
alphax-market/
├── yeno-market-fe          # React SPA (user + admin)
│   ├── pages/              # Routes
│   ├── features/           # Polymarket, trading, portfolio
│   ├── contexts/           # Wallet + session
│   └── lib/api.ts          # HTTP to backend
│
├── yeno-market-view        # Express API + workers
│   ├── routes/             # REST surface
│   ├── lib/                # Domain logic
│   ├── polymarket/         # PM + promo subsystem
│   ├── solana/             # Anchor client
│   ├── indexer/            # Chain event apply
│   └── prisma/             # Postgres schema
│
└── yeno-program            # On-chain matching / settlement
```

**Summary:** The core of the product resides in **`yeno-market-view`** — a single Express process serving REST, WebSockets, and background jobs — and **`yeno-market-fe`**, a Vite/React SPA built on the Privy dual-wallet model. Native markets settle on Solana via **`yeno-program`**, while Polymarket and promo trading extend the same user and portfolio surface over the Polygon CLOB APIs.