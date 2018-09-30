(Done in 0.21)

Writeup of proposed changes for the Wu Jian Council (WJC) god. The description of changes attributed to SteelNeuron are taken directly from his writeup [here](https://pastebin.com/7piyxwNK).

## Whirlwind 

### Lower-damage + Pinning (SteelNeuron)
* Whirlwind does slightly lower damage than a normal attack (80%), with number of attacks compensated by attack speed.
* Whirlwind pins the enemy in place for one "turn" (measured in your movement speed).
 
These changes make whirlwind essentially useless as a spammable ability, since you might as well tab with better attack damage. However, it turns into a limited defensive tool by allowing you to deterministically gain one tile of distance, on the condition that you were not fighting in safe terrain (e.g. corridors). It goes back to the roots of the god which were meant to reward fighting in unsafe and difficult terrain, but doesn't do so by forcing you to repeatedly use a move-attack ability over and over. Thinking ahead, you can also use the pin ability to set up Wall Jump, but the recurring theme here is that it's definitely not necessary to play optimally in every fight. Lastly, it also helps Serpent's Lash by allowing you to stack the pin down time.

## Wall Jump 

### Time-balanced movement-attack (SteelNeuron)
* Wall jump loses the restriction, can be used anywhere. However, it is not faster than walking (20 auts base to move 2 spaces) so other than traversing lava or water, it can not be used to facilitate fast travel or escape enemies.
* Wall jump deals a normal amount of damage, accounting for attack speed adjustments as is usual for WJC; no direct modifier. However, considering that you spent twice as many AUTs, attack damage grows proportionally.
* Wall jump gives you a *non-stacking* EV boost per enemy hit (e.g. 2 EV per enemy hit, fixed duration).
 
It has been my opinion for a while that wall jumping just doesn't work with the enemy restriction, and it wouldn't quite work either with cooldowns. It's a very haptic, fun ability that you'd really want to use freely to traverse lava pits and move organically without worrying about the interface. However, I fully understand now the problems with both speed, as it trivializes kiting and turn count speedrunning, and combat effectiveness, because nobody wants to feel forced to use Wall Jump in every fight.
 
I think making Wall Jump give an EV boost is interesting for a few reasons. First, it offers a real risk-reward tradeoff. By asking the player to jump into a group of enemies and essentially frontloading two turns of damage, you are also demanding them to suffer two consecutive turns of damage from that group of enemies. This creates an interesting dynamic where Wall Jump is good when you can expect to alpha strike a group of small enemies and enjoy the EV boost for the extended fight, but not a brainless ability for every conflict. Making the boost non-stacking is essential so you don't have an incentive to keep wall jumping in a fight. Finally, it indirectly enhances Serpent's Lash by enforcing synergy: Serpent's Lash allows you powerful Wall Jump attacks without being hit back, and also allows you to position yourself perfectly for a big EV boost.

#### Counterpoint about the EV bonus
The EV boost on wall jump may not even be necessary. Just wall jumping at normal walk speed + front loading should be still niche useful. This would go with a big decrease on Serpent's Lash cost (and making it first to unlock probably) so you can make all three moves get that extra boost more frequently

## Lunge

### Additional damage, balanced with whirlwind (SteelNeuron)
* Lunge does slightly higher damage than a normal attack (120%) with number of attacks compensated by attack speed, and has no other effects.
 
I chose the damage number precisely to make sure that constantly alternating between whirlwind and lunge is no better than tabbing. This is important to discourage the disliked "forced" movement combat. By being above the curve however Lunge remains viable as an initiator and as a stabbing tool, as well as part of max damage combos with Serpent's Lash.

## Serpent's Lash
This is useful as long as Whirlwind and Wall Jump are useful, which changes proposed above can eventually address. 

### Lowered Cost and Earlier Unlocking (SteelNeuron)
Making this ability more available can help make opportunities to use the other three movement-attacks.

### Clarification on "free moves" (SteelNeuron)
Before, Serpent's Lash used to give the player two "free moves". If the changes to Wall Jump speed are implemented, this should be clarified to read instead "free spaces". This way, using Serpent's Lash would allow 2 normal moves or 1 wall jump. In case the player casts Serpent's Lash, moves one space, and then wall jumps, only half of the wall jump time would be refunded (so in total, only two spaces have been covered for free).

## Heaven on Earth
Current plans leave this unchanged.