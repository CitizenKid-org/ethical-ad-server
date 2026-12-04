# Batch ad decisions with cross-placement flight deduplication

Date: 2026-12-04
Branch: `batch-decisions` (fork `CitizenKid-org/ethical-ad-server`, from `main`)

## Intent

CitizenKid pages can hold several ad slots close to each other, for example two
600x500 "pave" slots stacked in the same sidebar. Today each slot makes its own
call to `GET /api/v1/decision/`, and each call is decided independently, so both
slots can show the same flight (two newsletter self-promos, one above the other).

CitizenKid wants **ad diversity across placements**: on one page, two slots never
show the same flight, while the existing weighted draw (pacing, eCPM, priorities,
campaign-type cascade) still decides which flights are shown. No tracking, no
cookies, no state kept between requests: the rule is applied in memory, inside one
request that carries every slot of the page.

Concrete case driving the work: one campaign, two flights (newsletter self-promo,
ebox self-promo), two creatives each, two slots. Expected: slot 1 shows one flight,
slot 2 shows the other, never the same flight twice.

## What the current API does (and why a flag is not enough)

- `/api/v1/decision/` always returns **one** ad. Its `placements` list (GET:
  `div_ids` / `ad_types` / `priorities`) is a set of *alternatives for one slot*;
  the backend picks one ad and the first placement whose ad type matches
  (`BaseAdDecisionBackend.get_placement`).
- N slots on a page means N independent requests, with `placement_index` telling
  the server that a request is the 2nd+ slot (rejected unless
  `Publisher.allow_multiple_placements`). This is already documented in
  `test-site/docs/cdc-validation.md`, point 4, as a gap versus Google Ad Manager's
  single request architecture (SRA).
- So filling several slots at once needs a new response shape (one ad per slot),
  hence a new endpoint rather than a flag on the existing one.

## Goals

- One request fills every slot of a page and returns one result per slot.
- Within that request, no two slots show the same flight when another eligible
  flight exists.
- Fallback when no other flight is eligible: show another creative of an
  already-used flight. Never the same creative twice on the page. If no unused
  creative remains, the slot is empty.
- The weighted draw stays the rule for *which* flight and creative a slot gets.
- Billing and reporting are unchanged: each filled slot is a normal offer with its
  own nonce, view URL and click URL; each empty slot records a null offer, exactly
  as N single requests would today.
- `/api/v1/decision/` keeps its exact contract and behavior.
- Slots of one page can carry different keywords (CDC point 1, "Possibilite 1":
  three slots, one city each) and still be deduplicated in the same request.

## Non-goals

- Changing the `ethical-ad-client` JavaScript. citizenkid.com and the test-site
  call the API directly with `fetch`.
- A sequential `exclude_ads` parameter on `/api/v1/decision/` (approach B below).
  The backend exclusion built here makes it cheap to add later.
- Refreshing one slot in place after the page has loaded. CitizenKid is expected
  to make a single call per page (Alexandre, 2026-12-04, not confirmed by the
  client). A slot refreshed alone could not see the other slots, so any refresh
  must request the whole batch again; the docstring says so. If single-slot
  refresh turns out to be needed, approach B is the follow-up.
- Per-slot keywords on the single `/api/v1/decision/` endpoint.
- Several alternative ad types for one slot in the batch endpoint. In batch mode,
  one slot is exactly one `div_id` + one `ad_type` (+ optional priority).
- Deduplication across page views (frequency capping). That needs tracking.
- Proposing the change upstream to Read the Docs. The core change is kept free of
  fork-specific code so it can be proposed later, but that is a separate step.
- Deploying. Pushing `main` deploys `web`; that happens only on Alexandre's go.

## Anti-goals

- Any per-user or per-page-view state stored on the server (cookies, session,
  cache keyed by a page id). Parallel requests would race and it breaks the
  privacy-first model.
- A client-side "available candidates" endpoint where the browser picks: the
  client would have to replicate pacing and weights.
- Any behavior change for existing `/api/v1/decision/` callers.

## Approaches considered

- **A. New batch endpoint `/api/v1/decisions/` (chosen).** One request per page.
  The server decides slots in request order and excludes already-chosen flights in
  memory. Costs a new view and response shape; the front reads a list.
- **B. `exclude_ads` parameter on `/api/v1/decision/`.** Smallest diff, same
  response shape, but slot 2 waits for slot 1 (request waterfall) and the client
  orchestrates the order. Kept as a possible later addition.
