# Conglomerates (fan expansion, 2v2 team play)

[Source repository](https://github.com/JessyIsCute/terraforming-mars)

## Rules
<table>
<tr><td valign="top">
<ul>
<li> 2v2 team play (currently the only supported team size)
<li> New resource: Coordination
<li> 3 new team-only Standard Projects
<li> Team-scaled Milestones and Awards
<li> A live Team Score panel
<li> Teammate tile adjacency
<li> Shared Turmoil delegate colors
<li> Teammate Underworld corruption sharing
<li> 3 new project cards
</ul>
</td></tr>
</table>

Conglomerates pairs the table into two teams of two. Teammates share a new resource
(Coordination) that funds three Standard Projects benefiting a teammate, Milestones and
Awards get harder but reward the whole team, and several existing systems (tile placement,
Turmoil, Underworld) extend to treat a teammate a little like a second self. The goal is
cooperative play *within* the normal competitive structure -- your team still needs to beat
the other team, but you and your teammate are pulling in the same direction.

## Setup

On the Create Game screen, check the "Conglomerates" expansion box. A "Team" dropdown
appears next to each player's color choice. By default, players are paired by table order
(seats 1 & 3 form one team, seats 2 & 4 the other), matching the classic "sit crossed"
partnership arrangement so each player's neighbors are always on the opposing team.

Colors are locked while Conglomerates is on: **team 1 is always red + yellow, team 2 is
always green + blue.** This is deliberate -- team colors are fixed and predictable from game
to game, and different from the two *team* colors below so neither can collide with an
individual player's own color.

"Random First Player" still works normally: it randomizes who goes first without breaking
the alternating team seating (a full shuffle could otherwise seat two teammates side by
side).

Only 4-player, 2-team games are supported and tested today. The Create Game form will
reject any other team split.

## Term: Coordination

Coordination is a new per-player resource, separate from the six standard resources. It has
no production track of its own and can't be spent on card costs -- it exists solely to pay
for the three Team Actions below. Every player starts the game with **2 Coordination**, and
gains **2 more** at the start of every generation's production phase (regardless of how many
they currently have).

## Team Actions (Standard Projects)

Three new Standard Projects, usable once per turn like any other, each spending Coordination
instead of (or alongside) M€:

<table>
<tr>
<td><b>Give Patent</b>: Spend 2 Coordination. Give a card from your hand to your teammate.</td>
</tr>
<tr>
<td><b>Facility Access</b>: Spend 1 Coordination. Use one of your teammate's unused action
cards (not their corporation, unless they have Full Access Cooperation in play) as if it were
yours. The card is marked used against your <i>teammate's</i> turn, not yours.</td>
</tr>
<tr>
<td><b>Finance</b>: Spend 1 Coordination + 4 M€ + 2 of one standard resource (steel,
titanium, plants, energy, or heat). Send the M€ and the resource to your teammate.</td>
</tr>
</table>

**Escalating cost**: every time you use a given Team Action, its Coordination cost goes up by
1 *for you* (not your teammate), for the rest of that generation. Each of you tracks your own
cost separately. The cost resets back to its base value (2 / 1 / 1) at the start of the next
generation.

## Milestones

Milestone thresholds are scaled ×1.5 (rounded up) and evaluated on your **combined team
total** rather than your own stats alone -- e.g. Terraformer's threshold rises from 35 to 53
TR, combining both teammates' ratings. This applies to every milestone in the game, including
expansion ones (Venus, Turmoil, Moon, Ares, Underworld). Claiming a milestone still costs the
claimer 1 Coordination as usual, but its 8 VP is **team-only** -- it's added to your Team
Score, not to either teammate's own personal score.

Two exceptions:

- **Generalist** is redefined rather than simply scaled: instead of "1 point per production
  type you have at least 1 of," it requires your team's *combined* production of each of the
  6 resource types to be at least 2 (all 6, to claim).
- **Minimalist** (a maximum-hand-size milestone) and **Planetologist** (whose score is
  already capped at exactly its own threshold) are left unscaled -- scaling either would make
  them permanently unclaimable.

## Awards

Funding cost is raised from 8 / 14 / 20 M€ to **12 / 18 / 24 M€**. Awards are still ranked
live throughout the game, but ranking now compares each **team's** combined score, not
individual players. Funding an award still costs the funder 1 Coordination immediately; the
8 end-game VP is **team-only** (like milestones above) -- win-take-all to the team with the
best combined score (a tie means both teams get it), added to the Team Score, never to
either individual player's own score.

## Team Score

A live-updating panel shows each team's running total, broken into Players / Milestones /
Awards / Bonuses, plus each member's own personal score -- so you can see where your team
stands without waiting for the game to end.

## Tile placement

A teammate's tiles satisfy "adjacent to your own tile(s)" placement *legality* -- the
base-game greenery rule, and any card worded the same way (Mining Area, Arcadian
Communities, Kingdom of Tauraro's city preference). This does **not** extend to
adjacency-triggered *bonuses* (resource/card/TR gains for placing next to a tile, e.g. Storm
Surge Barrier or Hermetic Order of Mars) -- those only ever count your own tiles.

## Turmoil

Teammates place delegates under one shared color for display purposes: **team 1's delegates
are always orange, team 2's are always purple.** Delegate counts and ruling-party selection
work exactly as in the base game (a teammate's delegates already count toward the same
party). When your team holds a strict plurality of the new ruling party's delegates, both of
you gain 1 Coordination and your team gains 1 bonus VP.

Any card or rule that checks a minimum delegate count in a party (e.g. "requires a party
with at least 2 delegates") counts a teammate's delegates too, and that minimum rises from 2
to 3 in Conglomerates games.

## Underworld

At game end, once each player's own Underworld corruption has covered as much of their own
negative VP as it can, any *leftover* corruption a teammate still has can be used to offset
the other teammate's remaining negative VP.

## New cards

<table>
<tr><td><b>Selfish</b> (Automated, Earth, 10 M€)</td><td>Spend 1 Coordination. Increase your M€ production 4 steps.</td></tr>
<tr><td><b>Full Access Cooperation</b> (Active, 11 M€)</td><td>Facility Access can also use your corporation's action. When another player uses one of your action cards (including your corporation, with this card in play), gain 2 M€.</td></tr>
<tr><td><b>Help Request</b> (Event, 7 M€)</td><td>Give 2 Coordination to your teammate.</td></tr>
</table>

## Compatibility

Conglomerates has been built and tested for 4-player, 2-team games. Larger tables (3+
teams) aren't currently supported by the Create Game form's validation, even though most of
the underlying rules (tile adjacency, Turmoil sharing, Underworld sharing) don't inherently
assume exactly 2 teams.

## Known limitations / not yet implemented

- Unbalanced team sizes (e.g. 2v3)
- Team-level tiebreakers at game end
- Eliminated/resigned teammate edge cases
