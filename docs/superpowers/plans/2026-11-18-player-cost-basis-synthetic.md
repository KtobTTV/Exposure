# Player Cost Basis — Synthetic Implementation (Track T1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and test every provider-independent part of the Player Cost Basis feature using only synthetic data: contracts, ledger, pricing, cost engine, scoring and adjustment model, a KTC adapter skeleton, and a stand-alone profile prototype.

**Architecture:**
- **Modules:** plain-JavaScript ES modules in a new `costbasis/` folder, one module per responsibility, matching the design's layers 2–7.
- **Isolation:** the cost engine depends only on injected contracts: a provider object and a multiplier function. Synthetic fixtures and a fake provider stand in for Sleeper and KTC.
- **Kept out of the live app:** nothing is linked from `dashboard_template.html`, `index.html` or `build.py`.

**Tech Stack:** vanilla JS (ES2022 modules, `.mjs`), Node's built-in `node:test` and `node:assert/strict` (Node 24 is installed; no npm packages), `Intl.DateTimeFormat` for time zones, and plain HTML/CSS for the prototype.

**Spec:** `docs/superpowers/specs/player-cost-basis-design-v1.2.md`. Also read `player-cost-basis-validation-spec-v1.2.md` (test ids are cited below as V-…, T…, R…, D-…) and `player-cost-basis-owner-decisions-v1.2.md`.

## Global Constraints

- **Branch:** work only on the local branch `cost-basis-synthetic` (in a worktree, created via superpowers:using-git-worktrees from `main`). **Never push.** Never merge into `main` without the owner's explicit approval.
- **No network:** no live Sleeper or KTC requests anywhere, in code or tests. Engine modules never call `fetch` directly; network access only enters through an injected `fetchJson` (Task 13), and tests supply in-memory fakes.
- **Files that stay untouched:** `dashboard_template.html`, `index.html`, `build.py`, `README.md`, `PRODUCT.md`. Nothing in `costbasis/` is referenced from them.
- **Dependencies:** none. No `package.json` and no npm installs. Run tests with `node --test costbasis/test/`.
- **Synthetic data only:** fixtures use invented ids (e.g., `"L1"`, `"U1"`, `"p_wr1"`). No real league ids, names or usernames, and no KTC values copied from KTC.
- **Constants copied verbatim from the spec (export them from `costbasis/contracts.mjs`):**
  - `TZ = "America/New_York"`
  - `LAG_OBSERVED_MAX = 2`, `LAG_APPROX_MAX = 7`, `LAG_STALE_MAX = 30` (days)
  - `DRAFT_SPAN_EXACT_MAX_DAYS = 7`
  - `ROOKIE_DRAFT_SHARE = 0.8` (a later draft is a rookie draft when ≥ 80% of picks have `years_exp == 0`)
  - `AUCTION_UNVALUED_THETA = 0.05`
  - `MIN_GAMES = 6`, `TEAMS_BASE = 12`, `K_PRIOR = 0.5`, `CLAMP = [0.4, 1.8]`
  - `UNLISTED_POSITIONS = ["K","DEF","DL","LB","DB","DE","DT","CB","S","IDP"]`
  - `BASE_LINEUP = ["QB","RB","RB","WR","WR","WR","TE","FLEX","FLEX","SUPER_FLEX"]`
  - `BASE_SCORING = {pass_yd:0.04, pass_td:4, pass_int:-2, rush_yd:0.1, rush_td:6, rec:1, rec_yd:0.1, rec_td:6, fum_lost:-2, pass_2pt:2, rush_2pt:2, rec_2pt:2}`
  - `SLOT_ELIGIBILITY = {QB:["QB"], RB:["RB"], WR:["WR"], TE:["TE"], FLEX:["RB","WR","TE"], WRRB_FLEX:["WR","RB"], REC_FLEX:["WR","TE"], SUPER_FLEX:["QB","RB","WR","TE"]}`
  - `ENGINE_VERSION = "1"`
- **Tiers** (string constants): `"market-observed"`, `"market-approximate"`, `"stale"`, `"estimated"`, `"unpriced"`. **Headline** = observed + approximate. **Secondary** = headline + stale + estimated.
- **Sleeper shapes** (verified; fixtures must match):
  - transaction keys `adds, consenter_ids, created, creator, draft_picks, drops, leg, metadata, roster_ids, settings, status, status_updated, transaction_id, type, waiver_budget`;
  - traded-pick keys `league_id, owner_id, previous_owner_id, roster_id, round, season`;
  - draft-pick keys `draft_id, draft_slot, is_keeper, metadata, pick_no, picked_by, player_id, reactions, roster_id, round`, with `metadata.amount` a **string** and no timestamp.
- **Rounding:** only at display. Engine numbers are full-precision floats.

## Review Focus

1. **Sleeper value types:** `metadata.amount` is a string, roster ids are numbers, player ids are strings, and `waiver_bid` may be missing. Mixed types must still match (a `"5"` roster id never misses roster `5`). Test owned by Task 4 (`ledger handles numeric/string ids`) and Task 7 (`auction parses string amounts`).
2. **Trades near midnight Eastern and across daylight-saving changes:** a trade at 03:30 UTC belongs to the previous Eastern date, and DST weeks must not shift it. Test owned by Task 1 (`marketDate DST and midnight boundaries`).
3. **Same-timestamp events** (an add and a drop with identical `created`, or a trade and a waiver in the same millisecond): ordering must be deterministic, by `(instant, leg, transaction_id)`. Test owned by Task 2 (`orderEvents is total and deterministic`).
4. **Co-owned rosters:** a user who appears only in `co_owners` still holds that roster's players. Test owned by Task 4 (`co-owner counts as owner`).
5. **Division by zero:** all received pieces unknown (Σ LAV received = 0), an auction where every valued pick cost $0, ΣC = 0 in an aggregate. These must yield Unpriced, cost 0 or `"n/a"`, never NaN or Infinity. Tests owned by Task 6 (`all received unknown`), Task 7 (`auction with zero valued dollars`) and Task 8 (`R is null when sumC is 0`).

---

## File Structure

