Fedhas is a plant-themed god originally intended to support range combat. The god gives you plant allies that you can move and fire through allows you to create water to impede monster movement. Unfortunately the current design gives access to too many allies that are strong enough to carry the player through much of the game. These are either permanent or long-lived yet are stationary or have movement limitations, things that together encourage the player to lure monsters to specific locations. As a result, Fedhas has a tedious play-style, and this is reflected in the god's usage rate among players. This page proposes some major changes to the god that retains some of idea of supporting ranged combat.

New Fedhas will use only summoned allies and will allow less unfettered use of allies in general. The proposed abilities might not all work, so I've described some of the issues they have below. 
I'm not strongly attached to any of these individual abilities, but some or all of them could be a part of the rework. Fedhas might need a couple of iterations across versions to get it into a good final state, similarly to how we've done for Nemelex in the past. I've marked which abilities for which I've got an initial implementation and will put the code in a public branch/repo when it's cleaned up.

## Unchanged: Plant passives

Fedhas will still allow firing and moving through plant allies, since that aspect supports use of ranged attacks well. 

## Changed: Piety gain (Implemented)

Corpse sacrifice and ration offerings don't effectively limit use of Fedhas allies except at extreme levels. Food as the primary cost might work if crawl had a more aggressive food clock (e.g. without edible corpses and with less permafood). For now we can use piety as the primary cost for these abilities, allowing us to more effectively limit usage.

Firewood plants will no longer be the intermediary for creating allies; the abilities will create the plant summons directly with range-limited smite targeting. It also solves the problem of effectively giving lots of extra allies in the few branches were firewood plants frequently generate.

## Removed: Fungal Bloom, Sunlight, Growth\*, Evolution, and Rain (Implemented)

Fungal Bloom and Evolution wouldn't be necessary as the new abilities wouldn't use firewood monsters as intermediaries. Using Growth to create a ring of plants would also, no longer be necessary, but I'm tentatively using the name "Growth" for a new ability described below. This new ability is unrelated to the old Growth, and should probably get a different name.

Sunlight is a pretty tedious to use ability that strongly overlaps with TSO. Removing shallow and deep water when flight is extensively available is also not especially interesting.

Part of what Rain does is allow creation of plant allies, but this is no longer relevant with the new summoning abilities. The other prominent aspect of Rain is permanent creation of deep water, but this leads to a lot of luring. The new Wall of Brambles ability below provides some instantaneous limitation of monster movement, but in a way that doesn't make permanent terrain changes and hence less encourages luring.

## Added: Ledas' Liquefaction-like passive

This passive could increase monster movement energy costs like the Ledas' Liquefaction, but probably without affecting monster melee for balance reasons. There are two ideas for this passive described below. The theme of the passive would be tripping or grasping vines rather than liquid ground. It would likely retain the same limitation of not working on flying, clinging, or insubstantial monsters.

Regardless of the final details of the passive, it would likely be better to use a halo overlay instead of changing actual terrain. I have a working implementation with a basic halo that uses lightgreen as the halo overlay color, which isn't used as a floor color anywhere save Snake Pits (which could have its floor color changed). For tiles we could use a slightly off-green transparent overlay.

### Idea 1: Halo that increases with piety (Implemented)
 
In this version, monsters would have reduced movement speed and the player wouldn't have any movement hindrance.
The slow movement halo would start at 1\* piety with radius 1, increasing two tiles for each \* of piety before maxing at radius 7 at 4\*. Alternately it could increase by 1 and max out at 5 at radius 5\*. The effect would increase monster movement energy by a smaller amount than the Ledas effect, probably 3 or 4 instead of Ledas' 6. 

### Idea 2: Instant max radius halo

This version would have a player movement penalty but the halo would have full radius (be that 5 or 7) immediately when it was available. We could have the passive activate anywhere between 1\* and 3\*. The player movement penalty would be smallish at 1 or 2, but would grant a full-radius halo immediately. It would increase monster movement energy costs by 4 or 5.

### Problems with this passive

This effect is going to introduce kiting and will especially be attractive to the two slow movement species. We'd be adding another case where a god directly negates a significant species limitation.

## Added: Wall of Briars (Implemented)

This ability would encircle the player with summoned briar patches and would be available from 2\* or 3\*. The player can fire through these plants, and the briars damage monsters that attack them. Currently monsters don't try to hit briars, but the AI would be changed so that hostile monsters always try to attack briars that are friendly to the player.

