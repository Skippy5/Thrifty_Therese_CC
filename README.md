# Thrifty Therese — CC

A single-file, single-player flipping-and-reselling game. Therese has thirty days, two
hundred dollars, and a good eye. She works yard sales, church rummage sales, thrift stores,
flea markets, estate sales, and storage unit auctions, buys underpriced things, cleans them
up, and lists them on BidBarn. Rent's $125 a week whether the auctions closed or not.

**Goal:** $2,000 in the coffee can by day 30. Cash only — unsold stock at the buzzer is a
real loss.

## Playing it

Open `index.html`. That's the whole game — no build step, no server, no install.

The signature interaction is the **loupe**. Drag it out of the bottom-left corner and hold
it over an item card: a magnified circle follows the cursor and shows you the surface —
hallmarks, casting seams, solder beads, a hairline that stops at the shoulder. Let go over
a card and you spend one inspection and commit the findings permanently.

You get **3 + Eye** inspections per venue, so you can't look at everything. What an
inspection returns:

- a **value estimate as a range**, tightened by Eye — ±70% at Eye 1 down to ±8% at Eye 5
- **authenticity** — genuine / plated / reproduction / fake
- **hidden flaws** — cracks, chips, missing pieces, non-working, repairs, odor, water
- the **maker's mark**, if it has one

At Eye 1–2 an inspection **misreads 20% of the time** (10% at Eye 3, never at Eye 4+) and
comes back confidently wrong. The game doesn't flag it. You find out at auction.

Roughly 55% of every table is worth *less* than what the tag says. You are supposed to lose
money on some of these.

Somewhere in every run there's a **White Whale** — one item worth $600–$1,200 wearing a dull
name and a low tag. It only shows up after day 8, only at an estate sale or in a storage
lot, and only a completed inspection will tell you.

## The shape of a day

**Morning** — roll the day's event, pick a venue from three. Two visits a day (three for the
Estate Cleanout Crew). Gas and entry come out of the can.

**Midday** — the table. Inspect, haggle, buy. Haggling rolls d20 + Charm against a DC set by
how far under the seller's hidden floor you're offering; every roll and its math goes in the
log. Bundle several items into one price at DC −4 — that's how you clear a table. Run the
seller's Patience to zero and the whole table closes to you for the day.

**Evening** — the shop bench. Clean, repair, list on BidBarn, watch the watcher counts tick
up, collect what closed, pay what's due.

## BidBarn

Listing is a form with real decisions: three title keywords from twelve offered (some true,
some wrong, some pure 1998 noise), category, phone snap or staged shot, starting bid, an
optional Buy It Now, duration, and who pays shipping. It resolves to a single interest
number, and interest under 15 means nobody bids at all.

Sell a reproduction as genuine, or an item with a flaw you didn't mention, and there's a 60%
chance it comes back three days later — money reversed, fees kept, rating dinged. Disclosing
costs you 10 interest and makes the sale return-proof.

## Extending it

All game data sits in top-level tables above any logic: `CONFIG`, `CATEGORIES`, `FLAWS`,
`ITEM_TEMPLATES`, `BACKGROUNDS`, `VENUES`, `KEYWORD_NOISE`, `EVENTS`.

Adding an item template or an event is **appending one object to an array** — nothing else in
the file needs to change. Every balance number in the game lives in `CONFIG` and nowhere
else. Rules are pure functions (`generateItem`, `appraise`, `resolveHaggle`,
`computeInterest`, `closeAuction`) kept apart from rendering, and a single `render()` redraws
everything from one `state` object driven by an explicit phase machine.

Extension seams are commented in place; the full list is gathered at the bottom of the
script.

## Constraints it holds to

One file. Vanilla JS — no frameworks, no libraries, no CDN links, no build step. No external
assets: every bit of art is CSS, inline SVG, and Unicode. No `localStorage`, no cookies, no
network calls of any kind, so it runs the same double-clicked off the desktop as it does in
a sandboxed iframe.

An item's `trueValue` is never written into the DOM before it's legitimately revealed — not
as text, not in a `data-` attribute, not in a tooltip. The magnified detail under the loupe
is composed at drag time and lives only inside the lens.
