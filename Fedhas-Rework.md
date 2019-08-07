Fedhas is a plant-themed god intended to support range combat. Fedhas tries to do this by allowing you to create plant allies that you can move and fire through as well as allowing you to create water to impede monster movement. Unfortunately the current design just gives access to large numbers of allies that are strong enough to carry the player through much of the game. These are either permanent or long-lived and are stationary or have movement limitations, all of which encourage the player to lure groups of monsters to specific locations. The  result is that Fedhas has a tedious play-style that isn't very enjoyable, and this is reflected in the god's usage rate among players.

This write-up describes some major changes to the god that will likely go into trunk once the final details are agreed upon. New Fedhas will use only summoned allies, will allow less use of these allies in general, and will feature a new passive as well as an active ability that can permanently change walls. These changes would still give some synergy with use of ranged combat.

## Piety gain and plant passives

Corpse sacrifice and food offerings aren't effective limits on use of allies except at very extensive levels of usage. We can use piety costs and a switch to summons over permanent allies to limit ally usage more effectively. Instead of spending food to make permanent plant allies, Fedhas will have a set of abilities that diretly make plant summons. I have a rough sketch of these below.

Firewood plants will no longer be the intermediary for creating allies; the abilities will create the plant summons directly with range-limited smite targeting. This is much more convenient in terms of UI. Effectively giving lots of extra allies in branches were firewood plants frequently generate isn't interesting or necessary. Fedhas will still allow firing and moving through plant allies, since that aspect supports use of ranged attacks well. 

Fedhas will continue to turn harmful plant monsters peaceful.

## Removed abilities: Sunlight and Rain

Sunlight is a pretty tedious to use ability that strongly overlaps with TSO. Removing shallow and deep water when flight is extensively available is also not especially interesting.

Part of what Rain does is allow creation of plant allies, but this is no longer relevant with the new summoning abilities. The other prominent aspect of Rain is permanent creation of deep water, but this leads to a lot of luring. The new Wall of Brambles ability below provides some instantaneous limitation of monster movement, but in a more limited way.

## New Passive

I propose to give Fedhas a passive Ledas' Liquefaction halo that increases radius with piety. It would hinder monster movement like the Liquefaction spell does, but would use a halo overlay instead of changing actual terrain. The slow movement halo would start at 1\* piety with radius 1, increasing two tiles for each \* of piety before maxing at 4\*. Unlike Ledas' Liquefaction, the neither player's movement nor that of their plant allies would be hindered by the halo. This exemption could be extended to all player allies. The theme of the halo would probably be changed to that of tripping or grasping vines rather than liquid ground.

The slow monster movement effect is strong, giving the player one to a few extra ranged hits. It works nicely as a passive, since you don't have to worry about recasting, and will be much nicer to use when it doesn't also impede the player's movement. Unlike the other halos, a fairly large set of monsters will be immune: those that are flying, insubstantial, or clinging. 

### Ledas' Liquefaction

It's probably best to rework or remove this spell; at the very least we shouldn't have both the terrain effect and the halo effect.

## Possible 2\* or 3\* ability: Wall of Brambles

This ability would encircle a monster with short-duration summoned brambles. Only floor or shallow water tiles that have no monsters would be viable summon locations. The duration would be shorter, like shadow creatures or summon hydra, with the duration not increasing with Invocations. For balance purposes, it should have a summon cap of 8 brambles, only enough to surround one monster. The brambles' HP could scale with Invocations by increasing their HD, but this scaling shouldn't be aggressive.

## Evolution remains at 3\*, possibly renamed to Summon Ballistomycete

I thought about mixing these as summons into the 5* ability, but doing this in a random way would be frustrating in many portions of the game where most monsters could resist the spores' confusion. So we could have a lower-tier stationary summon ability at 3\* to go along with the 5\* one I propose below.

## Possible 4\* ability, tentatively named Growth

This ability is unrelated to the previous Growth ability. It would turn walls (including trees, rock, and metal) into summoned plant allies, permanently removing the walls. This would have a high piety cost, probably 12 piety. Some number of walls would be replaced with, say, brambles, oklob saplings, or wandering mushrooms. Only tiles currently in LOS and respecting los_no_trans could be affected, with targeting options discussed below. This gives players controlled access to difficult walled-in areas and creates blocking and damaging monsters at the point of access. Any monsters created would be summons of typical summon duration.

The set of summoned plants could be extended to include burning bushes, ballistomycetes, or oklobs, with chances for more top-tier summons depending on invocations. It's also possible to include fully mobile summons like shambling mangroves and thorn hunters, but we have had a consistent theme of stationary or near-stationary plant summons, and this as a niche might be more interesting for the god overall. Including mobile summons makes the god feel closer to a copy of the summoning school.

The type of monster created depend on the wall type (e.g. trees become mangroves), but this is a lot of extra complexity that has to be communicated to the player and makes balancing more difficult.

There are two options I could think of for how this ability would be used and targeted:

### Implementation 1: Corruption-style LOS application

Walls closer to the player would have a higher chance of being affected by Growth. This eliminates the need to have any weird targeter at all and makes the ability less able to exploit the use of kill holes. Since players will sometimes want pretty specific tiles replaced for trying to break into vaults, the chance increase based on proximity allows this without it being a guarantee.

Another possible benefit of this approach is that it fits well with the use of a corruption-style limit of one user per floor. We could restrict usage in the same way.

### Implementation 2: LRD-like targeter

Let the player select a wall or tree tile with an area having some radius above 1. Like for LRD, only tiles passing los_no_trans could be targeted/affected.

### Issues with this ability

The major issue is providing repeated use of some form of digging/wall breaking. It would be easy to lose access to the ability with extensive use given the high cost. As discussed above for the corruption-like limitation, we could put a one-per-floor limit on its use. Alternately and depending on what happens with the other Fedhas abilities, we could put it at 5*, further putting a limit on its usage.

## New 5\* ability, Summon Oklob

Smite-targeted ability with range of 2 or 3 to allow summoning an oklob on a specific square, similar to Summon Lightning Spire. The cost would probably be similar to Brothers in Arms/Summon Divine Warrior at 5 or 6, so enough where you could use it a few times before losing access. The HD of Oklobs would still scale using Invocations, but they would of course be summons and not permanent allies.

This is not an especially creative ability, but it's fun to play with strong stationary allies. At 5 or 6 piety piece, once could make quite a few oklobs if they began at 6*, so it's still possible to make a large group for a single fight on e.g. Zot:5.

## General Issues With This Rework

This is a still a ally-heavy god, and it's still god where kiting will be a thing. Stationary summons are less abusable than permanent stationary allies, but players will still lure monsters back to the location of their summons. Using short summon duration systematically, as opposed to just for Wall of Brambles, could help mitigate use of luring even further, but this makes the abilities generally more frustrating to use.

A major issue to some will be the loss of Fedhas' unique piety and ability food costs. I view these changes as a benefit, since turning abundant extra food into uses of god abilities leads directly to balance issues. Finding rations is functionally similar to piety on exploration or kills, and simply using surplus food doesn't give an interesting trade off; it just adds a limit that could just as well be made using piety.