---
name: ixigo-ticket-booking
description: Book an Indian Railways train ticket (General or Tatkal quota) on the ixigo website (www.ixigo.com/trains) by driving the user's browser. Use when the user asks to book, search, or prepare a train ticket on ixigo, including Tatkal bookings, checking seat availability, or filling passenger details. The user always enters passwords, OTPs, captchas and approves payment themselves.
---

# Book a train ticket on ixigo

This skill drives a browser (Claude in Chrome or the built-in browser — load that
browser's skill first) through ixigo's train booking flow. ixigo is an IRCTC
authorised partner, so every booking needs the user's **IRCTC User ID**, and the
final step happens on an IRCTC page.

## Ground rules

- **Never** type, store, or ask for passwords, OTPs, UPI PINs, or card details in
  chat. Hand control back to the user for every login, captcha, OTP and payment.
- **Never** click the final "Pay" / "Confirm payment" button without the user's
  explicit "yes" for that exact fare, train, date and passenger list.
- Do not try to bypass captchas, rate limits, queueing, or bot checks. If ixigo
  or IRCTC blocks or throttles, stop and tell the user.
- Book only for real passengers the user names; IRCTC rules limit Tatkal to
  4 passengers per PNR and require a valid ID for each.
- Report what actually happened (PNR, status, fare) — never assume success.

## Step 0 — Collect the trip details

Ask for anything missing before opening the browser:

| Field | Example | Notes |
|---|---|---|
| From station | NDLS / New Delhi | Station name or code |
| To station | BCT / Mumbai Central | |
| Journey date | 2026-12-05 | Tatkal opens **1 day before** journey (from the train's origin station) |
| Train preference | 12952 Rajdhani, or "any overnight" | Optional; a fallback list helps for Tatkal |
| Class | 3A, SL, 2A, CC… | |
| Quota | General / Tatkal / Premium Tatkal / Ladies / Senior | |
| Passengers | Name, age, gender, berth preference | Up to 6 (General) / 4 (Tatkal) |
| IRCTC User ID | (username only) | Password is entered by the user on the IRCTC page |
| Contact | mobile + email for ticket | Can be the ixigo account defaults |
| Options | Travel insurance, auto-upgrade, "book only if confirmed berth" | |

Confirm the summary back to the user in one block before proceeding.

## Step 1 — Prepare (do this early for Tatkal)

Tatkal windows (IST): **AC classes 10:00**, **non-AC (SL/2S) 11:00**, one day
before the journey. Seats often go within 1–2 minutes, so:

1. ~10 minutes before the window, open `https://www.ixigo.com/trains`.
2. Ask the user to **log in to ixigo** themselves (mobile number + OTP).
3. Check that the IRCTC User ID is saved in ixigo (Profile → IRCTC account), or be
   ready to enter it on the booking page.
4. Pre-save passengers in ixigo's **Traveller list** (Profile → Travellers) so
   they can be ticked instead of typed.
5. Ask the user to keep their payment method ready (UPI app / saved card /
   ixigo money) and their IRCTC password at hand.

## Step 2 — Search trains

1. On `ixigo.com/trains`, fill **From**, **To** (pick from the dropdown
   suggestion so the station code is set) and **Date**.
2. Click **Search**.
3. On the results page, filter by class and, if needed, by departure time.
4. For Tatkal, switch the quota selector to **Tatkal** (or Premium Tatkal).
5. Read back the shortlisted trains to the user: train number/name, departure,
   arrival, duration, class, availability (AVAILABLE / RAC / WL), fare.

If the preferred train shows WL/REGRET, offer the fallback trains instead of
silently picking one.

## Step 3 — Select train, class, quota

1. Click the class tile (e.g. `3A`) for the chosen train; open the availability
   for the journey date.
2. Confirm the quota shown is the one the user asked for.
3. Click **Book** for that date.
4. If ixigo asks for the IRCTC User ID, enter it (username only). If the user
   has forgotten it, use ixigo's "Forgot IRCTC User ID" flow with them.

## Step 4 — Passenger and contact details

1. Tick saved travellers or **Add Traveller** with name (as on ID), age, gender,
   berth preference, and for Tatkal the ID type/number if asked.
2. Set the boarding station if different from the origin.
3. Fill contact mobile and email for the ticket.
4. Set options the user chose: **"Book only if confirm berths are allotted"**,
   auto-upgradation, travel insurance, free cancellation (ixigo Assured) — only
   if the user opted in; untick add-ons they did not ask for.
5. Enter the captcha only if the user gives it to you from their screen; better,
   let them type it.

## Step 5 — Review and get explicit approval

Before payment, show the user:

```
Train:      12952 Mumbai Rajdhani
Date:       05 Dec 2026, NDLS 16:55 → BCT 08:35
Class/Quota: 3A / Tatkal
Passengers: 1. Ravi Kumar, 34, M, LB   2. ...
Availability: AVAILABLE-0012
Total fare: ₹X (incl. convenience fee ₹Y, add-ons ₹Z)
```

Wait for a clear "yes, pay". Any change in fare or availability → re-confirm.

## Step 6 — Payment and IRCTC confirmation (user acts)

1. Click **Proceed to Pay** and choose the payment method the user wants.
2. **Hand over to the user** to approve the UPI request / enter card OTP.
3. ixigo redirects to the **IRCTC page**: the user enters their IRCTC
   **password** and captcha and submits. Do not fill these.
4. Wait for the booking result page. Do not refresh or press Back during this —
   it can cause a double debit or a failed booking.

## Step 7 — Report the result

- On success: give the **PNR**, booking status per passenger (CNF/coach/berth,
  RAC or WL number), total paid, and where the e-ticket was sent.
- On failure: report the exact error. If money was debited without a ticket,
  tell the user ixigo/IRCTC refunds failed transactions automatically (usually
  within a few working days) and point them to ixigo **My Trips → Help**.
- Offer to check PNR status later at `https://www.ixigo.com/pnr-status`.

## Troubleshooting

| Symptom | Action |
|---|---|
| "IRCTC User ID not verified" | User must verify mobile/email on irctc.co.in first |
| Session expired / logged out | Ask user to log in again; re-check passengers |
| Availability changed to WL at payment | Stop, tell user, ask whether to continue or try a fallback train |
| Tatkal button disabled | Window not open yet, or it's not 1 day before journey from origin station |
| Page layout differs from these steps | ixigo changes its UI; read the page, find the equivalent control, and tell the user what you're clicking |
