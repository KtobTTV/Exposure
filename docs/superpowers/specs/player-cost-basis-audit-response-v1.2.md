# Player Cost Basis — Audit Response v1.2

Date: 2026-11-18 · Responds to the second independent audit and the owner's v1.2 direction · Result: `player-cost-basis-design-v1.2.md`

**Verdicts:**
- **Accepted:** the finding and its proposed fix both stand.
- **Partially accepted:** the finding is valid, but the fix or reasoning is changed.
- **Rejected:** the finding or fix is wrong, with reasons given.

Numerical examples use illustrative multipliers (TE-premium league: M_TE 1.30, M_RB 0.98, M_WR 1.00, M_QB 0.98; 1QB league: M_QB 0.74, M_RB 1.10). They aren't KTC-derived figures.

---

## Owner direction (Part 1): applied

- **Providers:** KTC is restored as the primary valuation provider and Sleeper is the league-data provider.
- **Authorization status:** both permission requests have been sent and **neither has been received.** The documents say so throughout.
- **No live collection or distribution** happens until written permission arrives. A denial stops that integration and goes back to the owner.
- **DynastyProcess** is a documented contingency only, never activated automatically.
- **Use:** private, free and friends-only.

**v1.1 decisions reversed by this direction:**
- **D1:** "DP default" is reversed.
- **D2:** "weekly precision" is now moot, because KTC is daily.
- **D4/D5:** "calibrate to DP" is reversed.

---

## A. Sleeper authorization: **Accepted.**

The v1.1 roadmap assumed P1/P2 could use live Sleeper data without authorization. That was wrong given the current terms.

**Evidence [Verified 2026-11-18]:**
- **Terms of Use:** the Sleeper General Terms of Use (last updated 2026-11-17) prohibit, without "express written consent of Sleeper":
  - accessing, querying, extracting or receiving data "through any automated means, bot, script, spider, robot, and/or other technology";
  - authorizing "any application, platform, service, or tool not developed or expressly authorized by Sleeper" to "retrieve data from your account or the Services on your behalf".
- **Approved Integration Partners:** the terms separately describe "Approved Integration Partners" that have a written agreement with Sleeper.
- **API documentation:**
  - It says "The Sleeper API is a read-only HTTP API that is free to use for non-commercial purposes", with "No API Token", and asks callers to "stay under 1000 API calls per minute".
  - It documents user, league, rosters, users, matchups, transactions, traded picks, drafts, picks, players, trending players and state.
  - It doesn't document the `stats`, `projections` or `schedule` endpoints.

**Answers:**

1. **What authorization is needed?** Written confirmation from Sleeper covering items S1–S6 in design §2.1:
   - browser-side read-only API use by each user for their own leagues;
   - the specific endpoints, **including the undocumented stats, projections and schedule endpoints**;
   - the request volume;
   - device caching;
   - private, free, friends-only use;
   - publishing a derived stats extract, if used.
2. **Does each friend accessing their own data change things?** It helps on privacy and scope, because there's no aggregation of other people's data. It doesn't remove the clauses: the app is still a third-party tool retrieving data by automated means on the user's behalf.
3. **Does browser-side processing change things?** No for authorization: the access is still automated. Yes for privacy: data never leaves the device.
4. **Does the non-commercial language in the API docs settle it?** **No.**
   - It's good evidence that Sleeper intends to allow non-commercial use of the **documented** API.
   - But the terms require "express written consent", and the docs don't cover the undocumented endpoints.
   - Sleeper's written reply is what settles it.
5. **If Sleeper denies permission:** stop the Sleeper integration for this feature and bring it to the owner. **This would also affect the existing Exposure app,** which uses the same API, including undocumented endpoints. **O1 (settled 2026-11-18, an explicit owner risk decision):** the current app keeps running for the owner's personal use only. No additional sharing, no increase in automated activity, and no claim of authorization.

**Design change:**
- **Synthetic development** (fixtures shaped like verified Sleeper responses) is separated from **live collection**.
- **Live collection for this feature** waits on Gate SL.
- **Disclosure:** research fetches of the owner's Sleeper data were made on 2026-11-18, before this question was raised. They won't be repeated until Gate SL, and the scratch copies have been deleted.

