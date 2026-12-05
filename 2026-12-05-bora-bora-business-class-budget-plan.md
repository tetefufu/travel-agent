# Bora Bora: fix the funding math, switch to the cheapest Business fare, lock a Business scenario

_Plan drafted 2026-12-05._

## Context

The trip reads as unaffordable and is causing arguments at home. Reconciling
`bora bora/bora-bora.html` against `bora bora/finance.txt`, `bora bora/Flight Leg options.txt`
and the booking confirmation in `bora bora/updates-2026-12/updates dec 2026.txt` shows the
affordability problem was mostly a reporting problem, plus one overpriced flight default.

**The calculator overstates the monthly ask by ~46%.** `updateBudget()`
(`bora-bora.html:678`) computes `shortfall = total - ALREADY_ALLOCATED` (27,000) and never
accounts for the **St. Regis prepayment of 1,402,592 XPF (~49,103 AED) charged 24 Nov 2026**.
`monthsUntilDeadline()` (`bora-bora.html:345-350`) also uses exclusive month math against a
March deadline, returning 3. The page shows ~25,933 AED/month each for a trip whose real ask is
~10,909/month household.

**The prepayment came out of the holiday fund** (user-confirmed), so it must not be subtracted
twice — the fund and the prepayment are the same money. Fund balance today is ~27,000.

**The flight default is 7,190 AED too expensive.** `populateFlights()` defaults to Qatar `3F`
(55,040) at `bora-bora.html:444`, but `Flight Leg options.txt:109` already ranks **Turkish `3U`
at 47,850** as the cheapest Business on the real locked dates — same cabin, same dates, both
one-stop (IST vs DOH), both verified direct from the airline on 2026-12-04
(`Flight Leg options.txt:117`). Emirates `3B` is the only nonstop Business at 70,300.

**Settled constraints — these close off the cuts previously considered:**
- **Business class on DXB↔LAX.** Economy and Premium Economy are both rejected. Keep the Tahiti
  legs in Economy per the existing convention at `Flight Leg options.txt:110`.
- **California stays** (10 nights). 48 hours of flying for 5 nights doesn't stand up. This
  supersedes `2026-12-05-bora-bora-skip-california-plan.md` — **do not implement that plan's §1
  research queue or §2 skip-California toggle.**
- **California hotels drop to the 4.7★ set.** `CA_CHEAP_HOTELS` (`bora-bora.html:243-249`) is
  10,369 vs 44,221 for the luxury picks — this is what pays for Business.
- **Flights are fronted from savings outside the holiday fund** and booked in January to hold
  the 47,850 fare, then repaid from the monthly savings.

**Outcome intended:** a correct funding model, the cheapest Business fare as the default, and
the remaining trade-offs visible as presets so both people decide from the same screen.

## Target scenario

| | AED |
|---|---|
| **Turkish `3U` Business DXB↔LAX** (1 stop IST, verified) | 47,850 |
| LAX↔PPT↔BOB economy (`atn-y`) + LAX→SFO hop | 11,068 |
| St. Regis 5 nights — booked, prepaid, untouched | 51,335 |
| Bora Bora activities (default 3) + dining est. | 9,267 |
| California hotels — the 4.7★ `CA_CHEAP_HOTELS` set | 10,369 |
| California car/meals/activities + one-way drop fee | 11,665 |
| **Total** | **141,554** |

## Funding model (replaces the broken one)

Two buckets, not one deadline — this is the structural fix:

- **Book in January** (fronted from outside savings, repaid monthly): flights **58,918**.
- **Pay at the trip, May 2027:** St. Regis balance ~2,228 (1,466,243 − 1,402,592 XPF) +
  CA hotels 10,369 + CA misc 11,665 + activities/dining 9,267 = **33,529**.

Remaining to find: `141,554 − 49,103 paid = 92,451`, less 27,000 in the fund = **65,451**.
Over Dec–May (6 months): **~10,909/month household** (~5,454 each). That is ~2,900/month above
the 8,000 in `finance.txt` — a deliberate, accepted overage for Business class.