```
costbasis/
  contracts.mjs       constants, tier helpers, JSDoc typedefs (Task 1)
  time.mjs            marketDate, lagDays (Task 1)
  fakeProvider.mjs    in-memory Provider for tests and the prototype (Task 1)
  rawcache.mjs        fingerprints, dedupe, ordering, revalidation plan, MemoryStore (Task 2)
  drafts.mjs          draft classification, pick instants (Task 3); startup/auction/rookie pricing (Task 7)
  ledger.mjs          Sleeper raw chain → events, trades, holdings, reconciliation (Task 4)
  pricing.mjs         observation selection, quality → tier (Task 5)
  trades.mjs          LAV allocation and incomplete-trade rules (Task 6)
  returns.mjs         share returns, aggregates, change-log diff (Task 8)
  engine.mjs          priceLeague, buildPlayerProfile, settings certainty (Task 9)
  scoring.mjs         points, settings hash, unsupported keys, reproduction and lift (Task 10)
  replacement.mjs     optimal lineup assignment, brute force (Task 11)
  multipliers.mjs     strengths, relative multipliers, decomposition, calibration, model release (Task 12)
  ktcAdapter.mjs      Provider over our published KTC file format, injected fetchJson (Task 13)
  profile.mjs         renderProfile(profile) → HTML string (Task 14)
  prototype.html      stand-alone page rendering the synthetic scenario (Task 14)
  fixtures/scenario.mjs  synthetic leagues + fake provider data used by Task 9 and Task 14
  test/*.test.mjs     one test file per module
```

---

### Task 1: Contracts, time utilities and fake provider (T1a)

**Files:**
- Create: `costbasis/contracts.mjs`, `costbasis/time.mjs`, `costbasis/fakeProvider.mjs`
- Test: `costbasis/test/time.test.mjs`, `costbasis/test/fakeProvider.test.mjs`

**Interfaces:**
- Produces:
  - **`contracts.mjs`:** every constant in Global Constraints; `TIERS`; `inHeadline(tier) -> boolean`; `inSecondary(tier) -> boolean`; `isUnlistedPosition(pos) -> boolean`; and JSDoc typedefs:
    - `Asset = {kind:"player", id:string, pos:string} | {kind:"pick", season:string, round:number, origRosterId:number}`
    - `Obs = {date:"YYYY-MM-DD", capturedAt:number|null, sf:number, oneqb?:number, tep?:number, tepp?:number, teppp?:number}`
    - `Provider` (below)
  - **`time.mjs`:**
    - `marketDate(instantMs:number) -> "YYYY-MM-DD"`, the Eastern calendar date via `Intl.DateTimeFormat("en-CA", {timeZone: TZ})`;
    - `lagDays(obsDate:string, marketDateStr:string) -> integer`, whole calendar days.
  - **`fakeProvider.mjs`:** `createFakeProvider({assets, snapshots, picks}) -> Provider`, where:
    - `assets[key] = {pos, sleeperId?, history:Obs[], current:{sf,…}|null}`
    - `snapshots[date] = {universeComplete:boolean, assets:[{key, pos, sf, rookie:boolean}]}`
    - `picks[`${season}|${round}|${tier}`] = key`
  - **Provider contract** (both fake and KTC):
    - `id: string`
    - `assetKey(asset) -> string|null`: players are looked up by `sleeperId`; picks by `pickKey`.
    - `status(asset) -> "valued"|"unlisted"|"unknown"`: `"unlisted"` iff `isUnlistedPosition(asset.pos)`; `"unknown"` if no key.
    - `history(key) -> Promise<Obs[]>` (ascending by date)
    - `current(key) -> Promise<{sf:number}|null>`
    - `snapshotDates() -> Promise<string[]>` (ascending)
    - `snapshot(date) -> Promise<{date, universeComplete, assets:[{key,pos,sf,rookie}]}|null>`
    - `pickKey({season, round, tier}) -> string|null`

- [ ] **Step 1: Write the failing tests**

`time.test.mjs`:
- `marketDate DST and midnight boundaries`:
  - `marketDate(Date.UTC(2025,2,4,3,30)) === "2025-03-03"` (EST, UTC−5)
  - `marketDate(Date.UTC(2025,6,4,3,30)) === "2025-07-03"` (EDT, UTC−4)
  - `marketDate(Date.UTC(2025,6,4,4,30)) === "2025-07-04"`
  - `marketDate(Date.UTC(2025,10,2,5,30)) === "2025-11-02"` (the DST-end day)
- `lagDays`: `lagDays("2025-03-01","2025-03-03") === 2`; `lagDays("2025-02-27","2025-03-01") === 2` (across the month end); `lagDays("2025-03-04","2025-03-03") === -1`.

`fakeProvider.test.mjs`:
- `status classes`: a K is `"unlisted"`; a WR with no asset entry is `"unknown"`; a WR present is `"valued"`.
- `history is sorted ascending` even when the input is unsorted.
- `pickKey returns null for unknown tier`.
- `inHeadline/inSecondary membership`: observed and approximate are in both; stale and estimated only in secondary; unpriced in neither.

- [ ] **Step 2: Run them to see them fail**

Run: `node --test costbasis/test/`. Expected: FAIL (modules not found).

- [ ] **Step 3: Implement `contracts.mjs`, `time.mjs` and `fakeProvider.mjs` with the signatures above**

- [ ] **Step 4: Run the tests**

Run: `node --test costbasis/test/`. Expected: all pass.

- [ ] **Step 5: Commit**

```bash
git add costbasis/contracts.mjs costbasis/time.mjs costbasis/fakeProvider.mjs costbasis/test/
git commit -m "costbasis: contracts, Eastern market dates, fake provider"
```

---

### Task 2: Raw cache utilities (T1b, design §5.2, §8.3)

**Files:**
- Create: `costbasis/rawcache.mjs`
- Test: `costbasis/test/rawcache.test.mjs`

**Interfaces:**
- Produces:
  - **`fnv1a(str:string) -> string`:** 32-bit FNV-1a, 8-digit lowercase hex. Reused by Tasks 7 and 10.
  - **`fingerprintRound(txs:Tx[]|"missing") -> string`:** `fnv1a` over the sorted lines `${transaction_id}|${status}|${status_updated}` joined by `\n`. `"missing"` returns the literal `"missing"`.
  - **`dedupeTransactions(txs) -> Tx[]`:** one entry per `transaction_id`, keeping the greatest `status_updated`.
  - **`orderEvents(events) -> events`:** a stable sort by `(instant, leg ?? 0, transaction_id ?? "", seq)`, where `seq` is an index assigned at creation.
  - **`planRevalidation(index:{[leagueId]:{lastChecked:number}}, nowMs, {perSession=3, maxAgeDays=7}) -> string[]`:** leagues whose `lastChecked` is older than `maxAgeDays`, oldest first, at most `perSession`, ties broken by leagueId.
  - **`class MemoryStore { async get(key); async set(key, value); async keys(prefix) }`:** the storage interface. The IndexedDB implementation comes in a later track (T5).

