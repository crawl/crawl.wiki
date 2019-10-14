The goal of [ebering's positional magic branch](https://github.com/ebering/crawl/tree/positional-magic) is to overhaul crawl attack magic aiming towards the following goals

1. Further differentiate attack magic from ranged combat
1. Make tactical positioning more relevant for magic users (interleaves with previous)
1. Further differentiate elemental schools among one another

These have been long standing goals; some efforts have been made over the years. Two major themes of these past attempts have been: tweak ranges, and funky cone targeters. Neither of these are particularly satisfying. The range differences (Bolt of Cold vs. Bolt of Fire e.g.) mostly don't affect strategic decision making over spell school and play basically the same. Funky cone targeters are hard to reason about, and often just pointed at a single target anyway.

To articulate a guiding player thought we'd like magic to induce often: "Should I use one of my spells, or move to make one or more of them more effective first?". This will eventually collide with luring, but that's a problem with luring shared by melee (and ranged to a lesser extent).

There are some other issues with magic that I (ebering) would like to look at in 0.25, but I'll start here. When the branch is a bit more mature and team members have had a chance to comment I'll start adding the results to trunk in an incremental fashion for play testing &c.

This page is organized by spell school, looking at conjurations and elemental schools. Dual school spells are listed in their element.

# Rough elemental themes

These are sketches, not all spells in the school will fit this description exactly, but these are the themes I'm going for.

- Fire "somewhat directed but explodey" or "set a nearby thing on fire over time"
- Air "bouncy, pointy, hard to direct"
- Ice "diffuse"
- Earth "directed"
- Poison "poisoning things" or "alchemy"
- Pure conjurations "pure magic" 

# Air

Air is already in a very good place. The single-target spells in air are Shock, Lightning Bolt, and Airstrike. Shock and LBolt bounce, and getting the most out of them requires some maneuvering. The remaining attack spells are clouds, non-target damage that depends on monster arrangement and target position, and a fixed position summon. SLS does have some issues related to being a summon, but as an attack spell it's very different from ranged and requires positional thought, so for the purposes of this exercise it's in a good place.

That leaves Airstrike. Airstrike is also in a pretty good place: it's smite targeted which is different from ranged. 

## Changed spells

### Airstrike

A good place doesn't mean there's no room for variation. Airstrike could scale with the empty space around the target. This is currently in the branch.

# Fire

Single target ranged conjurations are the primary culprit for "sameness". Fire has several of these. Fireball, while a directed single target spell, always hits and explodes; its signature properties that make it distinct from ranged (except one randart) and require some positional thinking (can't use it well in close quarters).

Flame tounge is L1; while I'd prefer something other than "damage but red" here, getting good positional effects requires some AOE or an air like approach. The range scaling does make it a bit more strategically interesting than a fixed range spell, and distinct from the other L1 damage spells. Some room will have to remain for these single target spells.

## Remove

Two spells can be unapologetically removed: Throw Flame and Bolt of Fire. The classic "damage but red" spells have no place in this overhaul.

## New Spells

### Starburst

L6 Fire/Conjurations. Fires a bolt of fire in each of the cardinal directions at range 5 (6 with Veh) with some fuzzing that decreases with spellpower. A sketch of the possible attack patterns as currently implemented (in open space) (include the rotation the other way).

```
....#...... .....#.....
....#...... .....#.....
....#...... .....#.....
.....#..... .....#.....
.....#..### .....#.....
...##@##... #####@#####
###..#..... .....#.....
.....#..... .....#.....
......#.... .....#.....
......#.... .....#.....
......#.... .....#.....
```

This fits with the "directable and exploding" theme of fire, but replaces Bolt of Fire's arbitrary targeting with a positional configuration. The fuzzing might not be a good idea, since it makes the spell harder to reason about and might be frustrating to use. The range could also go up to 6, which would guarantee a hit 3 cells out instead of 2 like the current implementation.

## Changed spells

### Inner flame 

As an attack spell this is awkward to use: the caster must kill a monster adjacent to the target. Until then the spell does nothing. It often gets used on allied monsters (skeletons and snakes, it doesn't work on summons) and shines a bit brighter there.

To open up more positional opportunities, I've decided to experiment with having it place flame clouds whenever the hexed monster takes damage. This makes it a stronger damaging spell, but also gives opportunities for breaking up packs or isolating a monster using clouds.

### Conjure flame

A very strong spell as it can be used to hold monsters that won't enter flame clouds at bay indefinitely, and used to build flame cloud walls that monsters will path into. (Again, the walls can be maintained for some time with the renewal feature).

Based on minmay's suggestion I've implemented having CF start on the caster's square only, the caster is immune to the cloud the turn after casting but must then either move or take damage. This eliminates the tedious refresh shelter and makes building walls take longer. It does also allow a player to create a flame cloud gap in a hallway, so the extent to which this change is a pure nerf is debatable.

# Ice

The "diffuse" school, most of Ice's spells are in a good place. The three that don't fit well with this overhaul are Throw Frost, Throw Icicle, and Bolt of Cold.

The changes as listed currently leave the IE starting book a little thin. A L2 Ice/Hex variation on slow would fit thematically with the book...

## Remove

The three baddies, Throw Frost, Throw Icicle, and Bolt of Cold

## New spells

### Hailstorm

L4 Ice/Conjurations. Throw Icicle like mixed damage, maybe less dice. AOE in an annulus of inner radius 2 outer radius 3 (4 with Veh). Sketch of the attack pattern.

```
.........
.#######.
.#######.
.##...##.
.##.@.##.
.##...##.
.#######.
.#######.
.........
```

A L4 AOE might be too strong, but the annular attack pattern is probably constraining enough to make it acceptable. I'm undecided on the impact of Veh (plus range or not?) and the interaction with allies (miss, hit but not hurt rC+ allies, hit all allies).