## Changes

All in `bora bora/bora-bora.html`. No new files, no new dependencies.

### 1. Default to the cheapest Business fare (one line, 7,190 AED)

Change the default at `bora-bora.html:444` from `f.id==='3F'` to `f.id==='3U'`. The `3U` row
already exists (`bora-bora.html:318`) and the dropdown is already price-sorted
(`bora-bora.html:439`) — nothing else needed.

### 2. Funding math (highest value — most of the perceived problem)

- Add `const BB_PREPAID = 49103;` beside `ALREADY_ALLOCATED` (`bora-bora.html:343`), with a
  sourcing comment citing the 1,402,592 XPF charge of 24 Nov 2026 at the file's existing
  XPF→USD→AED rate (0.00954 / 3.67), in the style already used at `bora-bora.html:209-212`.
- Replace the hardcoded `ALREADY_ALLOCATED` with a **number input for the current fund balance**,
  defaulting to 27000. A stale constant is part of how this drifted unnoticed.
- Rework the shortfall (`bora-bora.html:678`) to:
  `remaining = total - BB_PREPAID`, then `shortfall = Math.max(0, remaining - fundBalance)`.
  **Do not also subtract a separate allocation** — the prepayment was paid from the fund.
  Apply `BB_PREPAID` only when the booked week *and* St. Regis are selected; on any other
  week/hotel it isn't part of that total.
- Set `SAVINGS_DEADLINE` to `new Date(2027, 4, 1)` (May, the departure) and make
  `monthsUntilDeadline()` inclusive → 6 for Dec–May. Reword the tooltip
  (`bora-bora.html:683`) to the payment-count framing drafted in
  `2026-12-05-bora-bora-skip-california-plan.md` §2 — the one part of that plan worth keeping.
- Add two cost-table rows so the total visibly reconciles instead of being asserted:
  `Already paid — St. Regis prepayment (24 Nov 2026): −49,103 AED` and
  `Holiday fund balance: −<input> AED`.
- Show the two buckets beneath the monthly figure: *"Book in January: 58,918 · At the trip
  (May): 33,529"*, derived from the flight rows vs the rest rather than hardcoded.

### 3. Scenario presets

Buttons above the cost table, each setting the existing controls (`#flightSelect`,
`#tahitiSelect`, `#caCheap`, `#weekSelect`, the `bbhotel` radio) then calling `updateBudget()`.
Reuse the `.opt-row` / `.show` class-toggle pattern (`bora-bora.html:78-79, 603-618`); add no
new cost logic, since presets only drive existing inputs. Label each with its household monthly
figure — that's the number under dispute.

| Preset | Total | Household/mo |
|---|---|---|
| **Target — Turkish Business + economy Tahiti + 4.7★ CA** | **141,554** | **10,909** |
| Qatar Business `3F` + 4.7★ CA | 148,744 | 12,107 |
| Emirates nonstop Business `3B` + 4.7★ CA | 164,004 | 14,650 |
| **Business both legs** — Turkish `3U` + AF/Delta `af-c` + 4.7★ CA | 168,640 | 15,423 |
| As booked now (Qatar Business + luxury CA) | 182,596 | 17,749 |
| _Reference:_ Emirates PE `3D` + 4.7★ CA | 118,604 | 7,084 |

Keep the PE row as a labelled reference, not a recommendation — it keeps the cost of the
Business decision visible without re-opening it.

The "Business both legs" preset needs **no new cost logic** — `TAHITI_OPTIONS` already contains
`af-c` (17,492pp, 37,464 for 2 incl. PPT↔BOB) at `bora-bora.html:280`, so the preset just sets
`#tahitiSelect`. Verified 2026-12-04 in `lax-ppt-bob-flights-price-research-2027.csv`: the AF/Delta
codeshare is 6,312/pp cheaper than Air Tahiti Nui's own Poerava fare on the same nonstop, and the
real anchor dates are already the cheapest Business pairing in the ±3-day window (no date tension,
unlike Economy/PE). Carry the existing verify-before-booking caveat
(`bora-bora.html:690`) onto this preset's label.

