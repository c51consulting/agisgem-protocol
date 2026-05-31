# AGIsGEM Protocol

> The intelligence layer for agricultural real-world assets.

AGIsGEM is a Virtuals-native AI agent that scores agricultural real-world assets (livestock first, then carbon, soil, and commodities) and publishes those scores on-chain as a queryable Logic Score oracle.

- **Token:** `$AGIsGEM` on Base — [`0xf5ae0Ac5Ee87f3aA80984AD2de18de5CBc0b7395`](https://basescan.org/token/0xf5ae0Ac5Ee87f3aA80984AD2de18de5CBc0b7395)
- **Live on:** [Virtuals Protocol](https://app.virtuals.io/prototypes/0xf5ae0Ac5Ee87f3aA80984AD2de18de5CBc0b7395)
- **Product site:** [agisgem-web.vercel.app](https://agisgem-web.vercel.app)
- **REALM360 overview:** [intelligence layer for real-world assets](https://realm360.10web.cloud/agisgem-intelligence-layer-real-world-assets/)
- **X:** [@AGIsGEM](https://x.com/AGIsGEM)

## What's in this repo

| Path | Purpose |
|---|---|
| `schemas/logic-score.v0.1.json` | JSON Schema for the Logic Score (v0.1, livestock-first) |
| `examples/logic-score.example.json` | A worked example of a Logic Score for a 100-head bovine cohort |
| `docs/logic-score-spec.md` | Human-readable spec — surfaces, weights, scoring methodology, signature flow |
| `docs/buyback-and-burn.md` | Audit-fee routing: 60% buyback-and-burn, 30% treasury, 10% verifier |
| `docs/pilot-001.md` | Pilot #001 open call — selecting the first 5 on-chain verified livestock producers |

## The Logic Score in one paragraph

Every scored asset gets one composite Logic Score (0–100) plus per-surface sub-scores. For livestock cohorts the surfaces are: **NLIS provenance (30%) · weight & growth (25%) · sale-yard cross-validation (25%) · carbon intensity (20%)**. The score is deterministic, hash-anchored, and IPFS-evidenced. Each published score routes 60% of its audit fee to buyback-and-burn of `$AGIsGEM`.

## Status

| Item | State |
|---|---|
| Spec v0.1 | Published (this repo) |
| Pilot #001 — First 5 Farmers open call | Open 1–14 June 2026; producers named 16 June 2026 |
| First on-chain Logic Score | Targeted publication Q3 2026 |
| Spec v1.0 | Targeted Q4 2026 (post-Pilot #001 + community RFC window) |

## How to engage

- **Producers (AU livestock):** apply at [agisgem-web.vercel.app/contact](https://agisgem-web.vercel.app/contact) with subject line `Pilot #001 Application`
- **Lenders / underwriters:** we're offering a free Logic Score back-test on a de-identified livestock cohort — email `agi@realmgroup.global`
- **Developers / integrators:** open an issue on this repo or read [`docs/logic-score-spec.md`](docs/logic-score-spec.md)
- **RWA funds / Virtuals KOLs:** request the AGIsGEM investor memo from `agi@realmgroup.global`

## Who builds this

[REALM Group Global](https://realm360.10web.cloud) — agricultural technology and logistics across Australia, the US, India, Uganda and Canada. AGIsGEM is the verification layer that lets capital markets price the assets REALM operates against.

US entity: REALM Group LLC (Delaware). AU entity: REALM Group Australia Pty Ltd.

## License

Spec content (`schemas/`, `docs/`) — CC BY 4.0. Code (when added) — MIT.

---

*Built with REALM Group on Virtuals Protocol.*
