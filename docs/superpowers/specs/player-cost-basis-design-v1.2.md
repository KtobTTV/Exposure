# Player Cost Basis — Design v1.2

Date: 2026-11-18 · Status: **draft for owner review. Nothing is implemented.**
- **Settled by the owner (2026-11-18):** O1, O2 and O4–O19 (O7, O9–O13 and O15–O19 approved as the recommended defaults).
- **Deferred:** O3.
- **Remaining open:** none besides O3, which waits on KTC's reply. Next step: G0 approval to start synthetic work.
Supersedes: v1.1 (`player-cost-basis-design-v1.1.md`) and v1.0 (`2026-11-18-player-cost-basis-design.md`).
Companions:
- `player-cost-basis-audit-response-v1.2.md`
- `player-cost-basis-owner-decisions-v1.2.md`
- `player-cost-basis-validation-spec-v1.2.md`
- `player-cost-basis-roadmap-v1.2.md`
- `player-cost-basis-change-log-v1.2.md`

**Markers used throughout:**
- **[Verified]:** checked against a live source; the evidence is in the audit response, Appendix A.
- **[Assumption]:** not yet checked; each one has a validation item.
- **[Owner Ox]:** needs your decision (owner-decisions v1.2); the recommended default is shown.
- **[Claude]:** a methodology call made by Claude, open to challenge.

**Privacy note:** this document is public. It contains no league ids or names and no owner-specific aggregates. It contains no figures derived from KTC data; those stay in the git-ignored `.private/` notes until KTC's permission covers publishing them. Worked examples use illustrative numbers.

---

## 1. Intent

Treat each player like a stock position across a user's dynasty leagues. The profile answers one question: **did I acquire this player cheaply?** It shows:

- **Shares:** how many of the user's dynasty leagues roster him.
- **Current value:** his market value today, adjusted to each league.
- **Average cost:** what the user gave up to get him, priced at the market **when the acquisition happened**, in the same league-adjusted units.

**Users and use:** a small private group (the owner and friends). Each person connects their own Sleeper username and analyzes their own leagues. The use is free and non-commercial: no ads, subscriptions or revenue. No Sleeper passwords, tokens or session credentials are ever collected. Personal league data stays on each person's device.

## 2. Providers and authorization

| Role | Provider | Status |
|---|---|---|
| League data (leagues, rosters, transactions, drafts, scoring, stats) | **Sleeper** | **Plan of record.** Permission request sent by the owner; **no written reply yet.** |
| Market values (current and history, 1QB/SF, TE-premium variants, picks, startup snapshots) | **KeepTradeCut (KTC)** | **Plan of record.** Permission request sent by the owner on 2026-11-18; **no written reply yet.** |
| Contingency valuation | DynastyProcess open data | Documented contingency only. **Never activated without the owner's explicit approval.** |

**Working assumption (owner direction):** both permissions will be granted, and the target architecture is built around Sleeper and KTC.

**What we don't do until written permission arrives:**
- **No live collection:** no automated live retrieval from KTC, and no new automated live Sleeper collection for this feature.
- **No storing or distributing:** no storage or distribution of KTC data.
- **Outcomes:**
  - **Denial:** that provider's integration stops, and the issue goes back to the owner.
  - **Partial grant:** we build within the granted scope; any gap goes back to the owner.
  - **No substitution:** a different provider is never swapped in automatically.

### 2.1 Sleeper: what the terms say and what permission must cover

The Sleeper General Terms of Use (last updated 2026-11-17) prohibit two things without Sleeper's "express written consent" **[Verified]**:
- accessing, querying or extracting data "through any automated means, bot, script…";
- authorizing any application "not developed or expressly authorized by Sleeper" to retrieve data on a user's behalf.

The Sleeper API documentation says the API "is free to use for non-commercial purposes", needs no token, and recommends staying "under 1000 API calls per minute" **[Verified]**. The documentation lists users, leagues, rosters, matchups, transactions, traded picks, drafts, picks, players and trending players. It does **not** list the `stats`, `projections` or `schedule` endpoints **[Verified]**.

**The written permission must cover:**
- **S1:** browser-side, read-only use of the public API by each user, for their own leagues.
- **S2:** the endpoints used:
  - documented: user, leagues, league, rosters, users, matchups, transactions, traded_picks, drafts, draft, picks, players, state;
  - **undocumented:** `stats/nfl/regular/{season}/{week}`, `projections/...`, `schedule/...`.
- **S3:** request volume. A first history build is roughly 2,000 calls per user, spread out and well under the stated limit. Periodic revalidation comes on top.
- **S4:** device-side caching of the user's own data.
- **S5:** private, free use by a small group.
- **S6:** publishing a derived **stats extract** for the scoring model, if that is used (§7.1). The alternative is that each device fetches the stats itself.

**This also affects the existing Exposure app,** which already relies on the same API, including the undocumented projections and schedule endpoints.

**O1 (settled, an explicit owner risk decision):** the existing app keeps running for the **owner's personal use only** while Sleeper's reply is pending.
- No additional friends are given access during this period.
- No increase in automated API activity.
- This is **not** a claim that Sleeper has authorized the integration.
- It doesn't open Gate SL for this feature.

### 2.2 KTC: what permission must cover

KTC's Terms (§2.1–2.2) prohibit automated collection, reproduction, use on other websites, derivative works and redistribution, and grant only a personal-use license (§5) **[Verified]**.

**The written permission must cover:**

