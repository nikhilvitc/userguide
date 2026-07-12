# YeNo — Architecture Diagrams

Companion to [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md).  
Render these Mermaid diagrams in GitHub, Cursor preview, or any Mermaid-compatible viewer.

---

## 1. System context

```mermaid
flowchart TB
  subgraph Clients["Clients"]
    WEB["yeno-market-fe<br/>yeno.trade"]
    ADM["Admin UI<br/>admin.yeno.trade"]
  end

  subgraph Backend["yeno-market-view"]
    API["Express REST :3001"]
    WS["WebSocket server"]
    WORK["In-process workers"]
    RELAY["promoClobRelayStandalone<br/>(optional HK)"]
  end

  subgraph Data["Data stores"]
    PG[("PostgreSQL<br/>Prisma")]
    RD[("Redis<br/>cache / pub-sub")]
  end

  subgraph Chains["Blockchains"]
    SOL["Solana<br/>yeno-program"]
    POLY["Polygon<br/>Polymarket CLOB"]
  end

  subgraph External["External services"]
    PRIVY["Privy"]
    HELIUS["Helius"]
    CL["Chainlink / Binance"]
    MELD["Meld"]
    SM["SportsMonks"]
  end

  WEB -->|REST| API
  WEB -->|WS| WS
  ADM -->|REST| API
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
  WEB -->|sign native txs| SOL
  WEB -->|EIP-712 / CLOB| POLY
```

---

## 2. Repository / package map

```mermaid
flowchart LR
  ROOT["alphax-market/"]

  ROOT --> FE["yeno-market-fe<br/>React SPA"]
  ROOT --> BE["yeno-market-view<br/>Express API"]
  ROOT --> PROG["yeno-program<br/>Anchor / Solana"]
  ROOT --> DASH["polymarket-dashboard<br/>ops only"]
  ROOT --> DOCS["docs/"]

  FE -->|HTTP + WS| BE
  BE -->|IDL / txs| PROG
  BE -.->|builder fees| DASH
```

---

## 3. Backend internal layers

```mermaid
flowchart TB
  subgraph Edge["HTTP edge"]
    MID["requestId → CORS → helmet → morgan<br/>JSON → rateLimiter → errorHandler"]
  end

  subgraph Routes["routes/"]
    R1["/api/markets · /api/users · /api/trades"]
    R2["/api/trades/polymarket · /api/deposit · /api/withdraw"]
    R3["/api/rewards · /api/knockout · /api/admin · webhooks"]
  end

  subgraph Domain["Domain"]
    LIB["lib/ — matching, promo, referral, settle, portfolio"]
    PM["polymarket/ — CLOB, sync, promo, bridge"]
    SOLC["solana/ + indexer/"]
    SVC["services/ — Chainlink, rewards, deposits"]
  end

  subgraph Persistence["Persistence & I/O"]
    PG2[("Postgres")]
    RD2[("Redis")]
    EXT2["RPC / CLOB / Privy / AWS"]
  end

  MID --> Routes
  Routes --> Domain
  Domain --> Persistence
```

---

## 4. Backend request path

```mermaid
sequenceDiagram
  participant C as Client
  participant E as Express
  participant A as Auth middleware
  participant H as Route handler
  participant D as lib / polymarket / solana
  participant DB as Postgres / Redis

  C->>E: HTTP request
  E->>E: requestId, CORS, rate limit
  E->>A: auth / optionalAuth / adminAuth
  A->>H: validated user / admin
  H->>D: business logic
  D->>DB: read / write
  D-->>H: result
  H-->>C: { success, data } or AppError
```

---

## 5. Frontend provider & data flow

```mermaid
flowchart TB
  subgraph Boot["Boot"]
    HTML["index.html"]
    POLYFILL["polyfills.ts"]
    MAIN["main.tsx"]
    APP["App.tsx"]
  end

  subgraph Providers["Provider stack"]
    TH["ThemeProvider"]
    PR["PrivyProvider"]
    QC["QueryClientProvider"]
    WP["WalletProvider"]
    SP["SessionProvider"]
    RT["RouterProvider"]
  end

  subgraph Data["Data plane"]
    API["apiClient<br/>lib/api.ts"]
    TQ["TanStack Query"]
    WSH["shared WebSocket"]
  end

  HTML --> POLYFILL --> MAIN --> APP
  APP --> TH --> PR --> QC --> WP --> SP --> RT
  RT --> TQ
  TQ --> API
  RT --> WSH
  API -->|REST| BE["yeno-market-view"]
  WSH -->|WS| BE
```

---

## 6. Frontend route map

```mermaid
flowchart LR
  subgraph User["User app"]
    HOME["/"]
    MKT["/market/:id"]
    PORT["/portfolio"]
    UP["/updown"]
    LIVE["/live"]
    REW["/rewards"]
    REF["/referrals"]
    AFF["/affiliate"]
  end

  subgraph Admin["Admin host"]
    AD["/admin/*"]
  end

  HOME --> MKT
  MKT --> PORT
  HOME --> UP
  HOME --> LIVE
  HOME --> REW
  HOME --> REF
  HOME --> AFF
  AD -.->|same FE build| HOME
```

---

## 7. Dual market / trading paths