## B. KTC provider architecture: **Accepted.**

- **Restored as primary:** KTC is the primary provider again (design §2, §4.1–4.2).
- **The adapter supports:** daily history, current values, 1QB and SF, TE-premium variants, player and pick history, and full daily startup snapshots.
  - **Full snapshots** depend on permission K3. They're the only way to avoid survivorship bias when ranking startups: a history rebuilt from current player pages lacks every player removed since.
- **Permissions:** listed as K1–K11, covering automated retrieval, storage, derived calculations, friends-group distribution, public redistribution and commercial use, each separately.
- **Storage and distribution** follow the scope granted (design §4.4). **The choice is deferred (O3)** until KTC replies. The documented options are encrypted static files, public files (only with explicit public-redistribution permission), access-controlled hosting, and owner-only. None is selected or implemented.
- **DynastyProcess** is a contingency only.

**One refinement:** KTC's 1QB and TE-premium variants are used for **calibration**, not as the per-league value, because KTC doesn't offer variants for the many other scoring settings in use. The alternative is offered as owner decision O9.

## C. Trade allocation with league multipliers: **Accepted. Definitive method: league-adjusted allocation.**

v1.1 allocated using raw values and applied multipliers at display. That's inconsistent with the original intent, "what the user gave up, value-wise, in that league".

**Three methods compared:**
- **Raw allocation:** cost(r) = C_raw × raw(r)/Σraw; shown as cost × M(r).
- **Adjusted (LAV) allocation:** C = Σ raw(a)·M(a); cost(r) = C × LAV(r)/ΣLAV.
- **Hybrid:** store cost in "raw-equivalent units of the received asset" = cost_LAV / M(r). It shows the same figures as adjusted allocation. It's a storage format, not a different method.

| Case (league) | Raw allocation, displayed | Adjusted allocation | Comment |
|---|---|---|---|
| 1-for-1: sent TE 5,000 → WR 5,000 (TEP) | WR cost 5,000; value 5,000 → **0%** | WR cost **6,500**; value 5,000 → **−23.1%** | The user gave up 6,500 of league value. Raw hides the loss. |
| 2-for-1: TE 3,000 + WR 2,000 → QB 6,000 (TEP) | Cost 5,000 raw → shown 4,900; value 5,880 → **+20%** on day one | Cost 3,900 + 2,000 = **5,900**; value 5,880 → **−0.3%** | A market-fair trade should show about 0% on day one. Raw invents a 20% gain. |
| 1-for-2: WR 6,000 → TE 3,000 + RB 3,000 (TEP) | TE 3,000×1.30 = 3,900; RB 3,000×0.98 = 2,940; **shown total 6,840 ≠ 6,000 given** | TE 6,000×3,900/6,840 = **3,421**; RB **2,579**; total **6,000** | Raw breaks conservation in the displayed unit. |
| 1QB: sent QB 8,000 → RB 6,000 | RB cost 8,000 → shown 8,800; value 6,600 → **−25%** | Cost 8,000×0.74 = **5,920**; value 6,600 → **+11.5%** | In 1QB leagues, QBs trade at a discount; adjusted reflects that. |

**Definitive methodology:** allocate in **league-adjusted value (LAV)**.
- **Cost-side multipliers** use the league's settings **in the season of the acquisition** (owner decision O5, **settled**; mid-season changes with an unknown date are flagged `settings-uncertain`). The current value uses current settings.
- **Example:** a TE traded away in 2024, before the league added TE premium in 2026, costs 5,000, not 6,500. The user shouldn't be charged retroactively for a rule that didn't exist when the trade was made.

**Model versions and reproducibility:**
- **Frozen:** raw observations. **Computed:** LAV, deterministically from (raw, settings season, model version).
- **On a model change,** every figure is recomputed under the new version, with a visible notice and the old figures kept for comparison (design §8.3).
- **Example:** with M_TE changing from 1.30 to 1.20, the TE→WR trade's cost goes from 6,500 to 6,000 and its return from −23.1% to −16.7%.
- **Not chosen:** freezing M per acquisition. Value would then use the new M and cost the old one, mixing units within a single percentage.

