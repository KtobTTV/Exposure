# Player Cost Basis — Change Log v1.2

Date: 2026-11-18 · Revision: v1.2 with the owner decisions of 2026-11-18 (no new major version: no architectural change)

## Document package status

| Document | Status |
|---|---|
| `player-cost-basis-design-v1.2.md` | **Current** |
| `player-cost-basis-audit-response-v1.2.md` | **Current** |
| `player-cost-basis-owner-decisions-v1.2.md` | **Current** (decision register) |
| `player-cost-basis-validation-spec-v1.2.md` | **Current** |
| `player-cost-basis-roadmap-v1.2.md` | **Current** |
| `player-cost-basis-change-log-v1.2.md` | **Current** (this file) |
| v1.0 (`2026-11-18-player-cost-basis-design.md`) and v1.1 (five files) | **Removed** from the working tree and from the unpushed history (O14). Kept only on the local recovery branch, which is never pushed. |
| `.private/cost-basis-research-notes.md` | Private, git-ignored: owner aggregates, KTC-derived research figures, record of research fetches |
| `PRODUCT.md` | Generalized (O14): no username, no exact league or game counts |

## Revision 2026-11-18b: owner decisions applied

| Decision | Change |
|---|---|
| **O1 settled** | The existing app keeps running for the owner's personal use only, with no additional sharing and no increase in API activity. Recorded in design §2.1, the roadmap and the audit response §A. Not treated as authorization. |
| **O2 settled by direction** | No live Sleeper or KTC collection for this feature before written permission arrives |
| **O3 deferred** | Design §4.4 lists the options without selecting one. Roadmap T1e no longer includes encryption work. T3c and T6 wait on the O3 decision. |
| **O4 settled** | Tiers by valuation age: 0–2 Market-observed, 3–7 Market-approximate (headline), 8–30 Stale historical estimate (secondary), over 30 Estimated or Unpriced. Five separately labeled quality dimensions. Future observations only in Estimated. Validation boundary tests at 2/3, 7/8 and 30/31 days. |
| **O5 settled** | New design §5.6: acquisition-season settings for cost, current settings for value. Mid-season changes detected through the device's settings history and scoring-reproduction patterns, then flagged `settings-uncertain` (Estimated). Tests T20–T22, V-INV-15, V-SLP-9. |
| **O6 settled** | Design §8.1: identical rows for each figure, "Free" for zero-cost shares, "n/a" when ΣC = 0, no-current-value shares excluded from both sums, explanatory text. Tests R-1 to R-7, V-INV-14. |
| **O8 settled** | Unknown, never zero, in every acquisition method. Startup rank skips unlisted picks (D-S9). Rookie or startup picks of K/DEF/IDP are Unpriced. Auction rule reviewed: the 2% threshold is replaced by disclosure plus a provisional θ = 5% (`partial-market`), with V-AUC-1 to validate it. Tests T23, T24, D-A4 to D-A9. |
| **O14 executed** | The unpushed history was replaced by one clean commit. See the cleanup report below. |
| UI sketch | Recomputed so every figure reconciles exactly (v1.1's sketch figures didn't) |
| New open item | **O19:** confirm the interpretation that rows over 30 days old appear in the secondary figure when Estimated |

## Revision 2026-11-18c: remaining decisions approved

- **Settled:** the owner approved the recommended defaults for **O7, O9, O10, O11, O12, O13, O15, O16, O17, O18 and O19**. They're recorded in the decision register; the "[Owner Ox]" markers in the design are now marked "settled".
- **Still open:** only **O3** (KTC distribution), deferred until KTC replies.
- **No methodology changed:** each approved default was already what the documents described.
- **Next gate:** G0, the owner's approval to start synthetic work (roadmap track T1).

## Changes from v1.1 to v1.2 (summary)

