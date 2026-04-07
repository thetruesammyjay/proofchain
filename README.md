# ProofChain - Blockchain-Based Proof of Delivery System for SMEs

> A trustless, on-chain delivery verification platform designed to eliminate disputes, fraud, and payment delays in last-mile logistics built for small and medium enterprises operating in high-trust-deficit environments.

---

## Table of Contents

- [Overview](#overview)
- [What This Solves in Nigeria](#what-this-solves-in-nigeria)
- [Architecture](#architecture)
- [UML Diagrams](#uml-diagrams)
  - [Sequence Diagram - Delivery Flow](#sequence-diagram---delivery-flow)
  - [Activity Diagram - Courier Workflow](#activity-diagram---courier-workflow)
  - [Flowchart - Dispute Resolution](#flowchart---dispute-resolution)
  - [Class Diagram - Core Domain Model](#class-diagram---core-domain-model)
  - [State Diagram - Delivery Lifecycle](#state-diagram---delivery-lifecycle)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Monorepo Structure](#monorepo-structure)
  - [Using Solana](#using-solana)
  - [Using EVM](#using-evm)
- [Smart Contract Design](#smart-contract-design)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

ProofChain is a monorepo-based, full-stack blockchain application that allows SMEs to create, track, and verify deliveries using on-chain proofs. Each delivery is registered as an immutable record on-chain. When a package is received, the recipient signs a cryptographic confirmation - creating an unforgeable proof of delivery that can be used to trigger automated payments, settle disputes, and maintain audit trails.

The system bridges Web2 usability (a Next.js PWA accessible on any device) with Web3 guarantees (immutable delivery records, trustless escrow, and cryptographic signatures).

**Core capabilities:**

- On-chain delivery order creation with escrow-locked payment
- QR-code-based recipient confirmation with wallet signature
- Immutable proof stored on-chain (Solana or EVM-compatible chain)
- Automated payment release to courier on confirmed delivery
- Dispute resolution mechanism with configurable arbitrator
- Admin dashboard for SME owners and logistics managers
- Mobile-first courier interface for real-time status updates

---

## What This Solves in Nigeria

Nigeria's logistics and e-commerce ecosystem faces a structural trust problem that blockchain is uniquely positioned to fix.

### The Ground Reality

**"I never received it"** is one of the most expensive phrases in Nigerian e-commerce. Without enforceable proof of delivery, SMEs are caught between dishonest customers claiming non-delivery and couriers who genuinely lose packages with no accountability. The result is a broken ecosystem where:

- Merchants absorb losses they cannot prove or dispute
- Courier companies operate without accountability infrastructure
- Buyers distrust COD (Cash on Delivery) and hold back the growth of online retail
- Payment processors and fintech platforms cannot automate settlement because there is no trusted delivery signal

### Specific Problems Addressed

**1. Cash on Delivery Fraud**
COD remains the dominant payment method across Nigeria. Customers reject packages at the door after the courier has traveled far, sometimes without any compensation to the seller. ProofChain's escrow model means payment is locked at order time and only released when the recipient cryptographically signs off - making rejection-after-arrival economically costly and auditable.

**2. Courier Accountability Gap**
There is no standardized digital trail for last-mile delivery in Nigeria. Couriers use WhatsApp screenshots and handwritten signatures as proof - both easily fabricated. An on-chain signature from the recipient's wallet is cryptographically unforgeable.

**3. Dispute Resolution Without Courts**
EFCC complaints and small claims courts are not practical for SME-scale disputes (a N15,000 phone delivery gone wrong). ProofChain's on-chain arbitration module gives both parties a neutral, programmable resolution layer without litigation.

**4. BNPL and Trade Credit Barriers**
Fintech lenders (Carbon, FairMoney, Creditcorp) need delivery confirmation before disbursing trade credit. ProofChain's verifiable on-chain record can serve as a data point for credit scoring and lending decisions.

**5. Informal Market Formalization**
Markets like Alaba, Computer Village, and Idumota operate on trust networks. ProofChain extends that trust infrastructure to digital channels, giving informal traders the same verifiability that large formal retailers take for granted.

**6. FX and Crypto-Rail Settlement**
For cross-border trade (importers buying from China, Dubai, or the UK), stablecoin-based escrow on ProofChain removes the FX delay and counterparty risk inherent in traditional wire transfers and POS-based payments.

---

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        FE["Next.js PWA\n(Vercel)"]
        MOB["Mobile Browser\n(PWA)"]
    end

    subgraph Backend["Backend Layer"]
        API["Node.js / FastAPI\n(Railway / Hugging Face)"]
        DB[("PostgreSQL\n(NeonDB)")]
        STORE["File Storage\n(Cloudinary)"]
    end

    subgraph Chain["Blockchain Layer"]
        SOL["Solana Program\n(Anchor / Rust)"]
        EVM["EVM Contract\n(Solidity / Forge)"]
        ORACLE["Off-chain Oracle\n(GPS / QR Verify)"]
    end

    subgraph Infra["Infrastructure"]
        QUEUE["Job Queue\n(Bull / BullMQ)"]
        NOTIFY["Notification Service\n(Email / SMS)"]
        IPFS["IPFS / Arweave\n(Delivery Metadata)"]
    end

    FE --> API
    MOB --> API
    API --> DB
    API --> STORE
    API --> QUEUE
    API --> SOL
    API --> EVM
    QUEUE --> NOTIFY
    SOL --> ORACLE
    EVM --> ORACLE
    API --> IPFS
```

### Data Flow Architecture

```mermaid
graph LR
    subgraph SME["SME Owner"]
        A["Create Delivery Order\n+ Lock Payment (Escrow)"]
    end

    subgraph Courier["Courier"]
        B["Accept Order"]
        C["Pickup Confirmation\n(GPS + On-chain)"]
        D["Delivery Attempt\n(QR Scan)"]
    end

    subgraph Recipient["Recipient"]
        E["Scan QR Code"]
        F["Sign with Wallet\nor OTP"]
    end

    subgraph Contract["Smart Contract"]
        G["Verify Signature"]
        H["Release Escrow\nto Courier"]
        I["Emit DeliveryConfirmed\nEvent"]
    end

    subgraph Offchain["Off-chain Backend"]
        J["Index Event"]
        K["Update DB Record"]
        L["Send Receipt\nNotification"]
    end

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L
```

---

## UML Diagrams

### Sequence Diagram - Delivery Flow

```mermaid
sequenceDiagram
    actor SME as SME Owner
    actor Courier as Courier
    actor Recipient as Recipient
    participant Frontend as Next.js Frontend
    participant Backend as Backend API
    participant Contract as Smart Contract
    participant DB as PostgreSQL

    SME->>Frontend: Create delivery order
    Frontend->>Backend: POST /orders (item, recipient, amount)
    Backend->>DB: Insert order (status: PENDING)
    Backend->>Contract: createDelivery(orderId, amount, recipient)
    Contract-->>Backend: tx hash, escrow locked
    Backend->>DB: Update order (status: ESCROWED, txHash)
    Backend-->>Frontend: Order created + QR code URL
    Frontend-->>SME: Show order details

    SME->>Courier: Assign delivery (push notification)
    Courier->>Frontend: Accept delivery
    Frontend->>Backend: PATCH /orders/:id/accept
    Backend->>Contract: acceptDelivery(orderId)
    Contract-->>Backend: tx confirmed
    Backend->>DB: Update (status: IN_TRANSIT, courierId)
    Backend-->>Courier: Pickup instructions + package QR

    Courier->>Recipient: Arrive at destination
    Recipient->>Frontend: Scan QR code
    Frontend->>Backend: GET /orders/:id/verify (QR token)
    Backend-->>Frontend: Order metadata + signature challenge

    Recipient->>Frontend: Sign challenge (wallet or OTP)
    Frontend->>Backend: POST /orders/:id/confirm (signature)
    Backend->>Contract: confirmDelivery(orderId, signature)
    Contract->>Contract: verifySignature(recipient, signature)
    Contract->>Contract: releaseEscrow(courier, amount)
    Contract-->>Backend: DeliveryConfirmed event
    Backend->>DB: Update (status: DELIVERED, confirmedAt)
    Backend-->>Courier: Payment released notification
    Backend-->>SME: Delivery confirmed receipt
    Backend-->>Recipient: Thank you + receipt
```

### Activity Diagram - Courier Workflow

```mermaid
flowchart TD
    Start([Courier Opens App]) --> Login[Authenticate\nwith Wallet / OTP]
    Login --> Dashboard[View Available Orders]
    Dashboard --> Pick{Accept Order?}
    Pick -- No --> Dashboard
    Pick -- Yes --> Navigate[Navigate to Pickup Location]
    Navigate --> ScanPickup[Scan Pickup QR at Warehouse]
    ScanPickup --> ConfirmPickup[Sign Pickup Confirmation\nOn-chain]
    ConfirmPickup --> UpdateStatus[Status: IN_TRANSIT]
    UpdateStatus --> TrackGPS[GPS Tracking Active]
    TrackGPS --> Arrive[Arrive at Recipient Location]
    Arrive --> PresentQR[Present Delivery QR to Recipient]
    PresentQR --> RecipientSigns{Recipient Signs?}
    RecipientSigns -- Yes --> OnChainConfirm[Smart Contract:\nverifySignature + releaseEscrow]
    RecipientSigns -- No --> Attempt{Max Attempts\nReached?}
    Attempt -- No --> Retry[Reschedule Delivery]
    Retry --> TrackGPS
    Attempt -- Yes --> Dispute[Raise Dispute\nFlag to Admin]
    Dispute --> ArbitratorReview[Arbitrator Reviews\nOn-chain Evidence]
    ArbitratorReview --> Resolution{Decision}
    Resolution -- Release --> OnChainConfirm
    Resolution -- Refund --> RefundSME[Refund to SME\nfrom Escrow]
    OnChainConfirm --> PaymentReleased[Courier Receives Payment]
    PaymentReleased --> End([Order Complete])
    RefundSME --> End
```

### Flowchart - Dispute Resolution

```mermaid
flowchart TD
    Trigger[Dispute Triggered] --> Who{Raised By?}
    Who -- SME --> SMEClaim[SME Claims:\nNon-delivery or Damage]
    Who -- Courier --> CourierClaim[Courier Claims:\nRecipient Refusing to Sign]
    Who -- Recipient --> RecipientClaim[Recipient Claims:\nWrong Item or Damage]

    SMEClaim --> Evidence[Both Parties Submit\nOn-chain Evidence\nPhoto Hash / GPS Log]
    CourierClaim --> Evidence
    RecipientClaim --> Evidence

    Evidence --> AutoCheck{Automated\nVerification}
    AutoCheck -- GPS Match + Photo OK --> AutoResolve[Auto-resolve:\nRelease Escrow]
    AutoCheck -- Inconclusive --> Arbitrator[Assign Arbitrator\nMultisig or DAO]

    Arbitrator --> Review[Arbitrator Reviews:\n- On-chain delivery log\n- GPS coordinates\n- Photo hashes\n- Signature attempts]

    Review --> Decision{Arbitrator\nRuling}
    Decision -- Delivery Confirmed --> ReleaseCourier[Release Escrow\nto Courier]
    Decision -- Delivery Failed --> RefundSME[Refund Escrow\nto SME]
    Decision -- Partial Fault --> Split[Split Escrow\nPer Ruling Ratio]

    AutoResolve --> Log[Log Outcome\nOn-chain + DB]
    ReleaseCourier --> Log
    RefundSME --> Log
    Split --> Log
    Log --> Notify[Notify All Parties]
    Notify --> Close([Dispute Closed])
```

### Class Diagram - Core Domain Model

```mermaid
classDiagram
    class DeliveryOrder {
        +String orderId
        +String txHash
        +OrderStatus status
        +BigInt escrowAmount
        +String tokenMint
        +DateTime createdAt
        +DateTime updatedAt
        +create()
        +cancel()
        +getQRPayload()
    }

    class SME {
        +String walletAddress
        +String businessName
        +String email
        +String phone
        +KYCStatus kycStatus
        +createOrder(item, recipient, amount)
        +viewOrders()
        +raiseDispute(orderId)
    }

    class Courier {
        +String walletAddress
        +String fullName
        +String phone
        +Float reputationScore
        +acceptOrder(orderId)
        +confirmPickup(orderId)
        +submitDeliveryAttempt(orderId, geoHash, photoHash)
    }

    class Recipient {
        +String walletAddress
        +String phone
        +String email
        +confirmDelivery(orderId, signature)
        +raiseDispute(orderId, reason)
    }

    class DeliveryProof {
        +String proofId
        +String orderId
        +String recipientSignature
        +String geoHash
        +String photoIPFSHash
        +DateTime confirmedAt
        +String onChainTxHash
        +verify()
        +toIPFSMetadata()
    }

    class Dispute {
        +String disputeId
        +String orderId
        +DisputeStatus status
        +String raisedBy
        +String reason
        +String[] evidenceHashes
        +String arbitratorAddress
        +String ruling
        +DateTime resolvedAt
        +submitEvidence(hash)
        +resolve(ruling, splitRatio)
    }

    class SmartContract {
        +createDelivery(orderId, amount, recipient)
        +acceptDelivery(orderId)
        +confirmDelivery(orderId, signature)
        +openDispute(orderId, reason)
        +resolveDispute(orderId, ruling)
        +releaseEscrow(recipient, amount)
        +refundEscrow(sender, amount)
    }

    class Notification {
        +String notificationId
        +String recipientId
        +NotificationChannel channel
        +String message
        +Boolean sent
        +DateTime sentAt
        +send()
    }

    SME "1" --> "many" DeliveryOrder : creates
    DeliveryOrder "1" --> "1" Courier : assigned to
    DeliveryOrder "1" --> "1" Recipient : delivered to
    DeliveryOrder "1" --> "0..1" DeliveryProof : generates
    DeliveryOrder "1" --> "0..1" Dispute : may have
    DeliveryProof --> SmartContract : verified by
    Dispute --> SmartContract : resolved by
    DeliveryOrder --> Notification : triggers
```

### State Diagram - Delivery Lifecycle

```mermaid
stateDiagram-v2
    [*] --> DRAFT : SME creates order

    DRAFT --> ESCROWED : Payment locked on-chain
    DRAFT --> CANCELLED : SME cancels before escrow

    ESCROWED --> IN_TRANSIT : Courier accepts + scans pickup
    ESCROWED --> CANCELLED : No courier within timeout\n(escrow refunded)

    IN_TRANSIT --> DELIVERY_ATTEMPTED : Courier arrives, recipient absent
    IN_TRANSIT --> DELIVERED : Recipient signs confirmation
    IN_TRANSIT --> DISPUTED : Courier reports refusal

    DELIVERY_ATTEMPTED --> IN_TRANSIT : Rescheduled
    DELIVERY_ATTEMPTED --> DISPUTED : Max attempts exceeded

    DELIVERED --> [*] : Escrow released to courier

    DISPUTED --> UNDER_REVIEW : Arbitrator assigned
    UNDER_REVIEW --> DELIVERED : Arbitrator confirms delivery
    UNDER_REVIEW --> REFUNDED : Arbitrator rules non-delivery
    UNDER_REVIEW --> PARTIALLY_SETTLED : Split ruling

    REFUNDED --> [*] : Escrow returned to SME
    PARTIALLY_SETTLED --> [*] : Escrow split per ruling
    CANCELLED --> [*] : Order closed
```

---

## Tech Stack

| Layer | Technology | Hosting |
|---|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, PWA | Vercel |
| Backend (Node) | Node.js, Express, BullMQ | Railway |
| Backend (Python alt) | FastAPI, SQLAlchemy | Hugging Face Spaces |
| Database | PostgreSQL | NeonDB |
| File Storage | Cloudinary | Cloudinary CDN |
| Blockchain (EVM) | Solidity, Forge (Foundry) | Any EVM chain |
| Blockchain (Solana) | Rust, Anchor Framework | Solana Devnet / Mainnet |
| Smart Contract Testing | Foundry (EVM), Anchor Tests (Solana) | Local / CI |
| Metadata Storage | IPFS / Arweave | Pinata / Bundlr |
| Wallet Integration | wagmi + viem (EVM), @solana/wallet-adapter | Browser |

---

## Prerequisites

### General Requirements

- **Node.js** >= 20.x
- **pnpm** >= 9.x (used as the monorepo package manager)
- **Git** >= 2.40
- **Docker** (optional, for local PostgreSQL)

### For EVM Development

- **Foundry** - Install via:
  ```bash
  curl -L https://foundry.paradigm.xyz | bash
  foundryup
  ```
  This installs `forge`, `cast`, `anvil`, and `chisel`.

- **forge** >= 0.2.0
- A funded wallet on your target EVM network (Sepolia for testnet, Base / Polygon for cheap mainnet)
- An RPC URL (Alchemy, Infura, or QuickNode recommended)
- **Etherscan / Blockscout API key** for contract verification

### For Solana Development

- **Rust** - Install via:
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  rustup install stable
  ```

- **Solana CLI** >= 1.18:
  ```bash
  sh -c "$(curl -sSfL https://release.solana.com/stable/install)"
  ```

- **Anchor CLI** >= 0.30:
  ```bash
  cargo install --git https://github.com/coral-xyz/anchor avm --locked
  avm install latest
  avm use latest
  ```

- A funded Solana keypair (`solana-keygen new`)
- **Devnet SOL** via `solana airdrop 2`

### Python Backend (Alternative)

- **Python** >= 3.11
- **uv** (package manager):
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- Run `uv sync` inside `apps/backend-py/` to install dependencies

---

## Monorepo Structure

The root of the monorepo uses `pnpm workspaces`. Shared packages (types, utils, config) live in `packages/`. Applications live in `apps/`.

### Using Solana

```
proofchain/
├── apps/
│   ├── frontend/                          # Next.js PWA
│   │   ├── public/
│   │   │   ├── manifest.json
│   │   │   └── icons/
│   │   ├── src/
│   │   │   ├── app/                       # Next.js App Router
│   │   │   │   ├── (auth)/
│   │   │   │   │   ├── login/
│   │   │   │   │   └── register/
│   │   │   │   ├── (dashboard)/
│   │   │   │   │   ├── orders/
│   │   │   │   │   │   ├── [id]/
│   │   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   │   └── confirm/
│   │   │   │   │   │   │       └── page.tsx
│   │   │   │   │   │   ├── new/
│   │   │   │   │   │   │   └── page.tsx
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   ├── couriers/
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   └── disputes/
│   │   │   │   │       └── page.tsx
│   │   │   │   ├── verify/
│   │   │   │   │   └── [token]/
│   │   │   │   │       └── page.tsx       # Recipient QR landing page
│   │   │   │   ├── layout.tsx
│   │   │   │   └── page.tsx
│   │   │   ├── components/
│   │   │   │   ├── ui/                    # Shadcn/primitive components
│   │   │   │   ├── delivery/
│   │   │   │   │   ├── DeliveryCard.tsx
│   │   │   │   │   ├── DeliveryTimeline.tsx
│   │   │   │   │   ├── QRScanner.tsx
│   │   │   │   │   └── SignatureModal.tsx
│   │   │   │   ├── wallet/
│   │   │   │   │   ├── WalletProvider.tsx  # @solana/wallet-adapter
│   │   │   │   │   └── ConnectButton.tsx
│   │   │   │   └── layout/
│   │   │   │       ├── Sidebar.tsx
│   │   │   │       ├── BottomNav.tsx
│   │   │   │       └── Header.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useDelivery.ts
│   │   │   │   ├── useProgram.ts          # Anchor program hook
│   │   │   │   └── useWallet.ts
│   │   │   ├── lib/
│   │   │   │   ├── anchor/
│   │   │   │   │   ├── idl.json           # Generated Anchor IDL
│   │   │   │   │   └── program.ts         # Anchor client setup
│   │   │   │   ├── api.ts
│   │   │   │   └── utils.ts
│   │   │   └── types/
│   │   │       └── index.ts
│   │   ├── next.config.ts
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   ├── backend/                           # Node.js + Express
│   │   ├── src/
│   │   │   ├── config/
│   │   │   │   ├── db.ts                  # NeonDB connection (pg / drizzle)
│   │   │   │   ├── solana.ts              # Anchor provider setup
│   │   │   │   └── env.ts                 # Zod env validation
│   │   │   ├── modules/
│   │   │   │   ├── orders/
│   │   │   │   │   ├── orders.router.ts
│   │   │   │   │   ├── orders.controller.ts
│   │   │   │   │   ├── orders.service.ts
│   │   │   │   │   └── orders.schema.ts   # Zod request validation
│   │   │   │   ├── deliveries/
│   │   │   │   │   ├── deliveries.router.ts
│   │   │   │   │   ├── deliveries.controller.ts
│   │   │   │   │   ├── deliveries.service.ts
│   │   │   │   │   └── deliveries.schema.ts
│   │   │   │   ├── disputes/
│   │   │   │   │   ├── disputes.router.ts
│   │   │   │   │   ├── disputes.controller.ts
│   │   │   │   │   └── disputes.service.ts
│   │   │   │   ├── couriers/
│   │   │   │   │   ├── couriers.router.ts
│   │   │   │   │   ├── couriers.controller.ts
│   │   │   │   │   └── couriers.service.ts
│   │   │   │   └── auth/
│   │   │   │       ├── auth.router.ts
│   │   │   │       ├── auth.controller.ts
│   │   │   │       └── auth.service.ts    # Wallet sign-in (SIWS)
│   │   │   ├── queues/
│   │   │   │   ├── notification.queue.ts  # BullMQ workers
│   │   │   │   └── chain-event.queue.ts   # On-chain event indexer
│   │   │   ├── listeners/
│   │   │   │   └── solana.listener.ts     # WebSocket event listener
│   │   │   ├── middleware/
│   │   │   │   ├── auth.middleware.ts
│   │   │   │   ├── error.middleware.ts
│   │   │   │   └── rate-limit.ts
│   │   │   ├── db/
│   │   │   │   ├── schema/
│   │   │   │   │   ├── orders.ts          # Drizzle ORM schema
│   │   │   │   │   ├── couriers.ts
│   │   │   │   │   ├── disputes.ts
│   │   │   │   │   └── users.ts
│   │   │   │   └── migrations/
│   │   │   ├── utils/
│   │   │   │   ├── ipfs.ts               # Pinata upload helper
│   │   │   │   ├── qr.ts                 # QR generation / verification
│   │   │   │   └── notify.ts             # Email / SMS dispatch
│   │   │   └── index.ts
│   │   ├── drizzle.config.ts
│   │   ├── tsconfig.json
│   │   └── package.json
│   │
│   └── contracts-solana/                  # Anchor / Rust workspace
│       ├── programs/
│       │   └── proof_delivery/
│       │       ├── src/
│       │       │   ├── lib.rs             # Program entry point
│       │       │   ├── instructions/
│       │       │   │   ├── mod.rs
│       │       │   │   ├── create_delivery.rs
│       │       │   │   ├── accept_delivery.rs
│       │       │   │   ├── confirm_delivery.rs
│       │       │   │   ├── open_dispute.rs
│       │       │   │   └── resolve_dispute.rs
│       │       │   ├── state/
│       │       │   │   ├── mod.rs
│       │       │   │   ├── delivery_order.rs
│       │       │   │   ├── delivery_proof.rs
│       │       │   │   └── dispute.rs
│       │       │   └── errors.rs
│       │       └── Cargo.toml
│       ├── tests/
│       │   └── proof_delivery.ts          # Anchor Mocha tests
│       ├── migrations/
│       │   └── deploy.ts
│       ├── Anchor.toml
│       └── Cargo.toml
│
├── packages/
│   ├── types/                             # Shared TypeScript types
│   │   ├── src/
│   │   │   ├── order.ts
│   │   │   ├── courier.ts
│   │   │   ├── dispute.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── utils/                             # Shared utilities
│   │   ├── src/
│   │   │   ├── format.ts
│   │   │   ├── crypto.ts
│   │   │   └── index.ts
│   │   └── package.json
│   └── config/                            # Shared ESLint / Tailwind config
│       ├── eslint-base.js
│       ├── tailwind.config.base.ts
│       └── package.json
│
├── .github/
│   └── workflows/
│       ├── ci.yml                         # Lint, test, build
│       ├── deploy-frontend.yml            # Vercel deploy
│       ├── deploy-backend.yml             # Railway deploy
│       └── anchor-test.yml               # Anchor program CI
│
├── docs/
│   ├── api-spec.yaml                      # OpenAPI 3.0 spec
│   ├── contract-abi.json                  # Generated Anchor IDL (copy)
│   └── architecture/
│       └── diagrams/
│
├── scripts/
│   ├── deploy-solana.sh
│   └── seed-db.ts
│
├── pnpm-workspace.yaml
├── turbo.json                             # Turborepo build pipeline
├── package.json
├── .env.example
└── README.md
```

---

### Using EVM

```
proofchain/
├── apps/
│   ├── frontend/                          # Next.js PWA (identical structure to Solana)
│   │   ├── public/
│   │   │   ├── manifest.json
│   │   │   └── icons/
│   │   ├── src/
│   │   │   ├── app/                       # Next.js App Router
│   │   │   │   ├── (auth)/
│   │   │   │   │   ├── login/
│   │   │   │   │   └── register/
│   │   │   │   ├── (dashboard)/
│   │   │   │   │   ├── orders/
│   │   │   │   │   │   ├── [id]/
│   │   │   │   │   │   │   ├── page.tsx
│   │   │   │   │   │   │   └── confirm/
│   │   │   │   │   │   │       └── page.tsx
│   │   │   │   │   │   ├── new/
│   │   │   │   │   │   │   └── page.tsx
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   ├── couriers/
│   │   │   │   │   │   └── page.tsx
│   │   │   │   │   └── disputes/
│   │   │   │   │       └── page.tsx
│   │   │   │   ├── verify/
│   │   │   │   │   └── [token]/
│   │   │   │   │       └── page.tsx       # Recipient QR landing page
│   │   │   │   ├── layout.tsx
│   │   │   │   └── page.tsx
│   │   │   ├── components/
│   │   │   │   ├── ui/
│   │   │   │   ├── delivery/
│   │   │   │   │   ├── DeliveryCard.tsx
│   │   │   │   │   ├── DeliveryTimeline.tsx
│   │   │   │   │   ├── QRScanner.tsx
│   │   │   │   │   └── SignatureModal.tsx
│   │   │   │   ├── wallet/
│   │   │   │   │   ├── WalletProvider.tsx  # wagmi + RainbowKit
│   │   │   │   │   └── ConnectButton.tsx
│   │   │   │   └── layout/
│   │   │   │       ├── Sidebar.tsx
│   │   │   │       ├── BottomNav.tsx
│   │   │   │       └── Header.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useDelivery.ts
│   │   │   │   ├── useContract.ts         # wagmi contract hook
│   │   │   │   └── useWallet.ts
│   │   │   ├── lib/
│   │   │   │   ├── contracts/
│   │   │   │   │   ├── abi.ts             # Generated ABI from Forge
│   │   │   │   │   └── client.ts          # viem public/wallet client
│   │   │   │   ├── api.ts
│   │   │   │   └── utils.ts
│   │   │   └── types/
│   │   │       └── index.ts
│   │   ├── next.config.ts
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   ├── backend/                           # Node.js + Express (same as Solana version)
│   │   ├── src/
│   │   │   ├── config/
│   │   │   │   ├── db.ts
│   │   │   │   ├── evm.ts                 # viem public client + contract binding
│   │   │   │   └── env.ts
│   │   │   ├── modules/
│   │   │   │   ├── orders/
│   │   │   │   │   ├── orders.router.ts
│   │   │   │   │   ├── orders.controller.ts
│   │   │   │   │   ├── orders.service.ts
│   │   │   │   │   └── orders.schema.ts
│   │   │   │   ├── deliveries/
│   │   │   │   │   ├── deliveries.router.ts
│   │   │   │   │   ├── deliveries.controller.ts
│   │   │   │   │   ├── deliveries.service.ts
│   │   │   │   │   └── deliveries.schema.ts
│   │   │   │   ├── disputes/
│   │   │   │   │   ├── disputes.router.ts
│   │   │   │   │   ├── disputes.controller.ts
│   │   │   │   │   └── disputes.service.ts
│   │   │   │   ├── couriers/
│   │   │   │   │   ├── couriers.router.ts
│   │   │   │   │   ├── couriers.controller.ts
│   │   │   │   │   └── couriers.service.ts
│   │   │   │   └── auth/
│   │   │   │       ├── auth.router.ts
│   │   │   │       ├── auth.controller.ts
│   │   │   │       └── auth.service.ts    # SIWE (Sign-in with Ethereum)
│   │   │   ├── queues/
│   │   │   │   ├── notification.queue.ts
│   │   │   │   └── chain-event.queue.ts
│   │   │   ├── listeners/
│   │   │   │   └── evm.listener.ts        # viem watchContractEvent
│   │   │   ├── middleware/
│   │   │   │   ├── auth.middleware.ts
│   │   │   │   ├── error.middleware.ts
│   │   │   │   └── rate-limit.ts
│   │   │   ├── db/
│   │   │   │   ├── schema/
│   │   │   │   │   ├── orders.ts
│   │   │   │   │   ├── couriers.ts
│   │   │   │   │   ├── disputes.ts
│   │   │   │   │   └── users.ts
│   │   │   │   └── migrations/
│   │   │   ├── utils/
│   │   │   │   ├── ipfs.ts
│   │   │   │   ├── qr.ts
│   │   │   │   └── notify.ts
│   │   │   └── index.ts
│   │   ├── drizzle.config.ts
│   │   ├── tsconfig.json
│   │   └── package.json
│   │
│   └── contracts-evm/                     # Foundry project
│       ├── src/
│       │   ├── ProofDelivery.sol          # Core delivery contract
│       │   ├── DeliveryEscrow.sol         # Escrow logic
│       │   ├── DisputeResolver.sol        # Arbitration module
│       │   └── interfaces/
│       │       ├── IProofDelivery.sol
│       │       └── IEscrow.sol
│       ├── test/
│       │   ├── ProofDelivery.t.sol        # Forge unit tests
│       │   ├── DeliveryEscrow.t.sol
│       │   ├── DisputeResolver.t.sol
│       │   └── integration/
│       │       └── FullFlow.t.sol         # End-to-end test
│       ├── script/
│       │   ├── Deploy.s.sol               # Deployment script
│       │   └── Seed.s.sol                 # Test data seeder
│       ├── lib/
│       │   ├── forge-std/                 # Forge standard library (submodule)
│       │   └── openzeppelin-contracts/    # OZ contracts (submodule)
│       ├── out/                           # Compiled artifacts (gitignored)
│       ├── cache/                         # Forge cache (gitignored)
│       ├── foundry.toml
│       └── remappings.txt
│
├── packages/
│   ├── types/
│   │   ├── src/
│   │   │   ├── order.ts
│   │   │   ├── courier.ts
│   │   │   ├── dispute.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── utils/
│   │   ├── src/
│   │   │   ├── format.ts
│   │   │   ├── crypto.ts
│   │   │   └── index.ts
│   │   └── package.json
│   └── config/
│       ├── eslint-base.js
│       ├── tailwind.config.base.ts
│       └── package.json
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy-frontend.yml
│       ├── deploy-backend.yml
│       └── forge-test.yml                 # forge test --gas-report
│
├── docs/
│   ├── api-spec.yaml
│   ├── contract-abi.json                  # Copied from contracts-evm/out/
│   └── architecture/
│
├── scripts/
│   ├── deploy-evm.sh                      # forge script Deploy --broadcast
│   └── seed-db.ts
│
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
├── .env.example
└── README.md
```

---

## Smart Contract Design

### EVM - ProofDelivery.sol (Solidity)

The core contract manages delivery lifecycle and escrow. Key state transitions are enforced via modifiers and custom errors.

```
ProofDelivery.sol
  - createDelivery(bytes32 orderId, address recipient, address courier) payable
  - acceptDelivery(bytes32 orderId) onlyCourier
  - confirmDelivery(bytes32 orderId, bytes calldata signature) onlyRecipient
  - openDispute(bytes32 orderId, string calldata reason)
  - resolveDispute(bytes32 orderId, uint8 ruling, uint256 courierBps) onlyArbitrator

DeliveryEscrow.sol
  - lockFunds(bytes32 orderId) internal
  - releaseToCourier(bytes32 orderId) internal
  - refundToSender(bytes32 orderId) internal
  - splitRelease(bytes32 orderId, uint256 courierBps) internal

DisputeResolver.sol
  - assignArbitrator(bytes32 orderId, address arbitrator) onlyOwner
  - submitEvidence(bytes32 orderId, bytes32 evidenceHash)
  - rule(bytes32 orderId, uint8 decision, uint256 courierBps) onlyArbitrator
```

### Solana - proof_delivery program (Anchor / Rust)

Each delivery is stored in a PDA (Program Derived Address) derived from the order ID. The program uses SPL Token for escrow if paying in USDC/USDT, or native SOL for direct payments.

```
Instructions:
  - create_delivery    -> PDA: [b"delivery", order_id]
  - accept_delivery    -> validates courier pubkey
  - confirm_delivery   -> ed25519 signature verification via sysvar
  - open_dispute       -> PDA: [b"dispute", order_id]
  - resolve_dispute    -> multisig or DAO arbitrator

Accounts:
  - DeliveryOrder (PDA)
  - DeliveryProof (PDA, created on confirm)
  - Dispute (PDA, created on open_dispute)
  - EscrowVault (token account, authority = program PDA)
```

---

## API Reference

All endpoints are prefixed with `/api/v1`.

| Method | Path | Description | Auth |
|---|---|---|---|
| POST | `/orders` | Create a new delivery order | SME JWT |
| GET | `/orders` | List orders for authenticated SME | SME JWT |
| GET | `/orders/:id` | Get single order with full details | JWT |
| PATCH | `/orders/:id/accept` | Courier accepts order | Courier JWT |
| POST | `/orders/:id/confirm` | Recipient confirms delivery | Sig / OTP |
| GET | `/orders/:id/qr` | Get delivery QR payload | JWT |
| POST | `/orders/:id/dispute` | Open a dispute | JWT |
| GET | `/disputes` | List disputes (admin) | Admin JWT |
| PATCH | `/disputes/:id/resolve` | Resolve dispute with ruling | Admin JWT |
| POST | `/auth/wallet` | Sign in with wallet (SIWS/SIWE) | - |
| POST | `/auth/otp/request` | Request OTP for non-wallet users | - |
| POST | `/auth/otp/verify` | Verify OTP | - |
| GET | `/couriers` | List available couriers | SME JWT |
| POST | `/couriers` | Register as courier | - |

Full OpenAPI 3.0 spec is available at `docs/api-spec.yaml`.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/thetruesammyjay/proofchain.git
cd proofchain
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Fill in the required values. See [Environment Variables](#environment-variables) below.

### 4. Set Up the Database

```bash
# Push schema to NeonDB
pnpm --filter backend db:push

# Or run migrations
pnpm --filter backend db:migrate
```

### 5. Start Development Servers

```bash
# Start all apps in parallel (Turborepo)
pnpm dev

# Or start individually
pnpm --filter frontend dev
pnpm --filter backend dev
```

### 6. Deploy / Test Contracts

#### EVM

```bash
cd apps/contracts-evm

# Install submodules
forge install

# Run tests
forge test --gas-report

# Deploy to local Anvil
anvil &
forge script script/Deploy.s.sol --broadcast --rpc-url http://localhost:8545

# Deploy to Sepolia testnet
forge script script/Deploy.s.sol --broadcast \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $DEPLOYER_PRIVATE_KEY \
  --verify --etherscan-api-key $ETHERSCAN_API_KEY
```

#### Solana

```bash
cd apps/contracts-solana

# Build program
anchor build

# Run tests (local validator)
anchor test

# Deploy to devnet
anchor deploy --provider.cluster devnet

# Copy IDL to frontend
cp target/idl/proof_delivery.json ../../apps/frontend/src/lib/anchor/idl.json
cp target/idl/proof_delivery.json ../../apps/backend/src/config/idl.json
```

---

## Environment Variables

### Frontend (`apps/frontend/.env.local`)

```env
NEXT_PUBLIC_API_URL=https://your-backend.railway.app
NEXT_PUBLIC_CHAIN=solana          # or evm

# EVM
NEXT_PUBLIC_CONTRACT_ADDRESS=0x...
NEXT_PUBLIC_CHAIN_ID=11155111     # Sepolia

# Solana
NEXT_PUBLIC_PROGRAM_ID=YourProgram111...
NEXT_PUBLIC_SOLANA_RPC=https://api.devnet.solana.com
```

### Backend (`apps/backend/.env`)

```env
DATABASE_URL=postgresql://...@neon.tech/proofchain
PORT=4000
NODE_ENV=development

JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=7d

# EVM
EVM_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/...
CONTRACT_ADDRESS=0x...
DEPLOYER_PRIVATE_KEY=0x...

# Solana
SOLANA_RPC_URL=https://api.devnet.solana.com
PROGRAM_ID=YourProgram111...
AUTHORITY_KEYPAIR=./keypair.json

# Storage
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
PINATA_JWT=...

# Notifications
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_...
TERMII_API_KEY=...         # Nigerian SMS provider
```

---

## Deployment

### Frontend - Vercel

Connect the `apps/frontend` directory to a Vercel project. Set the root directory to `apps/frontend` and configure environment variables in the Vercel dashboard.

```bash
# Or deploy via CLI
vercel --cwd apps/frontend
```

### Backend - Railway

Create a Railway project and connect the `apps/backend` directory. Railway will auto-detect Node.js. Set environment variables in the Railway dashboard.

```bash
# Or deploy via Railway CLI
railway up --service backend
```

### Backend (Python Alt) - Hugging Face Spaces

Set the Space type to **Docker** and point to `apps/backend-py/`. The `pyproject.toml` and `uv.lock` files handle dependency management.

```bash
cd apps/backend-py
uv sync
uvicorn main:app --host 0.0.0.0 --port 7860
```

### Database - NeonDB

Create a project on [neon.tech](https://neon.tech), copy the connection string, and set it as `DATABASE_URL` in your backend environment.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature-name`
3. Commit using conventional commits: `git commit -m "feat(orders): add dispute escalation"`
4. Push and open a pull request against `main`

All PRs must pass CI (lint, type-check, unit tests, forge/anchor tests) before merging.

---

## License

MIT License. See [LICENSE](./LICENSE) for details.

---

> Built by [@thetruesammyjay](https://github.com/thetruesammyjay)