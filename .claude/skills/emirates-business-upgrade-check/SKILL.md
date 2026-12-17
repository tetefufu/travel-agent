---
name: emirates-business-upgrade-check
description: Use when checking whether Business class seats are available or what a Business upgrade costs on the booked Emirates DXB→SFO flight (EK225, PNR MSAE8W) — triggered by phrases like "check business seats on our Emirates flight," "what's the Business upgrade price for EK225," "is there room in Business DXB to SFO," "can we upgrade our Emirates booking," or /emirates-business-upgrade-check. Read-only — never completes a purchase, upgrade, seat assignment, or payment.
---

# Emirates Business Upgrade Check

## Overview
Two independent, read-only Emirates.com checks for the booked DXB→SFO leg: (A) mock a new search to read the live Business seat map, (B) check the real Business upgrade price on the existing booking. Neither ever completes a purchase. Run A before B in the same session — A needs a logged-out tab.

## Setup
- Load tools once: `ToolSearch("select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__get_page_text")`.
- Read booking facts live, don't trust stale text here — pull the `BOOKED`/`MSAE8W` row from `bora bora/dxb-lax-flights-price-research-2027.csv` (it sits among ~90 speculative research rows for other airlines/fares on the same corridor — match on the `BOOKED`/PNR tag, not just the flight number) and cross-check `bora bora/bora-bora.html`. Known as of writing: EK225 DXB→SFO nonstop, 1 May 2027, 09:10–14:00, PNR MSAE8W, passengers Joel Bellot + Sakhi.
- Passenger surname for Manage Booking lookup: try **Bellot** first (Sakhi's surname isn't recorded anywhere in the repo). If Emirates rejects the PNR+surname lookup, stop and ask the user for the correct surname rather than guessing further.

## Workflow A — mock search, check Business seat map
1. `tabs_create_mcp` a fresh tab (no incognito option exists in this toolset — closest available substitute).
2. Navigate to emirates.com. If the header shows an account name (already signed in from an earlier session), **sign out** first (click the sign-out control — no credentials needed), then continue once it shows "Sign in".
3. Search one-way DXB → SFO, 1 May 2027, 1 adult, Business.
4. Pick EK225 (09:10) if listed, else the closest nonstop Business option that day.
5. Advance only as far as the seat map. If the flow demands passenger info first, use fake info (made-up name/DOB/contact — never the user's real details) to get through. If it demands payment info before showing the seat map, stop and report that seat data isn't reachable without paying.
6. Screenshot the seat map (`computer` tool) and read it against its own legend: total available Business seats, the actual cabin layout shown (e.g. 1-2-1 vs 2-3-2 — read it, don't assume), and which available seats are adjacent in the same row with no aisle between, listed as pairs. Best-effort visual read — flag anything ambiguous rather than overstating confidence.
   - Report three counts: **total available Business seats**; **total middle-pair seats** (available seats that sit in a middle (non-window, non-aisle-only-single) position next to another available seat in the same row); and, of those middle pairs, **total "closer together" pairs** — pairs where the two seats sit immediately adjoining with at most a lowerable console/divider between them (true companion seats), as distinct from middle pairs that are staggered/offset with a visibly larger gap or a fixed console between them (not true companion seats). Zoom into the seat map legend/icons to tell these apart rather than assuming uniform spacing — Emirates' staggered Business layouts (e.g. 1-2-1 on the 777) mix both within the same middle pair.
7. Abandon: `tabs_close_mcp`. Never click Pay/Confirm/Purchase.

## Workflow B — check Business upgrade price on the existing booking
1. Navigate to Emirates sign-in.
2. Hard rule: never type a password into this site yourself, even if the user supplies one or says it's in an env var — no exception applies (the "testing your own app" exception only covers the user's own local dev/staging app). Never read or echo a credential env var via any tool.
   - If the email/password fields arrive already filled in by Chrome's own saved-password autofill (masked dots, never typed by you, value never seen by you), you may click "Log in" to submit — you aren't entering a password, just submitting what the browser's password manager already placed there.
   - If the fields are empty or only partially filled, do not type anything into them. Stop and ask the user to log in manually in the open tab; wait for their confirmation before continuing.
   - Either way, if an MFA/OTP prompt or CAPTCHA appears next, stop and ask the user to complete it manually.
3. Once confirmed: go to Manage Booking, retrieve the booking via PNR `MSAE8W` + passenger surname (see Setup).
4. Open the EK225 DXB→SFO (1 May 2027) segment.
5. Use the "Upgrade" / "Buy up" / "Improve your journey" option if offered; read the quoted price(s) exactly as shown (per-passenger and/or total, cash vs miles+cash).
6. Stop before any payment/confirmation step.

## Safety Rules (apply to both workflows)
- Never click Pay / Confirm Payment / Complete Booking / Confirm Upgrade, or any other final irreversible submit control.
- Never enter real payment details anywhere.
- Never type a password or echo a credential env var on this site — no exception.
- MFA/OTP/CAPTCHA appears → pause, ask the user to complete it manually in the tab.
- Close tabs when done.

## Reporting
Plain chat text, not an HTML file (this is a live operational check, not an `output.md`-governed destination-research deliverable). Cover: seat count + adjacency list (A), upgrade price + conditions (B), and anything the run stopped short on and why.

## Email the results
After reporting in chat, also send the same summary to joelbellot@gmail.com. No email-sending tool exists in this environment, so do it via Gmail in the browser (same claude-in-chrome tabs already loaded): open gmail.com, compose, To: joelbellot@gmail.com, subject "Emirates EK225 Business check — <today's date>", body = the same summary. Show the drafted email and get a quick confirmation before clicking Send — one approval doesn't carry forward as standing consent to send without confirmation on future runs.