- [ ] **Step 1: Write the failing tests**
  - `fingerprint is order-independent`: the same txs shuffled give an equal fingerprint.
  - `fingerprint changes on status_updated change`.
  - `missing is not empty`: `fingerprintRound("missing") !== fingerprintRound([])`.
  - `dedupe keeps newest status`: two records with `transaction_id "t1"`, `status_updated` 5 and 9, the second with `status "failed"`, give one record with status `"failed"`.
  - `orderEvents is total and deterministic`: three events with equal `instant`, legs 2/1/1 and transaction ids "b"/"a"/"a" (seq 0/1/2) order as `[a(seq1), a(seq2), b]`, and the same result comes out on reversed input.
  - `planRevalidation`: with 5 leagues, 2 fresh and 3 stale, it returns only the 3 stale ones, oldest first, capped at `perSession`.

- [ ] **Step 2: Run them to see them fail.** Run `node --test costbasis/test/rawcache.test.mjs`. Expected: FAIL.
- [ ] **Step 3: Implement `rawcache.mjs`**
- [ ] **Step 4: Run them to see them pass.** Expected: PASS.
- [ ] **Step 5: Commit** (`costbasis: raw cache fingerprints, dedupe, ordering, revalidation plan`)

---

### Task 3: Draft classification and pick instants (design §5.4, §5.5)

**Files:**
- Create: `costbasis/drafts.mjs`
- Test: `costbasis/test/drafts.test.mjs`

**Interfaces:**
- Consumes: constants from Task 1.
- Produces:
  - **`classifyDraft({isFirstInChain:boolean, picks:[{metadata:{years_exp:string|number}}]}, override?) -> "startup"|"rookie"|"dispersal"`:**
    - an override wins;
    - the first draft in the chain is `"startup"`;
    - a later draft is `"rookie"` when the share of picks with `Number(years_exp) === 0` is ≥ `ROOKIE_DRAFT_SHARE`;
    - otherwise `"dispersal"`.
  - **`pickInstant(draft:{start_time:number, last_picked:number}, pickNo:number, totalPicks:number) -> {instant:number, timing:"draft-start"|"interpolated"}`:**
    - span ≤ 7 days: `start_time` with `"draft-start"`;
    - otherwise linear: `start_time + (pickNo-1)/(totalPicks-1) * (last_picked-start_time)`, with `"interpolated"`;
    - `totalPicks === 1`: `start_time`.

- [ ] **Step 1: Write the failing tests**
  - `first draft is startup` even when 100% of the picks are rookies.
  - `later draft 80% rookies is rookie`; `79% is dispersal`.
  - `override wins`.
  - `3-hour draft uses start`: timing `"draft-start"` for pick 200.
  - `30-day draft interpolates` (D-S7): `totalPicks 301`, pick 151 gives the instant at exactly the midpoint, timing `"interpolated"`.
  - `exactly 7 days is draft-start`.
- [ ] **Step 2: Run them to see them fail.** Expected: FAIL.
- [ ] **Step 3: Implement `classifyDraft` and `pickInstant`**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: draft classification and pick dating`)

---

### Task 4: Sleeper ledger normalization (T1b, design §5.1–5.3)

**Files:**
- Create: `costbasis/ledger.mjs`
- Test: `costbasis/test/ledger.test.mjs` (builds its fixtures with small helper functions in the test file)

**Interfaces:**
- Consumes: `dedupeTransactions`, `orderEvents` (Task 2); `classifyDraft`, `pickInstant` (Task 3).
- Produces:
  - **`normalizeChain(chain, userId) -> Ledger`.**
    - `chain = {leagueId, seasons:[{season:string, league:{scoring_settings, roster_positions}, rosters:[{roster_id, owner_id, co_owners?, players}], transactions:{[round:number]: Tx[]|"missing"}, drafts:[{draft, picks}]}]}`, oldest season first.
    - `Ledger = {leagueId, rosterId:number, events:Event[], trades:Map<txId, TradeGroup>, holdings:Map<playerId, Event>, incomplete:boolean, missingRounds:string[], takeoverInstant:number|null, drafts:Map<draftId,{kind, draft, picks}>}`.
    - `Event = {id:string, kind, instant, timing, season, asset:Asset, ref:{txId?|draftId?, pickNo?}, faab?:number}`, with the kinds from design §5.3.
    - `TradeGroup = {txId, instant, season, sent:Asset[], received:Asset[], faabSent:number, faabReceived:number}`.
  - **`reconcile(ledger, currentPlayers:string[]) -> {ok:boolean, missing:string[], extra:string[]}`.**

**Rules:**
- **The user's roster** in a season is the one where `String(owner_id) === userId` or `co_owners` includes userId. `rosterId` is taken from the newest season [Assumption V-SLP-2: stable across seasons].
- **Only `status === "complete"` transactions count.**
- **Per type:**
  - `trade`:
    - **sent:** `drops` players whose value is `== rosterId`, plus `draft_picks` with `previous_owner_id == rosterId`;
    - **received:** `adds` players `== rosterId`, plus `draft_picks` with `owner_id == rosterId`;
    - **FAAB:** from `waiver_budget` entries `{sender, receiver, amount}`;
    - **events:** one `TRADE_IN` per received player and one `TRADE_OUT` per sent player.
  - `waiver`: `WAIVER_ADD` with `faab = Number(settings?.waiver_bid ?? 0)`, and `DROP`.
  - `free_agent`: `FA_ADD` (faab 0) and `DROP`.
  - `commissioner`: `COMMISSIONER_ADD` and `COMMISSIONER_DROP`.
- **Draft picks** with `roster_id == rosterId` give `STARTUP_PICK`, `AUCTION_PICK` (a startup whose `draft.type === "auction"`), `ROOKIE_PICK` or `DISPERSAL_PICK`, timed by `pickInstant`.
- **Holdings:** walk the ordered events. An acquisition sets the basis; a disposal clears it.
- **Takeover:** if the user owns the roster in season s but not in an earlier season present in the chain, `takeoverInstant` = the earliest event instant in season s. Holdings whose basis is earlier than `takeoverInstant`, and current players with no basis, become `INHERITED`. Without a takeover, current players with no basis become `UNKNOWN_ORIGIN`.
- **Missing rounds:** any `"missing"` round sets `incomplete = true` and appends `"${season}:${round}"`.
- **Ids:** all player ids are compared as strings and roster ids as numbers.

- [ ] **Step 1: Write the failing tests** (validation-spec ids in brackets)
  - `trade in and out` [T1 shape]: sent `p_te1`, received `p_wr1` gives a `TradeGroup` with sent `[p_te1]`, received `[p_wr1]`, and `holdings.get("p_wr1").kind === "TRADE_IN"`.
  - `three-team uses only own legs` [T14]: adds and drops for rosters 1, 2 and 3 produce a group with only roster 1's assets.
  - `draft picks in trades` [T5]: `draft_picks` entries with `previous_owner_id 1` go to sent and those with `owner_id 1` go to received, as `{kind:"pick", season, round, origRosterId: roster_id}`.
  - `FAAB amounts`: `waiver_budget [{sender:1, receiver:2, amount:20}]` gives `faabSent 20`.
  - `failed waiver ignored` [T18].
  - `duplicate tx once` [T17].
  - `commissioner add` [T19]: kind `COMMISSIONER_ADD`.
  - `reacquire replaces basis` [T15, T16]: trade in, drop, waiver $5 gives a holding of kind `WAIVER_ADD` with faab 5.
  - `co-owner counts as owner`.
  - `ledger handles numeric/string ids`: `adds {"p1": "1"}` with `rosterId 1` still matches.
  - `orphan takeover` [D-O1]: owner U2 in 2023 and U1 in 2024; a player acquired in 2023 by the roster gives `INHERITED`.
  - `unknown origin`: a current player with no events and no takeover gives `UNKNOWN_ORIGIN`.
  - `missing round flags incomplete` [C-2]: `transactions {3:"missing"}` gives `incomplete true`, `missingRounds ["2025:3"]`.
  - `auction startup pick kind`: the first draft has `type "auction"`, giving `AUCTION_PICK`.
  - `reconcile` [V-INV-7]: reports `missing` and `extra` lists correctly.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement `normalizeChain` and `reconcile`**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: Sleeper ledger normalization and reconciliation`)