### 4. Drop the phantom breakfast cost

`BB_MEALS_EST = 6881` (`bora-bora.html:255`) predates confirmation that breakfast is included
(`2026-12-04-st-regis-email-draft.txt` Q5: *"1 optin. included."*). Split into
breakfast/lunch/dinner components with breakfast at 0 for `stregis`, per §3 of
`2026-12-05-bora-bora-skip-california-plan.md` — already specified correctly there; follow it
rather than redesigning. Keep the flat placeholder for the other hotels, where breakfast
inclusion is unconfirmed.

### 5. Self-test

Extend `selfTest()` (`bora-bora.html:699-738`) with `assertEq` lines in the existing style:
- default flight is `3U` and its total is 47,850
- inclusive month count Dec 2026 → May 2027 is 6
- booked week + St. Regis: shortfall subtracts `BB_PREPAID` and the fund input exactly once
- non-booked week: shortfall does **not** subtract `BB_PREPAID`
- target preset totals 141,554
- the two buckets sum to `total − BB_PREPAID`

## Non-code follow-up (not part of this implementation)

Add to `bora bora/todo.txt`: **book Turkish `3U` Business in January 2027** — the 47,850 quote
is date-verified for 1→17 May and Business fares rise close in; this is the one item with a real
deadline.

## Explicitly not doing

- **Not touching the St. Regis booking.** Prepaid, and the confirmation contradicts itself
  ("cancel for no charge before 9 Apr 2027" vs "we will retain all or part of your
  prepayment"). Cancelling risks ~49,103 AED *and* the anniversary. The Deluxe Otemanu
  mountain-view upgrade (~10k over the Superior) is sunk, not recoverable, and not worth
  reopening.
- **Not skipping California**, and not running that plan's DXB→PPT research queue.
- **Not downgrading to Economy or Premium Economy** on the long-haul leg.
- **Not making Business-on-the-Tahiti-leg the default** (+27,086 via AF/Delta, +39,710 via Air
  Tahiti Nui's own fare). It's exposed as a preset and via the existing `#tahitiSelect`, so it's
  a visible choice rather than a baked one.
- **Not upgrading the LAX↔SFO hop** to Alaska domestic First (713 vs 345/pp, +736 total). A
  1h40m flight; the row is in `lax-sfo-flights-price-research-2027.csv` if ever wanted.

## Small correction while in the file

`bora-bora.html:266-267` states "PPT<>BOB<>PPT always Economy (no premium cabin on Air Tahiti's
ATR turboprop)", but `lax-ppt-bob-flights-price-research-2027.csv` has Air Tahiti "Business"
rows at 1,747/1,707 pp. Almost certainly the same artifact as the LAX–SFO data, where Google's
"Business" filter surfaces a non-lie-flat product (there, domestic First). Reword the comment to
say the premium fare on that 50-minute leg is a flexible-economy artifact rather than asserting
no premium cabin exists — keep pricing it in Economy either way.

## Verification

- Open `bora bora/bora-bora.html` in a browser; check the console for `selfTest` failures.
- On load, confirm the flight dropdown defaults to `3U — Business — Turkish` at 47,850.
- Before touching any preset, with the booked week + St. Regis selected, confirm the page no
  longer shows ~25,933/month each, and that the prepayment and fund rows both appear.
- Click the target preset; confirm 141,554 total, ~10,909/month household, and that the flight
  and California controls visibly move.
- Edit the fund-balance input (27000 → 0) and confirm the monthly figure rises to ~15,409
  rather than staying static.
- Switch to a non-booked week; confirm the prepayment row disappears and is no longer subtracted.
