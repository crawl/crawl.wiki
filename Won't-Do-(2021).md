# Refused and Rejected Concepts List

This is a list of often-suggested concepts that will deliberately never be
incorporated in crawl for various reasons. It is meant both to record the
reasons for their rejection and help people shape an idea of what is a good
"crawl concept".

This list is incomplete, out of date, and is for illustration plus historical reference. Please refer to the [current Won't Do list](https://github.com/crawl/crawl/wiki/Won't-Do-(2024)) before bringing this list up.

- Choosing your colour as a Draconian
  - Dr isn't meant to be nine subspecies, but to introduce a challenge where the player must adapt to the colour.
  - Similar for Ds muts
- Crafting.
  - The fun part of games with crafting is building something far better than
    could possibly drop. Unfortunately, this tends to make for optimal,
    no-brainer plays: always build the axe of Woe.
  - Combine this with crawl's emphasis on tactics and hack n slash gameplay, as
    opposed to being a sandbox, and extensive crafting is a won't do.
  - There are brand and enchant scrolls, which are limited enough to avoid
    balance issues and offer some interesting choice (hoard vs use
    immediately).
- Throwing potions, or dipping weapons into them
  - Weapon dipping is a subset of crafting.
  - In line with the clarity design goal, each item type has a single mode of
    interaction. Potions are quaffed, darts are thrown.
- Scroll of brand armour
  - Creates really boring un-decisions when armour of pondering generates,
    among other issues.
  - Unlike a weapon where the player can only use one at a time, the abundance
    of aux slots means they can be easily spread around.
- Dual wielding
  - Balancing 1-hand + shield vs 2-hand weapons to ensure interesting tradeoffs
    is already delicate enough without adding (number of 1-handers)^2 new
    2-handed weapons.
- Commands for individual monsters. ("give", "take", or assigning tasks like
  "follow me", "attack" to single allies). This is only relevant for permanent
  (or very longterm) allies, which over the development process have been
  removed or redesigned in ways to reduce the desire for this sort of feature.
- Restoring saves after death. There's Felids since version 0.8, though.
  - Crawl is a Roguelike! Come on, permanent death is a key feature.
- Two-headed player species. In particular, no to two-headed playable ogres,
  double no to wearing two amulets at once and double double no to simultaneous
  religions. (Combination: balance issue, interface issue, and technical
  nightmare).
- Selling items in shops
  - This just leads to scumming (drudgery) anyway.
- Getting loot from player ghosts (like bones in Nethack)
  - Again, scumming. Not much fun.
- Containers (like sacks or bags): 52 item slots, that's it.
  - For everything else, there's the stash tracker.
  - Hoarding creates far more tedium than interesting decisions.
- Removing the Ecumenical Temple.
  - It serves as an important milestone for almost all new and some veteran players, and creates flavour (there are animosities among the gods, but they are of the Greek or Norse type, not of the monotheistic variant).
- Adding acid spells to the Poison Magic school.
  - Poison is already well-defined, adding spells that bypass all of its drawbacks/advantages does not improve it.
  - Acid damage is not very different from plain nonelemental damage for
    players, since acid resistance is so rare and the monster corrosion effect
    is mostly insignificant.
- Removing Paralysis
  - Paralysis is interesting because it is impossible to respond to after being paralyzed.
- Different amounts of defence against different kinds of physical damage
  - (e.g., skeletons weak to maces and strong vs daggers as in D&D)
  - This mostly adds complication without any kind of noticeable effects. If
    the effect is strong enough to change player behaviour at all, then it will
    be in ways we don't actually want to encourage because they're not any fun,
    for example:
    - Good players must memorise a table of what kinds of weapons are best
      against every kind of enemy, armour, etc.
    - Good players must carry weapon swaps for dealing with specific enemy
      types. We already have hydrae, and they're bad enough on that front.