---

### Task 5: Observation selection and tiers (design §6.1, O4)

**Files:**
- Create: `costbasis/pricing.mjs`
- Test: `costbasis/test/pricing.test.mjs`

**Interfaces:**
- Consumes: `marketDate`, `lagDays` (Task 1); the constants.
- Produces:
  - **`selectObservation(history:Obs[], instantMs) -> {obs:Obs, lagDays:number, future:boolean}|null`:**
    - the latest observation with `date < marketDate(instant)`, or `date === marketDate` with `capturedAt != null && capturedAt < instant`;
    - otherwise the earliest later observation with `future:true` and `lagDays` negative;
    - `null` if the history is empty.
  - **`ageClass(sel|null, {pricedToday?:boolean}) -> "0-2"|"3-7"|"8-30"|">30"|"future"|"today"|null`**
  - **`classifyTier(q:Quality) -> tier`.**
    - `Quality = {unpriced?:string, age, timing:"exact"|"draft-start"|"interpolated", universe:"verified"|"unverified"|null, consideration:"complete"|"understated"|"overstated"|"faab-excluded"|"partial-market", settings:"known"|"settings-uncertain"}`.
    - **Rules:** `unpriced` set → `"unpriced"`. Then the most severe of:
      - `"estimated"` if `age ∈ {">30","future","today"}`, or consideration ∈ {understated, overstated, faab-excluded}, or settings-uncertain;
      - `"stale"` if age is `"8-30"`;
      - `"market-approximate"` if age is `"3-7"`, or timing is interpolated, or universe is unverified, or consideration is partial-market;
      - else `"market-observed"`.
  - **`worstAge(ages[]) -> age`:** the oldest input sets the lag (V-6b). Order: `0-2 < 3-7 < 8-30 < >30 < future < today`.

- [ ] **Step 1: Write the failing tests**
  - V-1 to V-6: lag 1 → `"0-2"`.
  - V-2: a same-day observation with `capturedAt null` is skipped and the previous day is used (lag 1).
  - V-3: a same-day observation with `capturedAt` before the instant gives lag 0.
  - Boundaries: lag 2 → `"0-2"`, 3 → `"3-7"`, 7 → `"3-7"`, 8 → `"8-30"`, 30 → `"8-30"`, 31 → `">30"`.
  - V-6: only a later observation exists → `future:true`, tier `"estimated"`.
  - V-6b: `worstAge(["0-2","8-30"]) === "8-30"`.
  - V-6c/d: lag 1 with timing interpolated → approximate; lag 1 with universe unverified → approximate.
  - T21: settings-uncertain with lag 1 → `"estimated"`.
  - D-A5: partial-market with lag 1 → `"market-approximate"` (never estimated).
  - `unpriced wins over everything`.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: observation selection and O4 tiers`)

---

### Task 6: Trade allocation in league-adjusted value (design §6.3)

**Files:**
- Create: `costbasis/trades.mjs`
- Test: `costbasis/test/trades.test.mjs`

**Interfaces:**
- Produces: **`allocateTrade({sent:[{key, lav:number|null}], received:[{key, lav:number|null}], faabSent:number, faabReceived:number}) -> {C:number|null, perReceived: Map<key, {cost:number|null, consideration, reason:string|null}>}`.**
  - `lav === null` means unknown (unlisted, missing or unmatched); the caller decides that.
  - **Normal case:** `C = Σ sent lav`; valued received assets get `C × lav / Σ valued received lav`.
  - **Unknown pieces:**
    - unknown received → that asset has cost null with reason `"no value"`, and the valued received are `"overstated"`;
    - any unknown sent → `"understated"`;
    - both → `"understated"` (reason lists both).
  - **All sent unknown, or no sent assets** (FAAB only) → every received is cost null (`"zero consideration"` or `"sent pieces without value"`).
  - **FAAB:** any `faabSent > 0 || faabReceived > 0` → `"faab-excluded"`, unless a more severe class applies (understated/overstated take precedence; the reason mentions FAAB).
  - **No valued received** (Σ = 0) → every received is cost null.

- [ ] **Step 1: Write the failing tests** (illustrative multipliers: TEP league M_TE 1.30, M_RB 0.98, M_WR 1.00, M_QB 0.98)
  - T1: sent TE 5000×1.30 → received WR 5000 gives cost **6500**, `"complete"`.
  - T2: sent TE 3000×1.30 + WR 2000 → received QB 6000×0.98 gives cost **5900**.
  - T3: sent WR 6000 → TE 3000×1.30 and RB 3000×0.98 gives **3421.0526…** and **2578.9473…** (to 1e-6); the sum equals 6000 (V-INV-1).
  - T4: 1QB league, QB 8000×0.74 → RB gives **5920**.
  - T7/T23: sent A plus an unknown piece → received `"understated"`.
  - T8: received X plus an unknown → X `"overstated"` with cost = full C; the unknown has cost null.
  - T11: FAAB → `"faab-excluded"`.
  - T13: sent nothing but FAAB → X cost null.
  - T24: sent only an unknown → cost null.
  - `all received unknown` → every cost null, no NaN.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: LAV trade allocation with incomplete-trade rules`)

