# Bora Bora site: skip-California option, flight research queue, cheaper hotel, payment tooltip fix

_Plan drafted 2026-12-05. Not started — implementation pending._

## Context

`bora bora/bora-bora.html` is a live JS budget calculator for a fixed Dubai → California → Bora Bora 2027 trip. California is currently mandatory — baked into the flight routing (`FLIGHTS[].group`), the day-by-day itinerary, and the hotel cost tables — with no way to see what the trip costs without it. The user wants to compare: skip California entirely, see if a better (cheaper, or nicer-cabin) direct DXB→Bora Bora flight brings total cost down, and whether a less-than-ultra-luxury hotel (beyond the Westin that's already there) helps too. They also want the "monthly savings" tooltip reworded for clarity.

Research done so far found a real gap: every non-California (direct DXB→PPT) flight fare in the repo is an old, one-way, wrong-month sample (April 2026 scrape) — none apply to the real 1–17 May 2027 dates, and the one live attempt at April 2027 data failed. Per user instruction, no further web research happened during planning — the searches are queued below to run one at a time in implementation.

## 1. Research queue (run one at a time, each result reviewed before moving to the next)

For each: round trip, 1 May 2027 out / 17 May 2027 back (or closest bookable dates), DXB origin, ending at Bora Bora (BOB) via Papeete (PPT). Capture per-passenger AED price, airline, routing/stops, and source.

1. **Economy** — direct-ish DXB→PPT→BOB (no California stop), e.g. Air France via Paris. Real quote for the actual dates.
2. **Premium Economy** — same routing, same dates.
3. **Business** — same routing, same dates.
4. **Alternate hub check** — `research-decisions.md` flagged a DXB→Auckland (AKL)→PPT routing as worth checking but never quoted. Try it for whichever cabin class the Paris routing is weakest in (likely Business, where one-stop AKL options sometimes beat Paris).
5. If live/date-specific quotes aren't obtainable through search/fetch, fall back to re-running `scrape_flights.py` (extend it for the DXB-PPT route) or a Claude-in-Chrome live check against an airline/OTA site for the exact dates — flag clearly in the UI as "verified via live site check on [date]" vs "search estimate."
6. **St. Regis Bora Bora on-site dining costs** — real per-person lunch and dinner prices (not breakfast, that's confirmed included) at its restaurants, for the §3 meals breakdown below.

Each result gets added to `FLIGHTS` as a new `group: 4` entry (see §2) only once verified — don't wire up a cabin-class option in the UI with unverified numbers.

## 2. `bora-bora.html` changes

**Skip-California toggle (cost-only, not a full itinerary rewrite — per user's choice):**
- Add a checkbox (same pattern as existing `#bufferNight`/`#extraHop`, `bora-bora.html:138-146`) in the Flights `<details>` block, e.g. `#skipCA`.
- New `FLIGHTS` entries with `group: 4` (direct DXB↔PPT↔BOB, no CA hop) — one per verified cabin class from §1. Follows the existing `{id, group, label, total}` shape (`bora-bora.html:290-332`).
- In `updateBudget()` (`bora-bora.html:588-695`): when `group === 4` or `#skipCA` is checked, skip adding `caHotelTotal`, `caMisc`, `bufferCost`, and the LAX↔SFO hop cost to `total` — zero those cost-table rows instead of hiding them, so the summary table stays visibly consistent (row shows "0 AED — California skipped").
- Leave `renderItinerary()`/`GENERIC_DAYS`/`FAMILY_OVERRIDES`/`LOC_FOR_DAY` untouched per the user's "cost-only" choice — itinerary text still shows the California days; this is a known, accepted inconsistency when the toggle is on (worth a one-line footer note, e.g. "itinerary above still shows the California leg — this total excludes it").
- Hide the CA hotel `<details>` block and the hop/buffer checkboxes when `#skipCA` is checked (reuse the `.show`/`display:none` class-toggle pattern already used for `#hopRow`/`#tahitiSelect`, `bora-bora.html:78-79, 603-618`).
- Add 1-2 `assertEq` lines to `selfTest()` (`bora-bora.html:699-738`) covering the skip-CA total calc, consistent with how `bufferNight` was tested.

**New hotel option — InterContinental Le Moana:**
- Add to `BB_HOTEL_OPTIONS` (`bora-bora.html:362-367`): `{key:'icmoana', name:'InterContinental Le Moana', sub:'5 nights, Overwater Bungalow — no plunge pool, no review-score data yet'}`.
- Add its verified rate (~5,205 AED/night, 10–15 May 2027 week) into `BB_RATES`/fallback alongside the other hotels (`bora-bora.html:199-216`), same lookup-by-week pattern.
- Footer note already lists caveats per hotel (`bora-bora.html:687-694`) — add one sentence flagging IC Le Moana has no review-score data in this repo yet (unlike St Regis/Four Seasons/Westin/Conrad, which do per `hotel-review-comparison.md`).

**Payment tooltip rewording:**
- Current: `monthsUntilDeadline()` (`bora-bora.html:345-350`) counts calendar months to March 2027 and the tooltip says "(${monthsLeft} mo left to Mar 2027)" (`bora-bora.html:683`).
- Change to explicit payment-count framing: "4x payments, Dec 2026 – Mar 2027 inclusive" instead of "X months left to Mar". Compute the inclusive month count the same way (keep `monthsUntilDeadline()`'s math, since today is Dec 2026 and deadline is Mar 2027 → 4 inclusive months) but change the label string at line 683 from `(${monthsLeft} mo left to Mar 2027)` to something like `(${monthsLeft}x payments, Dec 2026–Mar 2027 inclusive)`. Verify the inclusive count is actually 4 (Dec, Jan, Feb, Mar) rather than the current exclusive "months until" math, which may currently return 3 — fix the off-by-one if needed so the label is accurate, not just reworded.

## 3. Bora Bora meals estimate — breakfast adjustment + itemized breakdown

**Current state:** `BB_MEALS_EST = 6881` AED (`bora-bora.html:255`) is a single flat, unbroken-out "resort/fine dining estimate for 5 nights," added silently into the activities total (`computeActivitiesCost`, `bora-bora.html:561`) and shown in the Activities expander as one opaque note line (`populateActivities()`, `bora-bora.html:471-480`): `+ 6,881 AED estimated resort/fine dining for 5 nights — included in total, not itemised above.` The "9,267 AED" figure the user is looking at is this 6,881 + the 2,386 AED of default-checked activities (glass-boat 551 + jet ski 734 + spa 1,101).

**New information:** the booked St. Regis stay (Conf #75234470) includes breakfast. `BB_MEALS_EST` was built with no breakfast/lunch/dinner split and predates this fact, so it's currently double-counting breakfast that's already paid for in the room rate.

**Research queue item (next, one at a time per the research queue in §1):** real per-person lunch and dinner costs at St. Regis Bora Bora's on-site restaurants (Lagoon by Jean-Georges, St. Regis Café/other outlets) — looking for a believable per-meal AED figure, not a flat guess. `deep-research-bora-bora.md:36` has one adjacent data point (a full-day lagoon tour's included motu lunch at US$179.81pp) but that's an excursion lunch, not resort dinner pricing — doesn't substitute for real restaurant menu/pricing research.

**Changes to `bora-bora.html` once that research lands:**
- Replace the single `BB_MEALS_EST` constant with three named components (breakfast / lunch / dinner), each a per-person-per-night AED figure, matching the existing per-hotel-rate structure style (`BB_RATES`, `bora-bora.html:199-214`).
- Breakfast cost = 0 AED when the selected hotel is `stregis` (booking confirmed breakfast-inclusive) — for the other hotel options (`fourseasons`, `westin`, `icmoana`, `split`), breakfast inclusion is unresearched/unconfirmed, so keep the current flat placeholder behavior for those until checked, and flag that explicitly rather than assuming the same deal applies.
- In `populateActivities()`, replace the single flat note line with an itemized breakdown — one row per meal type (e.g. "Breakfast — included" / "Lunch — X AED × 5 nights × 2" / "Dinner — Y AED × 5 nights × 2"), styled consistently with the `.opt-row` activity rows above it, recomputed in `updateBudget()`/`computeActivitiesCost()` alongside the hotel selection so it updates live if the hotel radio changes.
- Add the new meals breakdown to the footer sourcing note (`bora-bora.html:687-694`) the same way other estimate caveats are listed.

## Verification

- Open `bora bora/bora-bora.html` in a browser (or via Claude-in-Chrome) and manually: toggle "skip California" and confirm the total/cost-table rows zero out correctly and the sticky total updates; select the new IC Le Moana hotel radio and confirm price updates; check the monthly-payment tooltip text reads the new wording with the correct payment count; confirm the meals breakdown shows breakfast as included (0 AED) for St Regis and the lunch/dinner line items update the total correctly.
- Run the page's existing `selfTest()` (check browser console for assertion errors) after adding the new assertions.
