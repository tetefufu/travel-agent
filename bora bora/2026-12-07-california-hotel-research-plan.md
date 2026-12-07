# California Road Trip — Additional Hotel Research

## Context

The California leg (`bora bora/bora-bora.html`, `SAKHI_HOTEL_OPTIONS`) already has 2-3 hotel options researched per stop (SF, Sonoma, Carmel, Big Sur, Santa Ynez Valley, LA — 10 nights total). The user wrote a stricter research checklist into `hotels.md` (budget + slightly-above tier, modern bathrooms, high review *count*, 4.5★+ floor, audit the worst reviews for genuine vs one-off problems, prefer newer/larger/branded hotels over small boutiques, hunt for "gems" — great price + 4.8★+ that doesn't look fake) and wants more candidates found under those rules before finalizing picks.

This is a budget-conscious pass for the California stopovers specifically — the established exception to `preferences.md`'s "never recommend budget/mid-range" rule (see memory: `CA_CHEAP_HOTELS` set was already an accepted exception for this exact leg). User confirmed: **total California hotel spend should land 10,000-20,000 AED across all 10 nights** (current cheapest pick per stop already sums to ~16,000 AED, so there's room either direction — new finds should hold inside this band, not blow past it).

Clarified scope:
- **Pilot:** LA first (weakest current coverage — only Waldorf Astoria [luxury] and Montrose [1,117 AED/night, 4.7★, 1357 reviews]). Find 2 new LA candidates under the full criteria, present a comparison, let the user react/refine before scaling.
  - **Pilot outcome (2026-12-07):** Sheraton Universal Hotel and Kimpton Everly Hotel were surfaced (see `bora bora/hotel-research-2026-12-la-pilot.md`). Sheraton passed every numeric filter (4.6★, 2,291 reviews, 466-room Marriott) but was **rejected** once the user saw real traveler photos — basic/generic pool, forgettable corporate-tower building, not the "elegant/stylish" vibe wanted. **Kimpton Everly Hotel confirmed as the LA pick** — rooftop pool, Hollywood building with character, 4.6★/1,143 reviews, $350/night (≈1,285 AED). This is what prompted the style/vibe screen added to the method below — apply it to the remaining 5 stops in the full round, not just LA. Also corrected in passing: both pre-existing LA rows' review counts (987 for Waldorf, 1,432 for Montrose) were a stale copy-pasted `1357` — re-verified live on TripAdvisor.
- **Full round:** all 6 stops, 2-3 new candidates each. Also open to **Airbnb/design-forward houses** (user's words: "Oppenheim Group LA houses type stuff... Selling Sunset life") as a candidate type in the full round, not the LA pilot — most promising at LA, but worth a quick look anywhere a striking architectural rental could beat a hotel on price+wow factor (Sonoma, Big Sur, Carmel all have design-forward rental markets too). This also closes an existing open item in `california/research-decisions.md` ("Airbnb feasibility... not yet researched").
- **Output:** a markdown research report (same pattern as `bora bora/hotel-review-comparison.md`) + a companion CSV of raw rows — not a direct edit to `bora-bora.html` yet. Folding winners into `SAKHI_HOTEL_OPTIONS` is a fast follow-up once the user has picked, not part of this pass.
- This plan document itself gets saved into `bora bora/2026-12-07-california-hotel-research-plan.md` (user's call — that folder already holds the related hotel/review research, e.g. `hotel-review-comparison.md`, `reviews-raw/`), not left only in the ephemeral plan-mode file. **Research does not start yet** — this pass is plan-save only.

## Approach

### Research method (reused for every stop)
For each candidate hotel:
1. **Find candidates** — browser search (Claude-in-Chrome) for 2-3 per stop that are plausibly branded/larger/newer and priced near or under that stop's share of the 10-20k AED total band (SF/LA nights cost more per night than Big Sur/Carmel nights — don't apply a flat per-night number, weight by nights at each stop).
2. **Screen on TripAdvisor** — rating ≥4.5★, review count high enough to trust (hundreds, not a handful). Reject anything below the floor outright.
3. **Audit the worst reviews** — pull the lowest-rated recent reviews (reuse the `hotel-review-score` skill's method: recency + reviewer reliability + relevance to this traveler's actual preferences from `preferences.md` — pool quality, vegetarian food, room/bathroom quality). Classify each hotel's worst complaints as **structural** (hot water, A/C, bedbugs, service, food — recurs across reviewers → avoid) or **one-off** (late checkout gripe, a single family's bad night → still fine).
4. **Bathroom check** — look at bathroom photos specifically; reject anything visibly dated.
5. **Brand/size/age screen** — prefer larger, branded, newer properties over small boutique one-offs, per the new rule; note when no such option exists in that market (e.g. Big Sur genuinely only has boutique/ultra-luxury, same caveat already on record for `CA_CHEAP_HOTELS`).
6. **Gem flag** — call out anything 4.8★+ with a price that still looks real (high review count, not inflated).
7. **Style/vibe screen (added after LA pilot, 2026-12-07)** — check **real traveler photos**, not just the hotel's own management gallery, for pool and property character before shortlisting:
   - Reject anything with a generic/basic-looking pool (standard-issue sunbeds, no distinct design) even if ratings are fine — a mediocre pool is worse than no pool.
   - Reject generic corporate-tower buildings; prefer properties with visible architectural/design character.
   - The bar is "where elegant, stylish people would stay," not just numerically 4.5★+ — ratings and review count are a pre-filter, not sufficient alone. (Sheraton Universal Hotel cleared every numeric filter — 4.6★, 2,291 reviews, branded, large — but failed this screen and was rejected; see LA outcome below.)

### Execution shape
- **Pilot (LA):** do this one directly, in this session — it's 2 hotels, fast, and needs to land in front of the user before anything scales.
- **Full round (6 stops):** once the user signs off on the pilot's output/approach, dispatch via parallel subagent forks — one per stop (or 2 stops per fork to limit concurrency), each running the same method via Claude-in-Chrome. Cap concurrency at ~3 simultaneous forks: the Bora Bora 4-hotel review pass hit an account-level browser session rate limit running too many forks at once (`bora bora/hotel-review-comparison.md`) — same risk applies here.
- Track a running total against the 10-20k AED band as candidates come in; flag explicitly if a stop's new picks would push the whole-trip total out of range.

### Files touched (once research actually starts — not this pass)
- New: `bora bora/hotel-research-2026-12.md` — narrative report, one comparison table per stop (existing options + new candidates), same structure as `bora bora/hotel-review-comparison.md`.
- New: `bora bora/hotel-research-2026-12.csv` — one row per candidate hotel (existing + new), columns matching `hotels.md`'s schema intent: `Stop, Hotel, Nights, Rate_AED, TripAdvisor_Rating, TripAdvisor_ReviewCount, Branded(Y/N), Est_Age, Bathroom_Modern(Y/N), Worst_Review_Theme, Structural_or_OneOff, Verdict`.
- Not touched this pass: `bora bora/bora-bora.html` (`SAKHI_HOTEL_OPTIONS`) — updated later, once the user picks winners from the report.

## Verification
- Markdown report renders/reads cleanly and every hotel listed has a working TripAdvisor URL (spot-check a few links resolve).
- CSV row count matches: 2 new LA candidates (pilot) + 2-3 new candidates × 6 stops (full round, LA's full-round count = pilot count, not double-researched).
- Running total of cheapest viable pick per stop recomputed at the end and checked against the 10,000-20,000 AED band; call out explicitly if it falls outside.
