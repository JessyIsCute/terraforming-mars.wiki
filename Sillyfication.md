# Sillyfication (fan expansion)

[Source repository](https://github.com/JessyIsCute/terraforming-mars)

## Rules
<table>
<tr><td valign="top">
<ul>
<li> ~100 new project cards
<li> 8 new preludes
<li> 7 new corporations
</ul>
</td></tr>
</table>
(Includes silly cards)

Sillyfication is a large, general-purpose card pool -- deliberately silly names, but every
card reads with the same terse, official-style wording as a real Terraforming Mars card. It
isn't built around one central new mechanic; instead it's a broad mix of automated, active,
and event cards spanning every tag, plus a handful of genuinely new tricks (real card
duplication, tag-substitution corporations, mid-generation research phases) sprinkled in
among more ordinary resource-and-production cards. A related fan module that used to be
folded into this one, "Teco," has since been fully merged in -- its cards (numbered `T##`)
are just part of the Sillyfication pool now. A separate expansion, **BetterMars**, was later
split *out* of Sillyfication and is documented on its own page.

## New corporations

<table>
<tr><td><b>Wellness Deluxe</b> (Earth; 32 M€, 4 heat)</td><td>First action: place an ocean. Whenever any ocean tile is placed (by anyone), gain 2 heat. Whenever the temperature rises a step, gain 1 M€.</td></tr>
<tr><td><b>Venus Ventures</b> (Venus, Venus; 40 M€, 2 M€ production)</td><td>Playing a Venus tag (including its own) adds a floater to any card. Action: remove any number of floaters from here for 2 M€ each.</td></tr>
<tr><td><b>Critterworld</b> (Animal; 36 M€, 8 animals on itself)</td><td>First action: draw 2 cards with an Animal tag. Whenever you add an animal to another card, mirror 1 animal onto this one. Action: remove 1 animal from any of your cards for M€ equal to half the animals held here. 1 VP per 4 animals here.</td></tr>
<tr><td><b>Nereid Biosystems</b> (Jovian, Microbe; 35 M€)</td><td>First action: draw a Jovian-tag card and a Microbe-tag card. Your Jovian tags also count as Microbe tags. Playing a Jovian tag adds 2 microbes to any card. Microbes on your cards can pay for Jovian-tagged cards at 2 M€ each.</td></tr>
<tr><td><b>The Syndicate</b> (Crime; 50 M€, −5 VP; needs Turmoil)</td><td>Starts with 1 influence. Playing any card with a negative-VP icon (including its own) gains 1 corruption (needs Underworld) and places a delegate. Action: spend 1 corruption to permanently add a delegate to your reserve.</td></tr>
<tr><td><b>Epsilon Dample</b> (Power, Building; 29 M€, 9 steel, 3 energy; needs Delta Project)</td><td>Grants a second, independent marker on the Delta Project track, movable either direction for energy, re-triggering that position's reward each time it lands there.</td></tr>
<tr><td><b>Zeta Tollkeeper</b> (14 M€, 6 M€ production; needs Delta Project)</td><td>Action: re-trigger your current Delta Project track position's reward on demand, without moving your marker.</td></tr>
</table>

## Notable mechanics

Most of the pool is straightforward resource/production/tag cards, but a few introduce
tricks worth knowing about specifically:

- **Real card duplication.** *Project Imitators* copies an opponent's played Automated card
  into your own hand as a genuinely independent card (discounted for the generation).
  *Prelude Cloning* copies and immediately plays a prelude an opponent has already played.
  *Deimos Double Down* hands every player a fresh copy of one drawn Space event -- the only
  card that duplicates outward to everyone rather than to yourself.
- **Tag substitution.** Nereid Biosystems (above) makes your Jovian tags also count as
  Microbe tags for every other card and requirement check in the game, not just its own text.
- **Dynamic tags.** *Gambling Problem* has no fixed tags printed on it -- it reveals and
  discards the top 2 deck cards when played and permanently takes on the union of their tags.
- **A global cost tax.** *Tag Taxer*, played as the very first action of a generation, makes
  every card cost +1 M€ per tag *the buyer* already owns matching that card's tags, for the
  rest of the generation.
- **An extra Research Phase.** *Research Phase* forces a full, out-of-cycle research phase
  mid-generation -- every player draws 4 and may buy, just like a generation start.
- **Simultaneous hand-swapping events.** *Rotating Hands* has every player pick a card to
  pass to the next player in turn order, all at once. *Show and Tell* has every opponent
  reveal 2 hand cards into a shared pool, and you pick 2 to keep.
- **Forced trades.** *Swaperoo* and *Switcharoo* make you send resources to a chosen
  opponent in exchange for a different resource type back (respecting any card that protects
  resources from being taken).

Several cards (*Project Imitators*, *Tag Taxer*, *Rounding Error*) independently hook the
same underlying "adjust this card's purchase price" mechanism for different purposes --
worth knowing that a temporary discount, a "tax," and an odd-cost rebate are all built the
same way under the hood, so they can in principle stack.

## Compatibility

A modest slice of the pool requires another expansion to appear at all:

<table>
<tr><th>Requires</th><th>Cards</th></tr>
<tr><td>Venus</td><td>Venus Ventures (corp), Venusian Subsidiary, Venusian Bees, Venuphile</td></tr>
<tr><td>Turmoil</td><td>The Syndicate (corp, also needs Underworld), Corrupt Governors, Nepotism, Evergreen Forest, Insurance</td></tr>
<tr><td>Underworld</td><td>The Syndicate (corp, also needs Turmoil), Insider Trading, Market Crash, Underground Worms</td></tr>
<tr><td>Prelude</td><td>All 8 prelude cards (Deimos Double Down, Generous Redistribution, Slow Start, Prelude Gambit, Balance, Mars Homestead Act, Insider Trading, Market Crash), plus the project card Prelude Cloning</td></tr>
<tr><td>Moon</td><td>Pharmacy on Luna, Moon Cow</td></tr>
<tr><td>Colonies</td><td>Overcrowded Colony, Colony Sale</td></tr>
<tr><td>Pathfinders</td><td>Garbage Dumps</td></tr>
<tr><td>Delta Project (a separate fan module)</td><td>Epsilon Dample and Zeta Tollkeeper (both corporations)</td></tr>
</table>

Everything else in the module -- the large majority of the pool -- works with the base game
alone.