---

### Task 7: Startup, auction and rookie pricing (design §6.4–6.6)

**Files:**
- Modify: `costbasis/drafts.mjs` (add exports)
- Test: `costbasis/test/draftPricing.test.mjs`

**Interfaces:**
- Produces:
  - **`startupCost({universe:[{key, lav, raw, rookie}], pickNo, unlistedBefore, includeRookies}) -> {cost, benchmarkKey, rankUsed} | {unpriced:"beyond-universe"}`:**
    - filter out rookies unless `includeRookies`;
    - sort by `lav` desc, then `raw` desc, then `key` asc;
    - `rankUsed = pickNo - unlistedBefore`; cost = the LAV at that rank (1-based).
  - **`universeHash(universe) -> string`:** `fnv1a` (Task 2) over the sorted `key|raw` lines.
  - **`auctionCosts(picks:[{pickNo, amount:string|number|null, lav:number|null, isKeeper:boolean, listed:boolean}]) -> {costs:Map<pickNo,{cost:number|null, consideration, reason}>, excludedShare:number, rho:number|null}`:**
    - `a = parseInt(amount, 10)`;
    - V = listed, non-keeper, numeric, `lav != null`;
    - `rho = ΣLAV_V / Σa_V`, or `null` if `Σa_V === 0`;
    - `excludedShare` = dollars spent on non-listed picks ÷ all numeric dollars;
    - consideration `"partial-market"` if `excludedShare > AUCTION_UNVALUED_THETA`, else `"complete"`;
    - picks outside V get cost null with a reason (`"no value"`, `"keeper"`, `"no amount"`);
    - when `rho === null`, every V pick costs 0 with consideration `"complete"`, because 0 dollars spent means an observed free price.

- [ ] **Step 1: Write the failing tests**
  - D-S1: universe [9000, 8000, 7000], pick 2 → cost 8000 and the benchmark key.
  - D-S3: a rookie with LAV 8500 is excluded when `includeRookies` is false.
  - D-S5: pick 4 of 3 → unpriced `"beyond-universe"`.
  - D-S9: pick 170 with `unlistedBefore 2` → `rankUsed 168`.
  - `ties broken by raw then key`.
  - V-INV-11: costs are non-increasing over picks 1..P, and their sum equals the sum of the top P LAVs.
  - D-A1 (`auction parses string amounts`): amounts `"88","28","60"` with LAVs 8800, 2800, 6000 give costs equal to amount × 100; Σ cost = Σ LAV (V-INV-12).
  - D-A2: amounts doubled gives identical costs.
  - D-A3: `"0"` gives cost 0.
  - D-A4: a K at `"1"` and a DEF at `"2"` out of 300 total dollars gives `excludedShare 0.01`, valued picks `"complete"`, and K/DEF cost null.
  - D-A5: excluded 6% → `"partial-market"`. D-A5b: 4.9% → `"complete"`.
  - D-A6: a keeper is excluded.
  - D-A7: `"abc"` gives cost null with `"no amount"`.
  - D-A9: removing an unvalued pick leaves every valued cost unchanged.
  - `auction with zero valued dollars` → costs 0, no NaN.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: startup rank, auction and universe hash pricing`)

---

### Task 8: Returns, aggregates and the change log (design §8.1, §8.3, O6)

**Files:**
- Create: `costbasis/returns.mjs`
- Test: `costbasis/test/returns.test.mjs`

**Interfaces:**
- Consumes: `inHeadline`, `inSecondary` (Task 1).
- Produces:
  - **`ShareRecord`** (typedef here; built by Task 9): `{leagueId, playerId, kind, tier, cost:number|null, now:number|null, category:"market"|"waiver"|"unpriced", faab?:number, quality, reasons:string[], obsDate?:string, lagDays?:number, multiplierNow?:number, provenance}`.
  - **`shareReturn(rec) -> number|"free"|null`:** `"free"` when cost is 0; `null` when cost or now is null.
  - **`aggregate(records, which:"headline"|"secondary") -> {n, sumC, sumV, avgCost:number|null, avgNow:number|null, R:number|null}`:**
    - eligible rows: `category === "market"`, the tier is in the set, `cost != null`, `now != null`;
    - R = `sumV/sumC − 1`, or `null` when `sumC === 0`.
  - **`diffRecords(prev:ShareRecord[], next:ShareRecord[], cause:"model-release"|"sleeper-history"|"engine-version"|"provider-change") -> [{leagueId, playerId, field, before, after, cause}]`:** matched by `provenance.eventId`; added and removed records reported with field `"record"`.

- [ ] **Step 1: Write the failing tests**
  - R-1: costs 100/6000/5000 and values 2000/5000/5500 give **R ≈ 0.1261** (12,500/11,100 − 1), not the mean +631%.
  - R-2: a $0 row and a C 4000/V 5000 row give `shareReturn` `"free"` and **R = 1.0**.
  - R-3 (`R is null when sumC is 0`).
  - R-4: a row with `now null` is excluded from both sums and `n` drops.
  - R-5: a waiver row is excluded.
  - R-6: headline vs secondary row sets (a stale row only in the secondary figure).
  - V-INV-6: `avgCost × n === sumC` within 1e-9.
  - `diffRecords reports cost change with cause`.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: share returns, aggregates, change-log diff`)

---

### Task 9: Cost engine orchestration and end-to-end synthetic scenario (T1c, design §6, §8)

**Files:**
- Create: `costbasis/engine.mjs`, `costbasis/fixtures/scenario.mjs`
- Test: `costbasis/test/engine.test.mjs`

