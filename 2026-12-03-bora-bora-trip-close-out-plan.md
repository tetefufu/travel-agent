# Bora Bora / California Trip — Close-Out Plan

## Context

St. Regis Bora Bora is booked and partially paid (confirmation #75234470, Overwater Deluxe Otemanu Villa, **Sun 09 May – Fri 14 May 2027**, 1,466,243 XPF total). This is the first hard date anchor for the whole trip. Everything else — the California leg, every flight, the output HTML — was researched against an earlier placeholder date (the itinerary logic was built around a "cheapest week" index, not these real dates) and now needs to be reconciled against it.

Separately, `todo.txt` has a backlog of flight research/booking items, a routing question (drive vs. fly between SF and LA), an unresolved St. Regis email (late-arrival transfer policy + a rate discrepancy on an already-charged prepayment), and a stale output file (`bora-bora.html` still presents the hotel as an open comparison at the wrong dates, and `index.html`'s cost pill is a rough placeholder).

Goal: go from "hotel booked, everything else loose" to "every leg has a real fare, California hotels are booked, the site reflects reality" — in phases, so each phase can be reviewed before moving to booking/spending money.

## Routing decision (confirming before I plan around it)

Resolving the open todo item "drive back to SFO/LAX or fly back": **fly DXB→LAX (international) → LAX→SFO (domestic hop) → one-way rental car SF→Carmel/Big Sur→Santa Barbara→LA (matches the already-locked itinerary direction) → fly LAX→PPT→BOB**. This avoids a round-trip car rental (no need to drive back up to SF) and reuses the LAX→SFO fare already found (~480 AED pp one-way). This is what I understood from your answer — flag it now if you meant something else, since the rest of the plan (and the exact dates in Phase 1) depends on this order.

## Phases

### Phase 1 — Lock the exact calendar — done 2026-12-03
Back-solve exact dates for every leg from the two fixed anchors: the locked 17-day skeleton (4 nights SF, 1 Carmel/Big Sur, 1 Santa Barbara, 3 LA, 5 Bora Bora) in `bora bora/research-decisions.md`, and the real Bora Bora dates (09–14 May 2027). Produces a day-by-day date list: DXB departure, LAX arrival, SFO hop, each hotel's check-in/out, LAX→PPT departure, BOB→PPT→LAX/DXB return. Needed before any fare search below, since every existing fare (Qatar 3F/3E in `Flight Leg options.txt`, the LAX-SFO fare) was priced against placeholder dates.

### Phase 2 — DXB ↔ LAX (international backbone) — done 2026-12-04
Re-verify the existing Qatar research against the real dates: business fare (route 3F, ~21,720 AED pp, direct from qatarairways.com) and economy (route 2C/3E, cheapest ~15,400 AED combo). Confirm both still price out the same for the actual travel dates from Phase 1. Per `preferences.md`, present both economy (default) and business with the price gap — don't just pick one.

### Phase 3 — LAX ↔ SFO (domestic hop) — done 2026-12-04
Re-verified the ~480 AED pp fare already found in `done.txt` against the real date from Phase 1 — see `bora bora/lax-sfo-flights-price-research-2027.csv`. Real anchor-date (1 May 2027) fare is actually cheaper: **345 AED pp** nonstop Alaska economy, superseding the old flat placeholder.

### Phase 4 — California: car + hotels — not started
- Car rental: confirm one-way SF→LA pricing (vs. the round-trip ~2,340 AED/9 days already budgeted) — one-way may carry a drop fee, worth comparing.
- Hotels: nothing is booked yet. `california/research-decisions.md` picked one hotel per base (SF, Carmel/Big Sur, Santa Barbara, LA) and `california/research-decisions.md` itself is marked superseded except for its flight/driving data — re-confirm those hotel picks still hold, then move to booking.

### Phase 5 — LAX ↔ Bora Bora — done 2026-12-04
Verified against the real dates (dep Sun 09 May, return Fri 14 May 2027 — the "~07–08 May" above was a stale placeholder). See `bora bora/lax-ppt-bob-flights-price-research-2027.csv` (±3-day grid, all 3 cabins, both LAX-PPT and PPT-BOB legs).
- Air Tahiti Nui nonstop LAX-PPT at the real anchor dates: Economy AED 3,949 pp, Premium Economy AED 13,473 pp, Business AED 23,804 pp (Business is the cheapest combo in the whole window on the real dates; Economy/PE are each ~AED 100-425 above their window-cheapest).
- United one-stop (via SFO) checked per the todo item: AED 3,784 Economy — only ~4% cheaper than Air Tahiti Nui and 3.5h slower (11h40m vs 8h10m) with a tight 1h22m SFO connection. Not meaningfully better — keeping Air Tahiti Nui nonstop, both for the price-for-convenience trade and to avoid adding a missed-connection point before the next-day PPT-BOB hop.
- New finding, not yet actioned: a Delta/Air France-ticketed codeshare on the same apparent flight is AED 5,098 (PE) / AED 6,312 (Business) cheaper than Air Tahiti Nui's own ticket — worth verifying before booking.
- Buffer-night item: already satisfied, not a separate line — the locked calendar's 1-night-pre/3-nights-post LA split (`research-decisions.md`) exceeds the risk-audit's single buffer-night ask.
- PPT-BOB connection timing: full day's flight-time options captured both directions. No real pressure on the arrival day (flights run 06:35-17:50). On the return day, the latest *safe* BOB-PPT connection is the 18:20/18:30/18:45 arrivals (~2-2.5h before the evening PPT-LAX departure); the actual last nonstop (19:25-20:15) cuts it closer. Still blocked on Phase 6 for the real St Regis boat cutoff time.

### Phase 6 — St. Regis email follow-ups — drafted, not sent
Draft ready at `bora bora/2026-12-04-st-regis-email-draft.txt` (covers member-rate-vs-public-rate, prepay discount, transfer policy, breakfast). Not yet sent.
Two items, both time-sensitive since a prepayment already posted:
- Late-arrival transfer policy (the resort's shared-boat transfer runs on a schedule — ties directly into the Phase 5 connection risk).
- Why the non-member rate priced lower than the quoted member rate — worth chasing given the prepayment already charged.

### Phase 7 — Book — not started
Once Phases 1–6 produce confirmed fares/rates: book DXB↔LAX, LAX↔SFO, LAX↔PPT↔BOB (+ return), and the three California hotels. (St. Regis is already booked — no action there beyond Phase 6.)

### Phase 8 — Update the output — done 2026-12-04
- `bora bora/bora-bora.html`: fix the stale date (currently built around a "31 May" placeholder, not the real 09–14 May booking), replace the hotel "options" framing with the booked confirmation, and fill in final flight costs.
- `index.html`: update the Bora Bora card's cost pill (currently a rough "~120K AED" placeholder) once real total cost is known from Phase 7.
- Tick the buffer-night item from the risk audit into whatever planner/checklist tracks it.

## Verification
- Each phase's fares/rates get sanity-checked against the specific dates from Phase 1 (not reused from stale research) before being treated as final.
- After Phase 8, open `bora bora/bora-bora.html` and `index.html` in a browser to confirm the booked dates, confirmation details, and updated cost pill render correctly per `output.md`'s format (tables only, no prose, pool/rating columns intact).
