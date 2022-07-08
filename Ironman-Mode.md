# Ironman Mode

## Overview

Inspired by a suggestion from Hellmonk, Ironman Mode is a linearized version of Dungeon Crawl. Once you go down stairs, you don't go up again! It's intended to be a fun alternate way to play Crawl, offering strategic branching choices at many junctures.

I'm also hoping to make Ironman runes into into recognition for taking more dangerous choices throughout the game, rather than as mainly late-game pickups. More on this later.

I'm *not* trying to make the game harder overall - no upstairs certainly is a difficulty increase in itself, but I believe it should be possible to offer compensatory buffs to the player and/or nerfs to enemies. I'm also not trying to preserve all content from normal crawl - it's quite likely that some branches and features (eg treasure troves, ghost vaults) may get cut, at least at first. Scoring will also not be directly comparable to normal crawl.

## Stone Stairs

As at present, floors will have downstairs, hatches, shafts, and/or branch entrances.

### Stairs

Once you go down stairs, you can't go back up 'em again. I'd like to take a leaf from Rift Wizard's book and let the player 'preview' downstairs, taking a peek down each before choosing which one to descend.

The hope is that this will help 'despoiler' choices, by letting the player see what different branching choices & downstairs actually have behind them, make ambush vaults a bit less brutal, and keep the 'three downstairs' rule meaningful. If this turns out to be tedious to play, we can cut or change it.

### Hatches

Hatches will be like stairs, but without the ability to 'preview' the destination. Once you're down, you're down!

### Shafts

Shaft trap features will work as hatches: they'll take you (or an unlucky monster) down exactly one floor.

Shaft malevolence effects (formerly known as exploration traps) will not exist.

### Branch Entrances

Branch entrances will allow previewing, as with stairs. Also as with stairs, you won't be able to come back up the way you came - even in something like Temple, when you leave, you'll arrive at the next level, not the one you came from.

There will be no normal downstairs, hatches or shafts on levels containing branch entrances. (This may require some vaults magic.)

## Runes
The linearity of Ironman means that the traditional purpose of runes, forcing the player to get in scary and exciting fights, is no longer relevant - it's not possible for the player to skip, say, Shoals:4 and then come back once they're powerful enough to trivialize the enemies. Requiring runes to enter Zot just has the potential to soft-lock the player, which isn't great.

Instead, I'd like runes to become a way for players to dynamically configure the difficulty of the game. Newer players, or players with a weaker character, can choose 'runeless' branches, while those seeking more of a challenge can try to shoot for some or even all runes. It may not be possible for all characters to get all runes (though I'm sure Yermak et al will prove me wrong on that). Picking rune routes may have some minor XP or loot associated, but overall should be winrate negative.

There should be many opportunities to pick up runes, not just at the end of the game. For example, players might be able to pick between entering the Ecumenical Temple or the Corrupted Shrine - the latter holds a rune, but also many dangerous demons and undead. This will provide exciting difficulty spikes for those who enter, and, if we balance rewards properly, should *not* result in a 'power spiral'.

This might be wildly overambitious and not make it in (at least for the first draft of Ironman), but it'd make me quite happy. We'll see.

I'll go into more detail about this below.

## Route

Here's a proposed 'runeless route' through the game - the easiest possible path.

```
D:1-5
Temple (TODO: decide whether we still want to randomize branch depths, and how much if so)
D:6-9
Lair:1-3
Orc:1-2
Lair:4-6?
D:10-15
S:1-3 (pick one of two)
Elf:1-2
Vaults:1-4
Depths:1-4
Zot
```

Orb run TBD - perhaps there will be a few (new) floors after picking up the orb, or perhaps just leaving Zot:5 with the orb will be a win. (Could also do a Brogue thing with mandatory orbrun extended, I suppose.)

## Rune Opportunities

Some ideas for where to place runes:
- Corrupted Shrine (alternating with Temple, per above)
- Something in/near Orc?
- End of Lair?
- End of D?
- End of S?
- Second S-branch (but just the last floor?)
- Elf:3
- Crypt after Vaults?
- Vaults:5 at end of Depths (instead of Zot:1?) (allow Slime:$ as an alternate, cut the rest of Slime?)

TBD: what should these rune floors be exchanged for? (the first floor of the next section, eg Lair:6 instead of D:10 or S:4 instead of Elf:1?)

TBD: where to put Hells, Tomb, and/or Pan?

TBD: What about the Abyss rune? Can we just leave that unchanged? Weird, if so.

## Miscellaneous Notes

I'm inclined to leave timed portals unchanged - they should work fine-ish.

We'll need to enforce connectivity more vigorously, and probably change Orc generation (and Slime, if we keep that).

As alluded to above, vaults that the player is expected to only come back to much later don't work in Ironman. That includes treasure troves, ghost vaults, and many other transporter vaults/runed vaults. These should either be cut or altered for Ironman.

Delver is out. Ignis (powers & wrath) will require some thinking.

We'll really need to do some thinking about how to scale XP & loot for the shorter and otherwise changed game.