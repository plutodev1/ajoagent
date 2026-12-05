## Inspiration

Ajo — esusu, in other parts of Nigeria — is how millions of people save. A group agrees on a
fixed amount and a rotation. Every week everybody pays in, and every week one person takes the
whole pot. When your turn comes you get a lump sum you could never have saved alone.

It runs on trust and an exercise book. And it breaks the same way every time: somebody has to
hold the money. When the organiser is careless, or just unlucky, the pot is gone — and there's
no record anyone outside the group can check.

I wanted to keep the exercise book and remove the person holding the cash.

## What it does

AjoAgent is the organiser, as an agent on Celo mainnet.

1. Members contribute a fixed amount of **USD₮** to the agent's wallet.
2. The agent watches the chain and credits contributions as they land.
3. When the pot is complete, it takes a firm quote from **Textile FX**, converts the whole pot
   **USD₮ → cNGN** (naira, on-chain), and pays the member whose turn it is.
4. It opens the next round and rotates until everyone has been paid.

Members see a read-only dashboard styled like the exercise book they already use — who has
paid, whose turn is next, and every payout with a link to the transaction. No wallet
connection, no app to install, works on a cheap phone.

**Round 1 of "Pluto Circle" collected 1 USD₮ and paid out 1,441.969372 cNGN on Celo mainnet.**
Stated plainly: that round was a self-funded proving run — both member wallets are mine, so the
first live execution of the swap risked only my own money. The code path is the one a real
circle uses.

## How I built it — Kiro built the member-facing product

The project has two halves. The agent core in `src/` — Celo client, Textile FX RFQ integration,
ERC-8004 registration, the payout state machine — was written before the dashboard work and not
in Kiro. I'm saying that plainly because the git history shows it.

**Kiro built the entire dashboard, spec-first.** 609 words of specification became 810 lines of
working, deployed frontend.

**Steering first.** Before writing any spec I put three files in `.kiro/steering/`, describing
the things that are easy to get wrong and expensive to undo:

- `product.md` — Nigerian savings groups, many new to crypto. Plain language, naira-first,
  mobile-first. Trust is the product.
- `tech.md` — Celo mainnet only. Every transaction goes through `sendTagged()` for its ERC-8021
  attribution tag, never `sendTransaction` directly. **No private keys in frontend code, ever.**
- `structure.md` — `web/` is built from the spec; `src/` is the agent core.

These did real work. The dashboard Kiro produced has no wallet connection, no signing, no write
path of any kind. I never had to correct that — it fell out of the steering rules.

**Then specs.** `.kiro/specs/ajo-dashboard/` holds the three-document flow: `requirements.md`
with five user stories and testable acceptance criteria ("WHEN all members have paid THEN it
SHALL show 'Pot complete, payout pending'"), `design.md`, and `tasks.md` broken into 8 tasks
that Kiro checked off as it completed them — so the file is an honest record of the build rather
than something written afterwards.

**And a hook.** `.kiro/hooks/rebuild-dashboard.json` watches `data/circle.json` — the file the
agent writes after every payout — and rebuilds the dashboard when it changes. The agent finishes
a round; the dashboard updates itself.

## Where Kiro made calls I didn't

Three decisions I left open, and Kiro got right:

1. **Vanilla TypeScript over React.** `design.md` deliberately said "Vite + vanilla TS or React,
   your call." Weighed against Requirement 5 — *usable on a low-end Android phone on 3G* — it
   chose vanilla. The result is 2.4 kB of JS and 1.5 kB of CSS gzipped.
2. **A demo-data banner.** The dashboard was built against a fixture with fake transaction
   hashes, because no real circle had run yet. Rather than hide that, Kiro made the page detect
   the fixture and warn: *"Demo data — transaction links will 404 on Celoscan. This is
   expected."* For a product whose entire pitch is verifiability, quietly showing unverifiable
   links would have been the worse failure. The live site serves a real circle now, so the
   banner correctly doesn't appear — but the honesty check is still in the code.
3. **Self-hosting the font.** The exercise-book theme uses a handwriting face, originally from
   Google Fonts. Asked to reconsider it against the 3G requirement, Kiro replaced it with a
   74 kB local `@font-face`. The deployed page now makes zero third-party requests.

## Challenges

**The swap couldn't be rehearsed.** Textile refuses a firm quote unless the agent already holds
the sell token, and `payoutRound` computes the pot from real on-chain contributions and throws
on an empty pot *before* the Textile call. So there was no dry run — the first time the
USD₮ → cNGN path ever executed, it executed with real money. That's why round 1 was self-funded.

**Nothing could be assumed about state.** `initCircle` sets the chain scan window to the current
block, so members must pay *after* the circle is created — pay first and sync never sees the
money. Forno also caps `getLogs` at 5,000 blocks.

**Failure in the middle of a payout is the dangerous case.** If the process dies after the swap
broadcasts but before the payout, cNGN strands in the agent wallet. The agent now writes the
swap to disk before settling, so a re-run resumes instead of double-swapping.

## What I learned

Writing constraints down *before* the spec changed the output more than anything I did during
the build. The "no private keys in frontend code" rule in `tech.md` is three words of steering
that removed an entire class of vulnerability from a product handling other people's savings —
and I never had to think about it again.

I also learned to let the spec argue back. Leaving the framework choice open and stating the
real constraint (3G, cheap Android) got a better answer than picking React out of habit would
have.

## What's next

A real circle with real members, which means the thing I deliberately haven't done yet: letting
other people's money into it. Then multi-circle support, and a recovery path for the stranded-
cNGN case that's currently handled by resume rather than prevented outright.

## Verify any of it

- Dashboard: https://ajoagent-dashboard.vercel.app
- Agent on ERC-8004: https://8004scan.io/agents/celo/10105 (agent ID 10105)
- Source: https://github.com/plutodev1/ajoagent
- Swap (USD₮ → cNGN): https://celoscan.io/tx/0x779311efad7c3c0613326d5d93e7427303827098f676e8a4190ff07926cf33ae
- Payout to the member: https://celoscan.io/tx/0x8c8c44e877e3e4eb643409c1233d0b0c6bc3caf6e10c0b8dd23b6ac1bd826777

Every transaction carries the ERC-8021 attribution tag `celo_e6beca1e3d05`. `npm test` verifies
all four on-chain.
