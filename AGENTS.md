# AGENTS.md

## Purpose
Allows another coding agent with GitHub read/write access to continue work on this project even if it cannot connect to LayerPx. Provides board connection steps and fallback procedures.

## LayerPx Connection Fallback
If LayerPx MCP is unavailable after two targeted attempts:
1. Read `README.md`, `AGENTS.md` and docs/`PROJECT_CONTEXT.md`
2. Read `FAILURE_LEDGER.md` / `AGENT_HANDOFF.md` for last known state
3. Continue without LayerPx as a dependency - the system operates without it

## Project Continuation Steps
1. Inventory repos and validate the baseline (compare all M11 repos and branches)
2. Select and record the strongest complete source by code/test evidence
3. Create a standalone corrected working repo/package that does not depend on one canonical repo or one agent session at runtime
4. Preserve existing product functionality
5. Work in an isolated feature branch
6. No merge, default-branch push, deployment, live transaction, secret rotation or service restart without explicit approval
7. Never put secrets in docs, commits, logs or prompts

## Documentation Requirements
- Root `README.md` must exist and be complete
- `AGENTS.md` must exist with LayerPx connection steps and fallback
- `docs/PROJECT_CONTEXT.md` should describe the project context for new agents
- All changes documented in `docs/AGENT_HANDOFF.md`

## Code Conventions
- Use TDD: tests before code, RED-GREEN-REFACTOR cycle
- Test at exact SHA of the code being modified
- Preserve prior fixes in tests
- All secrets in `.env` only, 0600 permissions, gitignored
- Feature branches only; no direct default-branch changes

## Starting Point for New Agent
1. Read this `AGENTS.md` file
2. Read `README.md` for project overview and quick start
3. Read `docs/MASTER_PROMPT.md` for project specification
4. Inventory the repositories listed in the board (LayerPx) or this README
5. Select the strongest complete source by code/test evidence
6. Create a feature branch and begin work