1. **Providers:** KTC is primary again and Sleeper is the league-data provider; both permissions are pending. DynastyProcess is a contingency only.
2. **Permission lists:** Sleeper S1–S6 and KTC K1–K11. A denial stops that integration.
3. **Trade allocation:** in league-adjusted value (LAV), using acquisition-season settings.
4. **Returns:** a v1.1 claim about multipliers cancelling was retracted; R = ΣV/ΣC − 1.
5. **Value classes:** only an observed zero counts as zero.
6. **Pricing tiers and quality dimensions:** O4.
7. **Scoring validation:** three levels (presence, numeric accuracy, reproduction); nothing is claimed as validated.
8. **Calibration:** anchors counted honestly, out-of-sample testing across seasons, the DynastyProcess-based k withdrawn.
9. **Startups and auctions:** a frozen universe hash and conservation checks.
10. **Cache:** completed seasons are revalidated, missing data is never treated as empty, and every change to a cost is logged on the device.
11. **Privacy:** owner aggregates and KTC-derived figures are private only.
12. **Roadmap:** tracks with gates SL, KT, B, C and D; synthetic work isn't blocked.

## Verdicts on the second audit

| Finding | Verdict |
|---|---|
| A Sleeper authorization | Accepted |
| B KTC provider architecture | Accepted (KTC variants used for calibration; alternative in O9) |
| C Trade allocation | Accepted; LAV is the definitive method |
| D Returns | Accepted; a v1.1 claim retracted |
| E Unvalued vs zero | Accepted; extended by O8 to every acquisition method |
| F Precision | Accepted; finalized by O4 |
| G Scoring validation | Accepted; a v1.1 overclaim corrected |
| H Calibration | Partially accepted (per-position or per-setting k rejected as overfitting) |
| I Startup and auction reproducibility | Accepted |
| J Cache integrity | Accepted |
| K Privacy | Accepted; executed by O14 |

## Git cleanup report (O14)

**Preflight:**
- **Branch and upstream:** `main` tracks `origin/main`.
- **Unpushed commits:** after fetching, local `main` was **4** commits ahead and 0 behind. The O14 text said 3 because it was written before the v1.2 commit.
  - `ba285b1` (v1.0)
  - `d4feabb` (v1.1)
  - `24f2059` (KTC note)
  - `9924122` (v1.2)
- **Remote check:** no remote branch contains them.
- **Contents:** only `docs/superpowers/specs/*` and `.gitignore`.
- **Unrelated work, preserved and untouched:** uncommitted changes to `dashboard_template.html` and `index.html`, and the untracked `Exposure.mp4`.
- **Private files:** `.private/` is ignored (`.gitignore` line 6), and no private files are tracked.

**Recovery reference:** the local branch `backup/pre-o14-cleanup`, pointing to `9924122`. **Never pushed.** Delete it once the owner is satisfied.

**Result:** one commit on top of `origin/main` (`792b24d`), containing only `.gitignore` (+ `.private/`) and the six v1.2 documents. A separate second commit generalizes `PRODUCT.md`, kept apart so it can be reviewed on its own. Commit references are in the final report.

## Final consistency check (2026-11-18, after the decisions)

| Check | Result |
|---|---|
| Sleeper and KTC primary; permissions pending | ✔ consistent in all six documents |
| DynastyProcess never automatic | ✔ |
| O1: personal use only, no additional sharing, not authorization | ✔ design §2.1, roadmap gates, audit response §A, decisions |
| O3 deferred, nothing selected or implemented | ✔ design §4.4, roadmap T1e/T3c/T6, audit response §B, Y2 |
| O4 tiers and boundaries | ✔ design §6.1, §9; validation V-4a–f, V-INV-9/16; audit response §F |
| Headline vs secondary rows | ✔ identical row rule (V-INV-6, V-INV-14) |
| O5 acquisition-season settings and the mid-season flag | ✔ design §5.6, §6.3; T20–T22; V-INV-15 |
| LAV allocation | ✔ design §6.3; T1–T5; V-INV-1 |
| O6 aggregate, Free, n/a, no-current-value | ✔ design §8.1, §9; R-1–R-7 |
| O8 unknown ≠ zero everywhere | ✔ design §6.2–6.6; T7, T8, T23, T24, D-A4–A9, D-S9, D-R3; V-INV-8 |
| No live collection or distribution before gates | ✔ roadmap tracks T2/T3 gated; T3c needs KT plus the O3 decision |
| Personal data private | ✔ device-only table; `.private/`; O14 executed |
