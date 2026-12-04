# Batch Ad Decisions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `GET|POST /api/v1/decisions/`, which fills every ad slot of a page in one request and never shows the same flight twice on that page (fallback: another creative of a used flight, never the same creative twice).

**Architecture:** The decision backends learn two optional exclusions (`exclude_flights`, `exclude_ads`). A new `AdDecisionsView` (subclass of `AdDecisionView`) decides slots in request order with one backend per slot, feeding the flights and ads already chosen into the next slot's exclusions, with a second pass that only excludes ads. Per-slot keywords are added on top of page keywords.

**Tech Stack:** Django, Django REST Framework, django-cors-headers, pytest via tox/uv; test-site is Vite + React + TypeScript.

**Spec:** `docs/superpowers/specs/2026-12-04-batch-decisions-design.md` (read it first; this plan does not repeat its reasoning).

## Global Constraints

- `/api/v1/decision/` keeps its exact contract and behavior; its existing tests must pass without edits.
- Response shape: `{"decisions": [item, ...]}`, one item per requested slot, in request order. Filled item = exactly the `/decision/` ad payload (including `div_id`). Empty item = `{"div_id": "<slot div id>"}`.
- Slot cap: setting `ADSERVER_DECISIONS_MAX_PLACEMENTS = env.int("ADSERVER_DECISIONS_MAX_PLACEMENTS", default=10)`; over the cap gives HTTP 400. Duplicate `div_id` gives HTTP 400. Zero slots gives HTTP 400.
- Slot `i` (0-based) uses `placement_index=i`; any `placement_index` sent by the client is ignored by the batch endpoint.
- The batch endpoint never reads or writes the sticky decision cache (`Publisher.cache_ads`).
- Per-slot keywords: GET `placement_keywords` (`|` between slots, `,` within a slot; missing/empty entry = none; extra entries ignored); POST `keywords` list inside each placement. Normalized like page keywords (lowercase, strip, drop blanks, first 20). Ignored when `Publisher.allow_api_keywords` is false. Effective slot keywords = page keywords + slot keywords (deduplicated, order kept).
- With no exclusions passed, backends issue the same queries as today (`test_database_queries_made` must pass unchanged).
- Code comments and docstrings in English, no emoji.
- After each code change run `uv run pre-commit run -a`. If it reports errors, commit `WIP: modif`, then fix.
- Commit messages: one line, no mention of Claude or any AI tool (a repo hook prefixes the branch name; leave it).
- Do not push, do not deploy, do not open an upstream PR.
- Work on branch `batch-decisions` of `fork/ethical-ad-server` (already created, spec committed).

## Review Focus

- Malformed GET `placement_keywords` (spaces, uppercase, trailing `|`, more entries than slots): expect normalization and no 400. Test in Task 3 (`test_placement_keywords_parsing`).
- Slots with different ad types where one type has no ad: expect that slot empty and the other filled. Test in Task 2 (`test_mixed_ad_types`).
- JSONP (`format=jsonp&callback=cb`) on the batch endpoint: expect `cb({"decisions": ...})`. Test in Task 2 (`test_jsonp`).
- Higher campaign type used up by slot 1: expect slot 2 to fall to the next campaign type (paid then house), not to be empty. Test in Task 2 (`test_campaign_type_fall_through`).
- Takeover flight live: expect it in slot 1 every time and another flight in slot 2. Test in Task 2 (`test_takeover_flight`).

---

### Task 1: Backend exclusions

**Files:**
- Modify: `adserver/decisionengine/backends.py` (`BaseAdDecisionBackend.__init__`, `AdvertisingEnabledBackend.get_candidate_flights`, `AdvertisingEnabledBackend.select_ad_for_flight`, `ProbabilisticFlightBackend.select_ad_for_flight`)
- Test: `adserver/tests/test_decision_engine.py` (class `DecisionEngineTests`)

**Interfaces:**
- Produces: `BaseAdDecisionBackend(request, placements, publisher, *, exclude_flights=None, exclude_ads=None, **kwargs)`; stored as `self.exclude_flight_ids: set[int]` and `self.exclude_ad_ids: set[int]` (empty sets when `None`).
- Semantics: excluded flights are never returned by `get_candidate_flights` (all branches, forced included); excluded ads are never returned by either `select_ad_for_flight`; in the non-forced branch, the `num_ads` annotation does not count excluded ads, so a flight whose only eligible ads are excluded is not a candidate.

