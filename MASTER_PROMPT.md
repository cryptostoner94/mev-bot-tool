# MASTER_PROMPT.md - MEV Arbitrage Bot with 1inch Resolver

## Project Overview
Implement the corrected M11 MEV system as a complete buildable project, not merely a forensic report. This system earns lucrative profit via order and transaction MEV and 1inch resolver integration.

## Board Connection
- Board: LayerPx board 424f70bd-f47b-4b57-848f-33058351c074
- Board UUID: 424f70bd-f47b-4b57-848f-33058351c074
- If LayerPx MCP unavailable after 2 attempts: use README.md, AGENTS.md and docs/PROJECT_CONTEXT.md / FAILURE_LEDGER.md / AGENT_HANDOFF.md

## Baseline Candidate
- Repo: `cryptostoner94/m11-production`
- Commit: `db584e7b712ca4a0da1027607f74fbdc848c950d`
- This is the current best candidate based on latest sampled integrated audit/registry commits
- Compare all M11 repos and branches, then select and record the strongest complete source by code/test evidence

## Primary Requirement: Full-Chain Discovery and Path Coverage
- Discover and index ALL supported tokens, verified meme/alpha/top assets and ALL pools
- Include every independently verified pool >= $20,000 TVL in the execution-eligible universe
- Discover smaller pools too and classify them (not hide them)
- Include ALL venue/factory generations, routers, quoters, event emitters, pool types and multi-hop routes
- Eliminate static-token-registry blindness and silent pool drops
- Every discovered asset/pool must have traceable path through: normalization → state → graph → quote → sizing → simulation → execution readiness
- Missing coverage is an engineering defect to fix

## Ground-Truth Discovery
- Use explorer-observed MEV transactions as ground-truth discovery and regression cases
- Decode actual emitters, pools, token transfers, route, ordering and state
- Reconstruct transaction's actual pre/intra-block state
- Use alternate archive providers or replay mechanisms when one endpoint fails
- Trace the first stage the system misses and implement the missing discovery/adapter/graph/quote/execution support
- Do NOT dismiss opportunity merely because the bot did not discover it
- Every blocker must have a concrete fix, owner, test and coverage metric; NO caveat-only reports

## Strategy Constraints (Critical)
- DO NOT engage in: sandwiching, front-running ordinary users, spoofing, manipulation or bypassing restrictions
- Implement ONLY legitimate atomic arbitrage and permitted backrunning/solver routes
- 1inch Fusion intents + limit-order fills
- UniswapX Dutch-auction fills

## Required Documentation (Must Create/Repair Exactly As Specified)
- Root `README.md` - complete project overview and quick start
- `AGENTS.md` - agent hand-off and continuation (see AGENTS.md)
- Docs must allow another coding agent with GitHub read/write access to continue even if it cannot connect to LayerPx
- Board connection steps and fallback are mandatory in those docs

## Work Discipline
- Work in an isolated feature branch
- No merge, default-branch push, deployment, live transaction, secret rotation or service restart without user's explicit approval
- Never put secrets in docs, commits, logs or prompts
- Use TDD: enforce RED-GREEN-REFACTOR, tests before code
- Preserve prior fixes, test at exact SHA
- Document all changes in LayerPx and `docs/AGENT_HANDOFF.md`

## Acceptance Criteria
- Keep acceptance at 0/5 until five separate mined transactions from the user's own executor show independently reconciled positive net P&L after all costs
- Do NOT promise profitability
- Acceptance based on independently reconciled P&L, not simulated results

## Deliverable
- Complete buildable project (NOT just a diagnosis)
- Source code, tests, documentation
- Configuration templates without secrets
- Reproducible build instructions
- Coverage/health telemetry
- ZIP/export-ready artifact
- Report: selected source repo+SHA, branch, files changed, tests and exact results, discovery coverage, unresolved external dependencies, next concrete step

## Begin By
1. Inventory repos and validate the baseline
2. Fix and build, rather than stopping at the report stage
