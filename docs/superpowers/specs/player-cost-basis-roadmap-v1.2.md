# Player Cost Basis — Roadmap v1.2

Date: 2026-11-18 · Relates to `player-cost-basis-design-v1.2.md` · Supersedes v1.1

**Plan of record:** Sleeper (league data) and KTC (values). Both permission requests were sent and neither has been received. The plan assumes both will be granted. Provider-independent work isn't blocked; live collection and distribution are.

## Gates

| Gate | Meaning | Who |
|---|---|---|
| **G0** | Owner approves design v1.2 to start synthetic work. Every decision except O3 is settled (O7, O9–O13 and O15–O19 approved as the recommended defaults on 2026-11-18); O3 is deferred until KTC replies. | Owner |
| **SL** | Sleeper's written permission received, scope recorded in `.private/` | Owner |
| **KT** | KTC's written permission received, scope (K1–K11) recorded | Owner |
| **B** | Private real-league validation accepted | Owner |
| **C** | Profile UI approved on a phone | Owner |
| **D** | O3 decided after KTC's reply, and distribution to friends matches the granted scope | Owner |

**Existing app during the wait (O1, settled):** the current Exposure app keeps running for the owner's personal use only. No additional friends get access, and automated API activity isn't increased. This doesn't open Gate SL or authorize any track below.

**If permission is denied:** SL denied → stop every Sleeper-dependent track and return to the owner (this would also affect the existing app; see O1). KT denied → stop the KTC tracks and return to the owner. No substitution without approval.

## Tracks

```
G0 ─┬─ T1 Synthetic engine work (no provider data) ─────────────┐
    │                                                           │
    ├─ SL ── T2 Live Sleeper (owner's own leagues, private) ────┤
    │                                                           ├─ B ── T5 UI (real data) ── C ── D ── T6 Publish to friends
    └─ KT ── T3 KTC adapter & job ── T4 Calibration ────────────┘
                                   T1 also covers the UI on synthetic data
```

| Track | Work | Needs | Live data? |
|---|---|---|---|
| **T1a** Contracts and fixtures | Provider, ledger and multiplier contracts; synthetic fixtures shaped like verified responses; the fake provider | G0 | No |
| **T1b** Ledger builder | Raw-cache model, fingerprints, normalization, events, holdings, reconciliation logic, revalidation logic (validation spec §6) | G0 | No |
| **T1c** Cost engine | LAV allocation, tiers, value classes, drafts, auctions, returns, change log, provenance (§§1–3, 5, 7) | G0 | No |
| **T1d** Scoring and adjustment engine | Dot-product scoring, optimal assignment, decomposition, normalization, clamp, model-release format (V-REP, V-SCO-C) using synthetic stats | G0 | No |
| **T1e** KTC adapter skeleton | Parsing and normalization against **synthetic** KTC-shaped files, behind the provider contract; independent of the delivery form. **No encryption, key sharing or hosting work (O3 deferred).** | G0 | No |
| **T1f** UI prototype | Profile sheet with synthetic data, reviewed early for layout | G0 | No |
| **T2a** Live Sleeper ledger | The owner's leagues, private: reconciliation, V-SLP checks | **SL** | Sleeper |
| **T2b** Scoring reproduction | V-SCO-P1/P2, N1–N3, R1–R3 on both seasons | **SL** | Sleeper |
| **T3a** KTC job | Retrieval per K1–K3 and K9; storage per K4; immutable files; audit log | **KT** | KTC |
| **T3b** KTC checks | V-KTC-1…7 | **KT** | KTC |
| **T3c** Distribution | Form chosen in O3 after KTC's reply, within the granted scope. **Nothing distributed before then.** | **KT** + **O3 decision** | KTC |
| **T4** Calibration | Fit k per dimension across seasons; V-CAL; release `mult-v1` | T2b, T3a | Both |
| **B** Real-league validation | Validation spec §9 | T2, T3, T4 | Both |
| **T5** UI on real data | Wire the profile to the engines; Settings overrides (draft classification); help text | B | Both |
| **T6** Publish to friends | `build.py`, publish, the distribution mechanism decided in O3, README/PRODUCT updates. Friends get access only after SL, KT and D. | C, D | — |

**Safe now (after G0):** all of T1.

**Blocked:** T2 (SL), T3 (KT), T4, B, T5, T6.

## Order of work

1. G0: owner review of the v1.2 package.
2. Privacy cleanup per O14: **done locally on 2026-11-18. Pushing awaits separate owner approval.**
3. T1a → T1b/T1c/T1d in parallel → T1e → T1f.
4. When SL arrives: T2a, T2b. When KT arrives: T3a–c.
5. T4 → B → T5 → C → D → T6.

## Risks

- **Replies take a long time:** T1 can finish fully; the feature waits at the gates without redesign.
- **Partial grants:**
  - KTC grants personal use only: friends can't receive values, so back to the owner.
  - Sleeper allows only the documented endpoints: the scoring model loses its stats source (stats are undocumented), so back to the owner.
- **Scoring reproduction fails for some keys:** those leagues are flagged approximate; if many fail, the scoring scope is revisited.
- **KTC has no full historical rankings (K3):** startups stay Market-approximate, universe `unverified` (counted in the headline under the settled O4).