**Interfaces:**
- Consumes: Tasks 1–8.
- Produces:
  - **`settingsCertainty(history:[{hash, firstSeen, lastSeen}], instant) -> "known"|"settings-uncertain"`:** uncertain iff two consecutive entries have different hashes and `prev.lastSeen < instant < next.firstSeen`.
  - **`priceLeague({ledger, provider, M, settingsBySeason:{[season]:settings}, currentSettings, settingsHistory, seasonsUncertainAfter?:{[season]:instant}, modelVersion, nowMs}) -> Promise<ShareRecord[]>`:** one record per holding.
    - **`M(settings, pos)`** returns `{m:number, approximate:boolean}`. Picks use `pos "PICK"`.
    - **LAV** of an asset at an instant: `selectObservation(await provider.history(key), instant).obs.sf × M(settingsBySeason[eventSeason], pos).m`.
    - **Picks in trades** use `provider.pickKey({season, round, tier:"mid"})` (exact slots wait on V-SLP-6).
    - **Startup:** the snapshot used is the latest from `snapshotDates()` dated before `marketDate(instant)`. None → Unpriced `"no snapshot before startup"`.
    - **`unlistedBefore` and `includeRookies`** come from the draft's picks (`metadata.position`, `years_exp`).
    - **Current value:** `(await provider.current(key))?.sf × M(currentSettings,pos).m`, otherwise `null` ("No current value").
    - **Waivers and free agents:** `category "waiver"`. INHERITED, UNKNOWN_ORIGIN and COMMISSIONER_ADD: `category "unpriced"`, with labels "Came with team", "No acquisition record", "Added by commissioner".
    - **Unlisted held player:** Unpriced (O8).
    - **Pre-history trade** (no observation at all, before or after): Estimated, priced at today's value, age `"today"`, reason `"priced at today's value (no history)"` (O17).
    - **Provenance:** `{eventId, kind, instant, timing, settingsSeason, settingsHash, modelVersion, engineVersion: ENGINE_VERSION, inputs:[{key, status, obs, lagDays}], universeHash?, benchmarkKey?, auction?:{excludedShare, rho}}`.
  - **`buildPlayerProfile(records:ShareRecord[]) -> {shares, totalNow, avgNowAll, headline:aggregate, secondary:aggregate, rows, waivers, unpriced}`.**
  - **`scenario.mjs`** exports `{chains, userId, providerData, settings, M}` for 3 synthetic leagues:
    - L1 (TE premium): a TE→WR trade, giving cost 6500;
    - L2: a 12-team $300 auction startup, including a K at $1;
    - L3: a snake startup with a 30-day span, plus one waiver add.

- [ ] **Step 1: Write the failing tests**
  - `L1 trade costs 6500 and is market-observed` (observation the day before).
  - `stale trade` (observation 19 days before) → tier `"stale"`, `lagDays 19`.
  - `settings season used for cost` (T20): a TE sent in 2024 with no TEP, league TEP in 2026 → cost 5000; current value uses the TEP multiplier.
  - `settings-uncertain` (T21) → `"estimated"`.
  - `unlisted K held` → `"unpriced"`.
  - `pre-history trade` → `"estimated"`, reason includes `"today's value"`.
  - `auction excluded share disclosed` in provenance.
  - `slow-draft startup` → `"market-approximate"`, `timing "interpolated"`.
  - `universe unverified` → approximate.
  - V-INV-3 (`deterministic`): two runs give identical results (`assert.deepEqual`).
  - V-INV-4 (`immutability`): add a later observation and change `current` → cost, obsDate and tier stay the same; `now` changes.
  - V-INV-13: 1-for-1 same-position, with two M tables differing only by a uniform factor → share return unchanged.
  - V-INV-2: every headline record's inputs have `obs.date < marketDate(instant)`.
  - V-INV-8: no headline record has an input with status ≠ `"valued"`.
  - V-INV-10: the engine imports nothing from `ktcAdapter.mjs` (read the source and assert no import of it).
  - `profile aggregates`: `buildPlayerProfile` over the scenario reconciles (V-INV-6).
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement `engine.mjs` and `scenario.mjs`**
- [ ] **Step 4: Run them to see them pass,** then run the full suite (`node --test costbasis/test/`). Expected: all pass.
- [ ] **Step 5: Commit** (`costbasis: league pricing engine, player profile model, synthetic scenario`)

---

### Task 10: Scoring (T1d, design §7.1, validation §4)

**Files:**
- Create: `costbasis/scoring.mjs`
- Test: `costbasis/test/scoring.test.mjs`

**Interfaces:**
- Produces:
  - **`playerWeekPoints(stats:{[key]:number}, scoring:{[key]:number}) -> number`:** `Σ stats[k] × scoring[k]` over the keys in `scoring` (missing stats count as 0).
  - **`settingsHash(league) -> string`:** FNV-1a over a canonical JSON of the sorted `scoring_settings` entries plus `roster_positions`.
  - **`OFFENSIVE_EXCLUDE_PREFIXES = ["idp_","def_","pts_allow","yds_allow","fgm","fgmiss","fga","xp","st_","blk_kick","pr_","kr_","fum_rec","sack","int","ff","safe","tkl","qb_hit"]`**
  - **`unsupportedKeys(scoring, statKeysSeen:Set<string>) -> string[]`:** non-zero offensive keys never seen in the stats, sorted.
  - **`reproduce(rows:[{playerId, week, stats, sleeperPoints}], scoring) -> {n, matched, matchRate, mismatches:[{playerId, week, ours, theirs, diff}], keyLift:[{key, lift, mismatchRateWith, mismatchRateWithout}]}`:**
    - a match is `|ours − theirs| ≤ 0.01`;
    - lift = mismatch rate among rows where `stats[key] ≠ 0` ÷ the rate where it is 0 (`Infinity` when the latter is 0 and the former > 0);
    - sorted by lift desc, then key.
  - **`midSeasonBreak(weekly:[{week, matchRate}]) -> number|null`** (design §5.6(b), T22): the first week w such that every earlier week has `matchRate ≥ 0.995` and every week from w on has `matchRate < 0.995`; `null` otherwise. The caller turns a returned week into `seasonsUncertainAfter` for Task 9.

- [ ] **Step 1: Write the failing tests**
  - T22: rates ≥ 0.995 for weeks 1–6 and 0.6 for weeks 7–17 → `7`; alternating rates → `null`; all passing → `null`.
  - `base PPR points`: 80 rec yd, 6 rec, 1 rec TD → 8 + 6 + 6 = **20**.
  - `TE premium bonus key`: `{bonus_rec_te: 6}` × `{bonus_rec_te: 0.5}` → 3.
  - V-SCO-N2: a float setting `rec_yd 0.10000000149011612` × 100 yd → within 0.01 of 10.
  - `settingsHash stable under key order`; `changes when a value changes`.
  - V-SCO-C6: `unsupportedKeys` lists `"made_up_bonus"` and ignores `idp_tkl`.
  - V-SCO-R2: synthetic rows where Sleeper's points include a hidden 1-point `rush_fd` bonus that our scoring lacks → `keyLift[0].key === "rush_fd"`.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: scoring dot product, settings hash, reproduction and key lift`)

---

### Task 11: Optimal lineup assignment and replacement level (design §7.2)

**Files:**
- Create: `costbasis/replacement.mjs`
- Test: `costbasis/test/replacement.test.mjs`

