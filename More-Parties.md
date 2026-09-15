# More Parties (fan expansion)

[Source repository](https://github.com/JessyIsCute/terraforming-mars)

## Rules
<table>
<tr><td valign="top">
<ul>
<li> 6 new Turmoil parties (Populists, Spome, Empower, Bureaucrats, Centrists, Transhumanists)
<li> 30 new Global Event cards, each tied to one of the 6 new parties
<li> A party "swap-in" mechanic for events tied to a party not currently in play
</ul>
</td></tr>
</table>

More Parties doubles the Turmoil pool: a game now randomly seats **6 of 12** parties (the 6
official ones plus these 6 new ones) instead of using all 6 official parties automatically.
The new parties lean into more speculative-futurist territory than the official industrial
lobbies -- event-card demagoguery, energy-as-currency, delegate/influence hoarding, tag
diversity, lunar/colony sprawl, and postlude/milestone-swapping -- and, like the official
parties, each has 2 Bonuses (both apply every generation) and 4 Policies (only the ruling
party's is active).

## The 6 new parties

### Populists
- **Bonus:** Gain 1 M€ for every Event card you've played.
- **Bonus:** The player(s) with the most Event cards played gain 1 TR.
- **Policy:** Every time you play a card worth VP (positive or negative), gain or pay twice that many M€.
- **Policy:** Action: spend 5 M€ to return one of your played Event cards to your hand (not one that placed a special tile).
- **Policy:** Every time you play an Event card, draw 1 card.
- **Policy:** Action: spend 4 M€ to buy the first Event card.

### Spome
- **Bonus:** Gain 1 M€ for every lunar habitat tile you have.
- **Bonus:** Gain 1 M€ for every tile you own adjacent to a city, and for every colony you have.
- **Policy:** Every time you place a city tile, draw 1 card.
- **Policy:** Every time you place a lunar habitat tile, gain 4 M€.
- **Policy:** Action: pay 15 M€ (titanium usable) to place a colony.
- **Policy:** Not implemented in this codebase (the source text needs concepts -- a "town tile," an individual city track -- that this engine doesn't model).

### Empower
- **Bonus:** Gain 1 M€ for every Power tag and every card with no tag you have.
- **Bonus:** Gain 1 M€ for every energy production level you have.
- **Policy:** You may use energy as M€, at 2 M€ per energy.
- **Policy:** Every time you raise or lower your energy production, gain 2 energy.
- **Policy:** You're considered to have 2 more Power tags.
- **Policy:** Action: choose a Power-tagged card, spend 4 M€ to buy the first card with that tag.

### Bureaucrats
- **Bonus:** Gain 2 M€ for every delegate you have in a party.
- **Bonus:** Gain 2 M€ for every influence you have.
- **Policy:** Action: spend 5 M€ to buy the first Active card.
- **Policy:** At the start of each turn, pay 3 M€ minus your influence (or as much as possible).
- **Policy:** Every time you place a delegate, gain 3 M€.
- **Policy:** Every time you play a card, discard a card. Doesn't apply to the chairman.

### Centrists
- **Bonus:** Gain 1 M€ for every different tag you have.
- **Bonus:** Gain 2 M€ for every kind of tile you have.
- **Policy:** Action: pay 1 of each standard resource except M€, gain 15 M€.
- **Policy:** Action: pay 7 M€ to raise one of your lowest productions 1 step.
- **Policy:** Every time you play a card with a tag you didn't already have, gain 4 M€.
- **Policy:** Action: choose a tag you don't have, spend 4 M€ to buy the first card with that tag.

### Transhumanists
- **Bonus:** Gain 1 M€ for every Wild tag and every card with a tag requirement you have.
- **Bonus:** Gain 2 M€ for every milestone or award you've claimed.
- **Policy:** You're considered to have 1 more Wild tag.
- **Policy:** Every time you play a standard project, gain 2 M€.
- **Policy:** Action: pay 15 M€ to draw and play a Prelude card.
- **Policy:** Action: spend 10 M€ to draw an unused milestone and an unused award, swap one in for an unclaimed milestone or unfunded award, then optionally claim/fund it immediately.

A few policies above are deliberate compromises where the original fan text leaned on concepts
this codebase doesn't model (population tracks, town tiles, postlude cards) -- each was
replaced with a mechanically-similar effect built from existing systems.

## The 30 new Global Events

Each event is tied to exactly one of the 6 new parties above (never an official one) --
that's the delegate icon shown when it's revealed a generation ahead.

<table>
<tr><th>Event</th><th>Party</th><th>Effect</th></tr>
<tr><td>Anti-Government Sentiment</td><td>Spome</td><td>Players with 3+ planet tags (reduced by influence) lose 5 M€.</td></tr>
<tr><td>Atmospheric Ports</td><td>Spome</td><td>Gain 2 M€ per active card holding a floater, plus influence.</td></tr>
<tr><td>Belt Tightening Policy</td><td>Centrists</td><td>Lose 2 M€ per 2 Automated cards owned (reduced by influence); discard an Active card or remove 2 card resources.</td></tr>
<tr><td>Black Swan Manifestation</td><td>Populists</td><td>Draw 1 card per 3 science tags (influence counts as science tags).</td></tr>
<tr><td>Brain-Machine Coupling</td><td>Transhumanists</td><td>Gain 1 delegate per 2 cities owned, plus influence.</td></tr>
<tr><td>Closed Biospheres</td><td>Spome</td><td>May lower plant production 1 step for 2 floaters, 3 titanium, or 5 steel (your choice), boosted by influence.</td></tr>
<tr><td>Construction of the Dyson Swarm</td><td>Bureaucrats</td><td>Lose 2 M€ per Infrastructure tag; most Infrastructure tags gains 2 TR, second-most gains 1 TR.</td></tr>
<tr><td>Cybernetic</td><td>Transhumanists</td><td>5+ science tags (with influence) raises titanium production 1 step.</td></tr>
<tr><td>Digitalization</td><td>Transhumanists</td><td>Lose 2 M€ per city/colony owned (capped, reduced by influence); may re-use up to 2 active-card actions.</td></tr>
<tr><td>Effects of Radiation</td><td>Spome</td><td>Lose 4 energy (reduced by influence); gain 2 M€ per Power tag.</td></tr>
<tr><td>Energy Economics</td><td>Empower</td><td>Gain 3 energy; lose 2 M€ per Power tag (capped, reduced by influence).</td></tr>
<tr><td>Extraterrestrial Politics</td><td>Centrists</td><td>4+ planet tags (influence counts as one) choose 2 titanium, 4 steel, or 5 M€.</td></tr>
<tr><td>Favoritism</td><td>Populists</td><td>Lose 5 placed delegates, reduced 1 per 3 cards in hand.</td></tr>
<tr><td>Financial Crisis</td><td>Populists</td><td>Gain 5 M€, then lose 1 step of M€ production per 5 TR above 15 (capped, plus influence).</td></tr>
<tr><td>Illegal Orbiting</td><td>Bureaucrats</td><td>Lose 1 M€ per Earth tag (capped, reduced by influence); most Space tags raises titanium production 1 step.</td></tr>
<tr><td>Independent Carriers</td><td>Bureaucrats</td><td>Take a colony bonus once per influence point; all colony tracks shift toward 0 colonists.</td></tr>
<tr><td>Interstellar Signal</td><td>Bureaucrats</td><td>Draw 1 card per influence.</td></tr>
<tr><td>Kuiper's Expansion</td><td>Empower</td><td>Gain 1 ore per Infrastructure tag and influence.</td></tr>
<tr><td>Life Extension</td><td>Transhumanists</td><td>Gain 2 M€ per city tile (plus influence); lose 1 M€ per city tag.</td></tr>
<tr><td>Loneliness in a Crowd</td><td>Spome</td><td>Gain 1 M€ per tagless card played, plus influence.</td></tr>
<tr><td>Mariner's Agreements</td><td>Centrists</td><td>Gain 2 M€ per city tag; draw 1 card per influence.</td></tr>
<tr><td>Old Earth Reserve</td><td>Spome</td><td>Gain 1 animal per Animal tag or per influence, whichever is higher.</td></tr>
<tr><td>Overpopulation</td><td>Populists</td><td>Draw 1 card; convert animals into microbes equal to microbe tags plus influence.</td></tr>
<tr><td>Population Collapses</td><td>Empower</td><td>All colony tracks shift toward 0 colonists; gain 2 M€ per colony.</td></tr>
<tr><td>Quantum Breakthrough</td><td>Empower</td><td>Draw 1 card per 2 energy-production levels (influence counts as production).</td></tr>
<tr><td>Radical Geoengineering</td><td>Empower</td><td>First player raises one global parameter and lowers a different one; lose steel per 5 TR above 15 (capped, reduced by influence).</td></tr>
<tr><td>Sanction on the Outskirts</td><td>Centrists</td><td>Lose 1 ore per Jovian tag (capped, reduced by influence); all colony tracks shift toward max colonists.</td></tr>
<tr><td>Speciation of Humanity</td><td>Spome</td><td>Most distinct tags (minus influence) discard 2 cards.</td></tr>
<tr><td>Universal Uprising</td><td>Bureaucrats</td><td>Gain 1 plant per greenery owned (plus influence); choose 5 M€ or 3 steel.</td></tr>
<tr><td>Venus Volcanism</td><td>Spome</td><td>Venus rises 2 steps (once); gain 2 heat per Venus tag (capped).</td></tr>
</table>

Nearly every event above scales off a player's **Turmoil influence** in some way -- as a
bonus multiplier, a threshold reducer, or a capped add-on -- which is the throughline for the
whole batch: political influence keeps mattering outside of just ruling-party selection.

Six events lean on another expansion to do anything meaningful (though none are blocked from
appearing without it): **Kuiper's Expansion**, **Construction of the Dyson Swarm**, and
**Sanction on the Outskirts** need High Orbit's Infrastructure tag/Ore resource; **Independent
Carriers** and **Population Collapses** need Colonies; **Venus Volcanism** needs Venus Next.

## The party swap-in mechanic

If a drawn Global Event's party isn't one of the 6 currently active in your game, that party
gets **swapped in** -- replacing whichever active party currently has the fewest delegates
(ties go to the leftmost board position). This keeps every drawn event's icon meaningful even
in a game that didn't happen to seat that particular party at the start.

## Compatibility

More Parties needs nothing beyond itself to function. A handful of its 30 Global Events are
more interesting (or only meaningful) with High Orbit, Colonies, or Venus Next also enabled,
as noted above.
