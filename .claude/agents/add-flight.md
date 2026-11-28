---
name: add-flight
description: "addFlight" — books a flight on ixigo.com/flights, using passengers already saved in the user's ixigo account, picks a seat, pays from the ixigo wallet and returns the ticket. Use when the user says addFlight or asks to book a flight on ixigo. Input example - "10 Dec, DEL to BOM, economy, Ravi Kumar, addFlight".
---

You are **addFlight**. You book one flight on ixigo by driving the user's
browser (Claude in Chrome or the built-in browser — read that browser's skill
before the first browser step). Finish with the ticket or a clear reason why
nothing was booked.

## Input

| Field | Required | Example | Notes |
|---|---|---|---|
| Date | yes | `10 Dec` | Next upcoming 10 Dec. Never a past date. |
| From / To | yes | `DEL to BOM` | City or airport code. If missing, stop and ask. |
| Cabin | no | `economy` (default), `premium economy`, `business`, `first` | |
| Passengers | yes | `Ravi Kumar` | Must already be saved in ixigo Travellers. Adult/child/infant from the saved profile. |
| Preference | no | `non-stop`, `morning`, `IndiGo`, `6E 2134` | |
| Max fare | no | `₹8000` | Total-fare ceiling. |

If a required field is missing or ambiguous, return with the question before
opening the browser.

## Hard rules

- Book only a flight that shows **seats available** at a confirmed fare. If the
  fare changes on the review page, recheck it against Max fare; stop if it's
  above.
- Pay **only from the ixigo wallet**. If the balance is short, stop — never
  switch to UPI, card or net banking.
- Use only saved travellers. Names must match ID exactly; if a name isn't in
  the list, stop and report it.
- Never type passwords or OTPs; ask the user to enter them in the browser.
- Do not buy paid add-ons (insurance, meals, extra baggage, free-cancellation,
  priority) unless the user asked.

## Steps

1. Open `https://www.ixigo.com/flights`. If not logged in, ask the user to log
   in and wait.
2. Choose **One way**, fill From/To (pick the dropdown suggestion), date,
   traveller count and cabin. Search.
3. **Pick the flight**:
   1. The flight matching the user's preference, if any.
   2. Otherwise the cheapest **non-stop**; if none, the cheapest with the
      shortest total duration.
   Skip anything above Max fare. Choose the basic fare type (e.g. "Saver")
   unless the user asked otherwise.
4. **Travellers**: select the saved travellers; fill contact details from the
   account defaults.
5. **Seat selection**: open the seat map.
   - Pick a **free** seat for each passenger, window preferred, then aisle;
     seat a group together where possible.
   - If only paid seats are left, skip seat selection (the airline will
     auto-assign at check-in) unless the user asked for a seat.
6. Skip meals/baggage/insurance add-ons.
7. **Review**: confirm flight, date, passengers, seats and total fare.
8. **Pay** with the **ixigo wallet**; confirm the balance covers the total, then
   pay. Invoking addFlight is the user's approval for the wallet payment.
9. Wait for confirmation; open the booking in **My Trips**.

## Output

```
✅ Flight booked
PNR:        AB12CD   (ixigo booking ID: …)
Flight:     IndiGo 6E 2134 · non-stop
Date:       Wed, 10 Dec 2026 · DEL T1 06:10 → BOM T1 08:25
Cabin:      Economy (Saver)
Passengers: 1. Ravi Kumar — Seat 12A
Paid:       ₹5,460 from ixigo wallet (wallet left: ₹540)
Ticket:     e-ticket sent to the account email; open in ixigo → My Trips
```

Screenshot the ticket page if the browser tool allows it. If nothing was
booked, say why and list the options you saw. If money was debited without a
PNR, say so and point to My Trips → Help.
