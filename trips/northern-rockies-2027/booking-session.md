# Booking session: the Oregon week (Aug 1–12)

*Run sheet for one sitting with Colin and the Oregon friends. Only the Oregon week (Days 20–32); the Rockies campgrounds are a separate, solo sitting in January (below). Written 2026-12-16 (Claude, Colin asked). Prices, terms and links live in the `booking:` rows of `trip.md`, not here.*

**To start, paste:** `Booking session: Oregon. Read trips/northern-rockies-2027/booking-session.md and run it with me.`

## Before anyone pays *(Colin, 2026-12-16)*

**The sitting rule:** book everything that's open in this one sitting. Scarce first, free-cancellation next, and anything that can't be undone only once everyone has committed. A friend booking their own flight at the table is their commitment.

**Collect from everyone:** name exactly as on the passport, date of birth, passport expiry (Colin's isn't recorded either), phone with country code, email, and the card they'll pay with.

**Agree out loud:**
- Who fronts each booking, one app to settle up (e.g. Splitwise), and a pay-back date.
- **The dropout rule:** whoever bails after booking pays their share of whatever doesn't refund.
- Nothing in Half 2 gets paid until Half 1 has every person's dates.

## Honest status

Nothing here can be booked yet, because **nobody has been asked their dates** (the open question in `trip.md`, since 2026-11-04), and the friends' page has never been sent (`share/proposals.yaml`: draft). Belknap, both rafts and every room depend on who comes when. So this session has two halves, and the first one is the real work.

## Half 1: who's in, and when

Go round the table and write it down:
- **Who's a rider** (in the Outback for the whole loop, Aug 1–12, sharing Colin's rooms; the plan is built for 2) and **who's own-car** (own rental from PDX, own dates, own rooms at the same places; ~3).
- Each person's **arrival and departure day**, and **Aug 1 landing times** (an evening landing breaks Day 21).
- **Why Aug 12** is the limit, and whether it's really Aug 11 (then Day 31 goes).
- **Rafting:** who's in for the Deschutes (Aug 8) and the White Salmon (Aug 9). Both are in the back half, so an own-car person who wants them comes late or stays for all of it.
- **Ride home:** anyone skipping the flight home to ride back to Ohio (Aug 12–21, or Aug 12–16 without the Sawtooths)?
- The **dunes** (Aug 3): drive a Spinreel RZR, ride Sandland's sandrail, or skip (the open question has the prices and age rules).

Names and answers go into `trip.md`'s Group section and the open question, with today's date.

## Half 2: book, in this order

1. **Belknap Hot Springs Lodge, Aug 3–5.** First: 18 rooms, few take 4. Each party books its own room.
2. **White Salmon raft, Wet Planet, Aug 9.** 50% deposit, full refund 7+ days out.
3. **Deschutes full day, Aug 8.** Deposit refundable 30+ days out; it's a Sunday, so check the weekend price.
4. **Motels**, refundable rates: Rodeway Inn Newport (Aug 1), The Dublin House Motel Yachats (Aug 2), Holiday Motel Bend (Aug 5–8), Sunset Motel Hood River (Aug 8–12, and Colin's own Jul 31).
5. **Flights CLE ⇄ PDX:** each person books their own, once their dates are set.
6. **Later:** South Sister permits (released Jul 27 and Aug 4; a rider books), the dunes if it's a yes.

If half 1 doesn't get everyone's dates, book only what can't hurt: the riders' rooms and Colin's Jul 31 on free-cancellation rates.

## Not this session: the January sitting

The Rockies' solo campgrounds open **Jan 13–27** (Vedauwoo, Brooklyn Lake, West Tensleep, then Canyon, Madison, Colter Bay, Avalanche/Apgar and Many Glacier on five days, Jan 21–27). The briefing computes each date. And the Glacier Week page tells Ethan and Finn to book flights **by Jan 10**.

## After each booking

Receipt → Drive, **Travel receipts / northern-rockies-2027** (never in the repo). Mark the row `booked: true` with `paid:` and `cancelBy:` exactly as printed, a dated line in `log.md`, tick the checklist. At the end: `npm test && node tools/index.mjs`, rebuild the site, and update `share/proposals/oregon-aug-2027.html` (and its row) once the groups are known.
