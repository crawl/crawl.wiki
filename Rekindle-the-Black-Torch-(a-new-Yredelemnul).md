# The state of permanent allies in general and Yred in particular

Permanent ally gameplay has been acknowledged as a wart in crawl [for almost a decade](https://crawl.develz.org/mantis/view.php?id=5475). [Past discussion focused](https://crawl.develz.org/wiki/doku.php?id=dcss:brainstorm:interface:ally_management) on the recall babysitting issue, and ultimately we ended up with inter-level recall with delay. At the time there was concern that this would lead to ally parking plus recall the swarm when a powerful army was needed; indeed that has come to pass (and has been the play with Yred for a while now).

Play with a large swarm of permanent allies has the following unpleasant characteristics:
* To conserve a scarce resource, much of the game is spent without them.
* When present allies often do dumb things like stand in damaging clouds and disengage from fights badly, leading to micromanagement.
* "Stop Recall" HD spoilers; Beogh's follower list reduces this problem a bit (for named orcs, anyway), but it remains for Yred.
* When the allied army *is* present the feeling can be one of "the game plays itself"; because the allies are permanent and can be recalled for dangerous moments and then parked again, this feeling persists leaving the player only the less dangerous parts to navigate without allies.
* The other Yred actives don't use the allies in any way.

Compare this to Hepliaklqana play:
* Hep takes a pound of flesh for the ancestor, which gives an incentive to keep it around and use it!
* A single ancestor has no recall spoilers, and because it respawns (and there's only one) its much easier to keep it out of trouble, and less consequential if it occasionally does wind up in small troubles.
* Hep's actives all interact with the ancestor in some way.
* Ancestor upgrade types support a variety of play styles.

Or to a Necromancy magic user:
* Starting a fresh floor is without an army. Bootstrapping to a momentum play requires getting off the ground some other way: a resource expenditure, non-ally tactics, etc. and there's no way to guarantee that this will be "easy".
* The duration reduction on undead raising magic in 0.26 means that attrition will typically stop the player before they can wipe the floor, even if they aggressively use Vamp Drain and Sublimation of Blood.
* Using magic has its entire host of strategic tradeoffs and alternatives, with a variety of character development avenues possible.

# Yred redesign goals

Primary:

* Preserve the identity of Yred (zombie momentum plays, reap and harvest the living).
* Minimize reliance on interlevel recall.
* Reduce the total number of permanent allies drastically.

Secondary:

* Experiment with novel non-traditional piety systems.

# The sketch

Yredelemnul is the God of the undead, as opposed to Kiku the god of necromancy. Flavorwise that distinction is pretty clear (Kiku is a scholarly god of a magic school) but how do we get good mechanics out of that dictum? Well, Yred undead should be unobtainable from necromancy magic.

This design sketch centers around a "medium-scale" alternative piety system filtered through raising undead.

## Conduct and Piety

Carry the black torch! Rouse the idle dead!

- Yredelemnul grants passive reaping of the living, with reaping chance scaling on invocations skill. Zombies reaped in this way are either permanent^\* or have a summon duration of 6. (So the snowball is easier to get going than with Necro magic)
- Yredelemnul piety is proportional to the (number of | total hd of | some other function of) zombies on the level.
- Abilities cost zombies, so there's a tradeoff between raw snowball power and using the abilities.
- **Zombies expire when you leave the level** this should be the case even if they are otherwise permanent. The momentum doesn't last and the new level starts fresh each time.

## Abilities

Since piety is just a proxy for zombie count, Yred abilities are priced in zombies. (Flavour: you offer up your harvest to the glory of the Dark god.)

- 0\* or 1\* Recall. For the Enslaved Soul/QoL within the level/Does have some cool tactical uses with repositioning slow Zs
- 3\* Light the Black Torch. Exchange some zombies for a temporary Yred gift (summon duration 6, quality scaled with Invo).
- 4\* Drain Life. 
- 5\* Enslave Soul. Should be rather expensive zombie-wise (all of them?), kind of a "challenge a monster without your horde to keep their soul" vibe. Works the same as the current Enslaved Soul.
