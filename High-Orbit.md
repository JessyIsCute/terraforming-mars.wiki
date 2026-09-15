# High Orbit (fan expansion)

[Source repository](https://github.com/JessyIsCute/terraforming-mars)

## Rules
<table>
<tr><td valign="top">
<ul>
<li> 18 new Infrastructure cards, sold from a shared market instead of the deck
<li> New Infrastructure tag
<li> New Space &gt; Infrastructure play requirement
<li> Paid natively in Titanium (or M€, at a fixed rate)
</ul>
</td></tr>
</table>

High Orbit is about standardized orbital infrastructure -- asteroid mining rigs, orbital
shipyards, propellant depots, comsats, weather satellites, science facilities -- represented
as multiple identical physical copies of the same design rather than unique one-off project
cards. Instead of being shuffled into the normal project deck, all 18 designs live in a
shared, always-visible **Infrastructure market** that every player buys directly from.

## The Infrastructure market

The market has 3 rows of 5 slots, refilled from a supply deck of the 18 designs (3-5 physical
copies each). Buying a card from a row **locks that whole row** for the rest of the
generation -- no one else can buy from it until it unlocks and refills at the start of the
next generation. This means the available designs (and who can still afford them) shift
generation to generation, and a popular row can sell out fast.

## Cost and the Infrastructure tag

Every Infrastructure card carries the new **Infrastructure** tag automatically, and (except
Planetary Outpost) requires you to already have **more Space tags than Infrastructure tags**
to play it -- so your first one just needs a single Space tag, but each additional
Infrastructure card raises the bar. Cost is paid natively in **titanium** (1-4 titanium per
card), substitutable for M€ at a fixed 4 M€ per titanium you don't spend. Planetary Outpost
is the one exception: it costs M€ normally and carries a Building tag instead of
Infrastructure.

## The 18 designs

<table>
<tr><th>Card</th><th>Cost</th><th>Effect</th></tr>
<tr><td>Space Trading Station</td><td>3 Ti</td><td>Action: spend 2 titanium → gain 7 M€, or spend 5 M€ → gain 2 titanium.</td></tr>
<tr><td>Orbital Headquarters</td><td>2 Ti</td><td>Wild tag. On play, gain 10 M€. Whenever you play a card sharing a tag with your corporation, gain 1 M€.</td></tr>
<tr><td>Observatory</td><td>2 Ti</td><td>Holds Data (1 VP per 3). Action: discard a card from hand to add 1 data here.</td></tr>
<tr><td>Propellant Depot</td><td>2 Ti</td><td>Holds Ore. Action: spend 1 energy to add 1 ore to any ore-capable card, or spend 1 ore here for 2 M€.</td></tr>
<tr><td>Auto Factory</td><td>2 Ti</td><td>Holds Ore. Action: add 1 ore to itself, or spend 1 ore here for 1 titanium, or spend 1 ore here for 2 steel.</td></tr>
<tr><td>Asteroid Mine</td><td>2 Ti</td><td>Holds Ore. Action: add 2 ore to any Infrastructure card you own, or remove 2 ore here for 1 energy + 1 heat.</td></tr>
<tr><td>Freighter</td><td>3 Ti</td><td>Holds Ore. Action: lower any colony track 1 step (gain 1 ore here if it had none), or spend 1 ore here to raise any colony track 1 step.</td></tr>
<tr><td>Orbital Shipyard</td><td>3 Ti</td><td>Space tag. Whenever you play a card with the Infrastructure tag (including itself), gain 2 M€.</td></tr>
<tr><td>Navigational Beacon</td><td>3 Ti</td><td>Cards with the Space tag cost you 1 M€ less.</td></tr>
<tr><td>Comsat</td><td>1 Ti</td><td>Whenever you perform a trade action, gain 1 M€.</td></tr>
<tr><td>Weather Satellite</td><td>1 Ti</td><td>Whenever you raise your own TR, gain 1 M€ per step.</td></tr>
<tr><td>Hydroponics</td><td>4 Ti</td><td>Action: spend 1 energy for 2 plants.</td></tr>
<tr><td>Salvage Depot</td><td>1 Ti</td><td>Action: spend 1 energy to shuffle the discard pile and draw a card from it.</td></tr>
<tr><td>Powersat</td><td>1 Ti</td><td>Action: spend 2 titanium for +1 energy production.</td></tr>
<tr><td>Planetary Outpost</td><td>4 M€</td><td>Building tag, no Space/Infrastructure requirement. On play, become first player. Only one copy may be played per generation, across all players.</td></tr>
<tr><td>Space Habitat</td><td>4 Ti</td><td>Action: spend 1 titanium for +1 M€ production.</td></tr>
<tr><td>Science Facility</td><td>3 Ti</td><td>Holds Science. Action: spend 1 energy + 1 titanium to add 1 science, or spend 1 science here to look at the top 4 deck cards and keep 1.</td></tr>
<tr><td>Probe</td><td>1 Ti</td><td>Holds Data (1 VP per data). Action: spend 1 M€ to reveal the top deck card, adding 1 data if it has the Science tag; discard it either way.</td></tr>
</table>

## Known deviation from the physical card

**Propellant Depot's** second action is a simplified stand-in: the printed card lets you
spend stored ore as 2 M€ specifically toward the cost of a Venus, Moon, or Jovian-tagged
card, but the payment system has no hook for a resource that's both scoped to one card and
gated by the tag of whatever you're buying. It's implemented here as a flat "spend 1 ore for
2 M€" conversion instead.

## Compatibility

High Orbit needs nothing beyond itself. A couple of cards are aware of other expansions
without requiring them: **Freighter** and **Comsat** interact with Colonies' trade track and
trade action (harmless no-ops without Colonies), and **Weather Satellite** triggers off any
TR increase regardless of which expansion caused it.