- [ ] **Step 1: Write the failing tests** in `DecisionEngineTests` (fixtures: with geo US/CA, eligible flights are `include_flight` (ad `advertisement1`) and `basic_flight` (ad `advertisement3`); `exclude_flight` is geo-excluded, `cpm_flight` has no ad)

```python
def test_exclude_flights(self):
    for backend_class in (AdvertisingEnabledBackend, ProbabilisticFlightBackend):
        backend = backend_class(
            request=self.request, placements=self.placements, publisher=self.publisher,
            exclude_flights=[self.include_flight.pk],
        )
        self.assertNotIn(self.include_flight, list(backend.get_candidate_flights()))
        for _ in range(10):
            ad, _ = backend.get_ad_and_placement()
            self.assertEqual(ad, self.advertisement3)

def test_exclude_all_flights(self):
    backend = ProbabilisticFlightBackend(
        request=self.request, placements=self.placements, publisher=self.publisher,
        exclude_flights=[self.include_flight.pk, self.basic_flight.pk],
    )
    ad, _ = backend.get_ad_and_placement()
    self.assertIsNone(ad)

def test_exclude_ads(self):
    advertisement4 = get(Advertisement, slug="ad4-slug", link="http://example.com",
                         live=True, image=None, flight=self.basic_flight)
    advertisement4.ad_types.add(self.ad_type)
    for backend_class in (AdvertisingEnabledBackend, ProbabilisticFlightBackend):
        backend = backend_class(
            request=self.request, placements=self.placements, publisher=self.publisher,
            exclude_flights=[self.include_flight.pk], exclude_ads=[self.advertisement3.pk],
        )
        for _ in range(10):
            ad, _ = backend.get_ad_and_placement()
            self.assertEqual(ad, advertisement4)

def test_exclude_ads_drops_flight_without_remaining_ads(self):
    backend = ProbabilisticFlightBackend(
        request=self.request, placements=self.placements, publisher=self.publisher,
        exclude_ads=[self.advertisement1.pk],
    )
    self.assertNotIn(self.include_flight, list(backend.get_candidate_flights()))
    for _ in range(10):
        ad, _ = backend.get_ad_and_placement()
        self.assertEqual(ad, self.advertisement3)

def test_exclude_flights_with_forced_ad(self):
    backend = ProbabilisticFlightBackend(
        request=self.request, placements=self.placements, publisher=self.publisher,
        ad_slug=self.advertisement1.slug, exclude_flights=[self.include_flight.pk],
    )
    ad, _ = backend.get_ad_and_placement()
    self.assertIsNone(ad)
```

- [ ] **Step 2: Run to verify they fail**

Run: `uv run pytest adserver/tests/test_decision_engine.py -k "exclude" -q`
Expected: FAIL (`TypeError`/unexpected results: kwargs ignored today, so excluded flights still get chosen).

- [ ] **Step 3: Implement the exclusions** in `adserver/decisionengine/backends.py`

Apply each exclusion only when its set is non-empty, so no-exclusion queries stay identical. In the `num_ads` annotation filter, add `& ~models.Q(advertisements__in=self.exclude_ad_ids)` (a conditional aggregate filter is compiled on the joined row, without a subquery). In both `select_ad_for_flight`, chain `.exclude(pk__in=self.exclude_ad_ids)` on `candidate_ads` (probabilistic, both forced and normal branches) and on the naive queryset.

- [ ] **Step 4: Run the engine tests**

Run: `uv run pytest adserver/tests/test_decision_engine.py -q`
Expected: all pass, including the unchanged `test_database_queries_made`.

- [ ] **Step 5: Pre-commit and commit**

```bash
uv run pre-commit run -a
git add adserver/decisionengine/backends.py adserver/tests/test_decision_engine.py
git commit -m "Let decision backends exclude flights and ads already chosen"
```

---

### Task 2: Batch decisions endpoint

**Files:**
- Modify: `adserver/api/views.py` (refactor `AdDecisionView.get`, add `sticky` kwarg to `_prepare_response`, add `AdDecisionsView`)
- Modify: `adserver/api/serializers.py` (add `AdDecisionsSerializer`)
- Modify: `adserver/api/urls.py` (route `decisions/`, name `decisions`)
- Modify: `config/settings/base.py` (`CORS_URLS_REGEX = r"^/api/v1/(decisions?|similar-.*)/$"`; add `ADSERVER_DECISIONS_MAX_PLACEMENTS` next to the other `ADSERVER_*` decision settings)
- Modify: `docs/user-guide/api.rst` (`.. autoclass:: adserver.api.views.AdDecisionsView` right after the `AdDecisionView` entry, same heading style)
- Test: `adserver/tests/test_api.py` (new class `AdDecisionsApiTests(BaseApiTest)` after `AdDecisionApiTests`)