```mermaid
flowchart TB
  U["User"]
  FE["yeno-market-fe"]
  API["yeno-market-view"]

  U --> FE --> API

  API --> N["Native YeNo path"]
  API --> P["Polymarket path"]
  API --> R["Promo Polymarket path"]

  N --> SOL["Solana yeno-program<br/>place → match → settle"]
  P --> CLOB["Polygon CLOB<br/>user / platform client"]
  R --> LEDGER["UserPromoBalance ledger"]
  R --> PCLOB["Platform CLOB<br/>+ optional HK relay"]
  PCLOB --> CLOB

  SOL --> DB["Trade / Position in Postgres"]
  CLOB --> DB
  LEDGER --> DB
```

---

## 8. Native Solana trade sequence

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant BE as Backend
  participant W as Embedded Solana wallet
  participant CH as Solana + yeno-program
  participant IX as Indexer / Helius

  FE->>BE: POST /api/trades/build-place-order-tx
  BE-->>FE: unsigned tx + intent
  FE->>W: sign transaction
  W-->>FE: signed tx
  FE->>BE: POST /api/trades/submit-tx
  BE->>CH: broadcast
  BE-->>FE: Trade PENDING
  CH-->>IX: MatchOrderResult
  IX->>BE: apply fills / settle
  BE-->>FE: WS / poll portfolio update
```

---

## 9. Polymarket + promo trade sequence

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant BE as Backend
  participant LED as Promo ledger
  participant CLOB as Polymarket CLOB
  participant WK as Polymarket worker

  alt User-funded Polymarket
    FE->>CLOB: place order (browser client)
    FE->>BE: register-order / sync
  else Promo-funded
    FE->>BE: POST /api/trades/polymarket/order
    BE->>LED: reserve / debit UserPromoBalance
    BE->>CLOB: platform place-order
  end

  WK->>CLOB: poll fills / books
  WK->>BE: reconcile Trade + portfolio
  Note over BE,LED: Promo legs flagged isPromo<br/>excluded from FIFO PnL
```

---

## 10. Auth & wallets

```mermaid
sequenceDiagram
  participant U as User
  participant FE as Frontend
  participant P as Privy
  participant BE as Backend

  U->>FE: Login
  FE->>P: OAuth / wallet / email
  P-->>FE: Privy tokens + embedded wallets
  FE->>BE: POST /api/users/sync
  BE->>BE: upsert User
  BE-->>FE: YeNo JWT
  FE->>FE: sessionStorage api_token
  FE->>BE: Bearer + optional X-Privy-* headers
```

```mermaid
flowchart LR
  subgraph Wallets["Wallet roles"]
    ES["Embedded Solana<br/>YeNo trades + USDC"]
    EE["Embedded EVM<br/>Polymarket / EIP-712"]
    LW["Login wallet<br/>deposit source only"]
  end

  ES --> NATIVE["Native markets"]
  EE --> PM["Polymarket CLOB"]
  LW --> DEP["Deposits"]
```

---

## 11. Realtime fan-out

```mermaid
flowchart LR
  subgraph Sources["Price / event sources"]
    CL["Chainlink"]
    BN["Binance"]
    PMW["Polymarket worker"]
    MATCH["Matching / indexer"]
  end

  subgraph Server["yeno-market-view"]
    WS["WebSocket server"]
    REDIS["Redis pub/sub"]
  end

  subgraph Clients["Browsers"]
    C1["Client A"]
    C2["Client B"]
  end

  CL --> WS
  BN --> WS
  PMW --> WS
  MATCH --> WS
  WS <--> REDIS
  WS --> C1
  WS --> C2
```

---

## 12. Deploy topology

```mermaid
flowchart TB
  subgraph Prod["Production"]
    CFE["CloudFront + S3<br/>yeno.trade / admin.yeno.trade"]
    CAPI["api.yeno.trade<br/>yeno-market-view"]
    CPG[("RDS Postgres")]
    CRED[("Redis")]
  end

  subgraph Staging["Staging"]
    SFE["staging.yeno.trade"]
    SAPI["api-staging.yeno.trade"]
  end

  subgraph Local["Local"]
    VITE["Vite :5173"]
    EXP["Express :3001"]
  end

  CFE --> CAPI
  CAPI --> CPG
  CAPI --> CRED
  SFE --> SAPI
  VITE -->|proxy /api| EXP
```

---

## 13. Data model (domain groups)

```mermaid
erDiagram
  User ||--o{ Trade : places
  User ||--o| UserPromoBalance : holds
  User ||--o{ Position : owns
  Market ||--o{ Trade : has
  Market ||--o{ Position : has
  Trade ||--o{ TradeFill : filled_by
  Trade ||--o| PolyPromoTrade : promo_leg
  User ||--o{ DepositAttempt : deposits
  User ||--o{ WithdrawAttempt : withdraws
  User ||--o{ UserInviteReferralProgress : referral
  User ||--o{ UserRewardProgress : rewards

  User {
    string privyId
    string solanaWallet
    string evmWallet
  }
  Trade {
    enum source
    bool isPromo
    bool placedViaPlatform
  }
  UserPromoBalance {
    decimal balanceUsd
  }
  Market {
    string id
    enum status
  }
```

---

## How to view

| Tool | How |
|------|-----|
| **Cursor** | Open this file → Markdown preview |
| **GitHub** | Push / view on GitHub (Mermaid renders natively) |
| **CLI** | `npx @mermaid-js/mermaid-cli -i docs/ARCHITECTURE_DIAGRAMS.md` (optional export to PNG/SVG) |

Narrative detail: [`SYSTEM_ARCHITECTURE.md`](./SYSTEM_ARCHITECTURE.md).
