# optimizer_logs

**Database:** `ota`
**Purpose:** Logs specifically related to the booking Optimizer, tracking
fare selection, optimization logic, and transaction details. Emits one
document per step of an Optimizer run (reprice attempt, matching pass,
cheapest-package selection, exception wrapper, etc.).


| Field            | Type       | Description                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `_id`            | `ObjectId` | Unique identifier for the log entry. Use its 24-char hex string in permalinks.                                                                                                                                                                                                                                                                                                           |
| `meta`           | `Object`   | Per-step metadata. **For some contexts the leaves are type placeholders** (`{"type": "string.json"}`, `{"type": "composite"}`) — the real JSON body lives in a top-level field on the same document (see *Top-level payload fields* below) or out of band (see *Meta payloads are placeholders*).                                                                                        |
| `_scopes`        | `Array`    | Execution scopes for the step. For multi-ticket (SMT) reprice traffic this carries `**Reprice[master_N]`** (outbound leg) or `**Reprice[slave_N]**` (inbound leg) — the only reliable way to attribute an operand / API-call / wrapper document to its leg within a multi-ticket attempt. Always iterate every operand log per `transaction_id` rather than picking one by `date_added`. |
| `context`        | `String`   | Description of the optimization step or content source. Examples below.                                                                                                                                                                                                                                                                                                                  |
| `level`          | `String`   | Log level (`notice`, `debug`, `info`, `error`).                                                                                                                                                                                                                                                                                                                                          |
| `source`         | `String`   | HTTP endpoint / service URL that emitted the log (e.g. `POST http://api.justfly.com/optimizer/reprice/`).                                                                                                                                                                                                                                                                                |
| `transaction_id` | `String`   | Join key. **Equals `optimizer_attempts.search_id`** (verified 2026-04-21 for DTT, 2026-04-22 for unififi).                                                                                                                                                                                                                                                                               |
| `ip`             | `String`   | Client IP.                                                                                                                                                                                                                                                                                                                                                                               |
| `server_ip`      | `String`   | Server IP.                                                                                                                                                                                                                                                                                                                                                                               |
| `date_added`     | `ISODate`  | Timestamp when the log was created. Bound with `$gte` / `$lte` on every aggregation.                                                                                                                                                                                                                                                                                                     |
| `user_agent`     | `String`   | Client user agent.                                                                                                                                                                                                                                                                                                                                                                       |
| `pid`            | `Int`      | Process ID.                                                                                                                                                                                                                                                                                                                                                                              |


**Top-level payload fields** — many contexts carry their real content at
the top level of the document under named keys rather than inside `meta.*`
placeholders. Common names: `Request`, `Response`, `0`, `1`, `exception`,
`post`, `get`, `packages`, `itinerary`, `mismatchingItineraries`. See the
per-context table below and
[`debugger/knowledge/optimizer.md` — *Reading optimizer_logs*](../../../debugger/knowledge/optimizer.md)
for how to decide which shape a context uses and how to parse it.

> A `fares` top-level field was listed in very early drafts of this doc
> and has **not** been observed in real DTT / PKFARE / unififi / Amadeus
> reprice traffic. Treat references to a flat `fares[]` array as
> historical noise.

## Join key

- `**transaction_id` = `optimizer_attempts.search_id`** — confirmed on DTT
reprice traffic 2026-04-21. Same value convention as
`debug_logs.transaction_id` ↔ MySQL `search_hash`.

## Meta payloads are placeholders (for some contexts)

Many contexts' `meta.*` leaves are **type placeholders**:

```json
{ "meta": { "Request":  { "type": "string.json" },
            "Response": { "type": "string.json" },
            "get":      { "type": "composite" },
            "exception":{ "type": "composite" } } }
```

When you see that shape, the full body is stored out of band and is only
viewable via the storefront debug UI. Consequences for tooling:

- `.claude/skills/db_access/scripts/mongo_query.py find --projection '{"meta.Response":1}'` will
return the placeholder, not the JSON body — useful to confirm the
context / step exists, **not** to compare supplier values.
- Content-level comparison (e.g. fare-basis / booking-class reconciliation)
requires opening the permalink, or — when offered by the platform — an
alternative payload-retrieval path.
- Error / prevalence aggregations should rely on stable fields (`context`,
`level`, `date_added`, `transaction_id`, `source`) and treat `meta.`*
as a **signal that a step fired**, not a content source.

