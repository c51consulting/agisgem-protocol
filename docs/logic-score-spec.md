# Logic Score — Specification v0.1

**Status:** Published (v0.1.0 · 8 June 2026)
**Scope:** Livestock cohorts (bovine), Australia, NLIS-tagged
**Successor:** v1.0 targeted Q4 2026 (post-Pilot #001 + community RFC window)

## 1. Purpose

The Logic Score answers one question for one audience: **is this real-world asset finance-ready, with verifiable evidence**? It compresses heterogeneous, off-chain, agricultural source data into a single deterministic number plus a structured evidence object — usable by lenders, insurers, marketplaces and tokenization platforms via a single API call or on-chain query.

## 2. Surfaces and weights (livestock_cohort, v0.1)

| Surface | Weight | What it measures | Source data |
|---|---:|---|---|
| `nlis` | 0.30 | Provenance integrity — every animal traceable, every transfer logged | NLIS database (AU Federal RFID, 30M+ cattle) |
| `weight` | 0.25 | Biological consistency — growth rate vs cohort and breed benchmarks | On-farm weighing systems, processor weigh-ins |
| `sale` | 0.25 | Market validation — sale channels, counterparty quality, price vs benchmark | AuctionsPlus, regional saleyards, direct-to-processor |
| `carbon` | 0.20 | Carbon intensity — kg CO2e per kg liveweight vs industry baseline | MLA CN30 methodology, on-farm carbon accounting |

Weights for livestock_cohort in v0.1 are fixed. Future surface types (carbon_project, warehouse_receipt, commodity_lot) will define their own weight vectors. Weights MUST sum to 1.0.

## 3. Scoring methodology

Each surface returns an integer sub-score in `[0, 100]`. The composite score is the weighted sum:

```
logic_score = round( Σ (surface.weight × surface.score) )
```

Risk bands map from `logic_score` ranges:

| Band | Range |
|---|---|
| A | 95–100 |
| A− | 90–94 |
| B+ | 85–89 |
| B | 80–84 |
| B− | 75–79 |
| C+ | 70–74 |
| C | 60–69 |
| C− | 50–59 |
| D | 30–49 |
| F | 0–29 |

Sub-score computation per surface is published in `docs/methodology/<surface>.md` (rolling, one per surface, beginning with NLIS in week 2 of Pilot #001).

## 4. Anchoring

Every published Logic Score includes:

- `computation_hash` — SHA-256 over the canonical JSON of `score` + `subject` + `surfaces` + the methodology version IDs
- `ipfs_evidence` — IPFS CID for the full evidence bundle (raw inputs, intermediate values, methodology snapshots)
- An on-chain memo transaction on Base referencing the computation hash and the IPFS CID

These three artifacts together are what \"verifiable\" actually means in v0.1. Anyone with the published score can reproduce the computation from the IPFS bundle.

## 5. Audit-fee routing (canonical)

Every paid Logic Score audit routes its fee:

- **60% → buyback-and-burn** of `$AGIsGEM` on Base (queryable on-chain)
- **30% → REALM Group treasury** (operating capital, audit ops)
- **10% → verifier(s)** (the human or institutional party that supplied the supporting data, where applicable)

These percentages are constants in v0.1 (constrained in the JSON Schema). Changes to the routing ratio constitute a breaking spec change.

## 6. Lifecycle

| State | Trigger | Action |
|---|---|---|
| `pending` | Audit request received | Source-data pulls begin |
| `computed` | All surfaces returned scores | Composite score signed, hashed, evidence bundle pinned to IPFS |
| `published` | On-chain memo transaction confirmed | Score is queryable from any oracle consumer |
| `expired` | `expires_at` passes (90 days default) | Score is no longer current; re-audit required for continued underwriting |

## 7. Pilot #001 binding

Pilot #001 is the first real-world cohort being scored against this spec. Methodology drift between v0.1 spec publication (8 June 2026) and Pilot #001 score publication (Q3 2026) will be cataloged as RFCs in `docs/rfcs/` and rolled into v0.2.

## 8. Open RFCs

- RFC-001: NLIS weight calibration once n ≥ 5 cohorts scored
- RFC-002: Carbon surface — when to require third-party verifier (Verra, Gold Standard) vs internal
- RFC-003: Extension to bovine in non-AU jurisdictions (US APHIS, BR Sisbov, NZ NAIT)
- RFC-004: Surface set for `carbon_project` and `warehouse_receipt` subjects

Comments welcome via GitHub Issues on this repo.

---

*Maintained by REALM Group Global. Last updated: 31 May 2026.*
