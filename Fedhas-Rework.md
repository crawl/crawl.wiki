Fedhas is a plant-themed god originally intended to support range combat. The god gives you plant allies that you can move and fire through allows you to create water to impede monster movement. Unfortunately the current design gives access to too many allies that are strong enough to carry the player through much of the game. These are either permanent or long-lived but are stationary or have movement limitations, things that together encourage the player to lure groups of monsters to specific locations. As a result, Fedhas has a tedious play-style, and this is reflected in the god's usage rate among players.

This page proposes some major changes to the god that retains some of idea of supporting ranged combat. New Fedhas will use only summoned allies and will allow less unfettered use of allies in general. The proposed abilities might not all work, so I've described some of the issues they have below. NThese changes would still give some synergy with use of ranged combat.

## Unchanged: Plant passives

Fedhas will still allow firing and moving through plant allies, since that aspect supports use of ranged attacks well. 

## Changed: Piety gain 

Corpse sacrifice and ration offerings don't effectively limit use of Fedhas allies except at extreme levels. Food as the primary cost might work if crawl had a more aggressive food clock (e.g. without edible corpses and with less permafood). For now we can use piety as the primary cost for these abilities, allowing us to more effectively limit usage.

Firewood plants will no longer be the intermediary for creating allies; the abilities will create the plant summons directly with range-limited smite targeting. It also solves the problem of effectively giving lots of extra allies in branches were firewood plants frequently generate.
and plant passives

## Removed abilities: Sunlight and Rain

Sunlight is a pretty tedious to use ability that strongly overlaps with TSO. Removing shallow and deep water when flight is extensively available is also not especially interesting.

Part of what Rain does is allow creation of plant allies, but this is no longer relevant with the new summoning abilities. The other prominent aspect of Rain is permanent creation of deep water, but this leads to a lot of luring. The new Wall of Brambles ability below provides some instantaneous limitation of monster movement, but in a more limited way.

## New Passive Idea: Ledas' Liquefaction-like effect

This passive could increase monster movement energy costs like the Ledas' Liquefaction, but probably without affecting monster melee. The theme of the passive would be tripping or grasping vines rather than liquid ground. It would likely retain the same limitation of not working on flying, clinging, or insubstantial monsters.

Regardless of the exact details of this effect, it would likely be better to use a halo overlay instead of changing actual terrain. I have a working implementation with a basic halo that uses lightgreen as the halo overlay color, which isn't used as a floor color anywhere save Snake Pits (which could have its floor color changed). For tiles we could use a slightly off-green transparent overlay.

### Idea 1: Halo that increases with piety

This version is closer to giving the player a speed mutation that's conditional on the monster's proximity 
The slow movement halo would start at 1\* piety with radius 1, increasing two tiles for each \* of piety before maxing at radius 7 at 4\*. Alternately it could increase by 1 and max out at 5 at radius 5\*. The effect would increase monster movement energy costs by a smaller amount than the Ledas effect, probably 3 or 4 instead of Ledas' 6. The player wouldn't have any movement hindrance.

### Idea 2: Instant max radius halo

This version would have a player movement penalty, which would be smallish at -1 or -2, but would grant a full-radius halo immediately. It would reduce monster movement by -4 or -5

### Ledas' Liquefaction

It's probably best to rework or remove this spell; at the very least we shouldn't have both the terrain effect and the halo effect.

## Possible 2\* or 3\* ability: Wall of Briars

This ability would encircle the player with summoned briar patches. Only floor or shallow water tiles that have no monsters would be viable summon locations. The brambles' HP could scale with Invocations by increasing their HD or by using a direct HP bonus, but this scaling shouldn't be too aggressive.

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