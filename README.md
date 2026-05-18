# Cipher
**Web3 Content Paywalls & Micro-Tipping Engine on Stellar**

Cipher is a decentralized content monetization protocol built on **Stellar using Soroban smart contracts**. It enables creators to encrypt any piece of content — articles, podcast episodes, videos, or downloads — and unlock it for readers instantly upon micro-payment, with fees as low as $0.02 per piece. Creators embed a single widget on any blog, app, or website. When a user pays in XLM or a stablecoin, the Soroban contract registers the transaction, updates access state on-chain, and emits an event that triggers secure decryption key delivery to the reader's browser.

The project solves the problem of high transaction fees making micro-payments economically unviable on most blockchains. Stellar's sub-cent fees make paying $0.02 for a single article genuinely profitable for creators — something architecturally impossible on Ethereum. Cipher is built for developers, indie creators, publishers, and communities who want composable, censorship-resistant content monetization without platform lock-in.

---

## 🚀 Core Features

- Non-custodial content paywall and tipping via Soroban smart contracts
- Symmetric content encryption with on-chain access state management
- Instant key delivery on payment — no polling, event-driven unlock
- Per-piece and subscription-style access tiers
- Support for XLM and USDC micro-payments (sub-cent transaction fees)
- Embeddable JavaScript widget — one script tag, any website
- Creator dashboard for content management, analytics, and earnings
- Tip jar mode for voluntary reader contributions without hard paywalls

---

## 🏗 Architecture Overview

Cipher is split across three repositories, each representing one layer of the full-stack decentralized application. They are designed to work together as a single end-to-end system.

- **Smart Contracts (`cipher-contracts`)**
  Soroban smart contracts written in Rust that define the entire on-chain protocol. This layer handles payment verification, per-user access state, tip registration, and event emission. When a valid micro-payment is received, the contract updates the buyer's access record and emits a structured unlock event that the backend listens for. No central party controls access — the contract is the source of truth.

- **Backend (`cipher-api`)**
  Node.js off-chain service layer that bridges the smart contracts and the embeddable widget. It manages content encryption and encrypted storage, indexes Soroban contract events in real time, and — upon detecting a confirmed unlock event for a user — delivers the decryption key over an authenticated short-lived channel. It also handles creator onboarding, content upload, analytics aggregation, and the tip ledger.

- **Frontend & Widget (`cipher-app`)**
  Next.js application and embeddable JavaScript widget. The creator-facing dashboard lives in the Next.js app. The embeddable widget is a self-contained script that creators drop onto any site with a single `<script>` tag — it handles wallet connection, payment initiation, event listening, and in-place content decryption entirely in the browser. The frontend reads on-chain access state directly from Stellar and calls the backend only for key delivery.

> **System flow:** Widget / Frontend → Backend → Smart Contracts
> The contracts define payment and access rules. The backend manages encryption and reacts to on-chain events. The widget surfaces the full experience on any third-party site.

---

## 📁 Repository Structure

### `cipher-contracts` — Soroban Smart Contracts
```text
cipher-contracts/
├── contracts/
│   ├── paywall/           # Payment verification and per-user access state
│   ├── tips/              # Tip jar registration and creator ledger
│   └── access/            # Subscription tier and expiry logic
├── tests/                 # Contract unit and integration tests
├── scripts/               # Deploy and invoke helpers
└── Cargo.toml
```

### `cipher-api` — Node.js Backend
```text
cipher-api/
├── src/
│   ├── content/           # Content upload, encryption, and encrypted storage
│   ├── keys/              # Decryption key custody and secure delivery
│   ├── indexer/           # Soroban event listener and access state sync
│   ├── creators/          # Creator onboarding, content management, payouts
│   ├── analytics/         # Earnings, view counts, tip aggregation
│   └── auth/              # Wallet-based authentication and key delivery sessions
├── prisma/                # Database schema and migrations
├── tests/
└── package.json
```

### `cipher-app` — Next.js Frontend & Embeddable Widget
```text
cipher-app/
├── app/
│   ├── dashboard/         # Creator dashboard — content, earnings, settings
│   ├── publish/           # Content upload and paywall configuration flow
│   └── explore/           # Public content discovery feed
├── widget/                # Embeddable paywall widget (self-contained bundle)
│   ├── src/
│   │   ├── Widget.tsx     # Core widget component
│   │   ├── payment.ts     # Stellar payment initiation
│   │   ├── decrypt.ts     # In-browser content decryption
│   │   └── events.ts      # On-chain event listener
│   └── dist/              # Built widget bundle (cipher-widget.js)
├── components/
├── lib/                   # Stellar SDK and API client utils
└── package.json
```