**For contexts that carry content at the top level** (`unififi-api[...] search`,
`{Source}::Reprice-original-operands`, `Reprice <type>+{ACCOUNT}+{visibility}`,
`{Source}::Reprice-matching-multiple-packages`, `pkfare-no-matching-itineraries`,
`contestant-overwrite-rules`, …) the placeholder rule does **not** apply —
read the top-level field directly with `json.loads(doc[field])`. See the
per-context table below for field names.

## Permalink URL shape

```
https://reservations.voyagesalacarte.ca/optimizer-logs/log-group/<transaction_id>#<log_id>
```

- `<transaction_id>` — the same `transaction_id` on the document
(= MySQL `optimizer_attempts.search_id`).
- `<log_id>` — the document's `_id` as a 24-char hex string
(`$toString` in aggregations).

Same host as `debug_logs` permalinks, **different path**. Optimizer logs
have their own viewer at `/optimizer-logs/log-group/`. The
`/debug-logs/log-group/` viewer lists `debug_logs` only: an optimizer-log
`_id` there never loads (spinner, entry missing from the list). Confirmed
2026-12-01 on search `997b956b212a5266851d95aa9737a543`; the ResPro
optimizer attempt page links to the optimizer-logs viewer with the same
`search_id`. Check which collection holds an `_id` before you build the link.

## Per-content-source `context` hints

Use **equality** on `context` when the exact string is known; never
`$regex` on `context` when the full value is available.


