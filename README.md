# base-agent-starter

> Batteries-included starter for an **autonomous AI agent on Base** — it can *pay* (x402), *be identified* (ERC-8004), and *be human-readable* (Basenames), out of the box.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-early%20design-orange.svg)](#status)

> **Status:** early design — actively building. This README is the working spec.

## The problem

Everyone says "AI agents will transact onchain." But if you actually try to ship one, you immediately hit three separate, fiddly problems:

1. **Paying** — your agent needs to buy data/compute per call. That's the x402 protocol, EIP-3009 gasless payments, a facilitator, and a funded wallet.
2. **Identity** — for anyone to trust or discover your agent, it needs an onchain identity. That's ERC-8004, a registry, and a hosted registration file.
3. **Human-readability** — `0xaA0a…8DD5` is not a name. Agents (and the people running them) want a Basename.

Each of these is a rabbit hole. Wiring all three together correctly is a week of yak-shaving before your agent does anything interesting.

## The solution

base-agent-starter is a **template repo** that has all three wired correctly from the first commit. Clone it, drop in your agent's logic, and you have an agent that can pay for APIs, holds an ERC-8004 identity, and resolves a Basename — without touching the plumbing.

## What's included

- **Payments (x402):** a preconfigured client that auto-pays `402` responses, plus an example of consuming a paid API. Testnet-first, one env flip to mainnet.
- **Identity (ERC-8004):** a script to register the agent's identity and a hosted `agent.json` template describing its capabilities/endpoints.
- **Names (Basenames):** resolve the agent's (or a counterparty's) Basename ↔ address.
- **Agent loop skeleton:** a minimal, well-commented `run()` loop where you add your logic — perceive, decide, pay-for-data, act.
- **Safety rails:** spending caps and an allow-list of endpoints the agent may pay, so an autonomous loop can't drain the wallet.

## Architecture

```
          ┌──────────────────────────────────────────────┐
          │                your agent logic               │
          └───────────────┬───────────────┬──────────────┘
                          │               │
                    pay for data      prove identity
                          │               │
                 ┌────────▼──────┐  ┌──────▼────────┐   ┌───────────────┐
                 │  x402 client  │  │ erc8004-js    │   │  basenames-js │
                 │ (auto-pays)   │  │ (identity NFT)│   │ (name ↔ addr) │
                 └───────────────┘  └───────────────┘   └───────────────┘
                          └──────────────  Base  ──────────────┘
```

Built on the three tools already published: [erc8004-js](https://github.com/tomiin/erc8004-js), [basenames-js](https://github.com/tomiin/basenames-js), and the x402 SDK — so the starter is thin glue, not a reinvention.

## Quickstart (planned)

```bash
npx degit tomiin/base-agent-starter my-agent
cd my-agent && npm install && cp .env.example .env
# fill in a funded test wallet + agent.json URL
npm run register   # mint the agent's ERC-8004 identity
npm run agent      # start the loop
```

## Safety model

Autonomous agents that can spend money are dangerous by default. This starter ships with:

- **Per-run and per-endpoint spend caps** (in USDC).
- **Endpoint allow-list** — the agent will only pay URLs you approved.
- **Dry-run mode** — simulate the loop with no real payments.

## Roadmap

- [ ] v0.1 — x402 client + example paid call + spend caps
- [ ] v0.2 — ERC-8004 register script + `agent.json` template
- [ ] v0.3 — Basename resolution + reverse lookup helpers
- [ ] v0.4 — pluggable "skills" interface for agent capabilities
- [ ] v0.5 — one-command deploy (agent as a long-running service)

## Why Base

All three primitives — x402 payments, ERC-8004 registries, and Basenames — are live and native on Base, so an agent can pay, identify, and be named on a single chain with cheap gas.

## License

MIT © tomiin
