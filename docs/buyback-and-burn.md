# Buyback-and-Burn — Mechanics

**Status:** Canonical · v0.1 spec
**Cadence:** Milestone-triggered (see below); weekly Holder Update on Fridays

## 1. The rule

Every paid Logic Score audit routes its fee:

| Allocation | Pct | Destination |
|---|---:|---|
| Buyback-and-burn | 60% | `$AGIsGEM` purchased on Virtuals / on-chain DEX, sent to `0x000…dead` |
| Treasury | 30% | REALM Group operating wallet — funds audit ops, methodology development, security |
| Verifier(s) | 10% | Human/institutional supplier of supporting data |

These percentages are constrained constants in [`schemas/logic-score.v0.1.json`](../schemas/logic-score.v0.1.json). Changing them is a breaking spec change requiring a major-version bump.

## 2. Pre-revenue bootstrap (June–July 2026)

Because Pilot #001 will not generate audit-fee revenue until Q3 2026, three small bootstrap buybacks are scheduled against non-revenue milestones, funded from the REALM Group treasury:

| Milestone | Trigger | Amount (USD) | Target date |
|---|---|---:|---|
| **M1** — Logic Score spec v0.1 published | This repo + tagged release | 1,000 | 8 June 2026 |
| **M2** — First 5 Farmers selected publicly | 16 June Virtuals + X announcement | 1,000 | 16 June 2026 |
| **M3** — First lender back-test data delivered | Public confirmation post | 1,000 | 28 June 2026 |

Total bootstrap: **USD 3,000 across 30 days**. Each event is announced with: pre-tx Holder Update, on-chain tx hash, post-burn confirmation.

## 3. Post-revenue buybacks (Q3 2026 onward)

Every published Logic Score from Pilot #001 onward triggers an automatic 60% audit-fee buyback. The event is bundled with the score publication: same X post announces the score, the tx hash, the burned `$AGIsGEM` amount, and links to the IPFS evidence bundle.

This couples token utility directly to verifiable real-world activity — there is no buyback without an audit, and every audit results in a buyback.

## 4. Reporting

| Cadence | Channel | Content |
|---|---|---|
| Per event | X + Virtuals | Tx hash, burned amount, milestone or audit ID, IPFS evidence link |
| Weekly (Friday) | X Holder Update | Week's audits, week's buybacks, cumulative burn, upcoming milestones |
| Quarterly | This repo (`docs/treasury/`) | Audited treasury statement: revenue, allocations, balances, supply impact |

## 5. Why not market-buy-and-distribute (vs buyback-and-burn)?

Buyback-and-burn is the cleaner alignment in early stages: it reduces supply, it's auditable on-chain by anyone, and it doesn't require a holder registry. Once `$AGIsGEM` is on a venue with native fee revenue accrual to holders (Virtuals graduation, then DEX-listed-with-revenue-share), v1.0 will revisit whether some portion of the 30% treasury allocation should route to a holder-revenue contract instead. That's an RFC for v1.0 — community input welcome.

---

*Maintained by REALM Group Global. Last updated: 31 May 2026.*
