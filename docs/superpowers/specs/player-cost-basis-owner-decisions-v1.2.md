# Player Cost Basis — Owner Decisions v1.2

Date: 2026-11-18 (decisions recorded 2026-11-18) · Relates to `player-cost-basis-design-v1.2.md`

## Status

| Item | Status |
|---|---|
| Sleeper permission request | **Sent by the owner. No written reply yet.** |
| KTC permission request | **Sent by the owner on 2026-11-18. No written reply yet.** |
| Working assumption | Both will be granted. The architecture targets Sleeper (league data) and KTC (values). |
| If either is denied | Stop that integration and return to the owner. No automatic substitution. |
| DynastyProcess | Contingency only, never activated without the owner's approval |
| Intended use | Private, free, the owner and a small group of friends. Non-commercial. |

## Decision register

| # | Decision | Status | Outcome |
|---|---|---|---|
| **O1** | The existing Exposure app while Sleeper's reply is pending | **Settled** (explicit owner risk decision) | Keeps running for the **owner's personal use**. No additional friends get access. No unnecessary increase in automated API activity. **Not** a claim that Sleeper has authorized it, and it doesn't open Gate SL. |
| **O2** | Live collection for this feature before the replies | **Settled by owner direction** (v1.2 brief) | No live Sleeper history collection and no KTC retrieval until written permission arrives. Synthetic work proceeds. |
| **O3** | How KTC data reaches friends | **Deferred** until KTC's written reply | Options stay documented (encrypted files, public files with explicit permission, access-controlled hosting, owner-only). Nothing selected, implemented or distributed. |
| **O4** | Headline average and precision | **Settled** | 0–2 days → Market-observed (headline). 3–7 → Market-approximate (headline). 8–30 → Stale historical estimate (secondary figure). Over 30 → Estimated or Unpriced (excluded from the headline). No hindsight in the headline. Observation date and lag always shown. Future observations only in the Estimated figure, with an explanation. Timing, universe, consideration and staleness are labeled separately. |
| **O5** | Settings used for historical costs | **Settled** | The acquisition season's settings for cost; current settings for value. A mid-season change with an unknown effective date is **flagged** (Estimated, `settings-uncertain`), never assumed. |
| **O6** | Aggregate percentage | **Settled** | R = ΣV/ΣC − 1 over identical rows. Reconciles with the averages shown. Cost-weighted, not an average of percentages. Individual returns are accessible. "Free" for a zero-cost share. "n/a" when ΣC = 0. Waivers and free agents separate. No-current-value shares are excluded from both sides, never 0. |
| **O8** | K, DEF and IDP | **Settled** | Unknown, never zero, in trades, auctions and every other acquisition. Affected pricing becomes Estimated or Unpriced by the evidence. Never redistributed and then labeled exact. |
| **O14** | Git history cleanup | **Settled; executed 2026-11-18** (see the change log, Git cleanup report) | The unpushed history is replaced by one clean v1.2 commit. v1.0/v1.1 are out of history. `.private/` is ignored. `PRODUCT.md` is generalized. **Not pushed.** |
| **O7** | Trades that include FAAB | **Settled** (recommended default) | Estimated, "FAAB not counted" |
| **O9** | How league adjustments use KTC's format values | **Settled** (recommended default) | One model for all leagues; KTC's 1QB/TEP values used for calibration only |
| **O10** | Where scoring-model stats come from | **Settled** (recommended default) | Each device fetches Sleeper weekly stats (after Gate SL); no published extract |
| **O11** | A calibration dimension that fails its accuracy test | **Settled** (recommended default) | Prior k = 0.5, labeled "uncalibrated" |
| **O12** | Slow drafts (more than 7 days) | **Settled** (recommended default) | Interpolated pick dates; Market-approximate with timing `interpolated` |
| **O13** | IDP league | **Settled** (recommended default) | Included; IDP players Unpriced; multipliers marked approximate |
| **O15** | Rookie taken with a pick acquired by trade | **Settled** (recommended default) | The rookie's draft-day value; the pick's trade cost doesn't carry through |
| **O16** | Players who came with an orphan team | **Settled** (recommended default) | Unpriced, "Came with team" |
| **O17** | Old trades with no KTC history | **Settled** (recommended default) | Estimated at today's value, labeled; secondary figure only |
| **O18** | After a model release | **Settled** (recommended default) | Recalculate everything, with a notice; previous figures kept for comparison |
| **O19** | Rows more than 30 days old | **Settled** (recommended default) | Estimated rows over 30 days old appear in the secondary figure; excluded from the headline |

### Interpretation recorded for O4 (confirmed by the owner as O19)

The O4 table says rows over 30 days old are "Estimated or Unpriced… Excluded", and that future observations "may only be used in the separately displayed Estimated figure". v1.2 reads these together as follows:
- **Over 30 days with an earlier observation:** Estimated. Excluded from the **headline**, but shown in the **secondary figure** alongside other Estimated rows.
- **Nothing defensible:** Unpriced, and in neither figure.