| Id | Permission | Needed for |
|---|---|---|
| K1 | Automated retrieval of **current** values: 1QB, SF, TE-premium variants, players and picks | Current value |
| K2 | Automated retrieval of **daily history** for every player and pick | Historical cost |
| K3 | Access to **full historical daily rankings**, including players and picks since removed | Startup pricing without survivorship bias (§6.4) |
| K4 | **Storing** the retrieved data | Snapshots |
| K5 | **Derived calculations**: costs, gains, league multipliers, calibration constants | The whole feature |
| K6 | **Distribution to a private friends group**, and in what form (public URL, access-controlled, or encrypted) | §4.4 |
| K7 | **Public** redistribution, only if the owner wants a public page | §4.4 |
| K8 | Display of KTC values and attribution wording | UI |
| K9 | Retrieval frequency and method (rate, user agent, endpoints, or a data feed KTC provides) | Job design |
| K10 | Future commercial or App Store use. **Not requested now;** called out so permission for private use isn't mistaken for it. | — |
| K11 | Revocation: what happens to stored and derived data if permission ends | Lifecycle |

**Permission for personal retrieval doesn't imply redistribution.** The storage and distribution design (§4.4) follows the scope actually granted.

---

## 3. Goals, non-goals, anti-goals

**Goals**
- Cost basis per share, priced at the market on the acquisition date, with explicit pricing tiers and observation dates.
- One league-adjusted accounting unit, used consistently for costs, allocations and current values.
- Snake, linear and auction startups, rookie drafts, trades, waivers and free-agent adds are all handled.
- Private by construction. Reproducible. Every number explainable.
- The valuation provider is separate from the cost-basis engine.

**Non-goals (v1.2)**
- Redraft and keeper leagues.
- A portfolio list across players.
- Judging trades from the partner's side.
- Converting FAAB into value units.
- Valuing positions KTC doesn't value (K, DEF, IDP).
- Commercial distribution.

**Anti-goals (failures even if the feature works)**
- A guess presented as a historical price, including today's rank curve applied to an old startup.
- **An unknown value treated as zero.** This doesn't cover an observed zero price (a $0 auction bid or $0 FAAB), which is a true price.
- A historical cost that changes without a recorded, visible reason.
- Any live collection or distribution beyond what was granted in writing.
- Personal league data in any public artifact.

---

## 4. Architecture

Seven layers, as directed by the owner.

```
 1 Sleeper integration      browser → api.sleeper.app (user's own data)       [device]
 2 Normalization            raw responses → seasons, rosters, drafts, txs     [device]
 3 Acquisition ledger       normalized events → holdings, acquisitions        [device]
 4 KTC valuation            authorized snapshots → price(asset, date)         [published per §4.4; read on device]
 5 Scoring & adjustment     stats + league settings → multipliers             [model public; league settings on device]
 6 Cost-basis engine        ledger + prices + multipliers → costs, returns    [device]
 7 Exposure interface       profile sheet, provenance                         [device]
```

**Boundaries:**
- **Layer 6** calls only the contracts of layers 3, 4 and 5. It never reads provider files or raw Sleeper responses.
- **Layer 4** knows nothing about leagues or trades.
- **Layer 3** knows nothing about values.
- **A provider change** touches only layer 4's adapter, and it is an explicit, versioned re-pricing (§8).