**What the cost means, in plain words for the user:** "What you gave up, valued in this league's terms on the day of the deal."

## D. Individual and aggregate returns: **Accepted. Retracts a v1.1 claim.**

v1.1 claimed the multiplier "cancels for each share", so a model change could never flip a gain. **That's only true for single-asset, same-position acquisitions with unchanged settings.**

**Derivation:**
- **Per share:** `r_i = raw_now·M_now(pos_i) / C_i − 1`, where `C_i` comes from the allocation over LAVs of the sent assets.
- **When the multipliers cancel:** for a 1-for-1, same-position trade with unchanged settings, `C_i = raw_sent·M(pos)`, so `r_i = raw_now/raw_sent − 1`, which is invariant.
- **When they don't:**
  - cross-position trades: the ratio M(sent)/M(held) remains;
  - multi-asset trades: different weights;
  - startup picks: the benchmark's position may differ;
  - settings changes.

**Aggregate:**
- **Equal-weight mean:** `r̄ = (1/n) Σ r_i`.
- **Cost-weighted portfolio return:** `R = ΣV/ΣC − 1 = Σ (C_i/ΣC) · r_i`.

**Example with three shares:**

| Share | Cost | Value now | Return |
|---|---|---|---|
| A | 100 (cheap auction pick) | 2,000 | +1,900% |
| B | 6,000 | 5,000 | −16.7% |
| C | 5,000 | 5,500 | +10.0% |

- **Equal-weight mean:** **+631%**. Absurd, because it's dominated by one cheap share.
- **Cost-weighted:** R = 12,500/11,100 − 1 = **+12.6%**. This equals average value 4,167 ÷ average cost 3,700, exactly the two numbers the profile shows.
- **Under a multiplier change:** if A's league multiplier moves from 1.0 to 1.2 (a same-position share, so r_A is unchanged), then V_A = 2,400 and C_A = 120, and R = 12,900/11,120 − 1 = **+16.0%**. **The aggregate moves even though no individual return changed.** That's expected, because league weights shift, and it's disclosed.

**Choice:** `R = ΣV/ΣC − 1` (owner decision O6, **settled**). Rules:
- identical rows for numerator and denominator;
- "Free" for a zero-cost share;
- "n/a" when ΣC = 0;
- shares without a current value are excluded from both sums.
- The percentage is labeled with its row count.
- Tapping it shows the per-row returns.
- A $0-cost share shows "free" instead of a percentage, while its value still counts in ΣV.

## E. Unvalued vs zero-value assets: **Accepted. Reverses v1.1's "known-zero" rule.**

v1.1 treated K/DEF/IDP as known-zero in trades. A provider not valuing something doesn't make it worthless. There are now six classes (design §6.2): Valued, Observed-zero, Unlisted position, Missing history, Removed/retired, Unmatched. **Only Observed-zero is ever 0.**

**Trade rules:**
- **Unknown on the sent side:** cost may be understated, so the trade is Estimated.
- **Unknown on the received side:** cost may be overstated, so it's Estimated.
- Neither case can silently inflate or deflate a cost that counts in the headline.

**Example:** received X (LAV 4,000) plus a K (unlisted) for A (6,000).
- v1.1 gave X an Exact cost of 6,000.
- v1.2 gives X "≈ 6,000 (cost may be overstated; 1 piece without value)", and it's excluded from the headline.

**Auction $0 bids:** cost 0 is an **observed** price and is consistent with the anti-goal, which now reads "an unknown value treated as zero" rather than "any zero".

**O8 (settled):** K/DEF/IDP are unknown, never zero, in every acquisition method.

**Two refinements made while applying it:**
- **Startup ranks:** picks that took unlisted players are skipped in the startup rank count.
- **Auctions:** the 2% unvalued-spending rule was reviewed and **replaced**.
  - **Why it doesn't redistribute:** written as `cost(i) = a_i × ρ_V`, the auction formula prices each valued pick from its own observed dollars and the value-per-dollar rate measured on valued picks. Excluding unvalued picks pushes none of their consideration onto others. So unvalued spending never makes a valued pick Estimated.
  - **What it does affect** is how much of the market the rate rests on.
  - **New rule:** the excluded share is always disclosed. Above a provisional θ = 5%, valued picks are Market-approximate (`partial-market`).
  - **Why not 2%:** it had no evidential basis, and normal K/DEF spending is assumed to be about 1–3%. θ is validated against the real auctions (V-AUC-1).