If you meant rows over 30 days to be left out of the secondary figure as well, it's a one-line rule change (D-tier membership in V-INV-9).

### Technical refinements made while applying the decisions (not reopening them)

- **O8, startups:** picks that took K/DEF/IDP players are skipped when counting the startup rank (N′ = N − earlier unlisted picks). They aren't valued as zero, and the pick itself is Unpriced.
- **O8, auctions:** the reviewed 2% rule. Excluding unvalued picks **doesn't** redistribute their consideration. Each valued pick's cost is its own observed dollars × the value-per-dollar rate measured on valued picks. So unvalued spending never makes a valued pick Estimated.
  - **What it does reduce** is how much of the market the rate is measured on.
  - **Disclosure and threshold:** the excluded share is always shown. When it exceeds a **provisional θ = 5%**, every valued pick in that auction is marked Market-approximate (`partial-market`).
  - **Why 5%:** 2% had no evidence behind it, and normal K/DEF spending is estimated at about 1–3% [Assumption]. θ is validated against the real auctions after Gate SL (V-AUC-1).
- **O5, detecting mid-season changes:** the device records a settings history for the current season. For completed seasons, a change is inferred from scoring-reproduction failures that hit some weeks but not others.

---

## Remaining open decisions

**Only O3**, deferred until KTC's written reply and then decided per the scope granted.

## Record of options for the decisions settled on 2026-11-18

Kept so the trade-offs behind each approved default stay visible. The owner approved option **(a)** for each one.

| # | Question | Options and consequences | Approved |
|---|---|---|---|
| **O7** | Trades that include FAAB | (a) Estimated, "FAAB not counted": accurate labeling, but those trades leave the headline. (b) Priced ignoring FAAB: they stay in the headline, with the cost misstated by an unknown amount. | **(a)** |
| **O9** | How league adjustments use KTC's format values | (a) One model for all leagues (KTC Superflex × modeled multiplier; KTC's 1QB/TEP values used for calibration): comparable everywhere, depends on model accuracy. (b) KTC's own 1QB/TEP values where they match, the model elsewhere: closest to KTC where it applies, but leagues end up valued by two methods. | **(a)** |
| **O10** | Where scoring-model stats come from | (a) Each device fetches Sleeper weekly stats (~36 calls per model release, cached): needs only endpoint permission. (b) A job publishes an extract: fewer calls per device, but also needs Sleeper's permission to republish (S6). | **(a)** |
| **O11** | A calibration dimension that fails its accuracy test | (a) Prior k = 0.5, labeled "uncalibrated": moderate, transparent. (b) k = 1 (raw model): likely overstates effects. (c) No adjustment for that dimension: ignores real differences. | **(a)** |
| **O12** | Slow drafts (more than 7 days, no pick timestamps) | (a) Interpolated dates, Market-approximate with timing `interpolated`: stays in the headline with a label. (b) All picks at the draft start: presents a guessed date as exact. (c) Interpolated, but Estimated: leaves the headline. | **(a)** |
| **O13** | IDP league | (a) Include it; IDP players Unpriced; multipliers marked approximate. (b) Exclude the league. | **(a)** |
| **O15** | Rookie taken with a pick acquired by trade | (a) The rookie's draft-day value (your rule): the price paid for the pick doesn't carry through. (b) Carry the pick's trade cost forward: answers a different question. | **(a)** |
| **O16** | Players who came with an orphan team | (a) Unpriced, "Came with team". (b) Valued at the takeover date: no player value was given up, so this would invent a cost. | **(a)** |
| **O17** | Old trades with no KTC history | (a) Estimated, priced at today's value with a label (your v1.0 choice), shown in the secondary figure only. (b) Unpriced. | **(a)** |
| **O18** | After a model release | (a) Recalculate everything, with a notice and the old figures kept for comparison: consistent units. (b) Keep each cost at its original model version: mixes versions inside one percentage. | **(a)** |
| **O19** | Confirm the O4 interpretation above | (a) Rows over 30 days old appear in the secondary figure when Estimated. (b) Excluded from both figures. | **(a)** |

## Decisions Claude made (open to challenge)

- **Allocation:** league-adjusted value (LAV) is the trade accounting unit, with conservation.
- **Value classes:** the six classes; only an observed zero is zero.
- **Observations:** the strictly-before rule in America/New_York dates; the oldest input sets a trade's lag.
- **Quality dimensions:** five dimensions, each labeled separately.
- **Model definitions:** base lineup and scoring, two-season window, 6-game threshold, optimal replacement, decomposition, k per dimension, clamp [0.4, 1.8].
- **Startups:** tie-breaking; picks excluded from the universe; rookies included only if drafted; unlisted picks skipped in the rank count.
- **Auctions:** the formula as a rate (ρ_V); provisional θ = 5% pending V-AUC-1.
- **Draft classification:** the 80% rookie rule, overridable per league.
- **Cache and change log:** raw-response cache with fingerprints; rolling revalidation; missing ≠ empty; an on-device change log.
- **Settings history:** recorded on the device for current-season change detection.