**Interfaces:**
- Consumes: Task 1 backend kwargs `exclude_flights`, `exclude_ads`.
- Produces:
  - `AdDecisionView._query_params_to_data(self, request) -> dict`: the current body of `AdDecisionView.get` minus the `decision()` call; `get` becomes `return self.decision(request, self._query_params_to_data(request))`.
  - `AdDecisionView._prepare_response(..., sticky=True)`: when `sticky` is false, skip both the sticky cache read and write.
  - `AdDecisionsSerializer(AdDecisionSerializer)`: same fields; `validate_placements` adds the cap (`settings.ADSERVER_DECISIONS_MAX_PLACEMENTS`) and unique `div_id` checks. Task 3 swaps its `placements` child serializer.
  - `AdDecisionsView(AdDecisionView)`: overrides `decision(self, request, data)`; URL name `api:decisions`. Its docstring documents GET and POST with `.. http:get:: /api/v1/decisions/` / `.. http:post::` blocks like the parent, including: one result per slot in request order, empty item shape, slot cap, unique div ids, request order decides priority between slots, per-slot `priority` does not reorder slots, sticky decisions not applied, a slot refresh must re-request the whole batch.

Decision algorithm for `AdDecisionsView.decision` (resolve publisher, permission check, `url`, page `keywords` (emptied when not `allow_api_keywords`), `campaign_types`, `rotations`, `forced`, `paid_eligible` exactly as the parent does):

```
used_flights, used_ads = set(), set()
for i, slot in enumerate(placements):
    common = dict(request=request, placements=[slot], publisher=publisher,
                  keywords=<slot keywords, Task 3; page keywords for now>,
                  campaign_types=..., url=url, placement_index=i,
                  ad_slug=force_ad, campaign_slug=force_campaign)
    backend = backend_class(**common, exclude_flights=used_flights, exclude_ads=used_ads)
    ad, _ = backend.get_ad_and_placement()
    if not ad and used_flights:
        backend = backend_class(**common, exclude_ads=used_ads)
        ad, _ = backend.get_ad_and_placement()
    if ad:
        used_flights.add(ad.flight_id); used_ads.add(ad.pk)
    item = self._prepare_response(ad=ad, placement=slot, publisher=publisher,
                                  keywords=backend.keywords, url=url, forced=forced,
                                  paid_eligible=paid_eligible, rotations=rotations,
                                  sticky=False)
    items.append(item or {"div_id": slot["div_id"]})
return Response({"decisions": items})
```

- [ ] **Step 1: Write the failing tests** in `adserver/tests/test_api.py`

```python
class AdDecisionsApiTests(BaseApiTest):
    def setUp(self):
        super().setUp()
        self.url = reverse("api:decisions")
        self.publisher.allow_multiple_placements = True
        self.publisher.save()
        self.flight2 = get(Flight, live=True, campaign=self.campaign, sold_clicks=1000, cpc=1.0)
        self.ad2 = get(Advertisement, slug="ad2-slug", name="ad2", link="http://example.com",
                       image=None, live=True, flight=self.flight2)
        self.ad2.ad_types.add(self.ad_type)
        self.query_params = {
            "publisher": self.publisher.slug,
            "div_ids": "a|b",
            "ad_types": f"{self.ad_type.slug}|{self.ad_type.slug}",
        }
        self.data = {
            "publisher": self.publisher.slug,
            "placements": [
                {"div_id": "a", "ad_type": self.ad_type.slug},
                {"div_id": "b", "ad_type": self.ad_type.slug},
            ],
            "user_ua": self.user_agent,
            "user_ip": self.ip_address,
        }

    def decisions(self, resp):
        self.assertEqual(resp.status_code, 200, resp.content)
        return resp.json()["decisions"]

    def flight_id(self, item):
        return Advertisement.objects.get(slug=item["id"]).flight_id
```