- **Dropped:** server-side page-view state (parallel requests race, adds state);
  `/available` candidates endpoint (client must replicate weights and pacing).

Alexandre picked A on 2026-12-04.

## Design

### Endpoint

`GET /api/v1/decisions/` and `POST /api/v1/decisions/`, URL name `api:decisions`.

Same parameters, permissions, renderers (JSON + JSONP) and authentication rules as
`/api/v1/decision/`:

- GET is unauthenticated when `Publisher.unauthed_ad_decisions` is true (browser
  use). POST is for server-to-server use and keeps the existing auth rules,
  `user_ip` and `user_ua`.
- GET: `div_ids` and `ad_types` are parallel `|`-delimited lists, optional
  `priorities` likewise. **Each index is one slot.** POST: `placements` array, each
  item is one slot (`div_id`, `ad_type`, optional `priority`).
- `keywords`, `campaign_types`, `url`, `rotations`, `format`/`callback`,
  `force_ad`/`force_campaign` behave as on `/decision/` and apply to every slot.

#### Per-slot keywords (decided by Alexandre, 2026-12-04)

Page-level `keywords` apply to every slot. Each slot may add its own keywords on
top; a slot's effective keywords are the union of the page keywords, its own
keywords, and the publisher/analyzer keywords the backend already merges.

- POST: optional `keywords` list inside each item of `placements`.
- GET: new optional `placement_keywords` parameter, one entry per slot in slot
  order, entries separated by `|` (as for `div_ids`), keywords of the same slot
  separated by `,`. An empty or missing entry means the slot adds no keywords;
  entries beyond the number of slots are ignored (same tolerance as `priorities`
  in the GET parsing).
- Per-slot keywords go through the same normalization as page keywords
  (lowercase, strip, drop blanks) and the same limit (first 20 per slot).
- When `Publisher.allow_api_keywords` is false, per-slot keywords are ignored like
  page keywords.
- Each slot's offer (or null offer) records that slot's effective keywords, so
  reporting stays per slot.
- Only the batch endpoint accepts per-slot keywords: they live in a batch-only
  placement serializer, not in the shared `AdPlacementSerializer`, so POST
  `/decision/` keeps ignoring a `keywords` key inside a placement (DRF drops
  unknown fields).

Examples:

```
# Same keywords for the whole page
GET /api/v1/decisions/?publisher=citizenkid
    &div_ids=slot-1|slot-2
    &ad_types=pave-600-x-500|pave-600-x-500
    &keywords=paris

# One city per slot (CDC point 1, "Possibilite 1")
GET /api/v1/decisions/?publisher=citizenkid
    &div_ids=slot-1|slot-2|slot-3
    &ad_types=pave-600-x-500|pave-600-x-500|pave-600-x-500
    &placement_keywords=strasbourg|paris|lyon
```

```json
{
  "publisher": "citizenkid",
  "keywords": ["famille"],
  "placements": [
    {"div_id": "slot-1", "ad_type": "pave-600-x-500", "keywords": ["strasbourg"]},
    {"div_id": "slot-2", "ad_type": "pave-600-x-500", "keywords": ["paris"]}
  ]
}
```

### Validation

- At least one slot (as today).
- At most `ADSERVER_DECISIONS_MAX_PLACEMENTS` slots (new setting, default 10).
  Each slot is a full decision, so the cap bounds the work per request. Over the
  cap: HTTP 400.
- `div_id` values must be unique within the request. Duplicates: HTTP 400.

### Response

HTTP 200 with a JSON object:

```json
{
  "decisions": [
    {"div_id": "slot-1", "id": "promo-newsletter-a", "html": "...", "view_url": "...", ...},
    {"div_id": "slot-2", "id": "promo-ebox-b", "html": "...", "view_url": "...", ...}
  ]
}
```

- One item per requested slot, in request order.
- A filled item has exactly the fields `/api/v1/decision/` returns for one ad
  (`id`, `text`, `body`, `copy`, `html`, `image`, `logo`, `link`, `link_domain`,
  `view_url`, `view_time_url`, `nonce`, `display_type`, `campaign_type`, optional
  `cpm`/`cpc`, `div_id`).
- An empty item is `{"div_id": "<slot div id>"}` (the single endpoint returns `{}`;
  the batch item keeps `div_id` so the client knows which slot is empty).