Only floor or shallow water tiles that have no monsters would be viable summon locations. The brambles' HP could scale with Invocations by increasing their HD or by using a direct HP bonus, but this scaling shouldn't be too aggressive.

## Changed: Evolution, renamed to Summon (or Grow) Ballistomycete (Implemented)

Ballistomycetes would be simplified so that there's just one type of monster, and these would have a natural ability that summons ballistomycete spores to attack a target, similar to conjure ball lightning. The spore explosion radius would be reduced to 1 from 2, and ballistos would use this ability at a rate somewhat reduced from Oklob plants' spit acid ability. 

The spore mold trail effects that sometimes grow other ballistomycetes and the innate explosion effect that ballistomycetes have would be removed. The summoned spores would be the only source of the damage effect.

I thought about mixing these as summons into the 5* ability, but doing this in a random way would be frustrating in many portions of the game where most monsters could resist the spores' confusion. So we could have a lower-tier stationary summon ability at 3\* to go along with the 5\* one I propose below.

## Added: Possible 4\* ability, tentatively named Growth

This ability is unrelated to the previous Growth ability. It would turn walls (including trees, rock, and metal) into summoned plant allies, permanently removing the walls. This would have a high piety cost, probably 12 piety. Some number of walls would be replaced with, say, brambles, oklob saplings, wandering mushrooms, or burning bushes. Only tiles currently in LOS and respecting los_no_trans could be affected, with targeting options discussed below. This gives players controlled access to difficult walled-in areas and creates blocking and damaging monsters at the point of access. Any monsters created would be summons of typical summon duration.

The set of summoned plants could be extended to include ballistomycetes, or oklobs, with chances for more top-tier summons depending on invocations. It's also possible to include fully mobile summons like shambling mangroves and thorn hunters, but that breaks the theme of stationary or near-stationary plant summons. Including mobile summons makes the god feel closer to a copy of the summoning school.

The type of monster created depend on the wall type (e.g. trees become mangroves), but this is a lot of extra complexity that has to be communicated to the player and makes balancing more difficult.

There are two options I could think of for how this ability would be used and targeted

### Implementation 1: Corruption-style LOS application

Walls closer to the player would have a higher chance of being affected by Growth. This eliminates the need to have any weird targeter at all and makes the ability less able to exploit the use of kill holes. Since players will sometimes want pretty specific tiles replaced for trying to break into vaults, the chance increase based on proximity allows this without it being a guarantee.

Another possible benefit of this approach is that it fits well with the use of a corruption-style limit of one user per floor. We could restrict usage in the same way.

### Implementation 2: LRD-like targeter (Implemented)

Let the player select a wall or tree tile with an area having some radius above 1. Like for LRD, only tiles passing los_no_trans could be targeted/affected.

### Issues with this ability

The major issue is providing repeated use of some form of digging/wall breaking. It would be easy to lose access to the ability with extensive use given the high cost. As discussed above for the corruption-like limitation, we could put a one-per-floor limit on its use. Alternately and depending on what happens with the other Fedhas abilities, we could put it at 5*, further putting a limit on its usage.

## New 5\* ability, Summon (or Grow) Oklob

Smite-targeted ability with range of 2 or 3 to allow summoning an oklob on a specific square, similar to Summon Lightning Spire. The cost would probably be similar to Brothers in Arms/Summon Divine Warrior at 5 or 6, so enough where you could use it a few times before losing access. The HD of Oklobs would still scale using Invocations, but they would of course be summons and not permanent allies.

This is not an especially creative ability, but it's fun to play with strong stationary allies. At a cost of 5 or 6 piety, a player at 6\* could make quite a few oklobs, so it's still possible to make a large group for a single fight on e.g. Zot:5.

## General Issues With This Rework

A major issue to some will be the loss of Fedhas' unique piety and ability food costs. I view these changes as a benefit, since turning abundant extra food into uses of god abilities leads directly to balance issues. Finding rations is functionally similar to piety on exploration or kills, and simply using surplus food doesn't give an interesting trade off; it just adds a limit that could just as well be made using piety.

The tentative ability set listed above still results in a ally-heavy god, and it's still god where kiting will be a thing. Stationary summons are less abusable than permanent stationary allies, but players will still lure monsters back to the location of their summons. Using short summon duration systematically, as opposed to just for Wall of Brambles, could help mitigate use of luring even further, but this makes the abilities generally more frustrating to use.