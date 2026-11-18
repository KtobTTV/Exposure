# Player Cost Basis — Validation and Testing Specification v1.2

Date: 2026-11-18 · Relates to `player-cost-basis-design-v1.2.md` · Supersedes v1.1

## 0. Status and fixture policy

**Updated 2026-11-18** for the settled owner decisions O4, O5, O6 and O8.

**Status of every test: not run.** Nothing in this spec is passing yet. The only verified facts are field presence and shapes (design Appendix / audit response Appendix A).

**Fixture classes:**
- **Synthetic:** invented ids, in `tests/fixtures/`, public. Shaped exactly like verified Sleeper responses: string auction amounts, no pick timestamps, `status` and `status_updated` present.
- **Real-league:** the owner's or friends' leagues, in `.private/fixtures/`, git-ignored. Only captured after Gate SL.
- **KTC:** only after Gate KT, and stored per the granted scope.

**Harness:** pure engine functions run in a standard-library Python harness that calls Node, if available, or on a browser `test.html` page (builder's call). The cost engine runs against a **fake provider** in every synthetic test.

**Fake provider pattern used below:**
- daily observations;
- `capturedAt` null unless stated;
- illustrative multipliers: TEP league M_TE 1.30, M_RB 0.98, M_WR 1.00, M_QB 0.98; 1QB league M_QB 0.74, M_RB 1.10, M_WR 1.10.

## 1. Invariants (every computation)

| Id | Invariant |
|---|---|
| V-INV-1 | **Trade conservation in LAV:** Σ cost(received, valued) = Σ LAV(sent) for every priced trade (1e-9 before rounding) |
| V-INV-2 | **No hindsight in the headline:** every input to a Market-observed or Market-approximate record has obsDate < market date (or capturedAt < instant) |
| V-INV-3 | **Determinism:** identical raw cache, KTC snapshots, model version, settings and engine version give bit-identical outputs |
| V-INV-4 | **Frozen inputs:** new KTC data, new current values or new model versions never alter any stored PriceObservation |
| V-INV-5 | **Traceability:** every change to a displayed cost has a change-log entry with cause ∈ {model release, Sleeper history change, engine version, approved provider change} |
| V-INV-6 | **Reconcilability:** displayed average × count = sum of displayed rows (±1 per row); the percentage = ΣV/ΣC − 1 over exactly the labeled rows |
| V-INV-7 | **Ledger reconciliation:** holdings from the ledger = current roster players, otherwise a targeted re-fetch, then "No acquisition record" |
| V-INV-8 | **No unknown treated as zero:** no Unlisted, Missing, Removed-without-history or Unmatched asset contributes 0 to any cost in the headline |
| V-INV-9 | **Tier membership (O4):** headline = Market-observed (lag 0–2) + Market-approximate (lag 3–7, or interpolated timing, unverified universe, or partial-market auction). Secondary = headline + Stale historical estimate (lag 8–30) + Estimated (lag > 30, future observation, today's value, incomplete consideration, FAAB, settings-uncertain). Unpriced and waiver rows in neither. |
| V-INV-14 | **Aggregate (O6):** R = ΣV/ΣC − 1 over identical rows for each figure; R = "n/a" when ΣC = 0; never ±∞ or NaN; zero-cost rows add V to ΣV and 0 to ΣC; no-current-value rows are in neither sum |
| V-INV-15 | **Settings season (O5):** every cost uses its acquisition season's settings hash; every current value uses the current hash; a cost in a `settings-uncertain` window is never Market-observed or Market-approximate |
| V-INV-16 | **Separate labels:** valuation age, timing certainty, universe completeness, consideration completeness and settings certainty are stored and displayed as separate fields; a single generic "approximate" label never stands in for them |
| V-INV-10 | **Provider separation:** the cost engine passes the whole suite against the fake provider without code changes |
| V-INV-11 | **Startup monotonicity:** cost(N) is non-increasing in N; Σ_{N≤P} cost = Σ top-P LAVs of the universe |
| V-INV-12 | **Auction conservation:** Σ_{i∈V} cost = Σ_{j∈V} LAV |
| V-INV-13 | **Multiplier cancellation, special case only:** a 1-for-1 same-position share with unchanged settings has an identical return under any two model versions |

## 2. Trade accounting

| Id | Fixture (TEP league unless noted) | Expected |
|---|---|---|
| T1 | TE 5,000 → WR 5,000 | WR cost 6,500 · Observed |
| T2 | TE 3,000 + WR 2,000 → QB 6,000 | QB cost 5,900; day-one return −0.3% |
| T3 | WR 6,000 → TE 3,000 + RB 3,000 | TE 3,421.05, RB 2,578.95, total 6,000 |
| T4 | 1QB league: QB 8,000 → RB 6,000 | RB cost 5,920; day-one +11.5% |
| T5 | 3-for-2, mixed positions plus a future 1st (order not set) | Pick at the Mid tier; conservation holds |
| T6 | Pick sent after the draft order is set, KTC lists the slot | Exact slot used |
| T7 | Sent A + K (unlisted) | Received Estimated "cost may be understated" |
| T8 | Received X + K | X Estimated "cost may be overstated"; K Unpriced |
| T9 | Sent A + retired R; R has history before the trade | R priced from history; Observed if lag ≤ 2 |
| T10 | Sent A + retired R with no history | Estimated (understated) |
| T11 | Sent A + $20 FAAB | Estimated "FAAB not counted" |
| T12 | Received FAAB only + sent A | No received valued asset → nothing to price; A's disposal recorded |
| T13 | Sent only FAAB, received X | X Unpriced (zero consideration) |
| T14 | Three-team trade | Only this roster's legs |
| T15 | Acquire by trade, drop, re-add on waivers for $5 | Basis = waiver $5 |
| T16 | Trade X away, reacquire by trade | Basis = second trade |
| T17 | Duplicate transaction_id with a newer status_updated | One event, newest status |
| T18 | Failed waiver | Ignored |
| T19 | Commissioner add | Unpriced |
| T20 | Settings change: TEP added a season after a TE was traded away | Cost uses the acquisition-season settings (M_TE 1.0) = 5,000; current value uses the current settings |
| T21 | Device settings history shows a change between Oct 2 and Oct 9; trade on Oct 5 | Estimated, `settings-uncertain`; never headline |
| T22 | Completed season where V-SCO-R1 passes weeks 1–6 and fails weeks 7–17 in a pattern consistent with a scoring change | Season flagged; acquisitions in that season after week 6 are `settings-uncertain` |
| T23 | Sent A + DEF (unlisted) | Received assets Estimated, consideration `understated`; DEF not valued as 0 |
| T24 | Sent only a K for X | X Unpriced (whole sent side unknown) |

### 2a. Aggregate returns (O6)

| Id | Fixture | Expected |
|---|---|---|
| R-1 | Rows: C 100/V 2,000; C 6,000/V 5,000; C 5,000/V 5,500 | R = 12,500/11,100 − 1 = +12.6%; never shown as the mean (+631%) |
| R-2 | One $0 auction share (V 3,000) plus C 4,000/V 5,000 | Row 1 shows "Free"; R = 8,000/4,000 − 1 = +100% |
| R-3 | Every eligible share has cost 0 | R = "n/a"; averages shown |
| R-4 | One share has no current value | Excluded from both ΣV and ΣC; the row count drops; the row shows "No current value" |
| R-5 | Waiver share | In neither sum |
| R-6 | Headline vs secondary | Each R uses its own identical row set; both reconcile with their averages |
| R-7 | Model change from M 1.0 to 1.2 on a same-position share | That share's r unchanged; R moves (+12.6% → +16.0% in the audit-response example) and the change is logged |

## 3. Valuation

| Id | Case | Expected |
|---|---|---|
| V-1 | Observation the day before the trade | Market-observed, lag 1; headline |
| V-2 | Same-day observation, capturedAt null | Not used; previous day used (lag 1) |
| V-3 | Same-day observation with capturedAt before the trade instant | Used, lag 0; Market-observed |
| V-4a | Lag exactly 2 | Market-observed; headline |
| V-4b | Lag exactly 3 | Market-approximate; headline; "~" and the date shown |
| V-4c | Lag exactly 7 | Market-approximate; headline |
| V-4d | Lag exactly 8 | Stale historical estimate; secondary only |
| V-4e | Lag 19 | Stale; label "KTC value from 19 days before" |
| V-4f | Lag exactly 30 | Stale; secondary |
| V-5 | Lag 31 or 45 | Estimated; secondary only |
| V-6 | No prior observation; first observation 3 days after | Estimated "valued 3 days after the deal (no earlier value)"; secondary only; never headline |
| V-6b | Trade with inputs at lags 1 and 9 | The oldest input sets the lag → Stale |
| V-6c | Interpolated slow-draft pick, lag 1 | Market-approximate with timing `interpolated`; the label is separate from age |
| V-6d | Startup, universe unverified, lag 1 | Market-approximate with universe `unverified`; separate label |
| V-7 | Trade before any history | Estimated "priced today" (O17) |
| V-8 | Missing current value (player removed) | Row shows "No current value"; excluded from ΣV and its cost from ΣC |
| V-9 | Historical draft pick (Mid tier) on the trade date | Observed |
| V-10 | Future pick beyond KTC's horizon | Estimated |
| V-11 | Trade at 23:30 UTC (18:30 ET) | Market date = ET date |
| V-12 | Two KTC snapshots for the same date | Deterministic choice (latest capturedAt) and a diagnostic |

## 4. Scoring (three separate levels)

**Level 1: key presence**

| Id | Test | Status |
|---|---|---|
| V-SCO-P1 | Every non-zero offensive key in the user's leagues appears in weekly stats, **2025** | Presence observed during research for the owner's leagues; to be re-run formally after Gate SL |
| V-SCO-P2 | Same, **2024** | Not checked |

**Level 2: numeric accuracy (controlled)**

| Id | Test |
|---|---|
| V-SCO-N1 | For 20 hand-picked player-weeks covering every key category (first downs, 40+ plays, long TDs, 100/200/300/400 thresholds, receptions by yardage tier, per-position reception bonuses, 2-pt, points per carry, completions and incompletions, sacks, pick-six): the computed points match the Sleeper app's displayed player-week points for that league, checked by hand |
| V-SCO-N2 | Float settings (e.g., 0.10000000149) give results within 0.01 |
| V-SCO-N3 | Base PPR scoring reproduces Sleeper's `pts_ppr` for all player-weeks within 0.01 |

**Level 3: reproduction**

| Id | Test | Pass criterion |
|---|---|---|
| V-SCO-R1 | For every user league, every completed week in **both** model seasons where the league existed: recompute `starters_points` | ≥ 99.5% of player-weeks within 0.01 |
| V-SCO-R2 | Attribution: lift of the mismatch rate when each stat key is non-zero; least-squares residual attribution; comparison of league pairs differing in ≤ 3 keys | Each failing key named; named keys hand-checked (V-SCO-N1 method) |
| V-SCO-R3 | Best-ball leagues: reproduce the points Sleeper awards (optimal lineup) | As R1 |

**Combinations and structure**

| Id | Test |
|---|---|
| V-SCO-C1 | Base league → all M = 1.000 |
| V-SCO-C2 | 1QB → M_QB < 1 for any k in [0.3, 1.6] |
| V-SCO-C3 | TE-premium sweep 0 → 1.5 → M_TE non-decreasing |
| V-SCO-C4 | 1QB + TEP combined → the decomposition holds: r = r_fmt·r_scr·r_int, and m uses the defined exponents |
| V-SCO-C5 | Two-TE lineup → "uncalibrated structure" label |
| V-SCO-C6 | Unsupported key (synthetic key absent from stats) → league "approximate", key listed, never silent |
| V-SCO-C7 | IDP and K slots → ignored and flagged |

**Replacement level**

| Id | Test |
|---|---|
| V-REP-1 | Optimal assignment = brute force on 12 synthetic pools mixing FLEX, SUPER_FLEX, WRRB_FLEX and REC_FLEX |
| V-REP-2 | Optimal ≥ greedy over 1,000 random pools; suboptimal greedy cases logged |
| V-REP-3 | Deterministic tie-breaking |
| V-REP-4 | Replacement levels identical across two runs and two machines |

**Calibration (after Gate KT)**

| Id | Test |
|---|---|
| V-CAL-1 | Per-dimension fit report: in-sample ≤ 5%, out-of-sample across seasons ≤ 8%, standard deviation of k ≤ 0.1; otherwise uncalibrated (O11) |
| V-CAL-2 | Interaction check against KTC 1QB+TEP values, if they exist (validation only) |

## 5. Drafting

| Id | Fixture | Expected |
|---|---|---|
| D-S1 | 12-team snake startup, draft lasting 3 h | Pick N = Nth LAV of the players-only universe; benchmark recorded |
| D-S2 | Linear startup | Same rule |
| D-S3 | Startup that drafted no rookies | Rookies excluded |
| D-S4 | Universe completeness unverified | Market-approximate |
| D-S5 | N beyond the universe | Unpriced |
| D-S6 | No snapshot before the startup | Unpriced (today's curve never used) |
| D-S7 | Slow draft, 30 days | Interpolated instants; Market-approximate (O12) |
| D-S8 | Model version change reorders rank N | Recomputed deterministically; change-log entry |
| D-R1 | Rookie draft, observation the day before | Observed |
| D-R2 | Rookie first valued 6 days after the draft | Estimated "first value after draft" |
| D-D1 | Later draft with 60% veterans | Dispersal; per-player pricing |
| D-O1 | Orphan takeover: roster owner changes between seasons | Pre-existing players INHERITED, Unpriced |
| D-A1 | Auction: 12 teams, $300, amounts as strings ("88", "28"…), all valued | Σ cost = Σ LAV; budget-independent |
| D-A2 | Same auction rescaled to a $200 budget | Identical costs |
| D-A3 | One $0 bid | Cost 0; return shows "free"; counted in ΣV, adds 0 to ΣC |
| D-A4 | K bought for $1, DEF for $2 (1% of spending) | K and DEF Unpriced, excluded from V; valued picks Market-observed; "1.0% of auction dollars on positions without values" shown |
| D-A5 | Unvalued spending of 6% (> θ = 5%) | Valued picks Market-approximate with consideration `partial-market`; never Estimated |
| D-A5b | Unvalued spending of 4.9% | Valued picks unaffected (Market-observed); share disclosed |
| D-A9 | Rate identity | cost(i) = a_i × ρ_V for every valued pick; removing any unvalued pick leaves every valued cost unchanged |
| D-S9 | Snake startup where picks 150 and 160 took a K and a DEF; check pick 170 | N′ = 168; the K and DEF picks are Unpriced |
| D-R3 | Rookie draft pick that took a K | Unpriced |
| D-A6 | Keeper in the auction | Excluded; earlier basis kept |
| D-A7 | Amount missing or "abc" | That pick Unpriced; excluded from V |
| D-A8 | 1% of the budget unspent | No effect |

## 6. Cache and history integrity

| Id | Case | Expected |
|---|---|---|
| C-1 | Completed-season round fingerprint changes (a commissioner reversal) | League ledger rebuilt; change log lists the removed acquisition |
| C-2 | 5xx on a round fetch | Round marked missing; league "history incomplete"; never treated as empty |
| C-3 | Newly available round (late data) | Ledger rebuilt; affected costs logged |
| C-4 | Duplicate transactions across pages | One event |
| C-5 | Same `created` timestamp for two events | Ordered by (leg, transaction_id) |
| C-6 | Roster mismatch after rebuild | Targeted re-fetch of that league, then "No acquisition record" |
| C-7 | IndexedDB cleared | Full rebuild gives identical results (V-INV-3) |

## 7. Reproducibility and provenance

| Id | Test |
|---|---|
| P-1 | Same pinned inputs on a fresh device → byte-identical cost records |
| P-2 | New KTC current values → no stored observation changes; only current value and returns move |
| P-3 | A provider change is impossible without an explicit owner-approval flag in the config; the test asserts the engine refuses to run with an unapproved provider id |
| P-4 | Model release vN → vN+1: every changed figure has a change-log entry, and the old figures are retrievable |
| P-5 | Every displayed figure's provenance view lists the kind, date and its quality, inputs, raw observations with dates, multipliers, model version, settings season and tier reason |

## 8. KTC and Sleeper assumption checks

**After the relevant gate:**

| Id | Check |
|---|---|
| V-KTC-1 | KTC daily capture time (is a date's value captured before or after events that day?) |
| V-KTC-2 | KTC date time zone |
| V-KTC-3 | Meaning of `tep`/`tepp`/`teppp`; whether 1QB values carry TEP variants |
| V-KTC-4 | Scale discontinuities in history (week-over-week change in the top-200 sum > 15% flagged) |
| V-KTC-5 | Pick assets: tiers and exact slots, availability of history after a pick is used |
| V-KTC-6 | Id mapping fields (`mflid` or similar) and coverage ≥ 98% of rostered offensive players |
| V-KTC-7 | Full historical rankings (K3) available, and whether removed players are present |
| V-SLP-2 | roster_id is stable across seasons in a chain |
| V-SLP-3 | Past-season /rosters = end-of-season state |
| V-SLP-4 | Orphan takeover detection |
| V-SLP-5 | co_owners semantics |
| V-SLP-6 | `slot_to_roster_id` timing |
| V-SLP-7 | How commissioner reversals appear |
| V-SLP-8 | Measured request volume and 429s during the first build stay within the documented guidance |
| V-SLP-9 | A completed season's league object reflects end-of-season settings |
| V-AUC-1 | Measure the share of dollars spent on K/DEF/IDP in the real auction startups; confirm or adjust θ (provisional 5%) with a recorded reason |

## 9. Private real-league validation (Gate B)

After Gates SL and KT, on the owner's leagues, privately. **Report:**
- tier distribution per acquisition kind
- V-INV-7 reconciliation
- V-SCO-R1/R2 per league
- 10 hand-checked trades, including cross-position, TEP and 1QB ones
- 3 startups (snake, linear, auction) with the full calculation shown
- the top-10 "bought cheapest" and "bought dearest" lists for an owner sanity check

**Acceptance:**
- reconciliation ≥ 99% of shares
- V-SCO-R1 passes or failing keys are attributed and the leagues flagged
- zero invariant failures
- the owner agrees with the hand-checked examples
