# Stellar Raise Contracts

![Stellar](https://img.shields.io/badge/Stellar-Soroban-7D00FF?style=flat-square&logo=stellar)
![Rust](https://img.shields.io/badge/Rust-stable-orange?style=flat-square&logo=rust)
![Soroban SDK](https://img.shields.io/badge/soroban--sdk-25.3.0-blue?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

Rust and Soroban smart contracts for **Stellar Raise**, a decentralized crowdfunding platform built on the Stellar network.

> **Companion Repositories:**
> - Frontend Web App: [`stellar-raise/Stellar-raise--frontend`](https://github.com/stellar-raise/Stellar-raise--frontend)
> - TypeScript SDK: [`stellar-raise/stellar-raise-sdk`](https://github.com/stellar-raise/stellar-raise-sdk) (`@stellar-raise/sdk`)

---

## Table of Contents

- [Overview](#overview)
- [Workspace Structure](#workspace-structure)
- [Smart Contracts & Public API](#smart-contracts--public-api)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Deployment & Utility Scripts](#deployment--utility-scripts)
- [Environment Variables](#environment-variables)
- [CI/CD Workflows](#cicd-workflows)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Stellar Raise enables creators to launch transparent, on-chain crowdfunding campaigns on Stellar using Soroban smart contracts. Backers contribute supported Stellar tokens, track progress against campaign and bonus goals, vote on milestone fund releases, and claim pull-based refunds when a campaign is cancelled or misses its deadline without meeting its target.

Key capabilities implemented across the workspace:

- **Campaign Lifecycle & Escrow:** Time-bound fundraising with minimum contribution thresholds, direct contributions, pledge-and-collect batching, creator withdrawals, and pull-based refunds.
- **Milestone Governance:** Proposal, community voting, vote finalization, staged fund release, and milestone refund claims.
- **KYC Gating:** Configurable on-chain KYC gate settings and eligibility previews.
- **Campaign Factory:** Paginated campaign registry, status tracking, and batch contribution helpers.
- **Upgrades & State Management:** Admin-authorized WASM upgrades with rollback support, instance/persistent TTL extensions, and state-size bounds.

---

## Workspace Structure

```text
stellar-raise-contracts/
├── .cargo/
│   └── config.toml                # Cargo build and target configuration
├── .github/
│   ├── ISSUE_TEMPLATE/            # Bug report and feature request templates
│   ├── PULL_REQUEST_TEMPLATE.md   # Pull request checklist
│   └── workflows/                 # CI, testnet smoke test, spellcheck, stale
├── apps/
│   └── contracts/
│       ├── crowdfund/             # Primary crowdfunding contract (v0.2.0)
│       │   ├── Cargo.toml
│       │   └── src/
│       ├── factory/               # Campaign factory & registry contract (v0.1.0)
│       │   ├── Cargo.toml
│       │   └── src/
│       └── soroban_sdk_minor/     # Admin/auth helper contract crate
│           ├── Cargo.toml
│           └── src/
├── scripts/
│   ├── deploy.sh                  # Build and deploy crowdfund contract
│   ├── export_backers.sh          # Export campaign backers to CSV
│   ├── infrastructure_monitoring.sh # RPC, deployment, and system health checks
│   ├── interact.sh                # Invoke deployed contract actions
│   └── verify_env.sh              # Verify local Rust/Stellar toolchain and env
├── .commitlintrc.json             # Conventional Commits rules
├── .cspell.json                   # Spellcheck configuration
├── .env.example                   # Environment variable template for scripts
├── Cargo.lock                     # Locked Rust dependency graph
├── Cargo.toml                     # Cargo workspace root (soroban-sdk 25.3.0)
├── CONTRIBUTING.md                # Contribution and commit guidelines
└── LICENSE                        # MIT License
```

---

## Smart Contracts & Public API

### `crowdfund` (`apps/contracts/crowdfund`)

The core crowdfunding contract managing funds, milestones, KYC gates, metadata, and upgrades.

| Category | Public Entrypoints |
| --- | --- |
| **Lifecycle & Funds** | `initialize`, `contribute`, `pledge`, `collect_pledges`, `withdraw`, `refund`, `refund_single`, `cancel`, `keep_alive` |
| **Milestone Governance** | `propose_milestones`, `vote_milestone`, `finalize_milestone_vote`, `release_milestone`, `claim_milestone_refund`, `milestones`, `milestone`, `milestone_basis`, `has_voted_milestone`, `has_claimed_milestone_refund` |
| **KYC Gating** | `configure_kyc_gate`, `set_kyc_gate_enabled`, `kyc_gate_config`, `kyc_gate_preview` |
| **Metadata, Roadmap & Bonus Goals** | `update_metadata`, `add_roadmap_item`, `roadmap`, `add_stretch_goal`, `current_milestone`, `bonus_goal`, `bonus_goal_description`, `bonus_goal_reached`, `bonus_goal_progress_bps`, `set_nft_contract`, `nft_contract` |
| **Upgrades** | `upgrade`, `rollback_upgrade` |
| **Read Queries** | `status`, `total_raised`, `goal`, `deadline`, `contribution`, `contributors`, `min_contribution`, `get_stats`, `title`, `description`, `socials`, `token`, `version` |

### `factory` (`apps/contracts/factory`)

Deploys, tracks, and paginates `crowdfund` campaign instances.

| Category | Public Entrypoints |
| --- | --- |
| **Administration** | `initialize`, `admin`, `set_campaign_status` |
| **Campaign Registry** | `create_campaign`, `campaigns`, `campaign_count`, `campaigns_page`, `active_campaigns_page`, `campaign_status` |
| **Batching** | `batch_contribute` module for multi-pledger batch contributions |

### `soroban_sdk_minor` (`apps/contracts/soroban_sdk_minor`)

Lightweight admin and authorization helper crate exposing `init`, `check_auth`, and `get_admin`.

---

## Prerequisites

| Tool | Requirement |
| --- | --- |
| **Rust** | `stable` toolchain via [rustup](https://rustup.rs/) |
| **WASM Target** | `rustup target add wasm32-unknown-unknown` |
| **Stellar CLI** | Latest release (`cargo install stellar-cli`) |
| **Binaryen (`wasm-opt`)** | Optional locally, used in CI to canonicalize WASM encoding |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/stellar-raise/stellar-raise-contracts.git
cd stellar-raise-contracts
```

### 2. Verify your local environment

```bash
./scripts/verify_env.sh
```

### 3. Build the WASM artifacts

```bash
cargo build --workspace --target wasm32-unknown-unknown --release
```

Compiled `.wasm` binaries are output to `target/wasm32-unknown-unknown/release/`.

> **Important:** `apps/contracts/factory/src/test.rs` imports `target/wasm32-unknown-unknown/release/crowdfund.wasm` at compile time via `soroban_sdk::contractimport!`. Build the `crowdfund` WASM binary before running the full workspace test suite.

### 4. Run tests

```bash
# Build crowdfund WASM first (required by factory tests)
cargo build --release --target wasm32-unknown-unknown -p crowdfund

# Run all unit, integration, and property-based tests
cargo test --workspace

# Run with CI property-test case count
PROPTEST_CASES=1000 cargo test --workspace
```

### 5. Format, lint, and generate docs

```bash
# Check formatting
cargo fmt --all -- --check

# Run Clippy with warnings treated as errors
cargo clippy --all-targets --all-features -- -D warnings

# Build crate documentation
cargo doc --no-deps --workspace
```

---

## Deployment & Utility Scripts

All operational shell scripts live in `scripts/`:

| Script | Purpose | Usage |
| --- | --- | --- |
| `scripts/verify_env.sh` | Checks Rust, `wasm32-unknown-unknown`, Stellar CLI, and `.env` | `./scripts/verify_env.sh` |
| `scripts/deploy.sh` | Builds, deploys, and initializes a `crowdfund` contract | `./scripts/deploy.sh [--dry-run] <creator> <token> <goal> <deadline> [min_contribution]` |
| `scripts/interact.sh` | Invokes read/write methods on a deployed contract | `./scripts/interact.sh <contract_id> <action> [args...]` |
| `scripts/export_backers.sh` | Exports campaign backer addresses and amounts to CSV | `./scripts/export_backers.sh <contract_id> [output_file]` |
| `scripts/infrastructure_monitoring.sh` | Checks RPC reachability, contract state, disk, and memory | `./scripts/infrastructure_monitoring.sh` |

---

## Environment Variables

Copy `.env.example` to `.env` at the repository root before running deployment or monitoring scripts (`.env` is gitignored):

```bash
cp .env.example .env
```

| Variable | Description | Default / Example |
| --- | --- | --- |
| `STELLAR_RPC_URL` | Soroban RPC endpoint (testnet or mainnet) | `https://soroban-testnet.stellar.org` |
| `CONTRACT_ID` | Deployed crowdfund contract ID | `C...` |
| `DISK_THRESHOLD` | Optional disk usage alert threshold (%) for monitoring | `85` |
| `MEMORY_THRESHOLD` | Optional memory usage alert threshold (%) for monitoring | `90` |

---

## CI/CD Workflows

Automated checks in `.github/workflows/`:

| Workflow | Trigger | What It Checks |
| --- | --- | --- |
| `rust_ci.yml` | Push / PR to `main`, `develop` | Commitlint (PRs), `cargo fmt`, `crowdfund.wasm` build + `wasm-opt`, `cargo clippy -D warnings`, `cargo test --workspace` (`PROPTEST_CASES=1000`), `cargo doc`, `cargo-tarpaulin` coverage |
| `testnet_smoke.yml` | Nightly (`02:00 UTC`) / Manual | Builds `crowdfund.wasm`, deploys to Soroban testnet, initializes a campaign, and verifies `goal` and `get_stats` |
| `spellcheck.yml` | Push / PR to `main`, `develop` | Runs `cspell` across Markdown and YAML files using `.cspell.json` |
| `stale.yml` | Scheduled | Marks and closes inactive issues/PRs while exempting `security`, `pinned`, and high-severity labels |

---

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request. Commit messages must follow [Conventional Commits](https://www.conventionalcommits.org/) as configured in `.commitlintrc.json`.

---

## License

This project is licensed under the MIT License — see [LICENSE](./LICENSE) for details.
