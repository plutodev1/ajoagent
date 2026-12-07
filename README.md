# AjoAgent

**An agent that runs Ajo/Esusu savings circles on Celo and pays each member out in naira stablecoin.**

Ajo and Esusu circles move money for millions of Nigerians every month, and most still run on an exercise book and trust. AjoAgent does the organiser's hardest job for them:

1. Members contribute a fixed amount of **USD₮** each round to the agent wallet.
2. The agent watches the chain and marks who has paid.
3. When the pot is complete, it gets a **Textile FX** quote, converts the pot **USD₮ → cNGN** in one transaction, and pays the member whose turn it is.
4. It opens the next round and rotates until every member has been paid.

Every transaction AjoAgent sends carries an ERC-8021 attribution tag, and the agent is registered on the **ERC-8004** identity registry.

Built for Celo's *Agents Open for Business* hackathon (Stablecoin Corridors track). It follows on from [AjoBook](https://github.com/plutodev1/ajobook-stellar), my earlier onchain Ajo ledger. AjoAgent is new code, written from 20 Nov 2026.

## Live on Celo mainnet

**Member dashboard: https://ajoagent-dashboard.vercel.app** — read-only, no wallet connection, works on a cheap phone. It is showing a real circle.

| | |
|---|---|
| Agent wallet | [`0xd3775dF8985310aCa976d4ed9413664d208f0d00`](https://celoscan.io/address/0xd3775dF8985310aCa976d4ed9413664d208f0d00) |
| ERC-8004 agent ID | [**10105** on 8004scan](https://8004scan.io/agents/celo/10105) |
| Attribution tag | `celo_e6beca1e3d05` — on every transaction below |

Two circles have run. **Every transaction below carries the attribution tag
`celo_e6beca1e3d05`** — check any of them with `npm run ajo -- verify <hash>`.

**Circle 2** — 1.008 USD₮ pot → **1,476.176526 cNGN**, paid to a community member
from the Celo Agent Hackathons Telegram group, outside the team:

| Step | Transaction |
|---|---|
| Approve USD₮ to the Textile reactor | [`0x8bf5f008…`](https://celoscan.io/tx/0x8bf5f0088b6942c5901606b7e2849c03d83c6c3b8767de7e13fc197060f00ea6) |
| Textile FX swap USD₮ → cNGN | [`0x92e057a8…`](https://celoscan.io/tx/0x92e057a89d42654ad6e496f5ca3ad7914e4d6900df4b42eb1a074c6b7f828ed2) |
| cNGN payout to the member | [`0x10f6d21b…`](https://celoscan.io/tx/0x10f6d21b8a9fed6cf47f290e24c53aed5ff5ec8f5e6580ef4f22bfb3232859f4) |

**Circle 1** — 1 USD₮ pot → **1,441.969372 cNGN**. A self-funded proving run, so the
first live execution of the swap risked only my own money:

| Step | Transaction |
|---|---|
| ERC-8004 registration | [`0xf334706a…`](https://celoscan.io/tx/0xf334706a1f711841698e8dfd1832222d65347f058fdf5019c249259522b88a07) |
| Textile FX swap USD₮ → cNGN | [`0x779311ef…`](https://celoscan.io/tx/0x779311efad7c3c0613326d5d93e7427303827098f676e8a4190ff07926cf33ae) |
| cNGN payout | [`0x8c8c44e8…`](https://celoscan.io/tx/0x8c8c44e877e3e4eb643409c1233d0b0c6bc3caf6e10c0b8dd23b6ac1bd826777) |

## How it works

```
member wallets ──USD₮──▶ agent wallet ──Textile FX RFQ (USD₮→cNGN)──▶ agent wallet ──cNGN──▶ this round's recipient
                         (sync scans                                     (amount actually received
                          Transfer logs)                                  is what gets paid out)
```

| File | What it does |
|---|---|
| `src/chain.ts` | viem clients; `sendTagged()` appends the attribution tag to every tx |
| `src/textile.ts` | Textile FX v2 RFQ: preview, firm quote with keyless wallet proof, submit |
| `src/circle.ts` | circle state, contribution sync from USD₮ `Transfer` logs |
| `src/payout.ts` | quote → approve → swap → report → pay recipient → next round |
| `src/register.ts` | ERC-8004 `register` / `setAgentURI` |
| `src/cli.ts` | commands + the autonomous `run` loop |

## Setup

Needs Node 22+.

```bash
npm install
cp .env.example .env      # fill in AGENT_PRIVATE_KEY and ATTRIBUTION_CODE
npm run ajo -- whoami     # prints the agent wallet address
```

Use a **fresh wallet** for the agent. Fund it with a little CELO for gas. Members fund the pot.

Keep `DRY_RUN=1` until you've checked the output. Every transaction is printed instead of sent.

## Run a circle

```bash
cp data/circle.example.json data/my-circle.json   # edit names, wallets, contribution
npm run ajo -- init data/my-circle.json
npm run ajo -- preview 2          # check the USD₮→cNGN rate for 2 USD₮
npm run ajo -- status
npm run ajo -- run 60             # sync every 60s, pay out automatically when the pot is full
```

Or step by step: `sync`, `status`, `payout`.

## Register the agent (ERC-8004)

```bash
# after pushing, agent.json is public at:
npm run ajo -- register https://raw.githubusercontent.com/plutodev1/ajoagent/main/agent.json
```

Copy the printed `registrations` entry into `agent.json`, then push again.

## Verify a transaction is tagged

```bash
npm run ajo -- verify 0x<txHash>
```

## Tests

```bash
npm test            # offline, no network or secrets needed
npm run test:onchain   # adds read-only checks against Celo mainnet
```

`npm test` covers the circle state machine — rotation order, pot arithmetic, and the
`pending` guard that stops a crashed payout from swapping the pot twice — plus the integrity
of the shipped circle data. It needs no network, no key and no `.env`, so it runs clean in CI.

`npm run test:onchain` adds read-only mainnet checks: that all four transactions of the real
payout succeeded and carry the attribution tag, that the agent owns ERC-8004 identity 10105,
that both tokens are 6 decimals, and that the agent wallet settled clean. Still no key and no
funds — nothing is sent.

Those onchain checks retry each receipt lookup. Forno is load-balanced and its pruned nodes
return null for older receipts, so a single lookup fails intermittently even for a
transaction that is definitely confirmed.

## Hackathon rules this follows

- Celo mainnet only. Corridor: USD₮ ↔ cNGN on Textile FX.
- Attribution tag on every transaction (`sendTagged`).
- ERC-8004 registration from the agent wallet.
- Payouts go to circle members, never back to the agent operator by design — `initCircle`
  rejects the agent wallet as a member.

**Status, stated plainly:** circle 1 was a self-funded proving run — both member wallets are
mine, deliberately, so the first live execution of the swap risked only my own money. Circle 2
paid a member outside the team. Contributions in circle 2 came from my wallet and the payout
was forced early, because the recipient joined as a member without contributing. Nobody is
using this in production yet.

## License

MIT
