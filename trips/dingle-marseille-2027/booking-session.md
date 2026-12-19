# Booking session: Ireland

*Run sheet for one sitting with Colin, Finn and Stick. Written 2026-12-16 (Claude, Colin asked). Prices, terms and links live in the `booking:` rows of `trip.md`, not here: read them there at the table, because they're a month old.*

**To start, paste:** `Booking session: Ireland. Read trips/dingle-marseille-2027/booking-session.md and run it with me.`

## Before anyone pays *(Colin, 2026-12-16)*

**The sitting rule:** book everything that's open in this one sitting. Scarce first, free-cancellation next, and anything that can't be undone only once everyone has committed. A friend booking their own flight at the table is their commitment.

**Collect from everyone:** name exactly as on the passport, date of birth, passport expiry (Colin's isn't recorded either), phone with country code, email, and the card they'll pay with.

**Agree out loud:**
- Who fronts each booking, one app to settle up (e.g. Splitwise), and a pay-back date.
- **The dropout rule:** whoever bails after booking pays their share of whatever doesn't refund.
- **Colin, for the car:** a *credit* card in his own name for Europcar's deposit hold, and his licence. That Irish desks often refuse debit cards for the hold is Claude's recall, not checked.

## Show everyone the trip first (~10 min)

Open these before anyone pays, in this order:
1. **The friends' page**, Ireland, May 9–22: https://claude.ai/artifact/WtBnyLPVdcefReEKcGuFxu. The plan day by day, the costs each, and what each person needs to do. ⚠️ It's private to Colin: share it from the page's Share menu first, or show it on his screen.
2. **The slideshow**: https://claude.ai/artifact/8GobA4o1TCzks3TUWws3wn. A cover per day and a picture per stop, good for a shared screen. Private too.
3. **The map**, Colin's Google My Map: https://www.google.com/maps/d/viewer?mid=1OEss3hq9FmWO11ZhM7HtJ4KaRPwgyJA. Its last import may be behind the plan.
4. **The site**, for anything deeper: https://friendofmankind.github.io/Colin-Travel-Planner/ (public).

## Where to book *(links from the booking rows and `research-log.md`; where no page was recorded, it says what to search)*

| # | What | Go to |
|---|---|---|
| 1 | Skellig landing, Sat May 15 | https://www.skelligmichaelcruises.com/booking-skellig-michael-tours/ or https://skelligislands.com/ |
| 2 | Car, Kerry Airport → Dublin Airport | https://www.europcar.ie (Colin's quote was Europcar) |
| 3 | Killarney ×2 | Booking.com: "The Black Sheep Hostel Killarney" |
| 4 | Doolin ×3 | Booking.com: "Doolin Court" (the two-bedroom townhouse) |
| 5 | Galway ×2 | Hostelworld: "Kinlay Eyre Square" |
| 6 | Dublin Airport ×1 | https://www.maldronhotels.com (Maldron Hotel Dublin Airport, the flexible rate) |
| later | FlightLink coach, May 10 | https://www.flightlink.ie |
| later | Lahinch tee time | https://www.lahinchgolf.com |
| later | Inis Mór ferry | https://www.doolinferry.com |

## What's done

- Flights, CLE ⇄ DUB for 3: **booked by the parents** *(Colin, 2026-11-17)*. The receipt isn't in Drive yet, so the exact flights and price aren't confirmed: ask for it first (it fixes the times everything else hangs on).
- Every bed and the car are **picked** *(Colin, 2026-11-11)*. This session is clicking "book", not choosing. The only real choices left are in "Decide at the table".

## Bring to the table

- Everyone: name exactly as on the passport, a phone number with country code (the boat company texts weather changes), a card.
- Colin: the card the car goes on, and that card's benefits guide (does its rental cover work in Ireland?).
- Stick: the grandparents' answer on the two lifts, if he has it (the open question in `trip.md`).

## Order

1. **Skellig Michael landing, Sat May 15, 3 seats.** First, because it's the scarcest and the only one that isn't freely refundable. Two operators now sell 2027 landings (`research-log.md`, 2026-12-16): Skellig Michael Cruises (12 seats a day; refund only if you cancel more than 14 days out; booking fee never refunded) and skelligislands.com (refund 7+ days out minus €15.50 each; its season says "mid-May", so check May 15 is actually offered). Either refunds in full if the weather cancels it. **Departures can move from 7:30 AM to 1 PM on the day**, so nothing else goes on May 15's morning.
2. **The car**, Europcar, Kerry Airport May 14 (~10:00) → Dublin Airport May 21. Settle the open question (cover and bags) *before* paying: read the quote's cover, deposit and fuel lines out loud. Free cancellation to 48 h before pickup.
3. **Beds**, on free-cancellation rates only *(Colin's rule, 2026-11-19)*:
   - Killarney ×2: The Black Sheep Hostel.
   - Doolin ×3: Doolin Court townhouse. Its cancellation terms weren't seen: read them before paying; if it's non-refundable, 11 Doolin Court (free cancellation) is the row's runner-up.
   - Galway ×2: Kinlay Eyre Square. Check whether €48 is per bed per night (the budget assumes it).
   - Dublin Airport ×1: the Maldron, but **not** the Prepay & Save rate (it doesn't cancel). Take the flexible one.
4. **Later, not today:** FlightLink coach (May 10), the Lahinch tee time, kayaks, the Inis Mór ferry, Dysert O'Dea's opening. They're on the checklist and none of them sells out in December.

## Decide at the table

- **Bags:** the Golf class takes 2 large bags. Three carry-on-size bags, or price a compact estate? *(Colin's own rule was an estate, 2026-11-02.)*
- **Killarney dorm:** fine with a stranger possibly taking the 4th bunk, or pay up for a private room (the row lists them)?
- **Money:** who pays each booking now, and how the three settle up (the budget in `trip.md` splits everything but flights three ways).
- **Golf:** still in for Finn and Stick?

## After each booking

Receipt → Drive, **Travel receipts / dingle-marseille-2027** (never in the repo). Mark the row `booked: true` with `paid:` and `cancelBy:` exactly as printed, a dated line in `log.md`, and tick the checklist. At the end: `npm test && node tools/index.mjs`, rebuild the site, and if the plan moved, the friends' page (`share/proposals/ireland-only-may-2027.html`).