## F. Historical pricing precision: **Accepted, with KTC daily data.**

v1.1's "Exact" tier allowed weekly observations up to 10 days old. That overstated precision.

**The v1.2 tiers follow owner decision O4 (settled):**

| Tier | Valuation age | Where it counts |
|---|---|---|
| **Market-observed** | 0–2 days | Headline |
| **Market-approximate** | 3–7 days | Headline |
| **Stale historical estimate** | 8–30 days | Secondary figure |
| **Estimated** | Over 30 days, a future observation, or today's value | Secondary figure |
| **Unpriced** | No defensible evidence | Neither |

Timing uncertainty, an incomplete ranking universe, missing consideration and uncertain settings are **separate labelled dimensions** (design §6.1), not folded into staleness.

**Specific rulings:**
- **Same-day observation published after the event:** KTC's capture time isn't known [V-KTC-1], so the previous day's value is used by default. Typical lag: 1 day.
- **Event date:** the America/New_York date of the Sleeper `created` instant [V-KTC-2].
- **Slow drafts:** interpolated pick instants are Market-approximate.
- **Future draft picks:** priced with information known on the trade date (tier or slot).
- **Visibility:** every row shows the observation date and lag. The headline counts Market-observed and Market-approximate rows, and the secondary figure adds stale and estimated rows (O4, settled).

## G. Scoring validation: **Accepted. Corrects an overclaim.**

v1.1's audit response called the scoring concern "largely resolved by evidence". That overstated it, since only **presence** of the keys was checked, and only for 2025.

v1.2 separates three levels (validation spec v1.2, §4):
1. **Key presence** in both model seasons: 2025 verified; 2024 not checked.
2. **Numeric accuracy** per key: controlled checks.
3. **Reproducing Sleeper's weekly points:** not run.

**Can V-SCO-1 identify failing keys?** Not by itself. A mismatched player-week mixes many keys, so v1.2 adds attribution and controlled tests:
- **(a) Lift analysis:** the mismatch rate among rows where a given stat is non-zero, against rows where it's zero.
- **(b) Natural experiments:** pairs of the user's leagues that differ in only a few keys.
- **(c) Least-squares attribution:** of the residuals over the keys.
- **(d) Hand-checks:** flagged keys are checked against a single player-week in the Sleeper app.

**Status:** the scoring engine is described as **"not validated"** until these pass.

## H. Calibration methodology: **Partially accepted.**

**Accepted:**
- The precise definitions are now in design §7.2: base lineup, scoring, seasons, games threshold, weighting, optimal replacement and decomposition.
- **Anchor count:** format has **one** independent anchor (the 1QB QB ratio); TE premium has three anchors from **one** mechanism.
- v1.1's rule ("≥ 3 anchors to fit") contradicted fitting the format dimension at all. v1.2 instead uses **repeated anchors across seasons** (one date per season, against that season's stats model) as the out-of-sample test, and requires the spread of k across seasons to be ≤ 0.1.
- The DynastyProcess-derived k_fmt (≈ 1.54) rested on a single median anchor from a ranking-derived curve. **Inadequate support. Withdrawn.**
- **Interactions:** handled through a decomposition with an interaction term. Validated (not fitted) against KTC's 1QB+TEP values if they exist.

**Rejected:** fitting k per position or per setting. With one or two independent anchors per dimension, that would overfit. One parameter per dimension remains.

**Unresolved until permission:** the actual k values. Research figures stay in `.private/`.

## I. Startup and auction reproducibility: **Accepted.**

**Frozen per startup:**
- the universe snapshot date and its content hash
- the benchmark asset at rank N, with its raw observation
- the settings season

**Computed:** LAV ranking under the active model (ties broken by raw value, then KTC id). This means a model release can change which asset sits at rank N. That's deterministic, and it's logged as a model-change effect.