- An object wrapper rather than a bare list leaves room for later top-level
  fields.

### Decision algorithm

The view decides slots one at a time, in request order, keeping two sets for the
request: `used_flight_ids` and `used_ad_ids`.

For slot `i`:

1. Build a decision backend (`get_ad_decision_backend()`) with
   `placements=[slot_i]`, `placement_index=i`, the shared request parameters,
   `keywords` = page keywords + slot `i` keywords, and
   `exclude_flights=used_flight_ids`, `exclude_ads=used_ad_ids`.
2. **Pass 1:** `get_ad_and_placement()`. Excluded flights are never candidates,
   so the normal weighted draw and campaign-type cascade (paid, affiliate,
   community, publisher house, house) run over the remaining flights. A slot may
   therefore fall to a lower campaign type when the higher one is used up.
3. **Pass 2 (fallback), only if pass 1 found no ad:** same, with
   `exclude_flights` empty and `exclude_ads=used_ad_ids`. A flight whose eligible
   creatives are all already used must not be selectable (otherwise the draw could
   pick it and leave the slot empty while another used flight still has an unused
   creative).
4. If an ad is chosen, add its flight id and its id to the two sets, then build
   the item with the existing `_prepare_response` logic (records the offer).
   Otherwise record a null offer for that slot and return the empty item.

Slot 1 never excludes anything, so it gets the same draw as a single request today.

### Backend changes (`adserver/decisionengine/backends.py`)

- `BaseAdDecisionBackend.__init__` accepts two optional kwargs, `exclude_flights`
  and `exclude_ads` (collections of primary keys, default empty).
- `AdvertisingEnabledBackend.get_candidate_flights` excludes `exclude_flights` from
  the queryset in every branch (including forced ad/campaign), and the
  "has a live ad of the requested types" annotation ignores `exclude_ads`, so a
  flight with no remaining creative drops out.
- Both `select_ad_for_flight` implementations (naive and probabilistic) skip
  `exclude_ads`.
- With no exclusions passed, behavior and queries are unchanged.

### View (`adserver/api/views.py`) and serializer (`adserver/api/serializers.py`)

- `AdDecisionsView` subclasses `AdDecisionView` to reuse the GET parameter parsing,
  permissions, renderers and `_prepare_response`; it overrides the decision step.
  Its docstring documents the endpoint (it is rendered by autodoc).
- `AdDecisionsSerializer` subclasses `AdDecisionSerializer`, uses a batch
  placement serializer (`AdPlacementSerializer` + optional `keywords`), and adds
  the slot cap and the unique `div_id` check.
- The GET parsing of the parent view is extended (in the subclass) to read
  `placement_keywords` into each placement's `keywords`.
- `paid_eligible`, `forced`, page `keywords` and the publisher are resolved once
  per request, as in the single endpoint.

### Rules carried over from the single endpoint

- `placement_index` is the slot index. Slots with index 1+ are empty (null offer)
  when `Publisher.allow_multiple_placements` is false, exactly as separate requests
  with `placement_index=1+` are today.
- `allow_api_keywords`, the publisher daily cap, mobile traffic exclusion and all
  flight targeting apply per slot as today.
- Forced ad/campaign: the forcing applies to every slot and so does the
  deduplication. Forcing one ad on two slots fills slot 1 only.
- Per-slot `priority` is accepted for parity with `/decision/` and passed to that
  slot's backend. With one placement per backend it scales every candidate flight
  of that slot equally, so it does not change which flight the slot gets, and it
  does not reorder slots: slots are always decided in request order, so the client
  puts its most important slot first. The docstring says so. (Builder check
  finding, settled by Claude.)
- Takeover flights: a takeover flight wins slot 1; deduplication still applies, so
  other slots get other flights.

### Sticky decisions (`Publisher.cache_ads`)

The batch endpoint ignores sticky decisions: it never reads or writes the sticky
cache. The sticky cache key is `publisher + ad type + client`, so two slots of the
same ad type would read the same cached ad, and a cached ad bypasses the
exclusion. Documented in the endpoint docstring. (Caching a whole batch response
can be added later if a publisher needs both.)

### Fairness, as it will behave

Slots are filled by weighted sampling without replacement, in request order:

