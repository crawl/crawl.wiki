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

Carry the black torch! Rouse the idle dead! Thanks to sdynet for the initial suggestion that zombies be used for an alternate piety system.

- Yredelemnul grants passive reaping of the living, with reaping chance scaling on invocations skill. Zombies reaped in this way are either permanent^\* or have a summon duration of 6. Permanent (or very long lived) allies are easier to snowball with than Necromancy magic; their types are restricted, so the player will only be able to treat them as supplements.
- Yredelemnul piety is proportional to the (number of | total hd of | some other function of) zombies in sight. Zombies on the level is easier from a micromanagement point of view but incentivizes leaving them in a closet most of the time. Zombies in sight also has significant tactical implication, working much better out in the open.
- Abilities cost zombies, so there's a tradeoff between raw snowball power and using the abilities.
- **Zombies expire when you leave the level** this should be the case even if they are otherwise permanent. The momentum doesn't last and the new level starts fresh each time.

This ``conduct'' and piety system should feel similar to Death Channel without the maintenance costs.

## Abilities

Since piety is just a proxy for zombie count, Yred abilities are priced in zombies. (Flavour: you offer up your harvest to the glory of the Dark god.)

- 0\* Recall. For the Enslaved Soul/QoL within the level/Does have some cool tactical uses with repositioning slow Zs. This ability isn't the shine at 0\*, the passive reaping is the exciting thing. No zombie cost.

- 3\* Light the Black Torch. Exchange a moderate collection of zombies for a temporary Yred-gift-monster (summon duration 4 or 5, quality scaled with Invo). This was written with the assumption that zombies would be permanent, so what follows doesn't quite make sense if the zombies are temporary. This ability is a trade: sacrifice part of the permanent momentum built up for the floor for a shorter-lived but more concentrated bit of force. Plus, allied bone dragons and profane servitors are cool and it would be a shame to lose them.

- 4\* Drain Life. This doesn't fit as well with the zombie/allies/sombie powered allies and maybe there's something better to put here. Moderate zombie cost. Also heals an enslaved soul (if you have one and its in sight).

- 6\* Enslave Soul. Should be rather expensive zombie-wise (all of them?), kind of a "challenge a monster without your horde to keep their soul" vibe. Works the same as the current Enslaved Soul, and can follow the player around through levels and all that. Unlocking an Enslaved Soul would make for a "bridge" point in a Yred game, where the player has been able to make a strong enough momentum run to reach 6\* piety, and then finish off a big tough good enslave target alone. Once achieved the Enslaved Soul will make it easier to get a momentum play off the ground. 

## Alternate Recall

The recall ability could only be available for and work on an Enslaved soul, since it's the only interlevel traveling ally. In this case it would not be a 0* ability but added when the player was keeping an Enslaved Soul around. Within a single floor this could mean being separated from allies by a teleport, but would solve any remaining issues with recall timing.

## Injury mirror

This is removed; possibly it could stick around with a cost in zombies proportional to the size of the mirrored damage, but it was a somewhat unfortunate ability. It `encouraged' getting hit (and taking big hits), but doing so would also cost a lot of piety.

## Other notes

The whole design is very sad in places without zombies. Tough, those aren't good places to have brought the black torch. Use your Enslaved Soul friend and fight through. 