Tests (assertions as stated):
- `test_two_slots_two_flights`: 10 GETs; each: `[d["div_id"] for d in items] == ["a", "b"]`, both have `"id"`, `flight_id(a) != flight_id(b)`.
- `test_post_two_slots`: same over POST with `self.data` (JSON).
- `test_fallback_other_creative_same_flight`: `flight2.live = False`; add `ad3` (slug `ad3-slug`, live, `self.ad_type`) to `self.flight`; 10 GETs: both filled, ids differ, same flight id.
- `test_fallback_no_creative_left`: `flight2.live = False`; GET: `items[1] == {"div_id": "b"}`; `Offer.objects.filter(div_id="b", advertisement=None).count() == 1`; `Offer.objects.filter(div_id="a").exclude(advertisement=None).count() == 1`.
- `test_offers_per_slot`: GET; `Offer.objects.count() == 2`; each div id has one offer whose `advertisement.slug` equals the item `id`.
- `test_multiple_placements_not_allowed`: `allow_multiple_placements = False`; GET: slot a filled, `items[1] == {"div_id": "b"}`.
- `test_validation`: GET without `div_ids`/`ad_types` gives 400; GET `div_ids=a|a` gives 400; with `@override_settings(ADSERVER_DECISIONS_MAX_PLACEMENTS=2)` (or `with override_settings`) three slots give 400 and two slots give 200.
- `test_unauth_permissions`: unauth GET gives 401; with `unauthed_ad_decisions=True` gives 200 with 2 items.
- `test_jsonp`: GET with `format=jsonp&callback=cb`: `resp.content.startswith(b"cb(")` and `b'"decisions"' in resp.content`.
- `test_sticky_cache_ignored`: `cache_ads=True`, `override_settings(ADSERVER_STICKY_DECISION_DURATION=5)`; two GETs: flights differ within each response; the slot-a nonces of the two responses differ. `cache.clear()` at the end.
- `test_campaign_type_fall_through`: `self.campaign.campaign_type = PAID_CAMPAIGN`; `flight2` moved to a new campaign `get(Campaign, campaign_type=HOUSE_CAMPAIGN, advertiser=self.advertiser1, publisher_groups=[self.publisher_group])`; 10 GETs: slot a is `ad-slug`, slot b is `ad2-slug`.
- `test_takeover_flight`: `flight2.takeover = True`; 10 GETs: slot a is `ad2-slug`, slot b is `ad-slug`.
- `test_mixed_ad_types`: `other_type = get(AdType, slug="y")`; `ad_types=f"{self.ad_type.slug}|y"`: slot a filled, `items[1] == {"div_id": "b"}`.
- `test_cors_headers`: like `AdDecisionApiTests.test_get_cors_headers` (decorated with `CORS_ALLOW_ALL_ORIGINS=False`, `CORS_ALLOWED_ORIGINS=["https://www.example.com"]`, `unauthed_ad_decisions=True`): allowed origin echoed in `Access-Control-Allow-Origin`, `https://evil.example.com` gets no header.

- [ ] **Step 2: Run to verify they fail**

Run: `uv run pytest adserver/tests/test_api.py -k AdDecisionsApiTests -q`
Expected: FAIL with `NoReverseMatch: 'decisions'`.

- [ ] **Step 3: Implement serializer, view, URL, settings and docs entry** as described in Interfaces.

- [ ] **Step 4: Run the API tests**

Run: `uv run pytest adserver/tests/test_api.py -q`
Expected: all pass, `AdDecisionApiTests` untouched.

- [ ] **Step 5: Pre-commit and commit**

```bash
uv run pre-commit run -a
git add adserver/api config/settings/base.py docs/user-guide/api.rst adserver/tests/test_api.py
git commit -m "Add a batch decision API that never shows the same flight twice on a page"
```

---

### Task 3: Per-slot keywords

**Files:**
- Modify: `adserver/api/serializers.py` (module function for keyword normalization, `AdDecisionsPlacementSerializer`, `AdDecisionsSerializer.placements`)
- Modify: `adserver/api/views.py` (`AdDecisionsView.get`, slot keywords in `AdDecisionsView.decision`, docstring)
- Test: `adserver/tests/test_api.py` (`AdDecisionsApiTests`)

**Interfaces:**
- Consumes: `AdDecisionView._query_params_to_data`, `AdDecisionsSerializer`, `AdDecisionsView` from Task 2.
- Produces:
  - `normalize_keywords(keywords: list[str] | None) -> list[str]` in `adserver/api/serializers.py`: lowercase, strip, drop blanks, first 20. `AdDecisionSerializer.validate_keywords` calls it (same behavior as today).
  - `AdDecisionsPlacementSerializer(AdPlacementSerializer)` with `keywords = serializers.ListField(child=serializers.CharField(allow_blank=True), max_length=100, required=False)` and `validate_keywords` using `normalize_keywords`. Only `AdDecisionsSerializer` uses it; `AdPlacementSerializer` is unchanged.
  - `AdDecisionsView.get`: `data = self._query_params_to_data(request)`, then split `placement_keywords` on `|` and each entry on `,`, setting `placement["keywords"]` for entries that have at least one keyword; extra entries ignored.
  - In `decision`, slot keywords = `list(dict.fromkeys(page_keywords + slot.get("keywords", [])))`, with slot keywords dropped when `publisher.allow_api_keywords` is false.

