# Sherpa Agent

> Smart-contract-backed spend controls for autonomous agents: on-chain USDC caps and access control, paired with an off-chain TypeScript policy, guardrail, and audit layer.

## Overview

Sherpa Agent gives an autonomous agent a delegated USDC budget that is enforced both on-chain and off-chain. A `SpendAccount` contract holds funds and lets a single designated agent spend up to configurable per-transaction, daily, and per-counterparty caps, with operator controls for pausing, revoking, and allow-listing counterparties. A set of off-chain TypeScript packages mirror the same rules so payment decisions can be evaluated, simulated, and explained before any transaction is sent, including for x402-style HTTP payment flows. An API service and a dashboard sit on top for inspection and demos.

It is built for developers who need verifiable spending limits and an audit trail around agent-initiated payments.

## Features

- On-chain spend account (`SpendAccount`) enforcing per-transaction, daily, and per-counterparty USDC caps with daily windows that reset by day index.
- Operator access control: pause/unpause, revoke agent, allow-list and cap counterparties, and withdraw funds; spends are restricted to the single configured agent address.
- Structured rejection reasons emitted on-chain (`NOT_AGENT`, `PAUSED`, `REVOKED`, `COUNTERPARTY_BLOCKED`, `ZERO_AMOUNT`, `PER_TX_CAP_EXCEEDED`, `DAILY_CAP_EXCEEDED`, `COUNTERPARTY_CAP_EXCEEDED`, `INSUFFICIENT_BALANCE`).
- `SpendAccountFactory` for deploying and tracking spend accounts per operator.
- Off-chain deterministic spend-policy evaluator (`@sherpa-agent/policy`) that mirrors the contract rules.
- x402 payment-requirement parsing and guardrail adapter (`@sherpa-agent/x402`) to gate HTTP 402 payment flows against a policy.
- Natural-language-ish intent parser and flow runner (`@sherpa-agent/intent`).
- Audit record creation, filtering, and summarization (`@sherpa-agent/audit`).
- Spend simulator (`@sherpa-agent/simulator`) for running attempt batches against a policy.
- TypeScript guardrails client (`@sherpa-agent/guardrails`) wrapping the contract ABI, amount helpers, and on-chain audit-event queries via viem.
- HTTP API exposing policy, intent, simulation, and x402 endpoints, plus a Vite dashboard for live audit logs.

## Tech stack

- **Contracts:** Solidity `0.8.24`, Foundry (`forge`, `cast`), OpenZeppelin Contracts.
- **Off-chain:** TypeScript, viem, Node.js (built-in `http` server), Vite (dashboard), tsx.
- **Tooling:** pnpm workspaces, Vitest, Foundry test/coverage.

## Architecture

This is a pnpm monorepo with Foundry contracts under `packages/contracts` and off-chain TypeScript packages and apps composed around them.

Packages:

- `packages/contracts` — Solidity `SpendAccount` and `SpendAccountFactory`, deploy/configure/fund scripts, and Foundry tests.
- `packages/policy` — deterministic spend-policy evaluator mirroring the contract caps and access rules.
- `packages/guardrails` — viem-based client for the contract: ABI, amount conversion, rejection-reason decoding, and audit-event log queries.
- `packages/x402` — x402 payment-requirement header parsing and a guardrail that evaluates requirements against a policy.
- `packages/intent` — payment-intent parsing and a flow runner that resolves an intent into a spend decision.
- `packages/audit` — audit record creation, filtering, and summaries.
- `packages/simulator` — runs batches of spend attempts against a policy.

Apps:

- `apps/agent` (`@sherpa-agent/demo-agent`) — demo agent that requests guarded spends.
- `apps/api` (`@sherpa-agent/api`) — HTTP service exposing policy/intent/simulate/x402 endpoints.
- `apps/dashboard` (`@sherpa-agent/dashboard`) — Vite dashboard that streams audit events.

## Getting started

### Prerequisites