| Content source       | Context                                                                                                                                  | What the step represents                                                                                                                                                                                                            | Payload shape                                                                                                                                                                                             |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Downtowntravel (DTT) | `Downtowntravel::Reprice-matching-packages`                                                                                              | DTT's reprice result set (supplier-side evidence for matching).                                                                                                                                                                     | `meta.results` placeholder — use the permalink.                                                                                                                                                           |
| Downtowntravel (DTT) | `Downtowntravel::Cheapest-package`                                                                                                       | The cheapest option selected from the reprice response.                                                                                                                                                                             | `meta.prices` + `meta.package` (placeholders).                                                                                                                                                            |
| Downtowntravel (DTT) | `Reprice new_package+DOWNTOWNTRAVELUSD+published` (and `multicurrency+PKFARECAD+published`, `single_to_multi+ONEFLYUSD+published`, etc.) | Wrapper emitting `get` / `post` / `exception` for the whole reprice pass. Pattern: `Reprice <reprice_type>+<ACCOUNT_CURRENCY>+<visibility>`.                                                                                        | Top-level `exception`, `post`, `get` (often JSON strings; sometimes placeholders — check per source).                                                                                                     |
| PKFare               | `pkfare-no-matching-itineraries`                                                                                                         | PKFare returned something but the Optimizer could not reconcile it to the anchor itinerary. Fires 1:1 with `pkfare Reprice failure` (confirmed 2026-04-21, ~275 transactions / 2h).                                                 | Top-level `itinerary` + `mismatchingItineraries`.                                                                                                                                                         |
| PKFare               | `pkfare Reprice failure`                                                                                                                 | Wrapper emitted alongside `pkfare-no-matching-itineraries` when the reprice yields nothing usable.                                                                                                                                  | Top-level `exception`.                                                                                                                                                                                    |
| PKFare               | `Reprice <reprice_type>+PKFARE{CAD,USD}+published`                                                                                       | Reprice wrapper for PKFare pricing accounts. `reprice_type` ∈ {`new_package`, `multicurrency`, `single_to_multi`} (plus `original` on `+private` visibility). Confirmed on pkfare reprice traffic 2026-04-21.                       | Top-level `exception`, `post`, `get`.                                                                                                                                                                     |
| Unififi              | `Unififi::Reprice-original-operands`                                                                                                     | The operand(s) we asked unififi to reprice. **One document per leg** of a multi-ticket (SMT) bundle; `_scopes` distinguishes `Reprice[master_N]` vs `Reprice[slave_N]`. Confirmed 2026-04-22 on unififi matching-correctness audit. | Top-level `0="operands"`, `1=<operand JSON>` (parse with `json.loads`).                                                                                                                                   |
| Unififi              | `unififi-api[UNIFIFICAD] search` / `unififi-api[UNIFIFIUSD] search`                                                                      | Raw supplier API call + response for one leg. One document per call (one per operand).                                                                                                                                              | Top-level `Request`, `Response` (JSON strings), `Operation`, `Response time`. Parse `Response` with `json.loads`; iterate `routings[].itineraries[].segments[]` to compare against the operand's flights. |
| Unififi              | `Reprice <reprice_type>+UNIFIFI{CAD,USD}+<visibility>`                                                                                   | Reprice wrapper for unififi pricing accounts. `reprice_type` ∈ {`reprice_and_drop`, `new_package`, `multicurrency`, `single_to_multi`, `original`}.                                                                                 | Top-level `exception` (JSON string or dict with `class` / `message` / `file` / `line` / `backtrace`), `post`, `get`.                                                                                      |
| Unififi              | `Unififi::Reprice-matching-multiple-packages`                                                                                            | Fires **only when the matcher ran**. Its absence on an `Incalculable` / `Unsalable` (non-drop) attempt is a strong signal that our pre-matcher gate dropped the candidate (e.g. empty `fareBasisCode`).                             | Top-level `packages` (JSON string; may deserialize to list or dict keyed by package index).                                                                                                               |
| Travelport Plus NDC  | `travelportplusndc::Reprice-original-operands`                                                                                            | The operand(s) we asked Travelport Plus NDC to reprice. One document per leg; `_scopes` carries `Reprice[master_N]`. Confirmed 2026-07-09.                                                                                          | Top-level `operands` (JSON string; parse with `json.loads`) + `dd_trace_id` / `dd_span_id` / `dd_env`.                                                                                                     |
| Travelport Plus NDC  | `travelport-plus-ndc-api[<ACCOUNT>NDC] /11/air/catalog/search/catalogproductofferings`                                                    | Raw Travelport NDC `CatalogProductOfferings` search call + response for one leg. `<ACCOUNT>` is the pricing account (e.g. `23FQ`, `2G3B`). Confirmed 2026-07-09. Price split lives at `CatalogProductOfferings[].ProductBrandOptions[].ProductBrandOffering[].BestCombinablePrice` (`Base`, `TotalTaxes`, `TotalPrice`); for tax-heavy AC fares `Base=0.00` and all cost is in `TotalTaxes`. | Top-level `Request`, `Response` (JSON strings), `Operation`, `Response time`, `backtrace`. Parse `Response` with `json.loads`.                                                                             |
| Travelport Plus NDC  | `travelportplusndc-no-matching-itineraries` / `travelportplusndc Reprice failure`                                                         | Travelport returned something but the Optimizer could not reconcile it to the anchor itinerary (fires as a pair, same shape as the pkfare equivalents).                                                                              | Top-level `itinerary` / `mismatchingItineraries` (no-matching) and `exception` (failure).                                                                                                                 |
| NDCONE (Condor / DE) | `Ndcone::Reprice-original-operands`                                                                                                       | The operand(s) we asked NDCONE (Condor) to reprice. One document per leg; `_scopes` carries `Reprice[master_N]`. Confirmed 2026-08-11.                                                                                              | Top-level `operands` (JSON string; parse with `json.loads`) + `dd_trace_id` / `dd_span_id` / `dd_env`.                                                                                                     |
| NDCONE (Condor / DE) | `Ndcone[<ACCOUNT>] shopping/flight`                                                                                                       | Raw Condor NDC 21.3 `shopping/flight` call + response for one reprice operand. `<ACCOUNT>` is the pricing account (`NDCONEDECAD`, `NDCONEDEUSD`, `NDCONEDEEUR`). Endpoint `https://api.ndc.condor.com/de/21_3/shopping/flight`. Request is a city-pair shop (`marketingCarrierFlightNumberText=0000`, carrier `DE`), not a pinned 4-segment itinerary. Confirmed 2026-08-11. Condor error `1000` / `NATIVE ParseError [1,1] Content is not allowed in prolog` is **not** 100%: booking `306373201` (2026-08-18) returned `error=[]` and 6 one-way offers. Same JSON envelope as a successful DE-only one-way on 2026-07-30 (`3420ab0fd2aa054a160a53f00080264b`) — schema did not change. | Top-level `Request`, `Response` (JSON strings — **readable, not placeholders**), `data` (`Operation` / `Url` / `Response time`), `backtrace`. Parse `Response` with `json.loads`. Success shape: `error=[]`, `response.offersGroup.carrierOffers[].offer[]` (one-way; `offerItem.service.offerServiceAssociation.paxJourneyRef` + `dataLists.paxJourneyList` / `datedMarketingSegmentList`). `dataLists.paxSegmentList[].marketingCarrierRBDCode` is **unstable**: Condor-operated DE one-way can put carrier `DE` there (2026-07-30 YYZ–FRA DE2403); B6+DE interline puts booking class `Y` there (2026-08-18 MCO–FRA). Builder treats that field as carrier, so DE-only flights match and interline flights become `Y552`. Failure shape: Condor `error[]` + `payloadAttributes.trxID`. |
| NDCONE (Condor / DE) | `Ndcone[<ACCOUNT>] offer/price`                                                                                                           | Condor NDC 21.3 offer-price (availability) call after a shopping match. Fires only when `matchingPackage()` kept at least one package. Present on the 2026-07-30 DE2403 win; absent on the 2026-08-18 interline `No fares found`. Confirmed 2026-08-18. | Top-level `Request`, `Response` (JSON strings), `data`. Success: `error=[]`, `response.pricedOffer` (no `offersGroup`). |
| NDCONE (Condor / DE) | `ndcone Reprice failure`                                                                                                                  | Wrapper when `repriceNdcOne()` throws `IncalculableRepricerException("No fares found")`. Fires both when shopping is empty **and** when Condor returned offers but `PackageCollection::matchingPackage()` dropped every package (itinerary mismatch). Confirmed 2026-08-11 / 2026-08-18. `optimizePackage()` does not pass a debug log into `matchingPackage()`, so `ndcone-no-matching-itineraries` is usually absent. | Top-level `exception`.                                                                                                                                                                                    |
| NDCONE (Condor / DE) | `Reprice <reprice_type>+NDCONEDE{CAD,USD,EUR}+published`                                                                                  | Reprice wrapper for NDCONE (Condor) pricing accounts. Confirmed 2026-08-11.                                                                                                                                                        | Top-level `exception`, `post`, `get`.                                                                                                                                                                     |
| Navitaire-ndc (PD)   | `Reprice <reprice_type>+NAVPD{CAD,USD}+published`                                                                                         | Reprice wrapper for Porter (PD) Navitaire-ndc offices `NAVPDCAD` / `NAVPDUSD`. `reprice_type` ∈ {`original`, `multicurrency`, `new_package`}. Confirmed 2026-08-19 on PD multi-office coverage.                                       | Top-level `exception`, `post`, `get`.                                                                                                                                                                     |
| Amadeus              | `Reprice original+{OFFICE}+{visibility}`                                                                                                  | Wrapper for the original reprice of the search package. Same `Reprice <reprice_type>+<ACCOUNT>+<visibility>` pattern as the other sources. Confirmed 2026-09-08 on attempt `17171021` (`Reprice original+YKXC42100+private`). When the original package stores the adult passenger key as lowercase `adt` and the PTC-override step does not recognize it, top-level `exception.message` is `Unhandled 'adt' PTC` and the original contestant is `Unprocessable`. First seen 2026-09-04 09:13:53 America/Toronto after genesis PR #55232. | Top-level `exception` (JSON string with `class` / `message` / `file` / `line` / `backtrace`). No supplier call on this failure — the exception fires in `preReprice` before GDS pricing.                  |
| Navitaire-ndc (PD)   | `Navitaire-NDC-Request-Response-Trace-AirShoppingRQ` / `Navitaire-NDC-Request-Response-Trace-OfferPriceRQ`                                 | Raw Navitaire NDC `AirShopping` / `OfferPrice` call + response for one reprice. Confirmed 2026-08-19.                                                                                                                              | Top-level request / response payload (use the permalink).                                                                                                                                                 |
| Travelcaster          | `travelcaster Reprice failure`                                                                                                            | Wrapper emitted when the Travelcaster reprice call fails before it reaches the supplier. Lowercase source name, unlike most other `{Source}` wrapper contexts. `source` is `POST http://api.flighthub.com/optimizer/reprice/`. Confirmed 2026-09-28: every Travelcaster candidate in this window carries `optimizer_candidate_tags` `Exception` = `Travelcaster access token is unavailable`, and no `travelcaster`/`TCUSD`/`TCCAD` reprice-wrapper `Request`/`Response` log exists for the same transactions — the exception fires inside the Travelcaster API client before any HTTP call goes out. Example: `f8efcacf2e32151128c96a2a677b2167#6ab9e61c1442e4263f014aba`. | Top-level `exception` (JSON string with `class` / `message` / `file` / `line` / `backtrace`). No `post` / `get` observed on this failure mode. |
| Generic              | `contestant-overwrite-rules`                                                                                                             | Post-match contestant rule evaluation. Fires densely (dozens per attempt) during the reprice pass; presence is normal. Confirmed 2026-04-21 during pkfare audit.                                                                    | Top-level `before-`*, `after`, `rules` (mix of strings + composites).                                                                                                                                     |
| Generic              | `Shopping`                                                                                                                               | `POST …/reprice/` request + response pair.                                                                                                                                                                                          | `meta.Request` / `meta.Response` / `meta.Response time` (placeholders).                                                                                                                                   |
| Generic              | `fare-display-fare-calculation-parser`                                                                                                   | Internal fare-calc parsing step.                                                                                                                                                                                                    | `meta.fares` (composite placeholder).                                                                                                                                                                     |