- [ ] **Step 1: Write the failing tests** in `AdDecisionsApiTests`

Shared setup for these tests: `self.flight.targeting_parameters = {"include_keywords": ["paris"]}`, `self.flight2.targeting_parameters = {"include_keywords": ["lyon"]}`, both saved.

- `test_get_placement_keywords`: GET with `placement_keywords="lyon|paris"`; 10 times: slot a is `ad2-slug`, slot b is `ad-slug`; `Offer.objects.filter(div_id="a").first().keywords` contains `"lyon"` and not `"paris"`.
- `test_post_placement_keywords`: same over POST with `"keywords": ["lyon"]` / `["paris"]` inside the placements.
- `test_page_and_slot_keywords_combine`: page `keywords="lyon"`, `placement_keywords="|paris"`: slot b's offer keywords contain both `"lyon"` and `"paris"`; slot a is `ad2-slug`.
- `test_untargeted_flight_shows_once`: `self.flight2.targeting_parameters = {}` (untargeted), three slots `div_ids=a|b|c`, `placement_keywords="paris|lyon|"`; 10 GETs: flight ids of filled items are unique.
- `test_placement_keywords_ignored_without_allow_api_keywords`: `allow_api_keywords=False`; GET `placement_keywords="lyon|paris"`: both items are empty (`{"div_id": ...}`), since both flights are keyword-targeted.
- `test_placement_keywords_parsing` (Review Focus): `placement_keywords=" LYON , |Paris||extra|"`: 200, slot a is `ad2-slug`, slot b is `ad-slug`.
- `test_single_decision_ignores_placement_keywords`: POST `reverse("api:decision")` with page `"keywords": ["paris"]` and one placement carrying `"keywords": ["lyon"]`; 10 times: 200 and `id == "ad-slug"` (the lyon-targeted `ad2-slug` is never served).

- [ ] **Step 2: Run to verify they fail**

Run: `uv run pytest adserver/tests/test_api.py -k "placement_keywords or slot_keywords or untargeted" -q`
Expected: FAIL (slot keywords ignored, targeted flights not served).

- [ ] **Step 3: Implement** as described in Interfaces; update the `AdDecisionsView` docstring with `placement_keywords` (GET) and placement `keywords` (POST).

- [ ] **Step 4: Run the full API and engine tests**

Run: `uv run pytest adserver/tests/test_api.py adserver/tests/test_decision_engine.py -q`
Expected: all pass.

- [ ] **Step 5: Pre-commit and commit**

```bash
uv run pre-commit run -a
git add adserver/api adserver/tests/test_api.py
git commit -m "Let each slot of a batch decision add its own keywords"
```

---

### Task 4: Full CI run

**Files:** none (fix-ups only if something fails)

- [ ] **Step 1: Run tox**

Run: `tox` (from `fork/ethical-ad-server`; envs `coverage`, `styles`, `migrations`, `docs`)
Expected: all envs pass. `docs` proves the new docstring renders; `migrations` proves no model change slipped in.

- [ ] **Step 2: Fix and commit any failure** with a one-line message describing the fix.

---

### Task 5: Local end-to-end check with the test site

**Files (in `/Users/alexandre/projects/freelance/citizenkid/test-site`, separate git repo):**
- Modify: `scripts/seed_demo_rotation.py` (demo data, publisher slug)
- Modify: `src/App.tsx` (batch fetch helper, tab 3 switched to one batch call, new tab 4)
- Modify: `docs/cdc-validation.md` (point 4 and point 5 table), `docs/api-affichage-ethical-ad-server.md` (new endpoint section and scenario rows)

**Interfaces:**
- Consumes: `/api/v1/decisions/` (Tasks 2 and 3).
- Produces (front): `fetchDecisions(slots: {divId: string; keywords?: string}[], pageKeyword?: string): Promise<Ad[]>` in `src/App.tsx`, calling GET `/api/v1/decisions/` with `div_ids`, `ad_types` (all `pave-600-x-500`), `placement_keywords`, `keywords`, and returning `decisions` in slot order.