- Node.js 20+
- pnpm 9 (the repo pins `pnpm@9.15.9`)
- [Foundry](https://book.getfoundry.sh/getting-started/installation) (for building, testing, and deploying contracts)

### Installation

```bash
pnpm install
cp .env.example .env
```

### Configuration

Environment variables are read from `.env` at the repo root (mirrored in `.env.example`). Set only the ones relevant to what you run; never commit secret values.

| Variable | Purpose |
| --- | --- |
| `ARC_TESTNET_RPC_URL` | RPC endpoint URL used by Foundry scripts and tooling. |
| `ARC_TESTNET_WS_URL` | WebSocket RPC endpoint URL. |
| `ARC_CHAIN_ID` | Chain ID. |
| `ARC_EXPLORER_URL` | Block explorer base URL. |
| `ARC_USDC_ADDRESS` | ERC-20 USDC token address (6 decimals). |
| `DEPLOYER_PRIVATE_KEY` | Private key used for deployment/funding scripts. |
| `AGENT_PRIVATE_KEY` | Private key of the agent that requests spends. |
| `OPERATOR_ADDRESS` | Operator (admin) address. |
| `AGENT_ADDRESS` | Agent address authorized to spend. |
| `COUNTERPARTY_ADDRESS` | Counterparty (payee) address. |
| `SPEND_ACCOUNT_ADDRESS` | Deployed `SpendAccount` address. |
| `SPEND_PER_TX_CAP_BASE_UNITS` | Per-transaction cap in token base units. |
| `SPEND_DAILY_CAP_BASE_UNITS` | Daily cap in token base units. |
| `COUNTERPARTY_DAILY_CAP_BASE_UNITS` | Per-counterparty daily cap in token base units. |
| `DEMO_FUND_AMOUNT_BASE_UNITS` | Amount to fund the spend account for demos. |
| `VITE_ARC_TESTNET_RPC_URL` | RPC URL exposed to the dashboard. |
| `VITE_SPEND_ACCOUNT_ADDRESS` | Spend account address the dashboard reads. |
| `VITE_COUNTERPARTY_ADDRESS` | Counterparty address the dashboard tracks. |
| `VITE_FROM_BLOCK` | Starting block for the dashboard's event query. |

The API service (`apps/api`) reads `PORT` (default `8787`) and `NODE_ENV` from its own `.env`.

### Running

Build everything:

```bash
pnpm build
```

Contracts (Foundry):

```bash
pnpm contracts:build      # forge build
pnpm contracts:test       # forge test
pnpm contracts:coverage   # forge coverage
```

Deployment and demo helpers (require a funded deployer wallet and a configured `.env`):

```bash
pnpm wallets:demo         # generate demo wallets
pnpm testnet:deploy       # forge script DeployArc
pnpm testnet:configure    # forge script ConfigureDemo
pnpm testnet:fund         # cast send USDC transfer to the spend account
pnpm testnet:agent        # run the demo agent
pnpm testnet:dashboard    # run the dashboard
```

Run individual apps directly:

```bash
pnpm --filter @sherpa-agent/api dev          # API on http://localhost:8787
pnpm --filter @sherpa-agent/dashboard dev    # Vite dashboard
pnpm --filter @sherpa-agent/demo-agent start # demo agent
```

## Usage

### Evaluate a spend off-chain

```ts
import { createDemoPolicy, evaluateSpendPolicy } from "@sherpa-agent/policy";

const policy = createDemoPolicy();
const decision = evaluateSpendPolicy(policy, {
  counterparty: "0x...",
  amountBaseUnits: 1_000_000n, // 1 USDC at 6 decimals
  action: "api-call",
});
```

### Guard an x402 payment requirement

```ts
import { createDemoPolicy } from "@sherpa-agent/policy";
import { guardX402Payment } from "@sherpa-agent/x402";

const result = guardX402Payment({
  policy: createDemoPolicy(),
  requirement: {
    resource: "/premium",
    amountBaseUnits: 3_000_000n,
    asset: "USDC",
    network: "arc-testnet",
    payTo: "0x...",
  },
  action: "x402-payment",
});
```

### API endpoints

The API service (`apps/api`) exposes:

- `GET /health`
- `POST /intent/parse`, `POST /intent/evaluate`, `POST /intent/demo`
- `GET /policy/demo`, `POST /policy/evaluate`
- `POST /simulate`, `POST /simulate/demo`
- `POST /x402/guard`

See `examples/sdk-spend.ts` and `examples/x402-guarded-payment.ts` for runnable examples.

## Testing

```bash
pnpm test            # build, then run Vitest across all packages
pnpm contracts:test  # Foundry tests for the contracts
pnpm typecheck       # build, then typecheck all packages
```

The TypeScript packages and apps have Vitest suites (e.g. `packages/*/src/index.test.ts`, `apps/api/src/routes.test.ts`). The contracts have a Foundry test suite (`packages/contracts/test/SpendAccount.t.sol`) with a `MockUSDC` helper.

## Project structure

```text
apps/
  agent/        Demo agent that executes guarded spends
  api/          HTTP API: policy, intent, simulate, x402
  dashboard/    Vite dashboard for audit events
packages/
  contracts/    Solidity SpendAccount + SpendAccountFactory (Foundry)
  policy/        Deterministic spend-policy evaluator
  guardrails/    viem client around the contract
  x402/          x402 requirement parsing + guardrail
  intent/        Payment-intent parsing and flow
  audit/         Audit records and summaries
  simulator/     Batch spend simulation
examples/       Minimal integration examples
scripts/        Deploy/check/readiness/proof tooling
docs/           Architecture, runbooks, threat model, and product docs
```

## Status

Early stage (version `0.1.x`). The on-chain contracts, off-chain policy/guardrail/x402/intent/audit/simulator packages, API, and dashboard are implemented and covered by Vitest and Foundry tests. The deployment and demo scripts target a testnet configuration and require your own funded wallet and RPC endpoint. A sample testnet deployment (chain, USDC, and `SpendAccount` addresses plus demo transaction hashes) is recorded in `deployments/arc-testnet.json`. Treat this as a working prototype rather than a hardened production system, and review the contracts and threat model in `docs/` before any real deployment.

## License

MIT (declared in `package.json`). No standalone `LICENSE` file is present in the repository.
