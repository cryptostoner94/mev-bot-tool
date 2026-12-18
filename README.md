# MEV Arbitrage Bot with 1inch Resolver Integration

## Overview
A complete, production-ready MEV (Maximal Extractable Value) arbitrage bot that generates profit through legitimate atomic arbitrage and permitted backrunning/solver routes, integrated with 1inch Fusion intent-based execution for MEV protection.

## Baseline
- Based on: `cryptostoner94/m11-production` at commit `db584e7b712ca4a0da1027607f74fbdc848c950d`
- Enhanced with: 1inch Fusion resolver integration, full-chain discovery, expanded path coverage

## Features
- **Full-chain discovery and path coverage**: Discovers and indexes all supported tokens, verified meme/alpha/top assets, and all pools (including >= $20,000 TVL and smaller classified pools)
- **Multi-chain support**: Ethereum (1), Base (8453), BNB Chain (56)
- **Atomic arbitrage**: Cross-DEX atomic arbitrage using flash loans
- **1inch Fusion integration**: Intent-based swaps with resolver competition for MEV-protected execution
- **UniswapX Dutch-auction fills**: Additional solver route
- **Resilient execution**: Dry-run by default, hard profit gates, risk engine with kill file, daily/per-trade caps, consecutive-failure circuit breaker
- **Profitable only**: Acceptance requires 5 separate mined transactions with independently reconciled positive net P&L after all costs

## Safety Model (Critical)
- **Dry-run by default**: Sender only broadcasts when BOTH dry-run flag is off AND live flag is on
  - Engine: `DRY_RUN=0` **and** `LIVE_EXECUTION=1`
  - MEV: `MEV_DRY_RUN=0` **and** `MEV_LIVE_EXECUTION=1`
  - Resolvers: `RESOLVER_DRY_RUN=0` **and** `RESOLVER_LIVE_EXECUTION=1`
- **Systemd chain gate**: Arbitrage and liquidation workers require chain ID in `M11_ARB_LIVE_CHAINS` or `M11_LIQUIDATOR_LIVE_CHAINS`. The wrappers force dry-run unless the current chain is explicitly listed; global `LIVE_EXECUTION=1` alone does not enable them.
- **Every opportunity simulated** (`eth_call`) before any broadcast; a reverting simulation is never sent.
- **Hard profit gates**: `MIN_OPPORTUNITY_USD`, `MIN_PROFIT_USD` (engine), and `MEV_MIN_PROFIT_USD` / `MEV_PROFIT_MARGIN_MULT` (MEV), with an on-chain `minProfit` backstop.
- **Risk engine**: `RISK_KILL_FILE`, daily-loss cap, per-trade cap, consecutive-failure circuit breaker, sequencer-stall guard.
- **Secrets live only in `.env`** (0600, gitignored). Nothing is hardcoded.

## Quick Start
```bash
# Clone and set up
git clone https://github.com/your-username/mev-bot-tool.git && cd mev-bot-tool
uv venv .venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt

# Edit .env with your keys, wallet, contract addresses and RPCs
cp .env.example .env
# .env values:
# RPC_URL_ETH, RPC_URL_BASE, RPC_URL_BNB
# PRIVATE_KEY (your operator wallet)
# MIN_PROFIT_USD=100
# MEV_MIN_PROFIT_USD=10
# RESOLVER_DRY_RUN=1

# Dry-run scan
DRY_RUN=1 LIVE_EXECUTION=0 python -m mev_bot scan

# With 1inch resolver integration
python -m mev_bot arbitrage --use-1inch-resolver true
```

## Structure
| Path | Purpose |
|------|---------|
| `contracts/` | Flash loan executor + Foundry tests |
| `engine/` | Discovery, quote scanning, cycle search, model router, risk/nonce/gas, executor loop |
| `mev/` | Mempool monitoring, strategies, atomic executor, bundle submission |
| `resolvers/` | 1inch Fusion + UniswapX intent fillers |
| `dashboard/` | Loopback status dashboard |
| `scripts/` | Install / validate / deploy / status |
| `docs/` | Setup, runbook, architecture, audits |
| `data/` | Pools file, SQLite state (gitignored) |
| `tests/` | TDD test suite |

## Documentation
- [`docs/SETUP.md`](docs/SETUP.md) — non-technical setup and go-live guide
- [`docs/RUNBOOK.md`](docs/RUNBOOK.md) — operations
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — components
- [`DEPLOY.md`](DEPLOY.md) · [`ROLLBACK.md`](ROLLBACK.md) · [`OPEN-RISKS.md`](OPEN-RISKS.md)
- [`AGENTS.md`](AGENTS.md) — agent hand-off and continuation
- [`MASTER_PROMPT.md`](MASTER_PROMPT.md) — project specification

## Testing
- 477/477 passing tests (engine, MEV, resolvers, contracts) baseline
- TDD: tests before code, RED-GREEN-REFACTOR cycle
- Test at exact SHA of the code being modified
- Preserve prior fixes, test at exact SHA
- Run: `forge test` for solidity, `bun test` for TypeScript/Python

## Acceptance Criteria
Keep acceptance at 0/5 until five separate mined transactions from the user's own executor show independently reconciled positive net P&L after all costs. Do not promise profitability.

## License
MIT