- [ ] **Step 1: Commit the test-site's current state first** (approved by Alexandre)

```bash
cd /Users/alexandre/projects/freelance/citizenkid/test-site
git add README.md src/App.tsx vite.config.ts docs scripts
git status --short   # .env must remain untracked
git commit -m "Save the current test site, seed scripts and CDC docs"
```

- [ ] **Step 2: Start the fork's stack**

From `fork/ethical-ad-server`: `docker compose up -d`, then `docker compose logs postgres | tail -20` (must show "ready to accept connections", no "database files are incompatible"), then `docker compose exec django uv run python manage.py migrate`. The compose project name is `ethical-ad-server`, so it reuses the same Postgres volume as the root checkout.
Expected: `curl -s -o /dev/null -w "%{http_code}" localhost:5000/` prints 200 or 302.

- [ ] **Step 3: Pick the publisher slug**

Run in `docker compose exec -T django uv run python manage.py shell`: `Publisher.objects.filter(slug__in=["citizenkid", "citizenkidcom"]).values("slug", "unauthed_ad_decisions", "allow_api_keywords", "allow_multiple_placements")`.
Use the slug that exists (if both, the one `App.tsx` uses) in the seed script and in `App.tsx`'s `PUBLISHER`.

- [ ] **Step 4: Extend the seed**

In `seed_demo_rotation.py`: make the publisher slug a constant (Step 3 value) used for `allow_multiple_placements=True`; add, under keyword `demodiversity`, campaign `demo-diversity` (house), flights `demodiversity-newsletter` and `demodiversity-ebox` (`prioritize_ctr=False`), two creatives each cloned with `clone_ad`: `demodiversity-newsletter-a` (TAPS), `demodiversity-newsletter-b` (PPSL), `demodiversity-ebox-a` (WOLF), `demodiversity-ebox-b` (TAPS). Print the four slugs. Run it twice (idempotent) with the command in its docstring, from `fork/ethical-ad-server`.

- [ ] **Step 5: Verify the API directly**

Run 30 GETs on `localhost:5000/api/v1/decisions/?publisher=<slug>&div_ids=s1|s2&ad_types=pave-600-x-500|pave-600-x-500&keywords=demodiversity` and parse with `python3 -I -c` (no `jq`): count draws where both ids share the same `demodiversity-<flight>-` prefix.
Expected: 0 duplicates, every draw has 2 ids, both flights appear in slot `s1` over the 30 draws.
Also one GET with `placement_keywords=strasbourg|paris|lyon` and three `pave-600-x-500` slots: the cities served match the single-slot tab.

- [ ] **Step 6: Update the test-site page**

- Tab 3 "Multi-emplacements": one `fetchDecisions(CITIES.map((city, i) => ({divId: `slot-${i}`, keywords: city.keyword})))` call; text says 3 slots = 1 request, no duplicate flight.
- New tab 4 "Sans doublon": two `Pave` stacked (sidebar-like) filled by `fetchDecisions([{divId: "slot-1"}, {divId: "slot-2"}], "demodiversity")`, a reload button, and a "Tirer 30 fois" button that runs 30 batch calls and shows per-slot counts by flight (flight = slug prefix `demodiversity-newsletter` / `demodiversity-ebox`) plus "doublons : N".

Run: `npm run build`
Expected: `tsc --noEmit` and `vite build` succeed.

- [ ] **Step 7: Check through the Vite proxy**

Run `npm run dev` in the background, then `curl -s "localhost:5173/api/v1/decisions/?publisher=<slug>&div_ids=s1|s2&ad_types=pave-600-x-500|pave-600-x-500&keywords=demodiversity"`.
Expected: JSON with two decisions from different flights. Leave the dev server running for Alexandre to open http://localhost:5173 (tab 4).

- [ ] **Step 8: Update the test-site docs**

`docs/cdc-validation.md` point 4: possible in 1 request via `/api/v1/decisions/`, no duplicate flight, demo tabs 3 and 4; point 5 table: "Plusieurs slots en 1 requete (SRA)" becomes covered. `docs/api-affichage-ethical-ad-server.md`: new section for `/api/v1/decisions/` (params, `placement_keywords`, response, empty item, fallback rule) and updated scenario table rows for tabs 3 and 4.

- [ ] **Step 9: Commit the test-site changes**

```bash
git add scripts/seed_demo_rotation.py src/App.tsx docs
git commit -m "Demo the batch decision API with one request per page and no duplicate flight"
```