**Interfaces:**
- Consumes: `SLOT_ELIGIBILITY` (Task 1).
- Produces:
  - **`assignStarters(players:[{id, pos, ppg}], slots:string[], teams:number) -> {assigned:[{id,pos,slot}], total:number, replacement:{QB,RB,WR,TE}}`:**
    - maximizes the total ppg of `teams × slots` starters under the eligibility rules;
    - `replacement[pos]` = ppg of the best unassigned player at that position, or 0 if none;
    - slots not in `SLOT_ELIGIBILITY` (K, DEF, IDP…) are ignored and reported via `ignoredSlots:string[]`.
  - **`bruteForceAssign(players, slots, teams) -> {total}`:** test-only exhaustive search for ≤ 12 players.

**Algorithm (min-cost flow):**
- **Nodes:** source → each player (capacity 1, cost 0) → each slot type the player is eligible for (capacity 1, cost `−ppg`) → sink (capacity `count(slotType) × teams`, cost 0).
- **Solver:** successive shortest augmenting paths with Bellman-Ford (negative costs). Stop when no path has negative total cost or no path exists.
- **Determinism:** players are pre-sorted by `(−ppg, id)` and slot types by name, and edges are iterated in that order.

- [ ] **Step 1: Write the failing tests**
  - V-REP-1: 12 hand-built pools mixing FLEX, SUPER_FLEX, WRRB_FLEX and REC_FLEX (generated by a seeded LCG in the test, seed 42) give `assignStarters(...).total === bruteForceAssign(...).total` (to 1e-9).
  - `greedy counterexample`: slots `[REC_FLEX, WRRB_FLEX]`, players WR 10, TE 9, RB 1 → optimal total **19** (greedy filling REC_FLEX with the WR first gets 10 + 1 = 11).
  - V-REP-3: the same inputs twice give `deepEqual` results.
  - `replacement is best unassigned`: QB pool [30, 25, 20], 1 team, slots [QB] → `replacement.QB === 25`.
  - `ignores K slot`: `ignoredSlots` includes `"K"`.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: optimal starter assignment and replacement levels`)

---

### Task 12: League multipliers, calibration and model release (design §7.2–7.5)

**Files:**
- Create: `costbasis/multipliers.mjs`
- Test: `costbasis/test/multipliers.test.mjs`

**Interfaces:**
- Consumes: `playerWeekPoints` (Task 10); `assignStarters` (Task 11); the constants.
- Produces:
  - **`seasonPpg(weekly:{[week]:{[playerId]:stats}}, positions:{[playerId]:pos}, scoring) -> [{id,pos,ppg}]`:**
    - games played = weeks with a stats record for the player; only players with ≥ `MIN_GAMES` are kept;
    - only QB/RB/WR/TE.
  - **`strengths(ppg, lineup:string[], teams) -> {QB,RB,WR,TE, counts:{QB,RB,WR,TE}}`:** the mean of (ppg − replacement) over assigned starters per position; 0 when none are assigned.
  - **`relative(strL, strB) -> {QB,RB,WR,TE}`:** `(L/B)_pos / mean((L/B)_RB, (L/B)_WR)`.
  - **`leagueMultipliers({seasons:[{weekly, positions}], league:{scoring, lineup, teams}, model:{kFmt, kScr}}) -> {M:{QB,RB,WR,TE,PICK}, approximate:boolean, reasons:string[], decomposition:{r, rFmt, rScr, rInt}}`:**
    - **Per season:** compute strengths for base (BASE_SCORING, BASE_LINEUP, TEAMS_BASE), full (league scoring, league lineup, league teams), fmt (base scoring, league lineup, league teams) and scr (league scoring, base lineup, TEAMS_BASE). Average each position's strength across seasons with equal weight.
    - **Calibration:** `m_pos = rFmt^kFmt · rScr^kScr · rInt^((kFmt+kScr)/2)`.
    - **Normalization** (formalizing design §7.2): with base strengths `S^b` and the league's starter counts `n^L`, `c = Σ n^L_pos·S^b_pos / Σ n^L_pos·S^b_pos·m_pos`, then `M_pos = m_pos·c`. Uniformly scaled scoring therefore gives M = 1.
    - **Clamp** to `CLAMP`; any clamp adds the reason `"clamped"` and sets approximate.
    - **Picks:** `PICK = (M.RB + M.WR)/2`.
    - **Ignored slots** (Task 11) add the reason `"unsupported lineup slots"` and set approximate.
    - **Two TE starters or extra flex slots** add the reason `"uncalibrated structure"`.
  - **`fitK(anchors:[{r, market}]) -> {k, residuals:number[], loo:number[]}`:**
    - `k = Σ ln r·ln market / Σ (ln r)²`;
    - residual = `r^k / market − 1`;
    - loo refits without each anchor in turn.
  - **`calibrationVerdict(fitsBySeason:[{k, residuals, loo}]) -> {ok:boolean, k:number}`:** ok iff max |residual| ≤ 0.05, max |loo| ≤ 0.08 and the stdev of k across seasons ≤ 0.1. Then k = the mean; otherwise `{ok:false, k:K_PRIOR}`.
  - **`makeModelRelease({version, seasons, kFmt, kScr, fitReports}) -> object`:** includes `base:{lineup, scoring, teams}`, `clamp`, `solver:"mincostflow-1"`, `provider:"ktc"`. Deep-frozen.
  - **`multiplierFn(release, seasonsData) -> (settings, pos) => {m, approximate}`:** memoized by `settingsHash`; this is what Task 9's `M` expects.

- [ ] **Step 1: Write the failing tests** (synthetic pools built by a seeded generator in the test)
  - V-SCO-C1 (`base league gives 1`): base settings → every M within 1e-9 of 1.
  - `uniform scoring scale gives 1`: all base scoring values × 2 → every M ≈ 1.
  - V-SCO-C2: 1QB lineup → `M.QB < 1` for `kFmt` in {0.3, 0.444, 1.0, 1.6}.
  - V-SCO-C3: `bonus_rec_te` 0 → 0.5 → 1.0 → 1.5 gives a non-decreasing `M.TE`.
  - V-SCO-C4: 1QB plus TEP → `r ≈ rFmt·rScr·rInt` holds exactly by construction (assert the identity to 1e-12).
  - V-SCO-C5: two TE slots → reasons include `"uncalibrated structure"`.
  - V-SCO-C7: a K slot → approximate with `"unsupported lineup slots"`.
  - `clamp`: an extreme synthetic setting → M within [0.4, 1.8] and `"clamped"`.
  - `fitK recovers k`: anchors generated as `market = r^0.45` exactly → k = 0.45 (1e-12) and zero residuals.
  - V-CAL-1: the verdict falls back to `K_PRIOR` when the seasonal k stdev is 0.2.
  - `release is frozen`: assigning to `release.kFmt` throws in strict mode.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: league multipliers, calibration fit, model release`)