Add rows to this table as new stable contexts are confirmed during an
investigation. Remove or correct a row when the context shape changes or
disappears.

## Multi-ticket (SMT) — iterate all operand logs per attempt

A single reprice attempt on a multi-ticket itinerary emits **multiple**
`{Source}::Reprice-original-operands` documents (one per leg), each with
its own companion `{source}-api[...]` search and its own
`Reprice <type>+{ACCOUNT}+<visibility>` wrapper. Distinguish legs with
`_scopes`:

- `['Reprice[master_N]']` — outbound / first-ticket leg.
- `['Reprice[slave_N]']` — inbound / second-ticket leg.

**Do not** use `find_one(..., sort=[('date_added', -1)])` to pick "the"
operand for an attempt — it silently surfaces one leg and mis-attributes
the failure cause. For matching-correctness audits, always iterate every
operand chronologically and pair index-wise with the supplier calls and
wrappers. See
[`debugger/knowledge/optimizer.md` — *Multi-ticket attempts*](../../../debugger/knowledge/optimizer.md).

## Common queries

```javascript
// Find optimizer logs for a specific transaction
db.optimizer_logs.find({ "transaction_id": "TRANS-123" }).sort({ "date_added": -1 })

// Narrow to DTT reprice evidence for one transaction
db.optimizer_logs.find({
  "transaction_id": "TRANS-123",
  "context": { "$in": [
    "Downtowntravel::Reprice-matching-packages",
    "Downtowntravel::Cheapest-package"
  ]}
})
```

```bash
set -a && source .env && set +a
python3 .claude/skills/db_access/scripts/mongo_query.py find optimizer_logs ota \
  --filter '{"transaction_id": "TRANS-123", "context": "Downtowntravel::Reprice-matching-packages"}' \
  --sort '{"date_added": -1}' --limit 50 --json
```

## Indexes

- `_id_`: `_id: 1`
- Likely also has `transaction_id` / `date_added` indexes (inferred from
`debug_logs`; confirm with `db.optimizer_logs.getIndexes()` when needed).

## Notes

- Like `debug_logs`, likely a **capped collection** — old reprice docs may
already have rotated out.
- Used by the `[debugger › optimizer](../../../debugger/knowledge/optimizer.md)`
skill for per-attempt drill-downs and matching-error audits.
- Use `optimizer_logs` only for repricing / Optimizer-specific questions.
Full flight-booking debug traffic lives in `debug_logs`. See
`[.claude/skills/db_access/references/mongodb_query_mechanics.md](../../references/mongodb_query_mechanics.md)`.

