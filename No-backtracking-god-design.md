# No backtracking god (possible Dithmenos rework)

**Note: This entire design is a work in progress and subject to major
revisions.**

This god enforces a "no backtracking" conduct where the player may not return
to a level once they've exited via one of its downstairs. Hence sub-branches
must be entered before exiting level where they generate, or they can't be done
at all. The idea is to make level monsters easier (or harder) based on how
difficult the level is relative to a player's XL by modifying monsters
appropriately. Additionally, players receive rewards in terms of passives
(and possibly actives) after they enter a new branches that are in addition to
the fixed set of rewards based on piety gain.

Some primary aims:

* Introduce new tactical consideration for how to conquer a level when up
  stairs can't be used, including use of stealth and temporarily or permanently
  avoiding combat with some monsters on the level.

* Introduce strategic considerations based on whether to attempt a given branch
  beyond the usual need runes and additional XP and loot.

Although a "stealth build" may not be required when using this god, attempting
to "brute force" via conventional combat may require targeting specific
branches to get specific powers that enable this approach. Conversely stealth
and avoidance perks may be easier to come by through this god.

Some secondary aims, which are optional:

* Use Dithmenos' lore and abilities as a basis for this god. Dith is commonly
  seen as a lackluster god because it's not especially great at realizing a
  stealthy play-style relative to other choices.

* Incorporate the Harm effect into the god's design. This would likely be as
  part of a conduct attached to a particularly powerful (possibly
  stealth-based) reward for e.g. a rune branch.

## Mechanics

### Stairs, Branch Entrances, and Runes
Dith locks all upstairs, up hatches, and branch exits so long as you worship.
Upon entering a branch, the player must proceed to the branch end where they
can take an exit provided by Dith. This exit will return the player to the
parent branch level from which they originally entered the current branch.

For Rune branches, Dith creates the branch exit at the location of the rune
when the rune is obtained. This forces the player to pick up the rune before
exiting. For branches without runes, we'll need a simple modification to the
end vaults that places a glyph resolving to the branch exit that will only
appear when the level generates with the player worshiping Dith. Unlike the
rune branch exits, these generate immediately.

#### Entering Zot
We still require 3 runes to enter Zot, but this can create unwinnable games if
the player manages to reach Depths:$ without obtaining any runes. The solution
I'm proposing is to always place an entrance to Hell on Depths:$. Additionally
we can require that the player have 3 runes before the exit to the Vestibule
is unlocked. However this doesn't require 3 runes from Hell branches, merely 3
runes of any type.This would apply regardless of where the player entered Hell,
e.g.  also when entering from the "hellmouth" Lair ending.

The Lore for this mechanic can be something about enmity between Makhleb and
Dith.

#### The Orb run
My current plan for the orb run is to reverse the stair lock so that the player
can only take upstairs, up hatches, and branch exits.

### TODO: Monster scaling
Scaling monsters upwards and especially downwards in threat level is a
necessity for this god. We're asking players to enter places like Lair branches
and Elf when they're far under-leveled for those areas. It's also necessary to
scale monsters upwards so that significantly more power players returning from
sub branches won't find the remained of the parent branch to be trivial.

### TODO: Branch entry rewards

### TODO: Piety gain
Possibly exploration piety is the best fit here.

### TODO: Abandonment and Wrath