---

### Task 13: KTC adapter skeleton over synthetic files (T1e, design §4.1–4.2)

**Files:**
- Create: `costbasis/ktcAdapter.mjs`
- Test: `costbasis/test/ktcAdapter.test.mjs`

**Interfaces:**
- Consumes: the Provider contract (Task 1).
- Produces: **`createKtcProvider({fetchJson:(path:string)=>Promise<any>, base:string}) -> Provider`** (same contract as the fake), reading **our own publishing format**, which the future job (track T3) will write:
  - **`${base}index.json`:** `{provider:"ktc", generatedAt:number, assets:{[ktcId]:{kind:"player"|"pick", pos?, sleeperId?, pick?:{year, round, tier}}}, current:{[ktcId]:{sf, oneqb?, tep?, tepp?, teppp?}}}`
  - **`${base}h/${ktcId}.json`:** `[[yymmdd:string, sf, oneqb|null, tep|null, tepp|null, teppp|null], …]`. `yymmdd` "250303" becomes `"2025-03-03"`; `capturedAt` is null.
  - **`${base}snap/index.json`:** a list of dates. **`${base}snap/${yymmdd}.json`:** `{universeComplete:boolean, assets:[[ktcId, sf]]}`. `pos` and `rookie` are joined from the index.
- **No delivery-form logic:** no encryption and no hosting choice (O3 deferred). `fetchJson` is the only I/O.
- **Caching:** each path is fetched at most once per provider instance.

- [ ] **Step 1: Write the failing tests** (in-memory `fetchJson` over a JS object; it counts calls)
  - `maps sleeper id to ktc key`.
  - `history parsed and ascending`.
  - `unlisted K` even when present in the index → `status "unlisted"`.
  - `unmatched player is unknown`.
  - `pickKey by tier`.
  - `snapshot joins pos`.
  - `fetches each path once` (two `history` calls → 1 fetch).
  - `contract parity`: run Task 9's L1 scenario with a KTC provider built from files equivalent to the fake data → identical ShareRecords (provider independence, V-INV-10).
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run them to see them pass**
- [ ] **Step 5: Commit** (`costbasis: KTC adapter skeleton over synthetic files`)

---

### Task 14: Profile renderer and stand-alone prototype (T1f, design §9)

**Files:**
- Create: `costbasis/profile.mjs`, `costbasis/prototype.html`
- Test: `costbasis/test/profile.test.mjs`

**Interfaces:**
- Consumes: `buildPlayerProfile` output (Task 9); `shareReturn` (Task 8).
- Produces: **`renderProfile(profile, {playerName, pos, team}) -> string`:** HTML; every text value is escaped. Display rounding: integers with thousands separators; percentages are whole numbers with a sign and ▲/▼.
  - **Headline line:** `Avg cost {avgCost} → now {avgNow}   {▲|▼} {±R%} total value vs total cost ({n} shares)`; `n/a` when R is null.
  - **Secondary line:** shown only when it differs from the headline: `≈ incl. {k} stale + {j} estimated: avg cost … → now … {±R%} ({n} shares)`.
  - **Rows:** marker (`~` approximate, `≈ stale` stale, `≈` estimated); the acquisition label; `KTC {Mon D} ({lag}d before)`; non-clean quality dimensions each on their own sub-line; the ×multiplier (`~×` when approximate); cost; now.
  - **Labels:** waiver rows show `Waiver · ${faab} FAAB`; unpriced rows show their label; a free row's return shows `Free`.
  - **Help text, verbatim:** "The percentage is total current value divided by total cost, minus one, over the rows counted. It is cost-weighted, not an average of each share's percentage."
- `prototype.html`:
  - imports `fixtures/scenario.mjs`, `engine.mjs` and `profile.mjs`, runs `priceLeague` per league, and renders one profile;
  - colors as CSS custom properties on `:root`, with a `prefers-color-scheme: dark` override and an explicit `body` background;
  - phone-first, at a max width of 480px;
  - a banner, verbatim: "Prototype · synthetic data only · not connected to Sleeper or KTC".

- [ ] **Step 1: Write the failing tests**
  - `design sketch reconciles`: the design §9 rows (costs 3900/5100/310 market, 5350 stale, 6370 estimated; values 7850/7690/8560/8000/7850) render as `"Avg cost 3,103 → now 8,033"`, `"+159%"`, `"(3 shares)"`, `"avg cost 4,206 → now 7,990"`, `"+90%"` and `"(5 shares)"`.
  - `free and n/a`: a single $0 row shows `"Free"` and the headline `"n/a"`.
  - `separate labels`: an interpolated-timing row shows its `"pick date estimated"` sub-line, apart from the lag text.
  - `escapes names`: `"<b>"` is rendered as `&lt;b&gt;`.
  - `no secondary line when identical`.
- [ ] **Step 2: Run them to see them fail**
- [ ] **Step 3: Implement `renderProfile` and `prototype.html`**
- [ ] **Step 4: Run them to see them pass,** then check by eye:
  - Run: `python -m http.server 8765` from the worktree root, open `http://localhost:8765/costbasis/prototype.html`, check light and dark themes at 390px width, then stop the server.
  - Expected: the banner and one profile with headline, secondary, rows and labels; no console errors; no network requests other than local module files.
- [ ] **Step 5: Commit** (`costbasis: profile renderer and synthetic prototype page`)

---

### Task 15: Whole-suite verification and branch report

**Files:** none created. Verification only.

- [ ] **Step 1: Run the full suite.** Run: `node --test costbasis/test/`. Expected: every test passes, 0 failures.
- [ ] **Step 2: Confirm the isolation constraints:**
  - `git diff --name-only main...cost-basis-synthetic` lists only `costbasis/**` paths;
  - `grep -rn "fetch(" costbasis --include=*.mjs` finds nothing outside test fakes;
  - `grep -rn "costbasis" dashboard_template.html build.py index.html` finds nothing.
- [ ] **Step 3: Confirm no remote.** Run: `git status -sb`. Expected: `cost-basis-synthetic` with no upstream. Do not push.
- [ ] **Step 4: Report to the owner:**
  - the test count;
  - any spec ambiguity met during implementation;
  - the next gates: SL for live Sleeper validation, KT for KTC.