---

## 🛠 Setup Instructions

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) — [Download](https://nodejs.org/)
- **npm** or **pnpm** — Comes with Node.js
- **Rust** (stable toolchain) — [Install](https://rustup.rs/)
- **Soroban CLI** — Instructions below
- **Stellar testnet account** — We'll create this in setup
- **PostgreSQL** (v14 or higher) — Required for the backend

### Installation Overview

1. Set up the Stellar identity and testnet
2. Clone and configure the smart contracts
3. Deploy contracts to testnet
4. Set up and run the backend
5. Set up and run the frontend and widget
6. Embed the widget on a test page
7. Run tests

---

## 🌐 1. Stellar & Soroban Setup

### Install Soroban CLI
```bash
cargo install --locked stellar-cli --features opt
```

Or use the install script:
```bash
curl -fsSL https://github.com/stellar/stellar-cli/raw/main/install.sh | sh
```

Verify installation:
```bash
stellar --version
```

### Configure Stellar Testnet
```bash
stellar network add --global testnet \
  --rpc-url https://soroban-testnet.stellar.org:443 \
  --network-passphrase "Test SDF Network ; September 2015"
```

### Generate Identity & Fund Account
```bash
stellar keys generate --global deployer --network testnet
```

Get your address:
```bash
stellar keys address deployer
```

Fund via Friendbot:
```bash
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
```

Verify balance:
```bash
stellar account balance --id deployer --network testnet
```

---

## 🔗 2. Smart Contracts Setup (`cipher-contracts`)

```bash
git clone https://github.com/your-org/cipher-contracts.git
cd cipher-contracts
```

### Add WASM Build Target
```bash
rustup target add wasm32-unknown-unknown
```

### Build Contracts
```bash
cargo build --target wasm32-unknown-unknown --release
```

### Deploy Contracts

Deploy the paywall contract:
```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/cipher_paywall.wasm \
  --source deployer \
  --network testnet
```

Deploy the tips contract:
```bash
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/cipher_tips.wasm \
  --source deployer \
  --network testnet
```

Save both contract IDs — you will need them for backend and frontend configuration.

### Initialize Paywall Contract
```bash
stellar contract invoke \
  --id YOUR_PAYWALL_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --usdc_token CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA \
  --min_price 20000 # 0.02 USDC in stroops
```

### Initialize Tips Contract
```bash
stellar contract invoke \
  --id YOUR_TIPS_CONTRACT_ID \
  --source deployer \
  --network testnet \
  -- initialize \
  --admin $(stellar keys address deployer) \
  --paywall_contract YOUR_PAYWALL_CONTRACT_ID
```

---

## 🖥 3. Backend Setup (`cipher-api`)

```bash
git clone https://github.com/your-org/cipher-api.git
cd cipher-api
npm install
```

### Create Environment File

Create `.env` in the project root:
```env
PORT=3001
NODE_ENV=development

# Stellar Network
STELLAR_NETWORK=testnet
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
HORIZON_URL=https://horizon-testnet.stellar.org

# Contract IDs (from deployment step)
PAYWALL_CONTRACT_ID=YOUR_PAYWALL_CONTRACT_ID
TIPS_CONTRACT_ID=YOUR_TIPS_CONTRACT_ID

# Encryption
# Master key used server-side to wrap and store per-content encryption keys
MASTER_ENCRYPTION_KEY=your_32_byte_hex_master_key_here

# Key delivery session TTL (seconds) — how long a decryption key link stays valid
KEY_DELIVERY_TTL=30

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/cipher

# Optional caching
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=your_jwt_secret_here

# Storage — where encrypted content blobs are stored
STORAGE_PROVIDER=local         # Options: local | s3 | r2
STORAGE_PATH=./storage         # For local provider
# AWS_BUCKET=your-bucket       # For s3 provider
# AWS_REGION=us-east-1
```

### Run Database Migrations
```bash
npm run migrate
```

### Start Backend Server
```bash
npm run dev
```

Backend should now be running at `http://localhost:3001`

### Verify Backend
```bash
curl http://localhost:3001/health
```

---

## 🌐 4. Frontend & Widget Setup (`cipher-app`)

```bash
git clone https://github.com/your-org/cipher-app.git
cd cipher-app
pnpm install
```

### Create Environment File

Create `.env.local` in the project root:
```env
NEXT_PUBLIC_BASE_URL=https://cipher.so
NEXT_PUBLIC_API_URL=http://localhost:3001

# Stellar
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_HORIZON_TESTNET_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org

# Contract IDs
NEXT_PUBLIC_PAYWALL_CONTRACT_ID=YOUR_PAYWALL_CONTRACT_ID
NEXT_PUBLIC_TIPS_CONTRACT_ID=YOUR_TIPS_CONTRACT_ID

# Community
NEXT_PUBLIC_DISCORD_URL=https://discord.gg/cipher
NEXT_PUBLIC_GITHUB_URL=https://github.com/your-org
```

### Run Development Server
```bash
pnpm dev
```

Frontend should now be running at `http://localhost:3000`

### Build the Embeddable Widget

The widget is a separate self-contained bundle built independently from the Next.js app:

```bash
cd widget
pnpm install
pnpm build
```

This outputs `widget/dist/cipher-widget.js` — the single file creators embed on their sites.

### Build for Production
```bash
pnpm build
pnpm start
```

---

## 🧩 5. Embedding the Widget

Once the widget is built (or served from your CDN), creators add one script tag and one placeholder element to their HTML:

```html
<!-- Place this where the paywall should appear -->
<div
  id="cipher-paywall"
  data-content-id="YOUR_CONTENT_ID"
  data-price="0.02"
  data-currency="USDC"
  data-creator="GXXXXXXX...YOUR_STELLAR_ADDRESS"
>
</div>

<!-- Load the Cipher widget -->
<script
  src="https://cdn.cipher.so/cipher-widget.js"
  data-api-url="https://api.cipher.so"
  data-network="testnet"
  async
></script>
```

The widget handles everything from this point — wallet detection, payment initiation, on-chain event listening, and in-browser content decryption. No server-side integration is required on the creator's website.

For tip jar mode (no hard paywall):
```html
<div
  id="cipher-paywall"
  data-content-id="YOUR_CONTENT_ID"
  data-mode="tip"
  data-suggested-tip="0.05"
  data-currency="XLM"
  data-creator="GXXXXXXX...YOUR_STELLAR_ADDRESS"
>
</div>
```

---

## 🧪 6. Running Tests

### Contract Tests
```bash
cd cipher-contracts
cargo test
```

Run a specific contract's tests:
```bash
cargo test -p cipher_paywall
cargo test -p cipher_tips
```

### Backend Tests
```bash
cd cipher-api
npm test
```

Run with coverage:
```bash
npm run test:coverage
```

### Widget Unit Tests
```bash
cd cipher-app/widget
pnpm test
```

### Frontend Tests
```bash
cd cipher-app
pnpm test
```

Run E2E tests (requires running backend and deployed contracts):
```bash
pnpm test:e2e
```

### Integration Tests

From any repository root:
```bash
npm run test:integration
```

> Integration tests require all three services running, contracts deployed on testnet, and at least one piece of test content uploaded via the backend.

---

## 🌍 Network Configuration

### Testnet

| Parameter | Value |
|---|---|
| Network Passphrase | `Test SDF Network ; September 2015` |
| RPC URL | `https://soroban-testnet.stellar.org:443` |
| Horizon URL | `https://horizon-testnet.stellar.org` |
| Friendbot | `https://friendbot.stellar.org` |

### Contract Addresses (Testnet)

| Contract | Address |
|---|---|
| Paywall Contract | `CXXXXXX...` *(update after deployment)* |
| Tips Contract | `CXXXXXX...` *(update after deployment)* |
| USDC Token | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` |

---

## 🐛 Troubleshooting

### Payment Sent But Content Stays Locked

**Error:** Widget shows "Payment confirmed" but content does not decrypt

**Solution:**
1. Check the backend indexer logs — it should have picked up the `ContentUnlocked` event from the contract
2. Verify the `PAYWALL_CONTRACT_ID` matches across all three services
3. Confirm the backend's `KEY_DELIVERY_TTL` has not expired — the key delivery window is short by design; the user may need to retry
4. Check that the content ID in the widget `data-content-id` attribute exactly matches the ID registered on-chain

### Decryption Key Delivered But Content Garbled

**Error:** Content renders as unreadable characters after unlock

**Solution:**
1. Verify the content was encrypted with AES-256-GCM and the IV is being passed correctly alongside the ciphertext
2. Ensure the `MASTER_ENCRYPTION_KEY` in `.env` has not changed since the content was originally encrypted — rotating this key invalidates all existing encrypted content
3. Re-upload the content via the creator dashboard to re-encrypt with the current key

### Widget Not Loading on Third-Party Site

**Error:** Widget placeholder `div` stays empty, no wallet prompt

**Solution:**
1. Check browser console for CORS errors — ensure the backend's allowed origins include the creator's domain
2. Verify `cipher-widget.js` is loading from the correct CDN or local path
3. Confirm the `data-content-id` and `data-creator` attributes are present on the placeholder `div`
4. Check that [Freighter](https://freighter.app) is installed — Cipher uses it for wallet interaction

### Frontend Can't Connect to Wallet

**Error:** `Failed to connect wallet`

**Solution:**
1. Ensure [Freighter](https://freighter.app) is installed in your browser
2. Switch Freighter to the **Testnet** network
3. Confirm `NEXT_PUBLIC_STELLAR_NETWORK=testnet` is set in `.env.local`

### Backend Can't Index Contract Events

**Error:** `RPC connection timeout` or `Ledger not found`

**Solution:**
1. Verify `SOROBAN_RPC_URL` is correct in `.env`
2. Check Stellar testnet status: [status.stellar.org](https://status.stellar.org)
3. Try the alternative RPC endpoint: `https://soroban-testnet.stellar.org:443`

### Contract Build Fails

**Error:** `wasm32-unknown-unknown target not found`

**Solution:**
```bash
rustup target add wasm32-unknown-unknown
```

### Contract Deployment Fails

**Error:** `insufficient balance`

**Solution:**
```bash
curl "https://friendbot.stellar.org?addr=$(stellar keys address deployer)"
```

---

## 📚 Documentation & Resources

- **Stellar Documentation:** [developers.stellar.org](https://developers.stellar.org/docs/build/smart-contracts)
- **Soroban Docs:** [soroban.stellar.org/docs](https://soroban.stellar.org/docs)
- **Freighter Wallet:** [freighter.app](https://freighter.app)
- **Soroban Examples:** [github.com/stellar/soroban-examples](https://github.com/stellar/soroban-examples)
- **Contract Architecture:** [cipher-contracts/README.md](https://github.com/your-org/cipher-contracts)
- **API Reference:** [cipher-api/README.md](https://github.com/your-org/cipher-api)
- **Widget Integration Guide:** [cipher-app/widget/README.md](https://github.com/your-org/cipher-app)

---

## 🤝 Contributing

See our detailed [CONTRIBUTING.md](CONTRIBUTING.md) for coding standards (Rust/Soroban, TypeScript), Git workflow, naming conventions, and the full PR process. Contributions across all three repositories are welcome.

---

## 🗺 Roadmap

### Current Phase (Q2 2026)
- ✅ Paywall and access state contract
- ✅ Per-content AES-256-GCM encryption pipeline
- ✅ On-chain event-driven key delivery
- 🚧 Embeddable widget (v1 — article and text content)
- 🚧 Creator dashboard — upload, pricing, earnings
- 🚧 Tip jar mode

### Next Phase (Q3 2026)
- Subscription-style access tiers (time-based access passes)
- Video and podcast episode paywall support
- Widget theming API (creators can match their site design)
- Payout aggregation and one-click withdrawal to creator wallet
- Mobile-optimized widget

### Future
- Mainnet deployment
- Permissionless creator onboarding (no backend account required)
- NFT-gated content access (own the NFT, bypass the paywall)
- DAO-governed protocol fee parameters
- Multi-CDN encrypted content delivery network
- Native mobile SDK (iOS / Android)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Stellar Development Foundation for the Soroban platform and sub-cent fee architecture
- Drips Wave for grants and support
- Open-source contributors and early creator testers

---

## 📞 Support

Need help? Here's how to get support:

1. Check the [Troubleshooting](#-troubleshooting) section above
2. Search [existing issues](https://github.com/your-org/cipher-contracts/issues)
3. Open a [new issue](https://github.com/your-org/cipher-contracts/issues/new) with detailed reproduction steps
4. Join our [Discord community](https://discord.gg/cipher) *(if available)*

---

**Built with ❤️ on Stellar**