**Checks:**
- **Startups:** costs never increase with N, and the sum over picks 1..P equals the sum of the top-P LAVs.
- **Auctions:** Σ cost = Σ LAV over V.

**Handled cases:** $0 bids (observed zero), keepers (excluded), missing amounts (Unpriced, excluded from V), unvalued positions (Unpriced and excluded; the excluded share is disclosed; above θ = 5%, valued picks are Market-approximate), unspent budget (irrelevant).

The test cases mirror the real field shapes (string amounts).

## J. Cache and historical data integrity: **Accepted. Reverses v1.1's "cache completed seasons forever".**

- **Raw responses are the device's source of truth,** fingerprinted per round. The ledger is a pure function of them and is rebuilt rather than patched.
- **Completed seasons are revalidated** on a rolling schedule, and immediately when reconciliation fails.
- **Duplicates** are removed by `transaction_id`, keeping the latest `status_updated`. Events are ordered deterministically.
- **A failed fetch** is marked missing, never treated as empty.
- **Changes in Sleeper history** (commissioner reversals or corrections) rebuild that league's ledger and are logged in "What changed".
- **Nothing requires a full rebuild** except a schema migration.

## K. Privacy: **Accepted.**

- **v1.2 public docs contain** no owner-specific aggregates and no KTC-derived figures. Those moved to the git-ignored `.private/cost-basis-research-notes.md`.
- **v1.0 and v1.1 contained both.** **O14 (settled, executed 2026-11-18):** the unpushed commits were replaced locally by one clean v1.2 commit, and v1.0/v1.1 don't appear in the resulting history. A local recovery branch holds the old commits and is never pushed. **Nothing was pushed.**
- **Outside this feature:** `PRODUCT.md` named the owner's Sleeper username and exact league and game counts. These were generalized as part of O14.

---

## Additional issues found

| # | Issue | Resolution |
|---|---|---|
| Y1 | The existing Exposure app has the same Sleeper-authorization exposure, including undocumented endpoints | O1 settled: personal use only, no additional sharing |
| Y2 | Friends-only distribution on a public Pages site | O3 deferred; options documented in design §4.4 |
| Y3 | KTC's TE-premium variant meanings (`tep`/`tepp`/`teppp`) are inferred | V-KTC-3 |
| Y4 | Removed players' histories are needed for old trades | Permission K3 plus the Removed/retired class |
| Y5 | Time zones: KTC dates vs Sleeper UTC instants | V-KTC-2; America/New_York assumed |
| Y6 | The setup link would carry the decryption key | The link must be shared privately; the help text says so |
| Y7 | A model release could change which asset sits at a startup rank | Logged as a model-change effect |
| Y8 | v1.1's validation spec and design disagreed on old-startup handling (fixed in v1.1 by a later edit) | Consistent in v1.2 |

## Appendix A — Evidence (2026-11-18)

- **Sleeper Terms:** `support.sleeper.com/en/articles/5486620-general-terms-of-use`, "Last Updated: November 17, 2026". The clauses are quoted in §A.
- **Sleeper API docs:** `docs.sleeper.com`, introduction quoted in §A. The endpoint list has no stats, projections or schedule entries.
- **KTC Terms:** `keeptradecut.com/terms-and-conditions`, §2.1, §2.2, §5.
- **Sleeper response shapes** (from the owner's data, before the terms question):
  - **Pick keys:** `draft_id, draft_slot, is_keeper, metadata{amount(str),…}, pick_no, picked_by, player_id, reactions, roster_id, round`. No timestamp.
  - **Transaction keys:** `adds, consenter_ids, created, creator, draft_picks, drops, leg, metadata, roster_ids, settings, status, status_updated, transaction_id, type, waiver_budget`.
  - **Traded-pick keys:** `league_id, owner_id, previous_owner_id, roster_id, round, season`.
  - **Transaction types seen:** trade, waiver (complete and failed), free_agent, commissioner.
  - **Offseason transactions:** concentrated in round 1.
- **Owner aggregates and KTC-derived figures:** `.private/` only.
