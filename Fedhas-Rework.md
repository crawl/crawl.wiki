Fedhas is a plant-themed god originally intended to support range combat. The god gives you plant allies that you can move and fire through allows you to create water to impede monster movement. Unfortunately the current design gives access to too many allies that are strong enough to carry the player through much of the game. These are either permanent or long-lived yet are stationary or have movement limitations, things that together encourage the player to lure monsters to specific locations. As a result, Fedhas has a tedious play-style, and this is reflected in the god's usage rate among players. This page proposes some major changes to the god that retains some of idea of supporting ranged combat.

New Fedhas will use only summoned allies and will allow less unfettered use of allies in general. The proposed abilities might not all work, so I've described some of the issues they have below. I'm not strongly attached to any of these individual abilities, but some or all of them could be a part of the rework. Fedhas might need a couple of iterations across versions to get it into a good final state, similarly to how we've done for Nemelex in the past.

I've marked which abilities for which I've got an initial implementation and will put the code in a public branch/repo when it's cleaned up.

## Unchanged: Plant passives

Fedhas will still allow firing and moving through plant allies, since that aspect supports use of ranged attacks well. 

## Changed: Piety gain and remove Fungal Bloom

Implemented [here](https://github.com/crawl/crawl/commit/0bcac689165725137a8d554213b05be2a7eb9e07).

## Removed: Sunlight, Growth, Evolution, and Rain

Implemented [here](https://github.com/crawl/crawl/commit/565790df6793251a337b5b81bf5166dac68748dc), [here](https://github.com/crawl/crawl/commit/f8721d89f46e960676695497e7e5d0fb99e9580c), [here](https://github.com/crawl/crawl/commit/d69d962101c66d2c3158842438cc4ccabfa5e482), and [here](https://github.com/crawl/crawl/commit/eb7e0a40652ecc816a68d2b23f447d6f6bb60932).

## Added: Wall of Briars 2\* ability

Implemented [here](https://github.com/crawl/crawl/commit/02586511ee12f76046b80d3b47179b1c46de3d17).

## Changed: Reproduction becomes Grow Ballistomycete

Implemented [here](https://github.com/crawl/crawl/commit/d00d2cc1f52981bd5e5291316b6a461882df89d8) and [here](https://github.com/crawl/crawl/commit/34aa4b05d9e2ca6665f185e43cd6394f84762ff8).

I thought about just mixing in ballistos as summons into the 5* ability, which would be the general "summon stationary plant" ability, but doing this in a random way would be frustrating in many portions of the game where most monsters could resist the spores' confusion.

## Added: Overgrowth 4\* ability

Implemented [here](https://github.com/crawl/crawl/commit/d88b5d6fb215782a9f9ed51c0c4dba9025d0090f).

It's possible to include fully mobile summons like shambling mangroves and thorn hunters, but that breaks the theme of stationary or near-stationary plant summons. Including mobile summons makes the god feel closer to a copy of the summoning school. The type of monster created could depend on the wall type (e.g. trees become mangroves), but this is a lot of extra complexity that has to be communicated to the player and makes balancing more difficult.

There are two options I could think of for how this ability would be used and targeted

### Alternate Implementation: Corruption-style LOS application

Walls closer to the player would have a higher chance of being affected by Growth. This eliminates the need to have any weird targeter at all and makes the ability less able to exploit the use of kill holes. Since players will sometimes want pretty specific tiles replaced for trying to break into vaults, the chance increase based on proximity allows this without it being a guarantee.

Another possible benefit of this approach is that it fits well with the use of a corruption-style limit of one user per floor. We could restrict usage in the same way.

### Issues with this ability

The major issue is providing repeated use of some form of digging/wall breaking. It would be easy to lose access to the ability with extensive use given the high cost. As discussed above for the corruption-like limitation, we could put a one-per-floor limit on its use. Alternately and depending on what happens with the other Fedhas abilities, we could put it at 5*, further putting a limit on its usage.

## Added: Grow Oklob Plant 5\* ability

Implemented [here](https://github.com/crawl/crawl/commit/cfc5dc120c20aa36131ce3ba99812d51c98249db).

## Idea: Ledas' Liquefaction-like passive

This passive could increase monster movement energy costs like the Ledas' Liquefaction, but probably without affecting monster melee for balance reasons. There are two ideas for this passive described below. The theme of the passive would be tripping or grasping vines rather than liquid ground. It would likely retain the same limitation of not working on flying, clinging, or insubstantial monsters.

Regardless of the final details of the passive, it would likely be better to use a halo overlay instead of changing actual terrain. I have a working implementation with a basic halo that uses lightgreen as the halo overlay color, which isn't used as a floor color anywhere save Snake Pits (which could have its floor color changed). For tiles we could use a slightly off-green transparent overlay.

### Idea 1: Halo that increases with piety

Implemented (but disabled) [here](https://github.com/crawl/crawl/commit/489c7708c85a89ac6151a94cc6aca2543461241c).
 
### Idea 2: Instant max radius halo

This version would have a player movement penalty but the halo would have full radius (be that 5 or 7) immediately when it was available. We could have the passive activate anywhere between 1\* and 3\*. The player movement penalty would be smallish at 1 or 2, but would grant a full-radius halo immediately. It would increase monster movement energy costs by 4 or 5.

### Problems with this passive

This effect is going to introduce kiting and will especially be attractive to the two slow movement species. We'd be adding another case where a god directly negates a significant species limitation.

## General Issues With This Rework

A major issue to some will be the loss of Fedhas' unique piety and ability food costs. I view these changes as a benefit, since turning abundant extra food into uses of god abilities leads directly to balance issues. Finding rations is functionally similar to piety on exploration or kills, and simply using surplus food doesn't give an interesting trade off; it just adds a limit that could just as well be made using piety.

The tentative ability set listed above still results in a ally-heavy god, and it's still god where kiting will be a thing. Stationary summons are less abusable than permanent stationary allies, but players will still lure monsters back to the location of their summons. Using short summon duration systematically, as opposed to just for Wall of Briars, could help mitigate use of luring even further, but this makes the abilities generally more frustrating to use.