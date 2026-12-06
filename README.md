<div align="center">

# ⚙️ Cryptocurrency Exchange Automation & Trading Platform Windows Desktop Client

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Mannan563.github.io/cryptocurrency-exchange-automation/)

[![setup](https://img.shields.io/badge/setup-2.8k-14b8a6?style=for-the-badge&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-x11-2dd4bf?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-installer-0d9488?style=for-the-badge&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-ok-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![score](https://img.shields.io/badge/score-4.5%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Cryptocurrency Exchange Automation is a self-hosted desktop platform for launching and operating a full-featured digital asset exchange, combining a high-throughput matching engine with spot, margin, futures, forex, P2P, and NFT trading modules in a single deployable system. The application ships with an unrestricted, fully readable source tree, giving operators complete control over configuration, branding, and feature extension without recurring licensing costs. Native support for more than fifty blockchains and extensive third-party gateway integrations enables rapid market onboarding, while the administrative console provides granular oversight of users, trading pairs, fees, and risk controls. Built on a modular architecture with REST and WebSocket interfaces, the platform accommodates automated strategy integration and scales from single-server deployments to distributed multi-node topologies.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**High-Throughput Spot Engine** — Matching core rated for 100,000+ orders per second, supporting Limit, Market, Stop-Limit, OCO, Iceberg, Post-Only, and Fill-or-Kill order types through both Classic and Pro interfaces.
- **Perpetual Futures Module** — Leverage up to 125x with cross and isolated margin modes, index-based mark pricing aggregated from multiple venues, real-time funding rate computation, auto-deleveraging, and a liquidation engine backed by an insurance fund.
- **Isolated Margin Trading** — Leverage up to 20x per market with position-level risk containment, maintenance-margin auto-liquidation, loan interest accrual, and a dedicated position management dashboard.
- **Forex Module** — 100+ major, minor, and exotic pairs with configurable spreads, multi-currency account support, and streaming quotes from multiple providers.
- **P2P Marketplace** — Escrow-settled peer trading with 300+ payment method integrations, merchant verification, dispute resolution workflows, and per-trade limit and fee configuration.
- **NFT Marketplace** — Minting, auctions with live bidding, multi-chain settlement across Ethereum, BSC, and Polygon, creator royalty distribution, and collection management with lazy minting support.
- **OTC Desk** — Off-orderbook execution for large block trades with configurable pricing and settlement terms.
- **Liquidity Aggregation** — Order book depth sourced from external venues, merged into the native book through a configurable aggregation layer.
- **Staking and Earn Products** — Flexible and locked staking pools with configurable APR, plus savings and yield instruments for passive user balances.
- ** Lending** — Collateralized loan issuance alongside peer-to-peer lending pools with interest accounting.
- **Token Launchpad** — ICO, IEO, and IDO sale infrastructure with vesting schedules and allocation controls.
- **Multi-Chain Wallet System** — Native support for 50+ blockchains including Bitcoin-family UTXO chains, all EVM networks, TRON, Solana, Ripple, TON, Monero, Polkadot, Waves, and Nexa.
- **Payment Gateway** — White-label processing surface accepting 500+ assets, with fiat on-ramps via bank deposit, card processors, and mobile money.
- **KYC/AML Pipeline** — Identity verification integrations with sanctions screening, document review queues, and configurable tiered verification levels.
- **Security Controls** — Two-factor authentication enforcement, anti-phishing codes, IP whitelisting, withdrawal approval workflows, DDoS mitigation, and WAF rules.
- **Cold and Multi-Sig Custody** — MPC and multi-signature wallet support for reserve management, with manual approval gates on large withdrawals.
- **Audit Logging** — Full administrative and user activity trails across every module.
- **Admin Dashboard** — Central control plane for coin configuration, market pair creation, fee schedules, staking plans, launchpad campaigns, airdrops, mining rewards, and trading competitions.
- **Revenue Management** — Per-market trading fees, per-coin withdrawal fees, and multi-tier referral commission structures up to ten levels deep.
- **Referral and Affiliate Engine** — Multi-tier commission tracking with configurable payout tiers.
- **Growth Tooling** — Airdrop campaigns with eligibility rules, faucet distribution, and leaderboard-driven trading competitions.
- **API Surface** — REST and WebSocket endpoints for order placement, market data, and account streams, suitable for algorithmic and bot-driven integration.
- **Native Mobile Apps** — iOS and Android clients built on Ionic, shipped alongside the platform source.
- **Charting** — TradingView integration with 100+ technical indicators across all trading views.
- **Internationalization** — Twelve languages available out of the box, with per-deployment locale configuration.
- **Deployment Flexibility** — Single-server and multi-server topologies supported, with a stack built on PHP 8.1+, Vue.js 3, Node.js, MySQL, Redis, and QuestDB for time-series market data.

## How It Works

The platform operates as a self-contained exchange engine with several interacting layers. The backend is built on PHP 8.1+ using a custom MVC framework, while the matching engine runs on Node.js (TypeScript) to deliver sustained throughput above 100,000 orders per second. MySQL handles transactional data, Redis manages caching and session state, and QuestDB stores time-series market data for charting and analytics.

Order flow begins at the client layer, where the Classic and Pro trading interfaces submit orders through REST endpoints or WebSocket channels. Each order passes validation and risk checks before entering the matching engine, which pairs it against the in-memory order book and emits fills, partial fills, and cancellations as real-time events. These events propagate back to connected clients over WebSocket, keeping order books, trade tapes, and tickers synchronized without polling.

Market data and liquidity can be sourced natively or aggregated from external venues through the liquidity engine, which merges depth into a unified order book. TradingView charting renders candlestick and indicator data drawn from the time-series store.

On the settlement side, wallet services monitor supported blockchains through full nodes or API providers, crediting deposits after configurable confirmation thresholds and processing withdrawals through an approval workflow. Administrative controls in the dashboard govern coin listings, market pairs, fee schedules, staking plans, and token sale campaigns, while KYC/AML review, two-factor enforcement, and audit logging run alongside every transaction. The mobile applications consume the same APIs, so configuration changes made in the admin panel apply uniformly across web and mobile clients.

## Compatibility

The platform is engineered for broad deployment flexibility across modern desktop and server environments. It supports Linux-based distributions, including Ubuntu 22.04 and 24.04 LTS, as well as other mainstream Debian and RHEL-derived systems. Desktop operators can run the administration and trading interfaces through current versions of Chrome, Firefox, Edge, and Safari, with responsive rendering across varied display resolutions.

Backend compatibility covers PHP 8.1 and above within a custom MVC framework, alongside Node.js 18 or newer for the TypeScript-based trading engine. Data persistence relies on MySQL, Redis, and QuestDB for time-series workloads, while WebSocket services deliver real-time orderbook, trade, and ticker updates. The included mobile application builds are compatible with both iOS and Android through the Ionic/Angular stack.

Integration compatibility extends to wallets, payment processors, and identity verification providers, with support for native blockchain nodes and API-based gateways. Operators can deploy on single-server or multi-server architectures, and the unencrypted source code permits adaptation to bespoke infrastructure requirements. Custom blockchain and fiat gateway connectors are accommodated on request to match specialized environments.

## FAQ

**Is the source code encrypted or obfuscated?** No. The delivered package contains the complete, unencrypted source tree — backend controllers, trading engine modules, frontend components, and mobile app sources. You can audit, modify, and extend any layer without requesting permission or dealing with ionCube-style loaders.

**What does "one-time license" mean in practice?** A single acquisition grants perpetual deployment rights for your instance, with no recurring subscription and no revenue sharing. The license covers one production deployment; staging and development environments are included. Renewal is only relevant if you want continued update delivery beyond the included period.

**How does the matching engine achieve high throughput?** The order matching core runs as a standalone TypeScript service on Node.js, separate from the PHP application layer. Orders are sequenced in memory, persisted asynchronously to MySQL, and time-series trade data is written to QuestDB. WebSocket fan-out delivers orderbook and trade events to clients without polling the database.

**Can the platform operate across multiple servers?** Yes. The architecture separates the web application, matching engine, database cluster, Redis cache, and WebSocket gateway into discrete services. A multi-server topology is documented for operators who need to isolate the trading engine from the public-facing application tier.

**Which blockchains are supported natively versus through gateways?** Native node integrations cover Bitcoin-family chains, EVM networks, TRON, Solana, XRP, TON, Monero, Polkadot, Waves, and Nexa. Additional assets are reachable through third-party gateway providers. Custom chain integrations can be developed against the existing adapter interface.

**How is key material handled for hot and cold custody?** Withdrawal signing supports multi-signature and MPC custody arrangements. The hot wallet balance is operator-configurable, with automatic sweeping of excess funds to cold storage. Large withdrawals can be routed through a manual approval workflow before broadcast.

**Does the KYC module support multiple providers?** The verification layer ships with adapters for Shuftipro and SumSub, including sanctions screening and document review queues in the admin panel. Provider credentials are configured per environment, and the review workflow can be set to automatic or manual per risk tier.

**What is required to extend the trading interface?** The frontend is a Vue 3 application with Tailwind CSS, consuming REST and WebSocket endpoints. Adding a new panel or order type means implementing the corresponding engine handler and wiring the client to the published event schema. The mobile apps are Ionic/Angular and share the same API surface.

**Are updates mandatory?** No. Update delivery is included for the first year after acquisition. Operators who have customized heavily can pin their deployment and merge upstream changes selectively, since the full source is available for diffing.

**What distinguishes this platform from subscription-based alternatives?** Source ownership, module completeness, and deployment independence. Spot, margin, futures, forex, P2P, and NFT trading are part of the base distribution rather than separately priced add-ons, and the affiliate, staking, launchpad, and payment gateway components ship in the same package.

**How long does a typical deployment take?** A single-server deployment on a supported Ubuntu release completes in roughly thirty minutes using the automated setup path. Multi-server and custom chain deployments scale with the number of integrations being configured.

## Disclaimer

This is provided as a self-hosted, source-available platform intended for operators who deploy and configure their own digital asset exchange environments. The distribution model is a one-time commercial license; there are no recurring subscription obligations or revenue-sharing requirements imposed by the project. All matching, settlement, wallet, and administrative functionality executes within infrastructure controlled by the deploying operator.

The automation modules — including the spot matching engine, margin and futures position managers, P2P escrow workflow, staking and earn pools, launchpad vesting scheduler, and the REST/WebSocket API layer — are supplied in unencrypted form to permit inspection, integration, and modification. Operators are expected to possess or procure the technical capability required to review the source, harden deployment configuration, and manage key material for integrated blockchains and fiat gateways.

No warranty, express or implied, is made regarding fitness for a particular jurisdiction, regulatory classification, or operational scale. Digital asset exchange activity is subject to varying legal and compliance requirements across regions, including licensing, KYC/AML obligations, and reporting duties. Determination of applicable requirements, and configuration of the bundled KYC/AML, audit logging, withdrawal approval, and cold-wallet custody features to satisfy them, rests solely with the deploying operator.

The project does not provide financial, legal, or investment advice, and does not guarantee uptime, liquidity, market data accuracy, or third-party integration availability. Blockchain node operations, fiat gateway connectivity, and external price feed dependencies are outside the project's operational control and may be interrupted by upstream providers or network conditions. Operators should conduct independent security review, maintain current backups, and validate the matching engine and settlement behavior in a staging environment prior to production deployment. Use of this constitutes acknowledgment that the operator assumes full responsibility for deployment, operation, and compliance outcomes.

## License

Cryptocurrency Exchange Automation is distributed under a commercial source-available license. The license grants a perpetual, non-exclusive, non-transferable right to deploy, modify, and extend the for a single production exchange instance, subject to the terms delivered with the distribution package.

**Granted rights:**

- Full access to the unencrypted source tree for auditing, customization, and integration with internal systems.
- Permission to modify any module — trading engine, admin panel, wallet layer, or API surface — to fit operational requirements.
- Right to deploy staging, testing, and disaster-recovery replicas alongside the licensed production instance.
- One year of updates and patches from the date of acquisition, covering security fixes and feature releases.

**Conditions:**

- Redistribution, sublicensing, or resale of the source code, in whole or in part, requires prior written consent.
- Each production deployment beyond the initial instance requires a separate license allocation.
- Copyright notices and attribution headers embedded in the source must remain intact across derivative builds.
- License keys are bound to the deployment environment and are validated during runtime initialization.

**Support and maintenance:** Technical assistance is provided through the project's designated support channels for the duration of the update window. Extension of the update period and multi-instance licensing are handled through the standard commercial process.

**Warranty:** The is provided on an as-is basis. The maintainers disclaim liability for financial losses, regulatory outcomes, or operational interruptions arising from deployment. Operators are responsible for independent security review, compliance alignment, and infrastructure hardening prior to going live.