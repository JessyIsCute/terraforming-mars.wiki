# MutationMarkets (fan expansion)

[Source repository](https://github.com/JessyIsCute/terraforming-mars)

## Rules
<table>
<tr><td valign="top">
<ul>
<li> A live market of biddable project cards
<li> 12 Mutations (permanent positive effects)
<li> 7 Infections (permanent negative effects)
<li> 2 new corporations
<li> A standalone Mutation/Infection Simulator page
</ul>
</td></tr>
</table>

MutationMarkets adds a shared, visible market alongside the normal game -- it doesn't touch
the research/draft phase at all. Project cards sit in a row, and on your turn, bidding on one
is simply one more option next to playing a card or using a standard project. Overlapping the
market is a second row of Mutation and Infection tiles -- win a project card while a tile
still covers its slot, and the card comes to you permanently modified. A Mutation is a reward
(usually gated behind a small requirement); an Infection is a penalty anyone can pick up.

## The Market

Six project-card slots sit in a row. The two end slots (leftmost and rightmost) are preview
slots -- visible, but not yet up for bidding. The four middle slots are active: on any turn
where it's available to you, bidding on one of them is an action you can take, right
alongside playing a card, using a standard project, or passing -- not a separate phase.
There's a fixed minimum bid per position (4 M€ / 3 M€ / 2 M€ / 1 M€, cheapest at the
newly-revealed end). Bid money is held immediately; if you're outbid, you get it back in
full. An auction settles automatically once a full round passes with no new bid -- the high
bidder wins the card into their hand.

Layered over the project slots are Mutation/Infection tiles, each spanning one or two card
slots (they rearrange and swap rows each generation, so which project card a given tile
covers keeps shifting). Each Mutation tile shows a requirement -- similar to a Milestone --
with a live per-player progress counter. **A Mutation only applies to your winning card if
you actually meet that tile's requirement at the moment you win the auction.** Infection
tiles have no requirement and always apply.

Winning a project slot slides the row over and deals in a fresh card from the far side.
Winning (or a fresh reveal replacing) a Mutation/Infection tile similarly slides the tile row
and deals a new one from a shared shuffled pile (mutations and infections mixed together,
so roughly 1 in 5 tiles you see will be an Infection). At the end of each generation, the
market bulk-shifts: the three leftmost project cards are discarded and three fresh ones
enter on the right.

## Mutations

A Mutation is permanent once applied -- it never wears off, and it never changes the card's
underlying identity, only a cosmetic name prefix plus a real effect on cost, tags, victory
points, or (rarely) card type.

<table>
<tr><th>Mutation</th><th>Shows as</th><th>Requirement to win it</th><th>Effect</th></tr>
<tr><td>Tag Diversifier</td><td>Diverse</td><td>5 unique tags</td><td>Gains one random tag not already on the card</td></tr>
<tr><td>City Planner</td><td>Planned</td><td>3 cities</td><td>Cost −25% (clamped −2 to −8 M€)</td></tr>
<tr><td>Greenery Keeper</td><td>Verdant</td><td>2 greeneries</td><td>+2 Plants the first time it's played</td></tr>
<tr><td>Ocean Surveyor</td><td>Tidal</td><td>4 oceans</td><td>+1 Heat production the first time it's played</td></tr>
<tr><td>Heat Banker</td><td>Thermal</td><td>3 Power tags</td><td>Gains a Power tag</td></tr>
<tr><td>Steel Baron</td><td>Reinforced</td><td>4 Building tags</td><td>Gains a Building tag</td></tr>
<tr><td>Science Patron</td><td>Sponsored</td><td>3 Science tags</td><td>Gains a Science tag</td></tr>
<tr><td>Animal Warden</td><td>Sheltered</td><td>2 Animal tags</td><td>Gains an Animal tag</td></tr>
<tr><td>Building Mogul</td><td>Monumental</td><td>6 Building tags</td><td>Flips the card's type between Automated and Event (no effect on Active cards)</td></tr>
<tr><td>Space Visionary</td><td>Orbital</td><td>4 Space tags</td><td>Gains a Space tag</td></tr>
<tr><td>Gigantic Undertakings</td><td>Gigantic</td><td>2+ cards costing 25 M€ or more played this game</td><td>Cost +50% (clamped +3 to +12 M€); gains 1 VP per 3 M€ of that increase</td></tr>
<tr><td>Mini Mutation</td><td>Mini</td><td>7+ cards costing under 7 M€ played this game</td><td>Cost −30% (clamped −3 to −12 M€)</td></tr>
<tr><td>Nested Mutation</td><td>Nested</td><td>3 cards played this generation, each cheaper than the last</td><td>The first time it's played, grants a fresh separate copy of the same card to your hand, discounted 40% (clamped −3 to −12 M€)</td></tr>
</table>

## Infections

Infections have no requirement -- whoever wins a card under an Infection tile gets the
penalty unconditionally. Every infected card also gains an "Infected" tag.

<table>
<tr><th>Infection</th><th>Shows as</th><th>Effect</th></tr>
<tr><td>Cost Inflation</td><td>Overpriced</td><td>Cost +4 M€</td></tr>
<tr><td>Value Siphon</td><td>Siphoned</td><td>−1 VP</td></tr>
<tr><td>Power Drain</td><td>Drained</td><td>Lose 2 Energy the first time it's played</td></tr>
<tr><td>Plant Rot</td><td>Rotted</td><td>Lose 2 Plants the first time it's played</td></tr>
<tr><td>Steel Rust</td><td>Rusted</td><td>Lose 2 Steel the first time it's played</td></tr>
<tr><td>Titanium Corrosion</td><td>Corroded</td><td>Lose 1 Titanium the first time it's played</td></tr>
<tr><td>Heat Loss</td><td>Chilled</td><td>Lose 2 Heat the first time it's played</td></tr>
</table>

Multiple tiles can cover the same slot, so a single card you win can come away with more
than one Mutation and/or Infection stacked together.

## New corporations

<table>
<tr><td><b>Blacklab Cartel</b> (Science, Crime; starts with 38 M€ and 1 corruption -- requires the Underworld expansion)</td><td>Action: spend 1 corruption. Look at 2 random cards from an opponent's hand, choose one, and infect it with one of 2 random Infections.</td></tr>
<tr><td><b>Helix Conference</b> (Science; starts with 40 M€)</td><td>Whenever you play a Science or Microbe tag (including this card's own), either bank a resource here, or -- once 2 are banked -- spend 2 to apply one of 3 mutations (Science Patron, Gigantic Undertakings, or Building Mogul) to a card in your own hand.</td></tr>
</table>

## Recognizing a mutated or infected card

A mutated card shows a green "MUTATED" ribbon; an infected card shows a red "INFECTED"
ribbon next to it (a card can carry both). Cost changes glow the cost number green
(mutation) or red (infection). The card's name shows the mutation/infection's prefix word,
though its real identity never changes.

## Mutation/Infection Simulator

A standalone reference page at `/mutation-simulator`, unrelated to any live game: pick any
card from the full catalog, check off any number of Mutations and/or Infections, and see the
card's cost/tags/VP recalculated side by side with the original. It's a rules-lookup tool,
not something you interact with mid-game.

## Compatibility

Blacklab Cartel requires the **Underworld** expansion to be enabled (it spends corruption).
Helix Conference has no expansion dependency.