- The weights still decide which flight gets slot 1 (usually the most visible).
- With K eligible flights and N slots, K <= N means every flight shows on every
  page view, so impression shares even out regardless of pacing weights. Pacing
  still controls which flights are eligible at all.
- Within a flight, creatives keep their weighted draw (placement priority, CTR
  when `prioritize_ads_ctr`, similarity when the extension is installed).

### CORS

`CORS_URLS_REGEX` in `config/settings/base.py` becomes
`r"^/api/v1/(decisions?|similar-.*)/$"`, so browsers on allowed origins can call
the new endpoint. Upstream already sends CORS headers on `/api/v1/decision/`
(upstream commit 70d2cf7d, with `test_cors_headers`), so this change belongs to
the upstreamable part: `/decisions/` must get CORS like `/decision/`. Only the
allowed-origin test (`test_get_cors_headers`) is fork-specific.

### Documentation

- `docs/user-guide/api.rst`: add an `autoclass` entry for `AdDecisionsView` next
  to `AdDecisionView`.
- Changelog: no entry now. Fork changelog entries are written at release time.

### Tests

- `adserver/tests/test_decision_engine.py`: backend exclusion. Excluded flights
  are never chosen; excluded ads are never chosen; a flight whose only eligible
  ads are excluded is not a candidate; no exclusion means unchanged behavior.
- `adserver/tests/test_api.py`, new test class for `/api/v1/decisions/`:
  - two flights, two slots: both slots filled with different flights, over many
    draws;
  - one flight with two creatives, two slots: both filled, different creatives
    (fallback);
  - one flight with one creative, two slots: slot 2 empty item with its `div_id`,
    null offer recorded;
  - per-slot keywords (GET `placement_keywords` and POST placement `keywords`):
    each slot gets the flight targeted at its keyword; an untargeted flight
    eligible in every slot still shows at most once; offers record each slot's
    effective keywords; ignored when `allow_api_keywords` is false;
  - `/api/v1/decision/` is unchanged: its existing tests pass without edits;
  - offers recorded per filled slot (one `Offer` per slot, correct `div_id`);
  - `allow_multiple_placements=False`: only slot 1 filled;
  - validation: no slot, too many slots, duplicate `div_id` give 400;
  - permissions and JSONP behave as on `/decision/`;
  - POST variant;
  - `cache_ads=True` does not make two slots share an ad;
  - CORS headers on `/api/v1/decisions/` for an allowed origin (fork test next to
    the existing decision CORS test).
- Full `tox` on the branch, and pre-commit.

### Test site (`test-site/`, separate git repo)

- First, commit the test-site's current uncommitted work as-is in its own commit
  (modified `src/App.tsx`, `README.md`, `vite.config.ts`; untracked `docs/` and
  `scripts/`), leaving `.env` out. Approved by Alexandre on 2026-12-04. The
  feature work goes in later commits.
- The existing "3 · Multi-emplacements" tab (one city per slot, three requests
  today) switches to one `/api/v1/decisions/` call with `placement_keywords`.
- Seed data (extend `test-site/scripts/seed_demo_rotation.py`, keyword
  `demodiversity`): one campaign, two flights (newsletter, ebox), two creatives
  each, for ad type `pave-600-x-500`.
- Publisher slug: `src/App.tsx` uses `citizenkid` while the seed scripts and docs
  use `citizenkidcom`, and only `citizenkidcom` gets `allow_multiple_placements`
  in the seed. The builder checks which publisher exists in the local database,
  points the demo at it and makes the seed set `allow_multiple_placements=True`
  on it; otherwise slot 2 is always empty. (Builder check finding, settled by
  Claude.)
- New section "Multi-emplacements sans doublon": two pave slots filled by one
  `/api/v1/decisions/` call, a reload button, and a "draw 30 times" check that
  reports how many draws had the same flight in both slots (expected 0) and the
  distribution per slot. The response does not expose the flight, so the check
  maps creative slugs to flights from the seed naming (or a small lookup table in
  the page).
- Update `test-site/docs/cdc-validation.md` (point 4 and the point 5 table) and
  `test-site/docs/api-affichage-ethical-ad-server.md` to describe the new endpoint.

## Left to the builder

- Exact names of the helper that runs the two passes, and whether it lives in the
  view or as a small function next to the backends.
- Whether to reuse the analyzer keywords and embeddings across slots instead of
  recomputing per slot (fine to recompute; at most 10 slots).
- Exact wording of docstrings and test-site copy.