**Stack (unchanged):**
- **App:** vanilla HTML/CSS/JS in `dashboard_template.html`, built by `build.py`. The engine lives in the template or a sibling `.js` file served beside `index.html` (builder's call).
- **Data jobs:** standard-library Python, run by GitHub Actions only within granted scope.
- **Device storage:** IndexedDB.
- **No new frameworks or servers.**

### 4.1 Valuation provider contract (layer 4)

```
Provider {
  id: "ktc"                                   // contingency adapters would use other ids
  granularity: "daily"
  formats: ["sf","1qb"], variants: ["base","tep","tepp","teppp"]   // KTC naming [Assumption: tep=+0.5, tepp=+1.0, teppp=+1.5 per reception → V-KTC-3]
  snapshot(date) → {date, capturedAt|null, universeComplete: bool, assets:{assetKey:{sf, oneqb, tep?…}}}
  history(assetKey) → [[date, sf, oneqb, …]]
  assetKey(sleeperPlayerId | pick{year, round, slot|tier}) → assetKey | null
  status(assetKey, date) → "valued" | "unlisted" (known asset, no value) | "unknown" (unmatched)
}
price(assetKey, eventInstant) → PriceObservation {
  provider, snapshotDate, capturedAt|null, raw:{sf, oneqb, variants}, lagDays, tier, reason
}
```

- **Base unit:** the KTC **Superflex** value. Format and scoring adjustments come from layer 5 (§7).
- **Variants:** KTC's own 1QB and TE-premium variants are used **for calibration only**, not as the per-league value. This keeps one consistent model across leagues that combine settings KTC doesn't offer, such as 6-point pass TDs or first-down scoring. (O9, settled.)
- **No rescaling:** KTC history is used as published (no per-snapshot rescaling). V-KTC-4 checks for scale discontinuities; if one is found, it comes back to the owner.

### 4.2 KTC data the job retrieves (within granted scope)

- **Current values:** all players and picks, all formats and variants, once a day.
- **Histories:** one file per asset, `[[yymmdd, sf, oneqb, tep, tepp, teppp]]` (approach A, owner-approved).
- **Daily full snapshots:** for startup ranking (§6.4), all valued assets on each date, built from K3 data.
- **Pick assets:** year × round × tier (early/mid/late), plus exact slots where KTC lists them [Assumption → V-KTC-5].
- **Id map:** KTC id → Sleeper id, using the MFL id where both sides carry one [Assumption that KTC exposes `mflid` → V-KTC-6], otherwise normalized name + position + team, with a small overrides file.

### 4.3 Stats for the scoring model (layer 5)

- **Source:** Sleeper weekly stats for the two most recent completed regular seasons.
- **Where they're fetched:** either each device fetches them itself (~36 calls per model release, cached), or a job publishes a compact extract.
- **Default:** fetch on the device. That needs only S2. Publishing an extract would also need S6 (O10, settled: fetch on the device).

### 4.4 Storage and distribution of KTC data: **decision deferred (O3)**

**O3 is on hold** until KTC's written response. Nothing below is selected or implemented. There is no encryption, no key sharing, no new hosting, and no distribution of KTC data to friends.

The rest of the architecture doesn't depend on this choice: layer 4 reads immutable files through the provider contract, whatever form they're delivered in.

| Option (documented, not selected) | Requires |
|---|---|
| Public static files on GitHub Pages beside `index.html` | KTC's explicit permission for **public** redistribution (K7) |
| Encrypted static files on Pages (AES-GCM through WebCrypto), key shared privately with group members | KTC permission for friends-group distribution (K6) |
| Access-controlled hosting | K6, plus new infrastructure |
| Owner-only (values never leave the owner's device or machine) | Personal-retrieval permission only; friends can't use the feature |
| None | KTC denies; the integration stops and the question goes back to the owner |

Whatever the option, every file is immutable and named by content date, and the job keeps an audit log of what was retrieved and when.

### 4.5 What lives where

| Data | Location |
|---|---|
| Sleeper user id, league ids and names, rosters, transactions, drafts, scoring settings, raw Sleeper responses, the ledger, cost records, multipliers for the user's leagues | **Device only** (IndexedDB) |
| KTC snapshots and histories | Per §4.4 (deferred, O3) |
| Model releases (stats seasons, k values, base lineup), engine code | Public repo |
| Real-league fixtures, owner aggregates, KTC-derived research figures | `.private/` (git-ignored) |

---

## 5. Sleeper normalization and acquisition ledger (layers 2–3)

### 5.1 Inputs

Field names are **[Verified]** from real responses unless marked.
- **League chain:** `/league/{id}`, following `previous_league_id` until `"0"` or null. Each season's league object carries **that season's** `scoring_settings` and `roster_positions`.
- **Transactions:** `/league/{id}/transactions/{round}`, rounds 1–18.
  - Offseason transactions arrive in round/leg 1.
  - Types: `trade`, `waiver`, `free_agent`, `commissioner`. Status: `complete` / `failed`.
  - Fields: `transaction_id`, `created`, `status_updated`, `roster_ids`, `adds`, `drops`, `draft_picks[] {season, round, roster_id(original), owner_id(new), previous_owner_id}`, `waiver_budget[]`, `settings.waiver_bid`.
  - **Traded picks carry no slot.**
- **Drafts:**
  - `/league/{id}/drafts` and `/draft/{id}`: `type` (snake/linear/auction), `settings.budget`, `teams`, `rounds`, `start_time`, `last_picked`, `slot_to_roster_id` [Assumption → V-SLP-6].
  - `/draft/{id}/picks`: `pick_no`, `round`, `draft_slot`, `roster_id`, `picked_by`, `player_id`, `is_keeper`, and `metadata.amount` as a **string**.
  - **Picks carry no timestamp.**
- **Rosters:** `/league/{id}/rosters`, with `owner_id`, `co_owners` and `players` (past seasons: end-of-season state [Assumption → V-SLP-3]).

### 5.2 Raw cache and derived ledger

- **Raw responses are the source of truth on the device.** They're stored per (league, season, endpoint, round) with a fingerprint.
- **The ledger is a pure function of cached raw responses.** It is rebuilt locally (milliseconds to seconds) whenever any raw input changes, never patched in place.
- **Fingerprint** per transaction round: the sorted list of `(transaction_id, status, status_updated)`, hashed.

### 5.3 Events

```
AcqEvent  { id, chainId, rosterId, season, instant, instantQuality: "exact"|"interpolated"|"draft-start",
            kind: STARTUP_PICK | AUCTION_PICK | ROOKIE_PICK | DISPERSAL_PICK | TRADE_IN | WAIVER_ADD | FA_ADD
                  | COMMISSIONER_ADD | INHERITED | UNKNOWN_ORIGIN,
            asset, ref }
DispEvent { id, ..., kind: TRADE_OUT | DROP | COMMISSIONER_DROP }
TradeGroup{ txId, instant, sent:[asset], received:[asset], faabSent, faabReceived }
```

**Rules [Claude]:**
- **Filtering and ordering:**
  - Only `status == "complete"` counts.
  - Duplicates are removed by `transaction_id`; the record with the latest `status_updated` wins.
  - Order is `(instant, leg, transaction_id)`, a deterministic tie-break.
- **Commissioner moves:** a commissioner add is Unpriced ("Added by commissioner"). How a reversed trade appears is [Assumption → V-SLP-7]. Whatever form it takes, the ledger is rebuilt from raw data, so a reversal removes the acquisition and the change is logged (§8.3).
- **Orphan takeover:** players on the roster when the user's ownership begins are `INHERITED` (Unpriced, "Came with team"). Takeover detection is [Assumption → V-SLP-4], falling back to the first season in which `owner_id`/`co_owners` includes the user.
- **Imported leagues:** players with no acquisition event are `UNKNOWN_ORIGIN` (Unpriced).
- **Holding period:** a share's basis is the **latest acquisition after its last disposal**. Reacquisition replaces the basis.
- **Reconciliation:** ledger holdings must equal the current `/rosters` players. A mismatch triggers a targeted re-fetch of that league (§8.3), then shows "No acquisition record" if it persists.

### 5.4 Draft classification [Claude; overridable per league in Settings]

| Draft | Rule |
|---|---|
| Startup | The first draft in the league chain |
| Rookie | A later draft where ≥ 80% of picks have `years_exp == 0` at draft time |
| Dispersal / supplemental | A later draft with > 20% veterans; priced per player (§6.5) |

### 5.5 Event times

- **Transactions:** `created` (ms, UTC). The **market date** is the America/New_York calendar date of that instant [Assumption: KTC dates are US Eastern → V-KTC-2].
- **Drafts ≤ 7 days** (`last_picked − start_time`): every pick is dated at `start_time`, quality `draft-start`.
- **Slow drafts > 7 days:** pick instants are interpolated linearly by `pick_no` between `start_time` and `last_picked`, quality `interpolated` (O12, settled).

### 5.6 League settings by season (O5, settled)

- **Cost:** the league's settings **from the acquisition season**.
- **Current value:** the **current** settings.
- **Example:** a TE acquired before the league introduced TE premium is priced with the pre-TEP settings.

**Sources:**
- **Completed seasons:** each season's league object in the `previous_league_id` chain. It holds that season's settings as they stood **at the end** of the season [Assumption → V-SLP-9].
- **Current season:** the live league object. The device also records a `(settingsHash, firstSeen, lastSeen)` history each time it loads the league, so a change made during this season is detected from the day the device first sees it.

**Settings changed mid-season (effective date unknown):**
- **How it's detected:**
  - (a) the device's own settings history shows a change, with an effective date only bounded between two observations; or
  - (b) scoring reproduction (V-SCO-R1) passes for some weeks of a season and fails for others in a way consistent with a configuration change.
- **What happens:** acquisitions in that season that fall in the uncertain window are flagged `settings-uncertain`. **They're never silently priced under either configuration.** Tier treatment is in §6.1.

---

## 6. Pricing (layers 4 and 6)

### 6.1 Observations and tiers

**Observation rule.** Use the latest KTC observation dated **strictly before** the event's market date.
- **Same day:** a same-day observation is used only if its `capturedAt` is known and earlier than the event instant. KTC's capture time isn't known [Assumption → V-KTC-1], so in practice this means the previous day's value.
- **Never later:** an observation dated after the event is never used except in the Estimated tier, where it's labeled.

`lagDays` = market date − observation date. For an acquisition with several inputs, such as a trade, **the oldest input sets the lag.**

**Five quality dimensions,** each recorded and shown separately so different kinds of uncertainty never blur into one another:

| Dimension | Values | What it describes |
|---|---|---|
| **Valuation age** | `lagDays` 0–2 / 3–7 / 8–30 / > 30 / future observation / today's value | How old the market observation is |
| **Timing certainty** | `exact` / `draft-start` / `interpolated` | Whether the acquisition instant itself is known |
| **Universe completeness** (startups) | `verified` / `unverified` | Whether the historical ranking universe may miss players |
| **Consideration completeness** (trades, auctions) | `complete` / `understated` / `overstated` / `FAAB-excluded` | Whether every piece given or received has a value |
| **Settings certainty** (O5) | `known` / `settings-uncertain` | Whether the acquisition-season settings are known |

**Tier rules (O4, settled).** The tier is the most severe that any dimension triggers:

| Tier | Triggered by | Shown as | Counts in |
|---|---|---|---|
| **Market-observed** | Age 0–2 days, with every other dimension clean (`exact`/`draft-start`, `verified`, `complete`, `known`) | Cost · "KTC Mar 3 (1 day before)" | **Headline** |
| **Market-approximate** | Age 3–7 days; **or** timing `interpolated` (O12); **or** universe `unverified` (each labeled with its own reason) | "~" · cost · reason · observation date | **Headline** |
| **Stale historical estimate** | Age 8–30 days (an observation from before the acquisition, but stale) | "≈ stale" · cost · "KTC value from 19 days before" | **Secondary figure** |
| **Estimated** | Age > 30 days with a prior observation; **or** only a **future** observation exists; **or** priced at today's value (no history); **or** consideration `understated`/`overstated`/`FAAB-excluded`; **or** `settings-uncertain` | "≈" · cost · explicit reason | **Secondary figure** |
| **Unpriced** | No defensible evidence (§6.2–6.7) | A label only | Neither |

**Rules:**
- **No hindsight in the headline.** Only observations dated before the acquisition (strictly before the market date, or same-day with a known earlier `capturedAt`) can produce a headline row. A **future** observation can only produce an **Estimated** row, labeled "valued N days *after* the deal (no earlier value)".
- **The headline** = Market-observed + Market-approximate rows.
- **The secondary figure** = headline rows + Stale historical estimate + Estimated rows, labeled with its counts by tier.
- **Rows over 30 days old** are Estimated when an earlier observation exists. They're **Unpriced** when nothing defensible exists, such as an asset KTC never valued or a missing acquisition record.
- **Waiver and free-agent pickups** are their own category (FAAB dollars, owner decision) and appear in neither figure.
- **Every priced row shows its observation date and lag,** plus any non-clean dimension as its own label.

### 6.2 Asset value classes (no unknown is treated as zero)

| Class | Example | Value used |
|---|---|---|
| **Valued** | A KTC-listed player or pick with an observation | Its observation |
| **Observed-zero** | A $0 auction bid, $0 FAAB, an empty trade side | 0. This is a real observed price, not a missing value. |
| **Unlisted position** | K, DEF, IDP (KTC doesn't value these) | **Unknown, never 0** (O8, settled). Applies to trades, startups, auctions, rookie drafts and every other acquisition. A K/DEF/IDP acquired by any method is itself **Unpriced**. |
| **Missing history** | A listed asset with no observation on or before the date (e.g., added to KTC later) | No headline value. Estimated from its first later observation, labeled as a future observation, if any exists. Otherwise unknown. |
| **Removed/retired** | No current KTC entry | Its last historical observation, if the event falls within its history (needs K2/K3). Otherwise unknown. Current value: "No current value". |
| **Unmatched** | Id map failure | Unknown. Flagged in diagnostics. |

### 6.3 Trades: league-adjusted allocation (definitive)

**The accounting unit** is **league-adjusted value (LAV)**:

`LAV(a, t) = raw_sf(a, t) × M(L, pos(a), settings_season(t), modelVersion)`

where `settings_season(t)` is the league's settings in the **season of the trade** (O5, settled; §5.6).

**Formulas:**
- `C = Σ_{a∈sent} LAV(a, t)`
- `cost(r) = C × LAV(r, t) / Σ_{x∈received} LAV(x, t)`
- **Conservation in displayed units:** `Σ cost(r) = C`.

**Why LAV, not raw values plus a multiplier at display:**
- Raw allocation shows the WR in a TE-for-WR trade at 5,000 even though the user gave up 6,500 of league value.
- It breaks conservation in the units shown (see the audit response §C for worked numbers).

**Rules for incomplete trades.** An unknown piece's consideration is **never** silently redistributed and then labeled market-priced.
1. **Unknown on the sent side** (e.g., the user sent a K): the cost is understated, so every valued received asset is **Estimated** (consideration `understated`: "1 piece sent without value"). If the entire sent side is unknown, every received asset is Unpriced.
2. **Unknown on the received side:** the valued received assets would absorb that piece's share, so they're **Estimated** (consideration `overstated`: "1 piece received without value"). The unknown received asset is Unpriced.
3. **FAAB moved either way:** Estimated ("FAAB not counted") (O7, settled).
4. **Zero consideration** (C = 0 because only FAAB or nothing was sent): Unpriced.
5. **Three-team trades:** only the assets this roster sent and received.
6. **Picks:** priced with information known on the trade date:
   - the exact slot, if the draft order was set before t [Assumption → V-SLP-6] and KTC lists the slot;
   - otherwise KTC's **Mid** tier for that round and year.
   - Missing pick history: Estimated.
   - Pick multiplier: the RB/WR mean [Claude].
7. **Reacquisition:** replaces the basis (no blending).

### 6.4 Snake and linear startups

On the startup market date (draft start, or the interpolated pick date):
- **Universe:** every KTC **player** valued on that date. Picks are excluded. That year's rookies are included only if the draft drafted any.
- **Ranking:** by LAV, under the startup season's settings and the active model; ties broken by raw SF, then KTC id.
- **Cost:** pick N costs the N′th-ranked LAV, where N′ = N − (the number of picks before N that took unlisted-position players: K, DEF, IDP). Those picks consumed draft slots but aren't in KTC's universe, so they're skipped rather than given a value. The benchmark asset at rank N′ is recorded.
- **A pick that took a K, DEF or IDP player** is itself Unpriced (O8).
- **Tiers:**
  - The universe snapshot needs K3 (full historical rankings). Without verified completeness, picks are **Market-approximate**, universe `unverified` ("ranking may miss players KTC has since removed"). This is labeled separately from valuation age.
  - N beyond the universe: Unpriced.
  - No snapshot before the startup at all: Unpriced. **Today's curve is never used** (owner rule).

### 6.5 Rookie, dispersal and supplemental drafts

- **Cost:** the drafted player's own LAV at the draft market date (owner rule for rookies; Claude's call for dispersal drafts).
- **Missing history:** if KTC has no observation before that date, use the first observation after, as **Estimated** ("valued N days after the draft; no earlier value").
- **Drafted player is a K, DEF or IDP:** Unpriced (O8).

### 6.6 Auction startups

Let V = the auction's picks that are **valued, not keepers, and have a numeric amount**.

`cost(i) = a_i / Σ_{j∈V} a_j × Σ_{j∈V} LAV(j, t)`, for i ∈ V.

- **Conservation:** `Σ_{i∈V} cost(i) = Σ_{j∈V} LAV(j, t)`.
- **`a_i`** is `parseInt(metadata.amount)`. The field is confirmed present as a string in real auctions **[Verified]**.
- **Budgets** cancel out; only shares of dollars spent matter.
- **Unspent budget** is excluded automatically.
- **A $0 bid** gives cost 0. That's an **observed zero**, so it's allowed (it doesn't violate the anti-goal). Its per-share return shows "free" instead of a percentage.
- **Keepers** are excluded and keep their earlier basis.
- **Missing or non-numeric amount:** that pick is Unpriced and excluded from V.
- **Unlisted positions** (K/DEF/IDP) are **Unpriced** themselves (O8) and excluded from V, both their dollars and their unknown value.

**Why excluding them doesn't redistribute their consideration.** Rewrite the formula as `cost(i) = a_i × ρ_V`, where `ρ_V = Σ_{j∈V} LAV(j) / Σ_{j∈V} a_j` is the auction's value per dollar, measured on the valued picks.
- A valued pick's cost depends only on **its own observed dollars** and ρ_V.
- An unvalued pick's dollars aren't pushed onto anyone else.
- **The remaining assumption:** dollars buy value at one rate across the auction, so ρ_V stands in for the whole auction's rate.
- **When that becomes questionable:** if a large share of the money went to positions with unknown value (e.g., an IDP auction), ρ_V rests on a smaller part of the market.

**Unvalued-spending threshold, reviewed:**
- **What v1.2 originally had:** a 2% rule. It was a heuristic with no evidence behind it.
- **Replacement:**
  - **Always display** the share of dollars excluded ("3.1% of auction dollars went to positions without values").
  - **When the excluded share exceeds `θ`,** mark every valued pick in that auction **Market-approximate**, with consideration `partial-market` (a label distinct from valuation age).
  - **Provisional θ = 5%** [Claude]. A normal K/DEF spend in a 10–12-team auction is roughly 20–48 picks at $1–2, about 1–3% of the budget [Assumption]. 5% leaves room for that and still flags IDP-heavy auctions.
- **Validation:** θ is checked against the real auctions once Gate SL opens (V-AUC-1), and adjusted with a recorded reason if the measured K/DEF spend says otherwise.
- **This never makes a valued pick Estimated.** Its own consideration (its dollars) is fully observed. Only the rate's coverage is reduced.

### 6.7 Waivers and free agents

- **Cost:** `settings.waiver_bid` FAAB dollars, or "Free agent" (owner decision). These form a separate category, outside every average.

---

## 7. Scoring and adjustment engine (layer 5)

### 7.1 Scoring

- **Formula:** player-week points = `Σ_k stat[k] × setting[k]` over the league's scoring keys, using Sleeper weekly stats (the same keys as `scoring_settings`).
- **Key presence:** every non-zero offensive key used across the owner's dynasty leagues was **present** in the 2025 weekly stats **[Verified, presence only]**. 2024 presence is **not yet checked**.
- **Numeric accuracy and reproduction of Sleeper's points:** **not yet tested.**
- **The scoring engine is not validated** until the tests in the validation spec, §4, pass.

### 7.2 Model definition (all assumptions explicit) [Claude]

- **Base league:**
  - **Lineup:** 12 teams. QB, RB, RB, WR, WR, WR, TE, FLEX, FLEX, SUPER_FLEX.
  - **Scoring:** pass yd 0.04, pass TD 4, INT −2, rush/rec yd 0.1, rush/rec TD 6, reception 1, fumble lost −2, 2-pt 2.
- **Seasons:** the two most recently completed regular seasons (weeks 1–18), each computed separately and then averaged with equal weight.
- **Players:** QB/RB/WR/TE with at least 6 games played in that season, counting weeks with a stat record. Points per game = season points ÷ games played.
- **Replacement level:** an optimal assignment of players to the `teams × starting slots` that maximizes total starter points per game, respecting eligibility:
  - **Slot eligibility:** QB, RB, WR, TE; FLEX = {RB, WR, TE}; WRRB_FLEX = {WR, RB}; REC_FLEX = {WR, TE}; SUPER_FLEX = {QB, RB, WR, TE}.
  - **Solver:** min-cost flow over position → slot-type edges.
  - **Ties:** broken by player id.
  - **Replacement for a position:** the best player at that position left unassigned.
  - **IDP and K slots** are ignored; leagues with them are flagged (§7.4).
- **Strength:** `S_pos` = mean of (ppg − replacement) over the assigned starters at that position, averaged across the two seasons.
- **Raw relative multiplier:** `r_pos = (S_pos^L / S_pos^base) / mean_{RB,WR}(S^L / S^base)`.
- **Decomposition:**
  - `r^fmt`: league lineup, base scoring.
  - `r^scr`: base lineup, league scoring.
  - Interaction `r^int = r / (r^fmt · r^scr)`.
- **Calibration:** `m_pos = (r^fmt)^{k_fmt} · (r^scr)^{k_scr} · (r^int)^{(k_fmt + k_scr)/2}`.
- **Normalization:** `M_pos = m_pos · c`, where c makes the league's total starter value equal to the base total.
- **Clamp:** [0.4, 1.8]. A clamp makes the league "approximate".
- **Picks:** the mean of M_RB and M_WR.

### 7.3 Calibration (with KTC permission K5)

**Anchors from KTC's own variants, compared as relative ratios against the RB/WR mean:**
- **Format:** the QB relative ratio for 1QB vs SF. That's **one** independent anchor; the TE and RB ratios in 1QB are uninformative because the model predicts ~1.
- **Scoring:** TE relative for `tep`, `tepp` and `teppp`. Three anchors from a single mechanism. They test the functional form, but they aren't independent dimensions.
- **Interaction:** 1QB combined with TEP, if KTC's 1QB values carry TEP variants [Assumption → V-KTC-3]. Used **only to validate** the interaction term, never to fit it.

**Fit:**
- `k_d = Σ ln r · ln m / Σ (ln r)^2` over that dimension's anchors, through the origin, in log space.
- **Robustness:** because format has one anchor at a single date, the fit is repeated on **one anchor date per season** (each season's market against that season's stats model). This gives up to 6 out-of-sample checks across 2021–2026.
- **Acceptance:** in-sample error ≤ 5%, out-of-sample ≤ 8%, and the across-season standard deviation of k ≤ 0.1. Otherwise that dimension is "uncalibrated", with a prior of k = 0.5, labeled "uncalibrated" (O11, settled).
- **Uncovered effects:** lineup-structure effects that no anchor covers, such as two-TE lineups or extra flex slots, use k_fmt and are labeled "uncalibrated structure".
- **Research note:** pre-permission research suggests a single k fits the TEP and 1QB anchors closely once compared as relative ratios. The figures stay private until K5/K7 cover publishing them.

### 7.4 Unsupported settings

A league's multipliers are marked **approximate**, with the reasons listed, when any of these holds:
- **Unsupported key:** a non-zero offensive scoring key is absent from the model's stats window, or failed validation.
- **Unusual lineup:** the lineup contains IDP or K slots, or slot types outside the list in §7.2.
- **Clamp:** a multiplier was clamped.

Never silent.

### 7.5 Model releases

- **Release file:** an immutable `model/mult-vN.json` containing the stats seasons, base league, solver version, k values with their fit reports, clamp bounds and provider id.
- **Cadence:** at most one release per season, with a changelog.
- **Active version:** the device uses the newest one.

---

## 8. Returns, reproducibility and provenance (layer 6)

### 8.1 Returns

**Settled (O6):**
- **Per share:** `r_i = V_i / C_i − 1`, with `V_i = raw_now_i × M(L_i, pos_i, settings_now, modelVersion)`. A share with `C_i = 0` (an observed free acquisition, e.g., a $0 auction bid) shows **"Free"** instead of a percentage.
- **Aggregate:** `R = (Σ Current Value / Σ Acquisition Cost) − 1`, computed over **exactly the same eligible rows** for numerator and denominator:
  - **Headline:** Market-observed + Market-approximate rows.
  - **Secondary figure:** those plus Stale historical estimate + Estimated rows.
- **What it means:** `R` equals (average value ÷ average cost) − 1 for the rows shown, so it reconciles with the two averages displayed. It is **cost-weighted portfolio performance**, `R = Σ (C_i/ΣC)·r_i`, **not** the arithmetic mean of the individual returns. The help text says so, and the individual returns are one tap away.
- **Zero-cost rows** (observed free) are eligible. They add their current value to ΣV and 0 to ΣC.
- **If ΣC = 0** for a set of rows (every eligible share was free), the aggregate percentage shows **"n/a"**, never infinity or an arbitrary number. The averages are still shown.
- **No current value:** a share whose player has no current KTC value (e.g., removed) shows "No current value". **It is excluded from both ΣV and ΣC,** never counted as 0, and the row count says so.
- **Waiver and free-agent pickups** stay outside both figures.
- **Invariance:**
  - `r_i` doesn't change under a model-version change **only** for a single-asset, same-position acquisition whose acquisition-season and current settings give the same multiplier.
  - Cross-position or multi-asset trades, startup picks, and leagues whose settings changed **do** move with M. That's deliberate: what the user gave up is measured in that league's terms.
  - R also changes when M changes, because league weights shift.
  - The audit response, §D, has worked numbers.

### 8.2 What is frozen and what is computed

**Frozen per acquisition** (device ledger, never edited in place):
- event id and kind
- Sleeper ids
- instant and its quality
- every input asset
- each one's `PriceObservation`: provider, snapshot date, capturedAt, raw values and lag
- the startup universe snapshot date and its hash, plus the benchmark rank
- auction amounts
- `engineVersion`

**Computed at display time, deterministically:** M (model version × settings), LAV, allocation, tier, cost, returns.

Every cost therefore reproduces exactly from the frozen inputs, the model version and the settings.

### 8.3 Change control: costs never change silently

A displayed cost can change for only four reasons. Each change is logged on the device and visible ("What changed"):
1. **A new model release.** Every figure shows its model version. On a release, the profile shows "Values recalculated with scale model vN (was vN−1)". The device keeps the previous version's figures for comparison until dismissed.
2. **Sleeper history changed:** revalidation found a different transaction set, such as a commissioner reversal, a correction or a late-arriving record. The affected league's ledger is rebuilt, and the log lists the acquisition records that were added, removed or changed.
3. **An engine bug-fix release** (`engineVersion` bump) with a changelog.
4. **An owner-approved provider change.** Explicit and versioned. Old records are kept.

**Cache revalidation [Claude]:**
- **Current season:** re-fetched on every refresh.
- **Completed seasons:** **not** immutable. They're revalidated by fingerprint on a rolling schedule, a few leagues per session so each league is checked about weekly, and immediately when reconciliation fails.
- **Failed fetch** (network error or 5xx): that round is marked `missing`, the league is "history incomplete", affected shares are flagged, and the fetch is retried next session. A missing round is never treated as empty.

### 8.4 Provenance

Tapping any figure shows:
- **acquisition kind and date** (with "estimated date" when interpolated)
- **rule applied** and **inputs** (assets with raw values and observation dates)
- **multipliers** used and **model version**
- **tier and reason**
- **settings season** used for the cost

---

## 9. Exposure interface (layer 7)

```
Puka Nacua · WR LAR                                              [Close]
7 shares · now 8,111 avg · 56,780 total
Avg cost 3,103 → now 8,033   ▲ +159% total value vs total cost (3 shares)
  ≈ incl. 1 stale + 1 estimated: avg cost 4,206 → now 7,990  ▲ +90% (5 shares)
  Not priced: 1 waiver ($27 FAAB) · 1 came with team
KTC values · scale model v1 · how these numbers work ⓘ

By league   ×adj  how acquired · KTC value as of                    cost    now
 League A   1.00  Trade Mar 4 2025 · KTC Mar 3 (1d before)           3,900  7,850
 League B   0.98  ~ Startup Jul 2023 · $58 of $300 · KTC Jul 6 (1d)  5,100  7,690
                    ~ ranking universe unverified
 League C   1.09  Rookie May 2023 · 4.02 · KTC Apr 30 (1d)              310  8,560
 League D   1.00  ≈ stale · Trade Aug 2024 · KTC Jul 14 (19d before) 5,350  8,000
 League E   1.00  ≈ Trade 2019 · priced at today's value (no history) 6,370  7,850
 League F   1.00  Waiver · $27 FAAB                                     —    8,060
 League G   1.00  Came with team                                        —    8,770
```

The example's numbers reconcile exactly:
- **Headline (rows A–C):** ΣC = 3,900 + 5,100 + 310 = 9,310 (average 3,103). ΣV = 7,850 + 7,690 + 8,560 = 24,100 (average 8,033). R = 24,100 / 9,310 − 1 = **+159%**.
- **Secondary (rows A–E):** ΣC = 21,030 (average 4,206). ΣV = 39,950 (average 7,990). R = **+90%**.
- **All 7 shares, current value:** 56,780 total, 8,111 average.

v1.1's sketch showed "4,410 / +82%". Those figures didn't reconcile with its own rows and are corrected here.

- **Reconcilable:**
  - Each percentage is `ΣV/ΣC − 1` over **the same rows** as the averages beside it, labeled with its row count.
  - Average × count = the sum of the rows, rounded only at display.
  - Tapping a percentage shows the per-row percentages ("Free" for zero-cost rows).
  - If ΣC = 0, the percentage shows "n/a".
- **Tier markers:**
  - "~" means Market-approximate, with its specific reason on its own line.
  - "≈ stale" means a stale historical estimate.
  - "≈" means Estimated.
  - The observation date and lag are always shown. Timing, universe, consideration and settings uncertainties each get their own label.
- **Approximate multipliers** show "~×1.21".
- **Signs:** ▲/▼ and a +/− sign, never color alone.
- **First load:** progress indicator ("Building trade history: 12 of 30 leagues").

---

## 10. Performance and storage

- **First build:** about leagues × seasons × 18 transaction calls plus drafts and picks, roughly 2,000 calls for a heavy user. Concurrency ≤ 8 using the existing `pool()` with backoff, far under the documented 1,000/min.
- **Revalidation** is spread across sessions.
- **IndexedDB** holds raw responses, the ledger, cost records and the change log. All of it is rebuildable, so losing it only costs a re-fetch.
- **KTC files:** the device fetches only histories for assets in its ledger, the snapshots for its startup dates, and the current values.

## 11. Owner-approved decisions carried forward

1. Cost = the market value of what was given up, on the acquisition date.
2. Pre-history startups are never priced from today's curve.
3. Rookie pick cost = the drafted player's value at the draft.
4. Waivers and free agents = FAAB, shown separately.
5. All dynasty leagues count, including best ball. Redraft is a later follow-up.
6. Per-league multipliers (1QB QB below 1; TE premium above 1; scoring modeled, not hand-weighted).
7. Snake, linear and auction startups are all supported.
8. Approach A: per-asset histories fetched on demand, with computation on the device.
9. **KTC is the primary valuation provider and Sleeper the league-data provider (v1.2 owner direction).** Both permissions were requested; neither has been received. Denial stops that integration and returns the question to the owner. DynastyProcess is never substituted automatically.
10. Private, free, friends-only use.
11. **O1:** the existing app keeps running for the owner's personal use only; no additional sharing while Sleeper's reply is pending.
12. **O4:** observation-age tiers 0–2 / 3–7 (headline), 8–30 (secondary), over 30 (Estimated in the secondary figure, or Unpriced).
13. **O5:** cost uses the acquisition-season settings; value uses current settings; a mid-season change with an unknown date is flagged.
14. **O6:** R = ΣV/ΣC − 1 over identical rows; "Free" for zero-cost shares; "n/a" when ΣC = 0.
15. **O8:** K/DEF/IDP are unknown, never zero, in every acquisition method.
16. **O14:** the unpushed history is replaced by one clean v1.2 commit; nothing is pushed without separate approval.
17. **O3:** **deferred** until KTC replies.
18. **O7, O9–O13, O15–O19:** the recommended defaults were approved on 2026-11-18. The full list is in the owner-decisions register. In brief:
    - **O7:** FAAB trades are Estimated.
    - **O9:** one model for all leagues.
    - **O10:** stats are fetched on the device.
    - **O11:** k = 0.5 prior when a calibration fails.
    - **O12:** slow-draft picks get interpolated dates and are Market-approximate.
    - **O13:** the IDP league is included, with IDP players Unpriced.
    - **O15:** a rookie from a traded-for pick costs his draft-day value.
    - **O16:** "Came with team" players are Unpriced.
    - **O17:** pre-history trades are Estimated at today's value.
    - **O18:** costs are recalculated with a notice after a model release.
    - **O19:** Estimated rows over 30 days old go in the secondary figure.

## 12. Left to the builder

- File layouts and compression.
- The IndexedDB schema.
- The min-cost-flow implementation (must pass the V-REP tests).
- Retry and backoff numbers.
- Revalidation scheduling details.
- Visual design within the existing themes (WCAG AA).
- Where the engine code lives.
