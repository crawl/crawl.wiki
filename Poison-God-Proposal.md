Ithoriphede is a god born from the dreams of things that scuttle and slither in dark places. It transforms its followers' wounds into poison and allows them to use that poison as a resource.

From a design standpoint, Ithoriphede intended to play with 'damage taken' as a tactical resource that hasn't been explored much elsewhere, and also to make poison feel different from how it does in a normal game. It's very loosely inspired by the Kimchi fork's poison god.

# Progression

## Conduct

### 0* 

On worship, Ithoriphede strips away the player's rPois and/or poison immunity (if any), allowing even gargoyles and the undead to be poisoned. (Poison that eats away stone and dissolves mummified flesh...) This will allow for the god's gimmick to work later, but it has to apply now to prevent an incentive to drop below 1* early on against adders/etc.

Likewise, Ithoriphede prevents potions of curing from curing poison. (They can still heal and get rid of confusion.) This prevents players from using them as mega-healing potions later on, and it has to apply at 0* to prevent weird piety disincentives (drop your piety quickly to avoid dying!)

Finally, the flagship passive kicks in here. A fraction of incoming non-poison damage the player takes turns into poison - initially 50%, ramping up to 100% of damage at max piety. This is slightly good inherently, since it lets players regen a bit before the damage hits, but it's also useful for the god's abilities.

It's unfortunate for a god to start out mostly 'worse than atheist', though there are a limited number of characters that have rPois early on. Still, we'll need the 1* effect to be good to compensate.

### 1*

Ithoriphede's first active ability is unlocked at 1*. Expel Venom (name TBD) consumes all poison currently in the player's system (reducing their HP to the point shown on the HP bar) and uses it to power an attack, scaling in strength with the amount of poison used and the player's Invocations.

Piety cost of the active should be very low to nil - we want this to be something the player uses very often. Details of the attack TBD - could be Poison Arrow, Venom Bolt, a smitey venom attack, or an untargeted attack of some kind (eg AZ targeting). Since we want this used heavily, the latter might be best.

### 2*

Passive: you can poison everything, even poison immune enemies. This matches the effect on the player themselves, which is nice aesthetically, and also makes the offensive active ability more useful.

### 3*

Second active ability. This costs a specific amount of poison to use (maybe 15hp?), along with a modest piety cost, and gives the player Fast, Might, and some MP restoration. As with the first active ability, the player is damaged by the amount of poison they used up. You're using the poison to really mess up your central nervous system! It's a good time. Success and duration scales with Invocations.

### 4*

Passive: your poison works better over time against high-MHP enemies, doing max(normal poison damage, some % MHP). This allows poison to scale better into the late game, when the normal max of (1 + 1d5) damage per turn becomes less relevant.

### 5*

Third active. This costs a huge amount of piety and also requires high Invocations to get a good success chance, but removes all of the poison the player has *without* damaging them correspondingly - effectively a huge heal. Maybe it also blasts poison across the screen? This might be too strong without more downside, or maybe the % of damage taken as poison can't scale to 100% if we want to have this effect.

### 6*

Capstone: you get to venom brand a weapon. Mostly I think this is extremely funny to have as a capstone, but also with the various passives it might actually be really good?

# Wrath

Abandoning Ithoriphede immediately applies all poison as damage to you, meaning that you can't abandon Ithoriphede to avoid death by poisoning. (Probably we shouldn't let players abandon if it would instantly kill them.) While wrath is ongoing, you still can't get rPois, and some other bad things happen to you. TBD.

# Other Notes

## What If It's Not Poison?

Lasty suggested that we don't actually need to use poison here. Quoting:

    The interaction with actual poison might be ungood --
    it might be better to use a not-poison that works similarly
    so that you can implement it in the way that works best for
    gameplay. Overloading poison means this god could unhelpfully
    1) make player seek/avoid rPois to game the god's powers;
    2) encourage the player seek self-poisoning and/or lure poisoning
    monsters into specific situations; 3) make it hard to adjust
    poison mechanics w/o also changing this god's power level, or
    hard to change god's power level w/o impacting poison mechanics,
    or force special-casing all poison while under this god,
    making it all more/less impactful.

It's true that the god might be simpler if you just get a "damage taken" resource (displayed as a numerical status ala Flay) that ebbs over time and that you can spend as a resource. That would certainly interact with fewer of the game's systems, for better or worse. I don't currently have a decisive opinion on this.

A theme for this approach could be something like 'God of Suffering', with Pain(x) being the resource you get for having taken damage. (Though the overlap with the brand isn't ideal...)

## Death By Poison

Death by poison might feel really bad if you can see death coming but absolutely can't do anything about it. Not sure what the best solution is here (other than not using poison, as above). We could make poison never actually kill you under this god (only reduce you to 1 hp) and/or make the "turn damage into poison" effect stop working when you already have enough poison to drop you to 1 hp?

## Offensive Venom vs Self-Venom

This design has gone very hard into the poison aspect, but you can imagine taking another path with the core idea ('damage to you turns into poison') that doesn't also involve poisoning monsters.

## Deep Dwarf Damage Shaving

We'd need to do some work to avoid deep dwarves 'double dipping' on normal damage shaving + poison psuedo-damage-shaving. A headache...

# Lasty's Alternate Suggestion

All abilities deal non-typed damage.
0: damage into poison
1: toggle-able ability that spends your stacked poison as an irradiate-type short-range AOE when you hit an enemy in melee. Scales from light to moderate damage based on Invo, no piety cost.
2: active ability: pull enemy near you and stun it, take some self-damage, light piety cost. 
3: active ability: Current 1* ability.
4: poison damage procs half as fast on you.
5: transform if you die.

On death, come back as poison lich. Can no longer drink or read. Health is reduced by 30%.
1: AOE range goes to 2, damage scales from moderate to heavy.
2: stun length and self-damage doubled.
3: damage increased, piety cost increased.
4: poison damage procs 1/4th as fast on you.
5*: passive: when damaged by an enemy, deal damage proportional to current poison level to all enemies in LOS.

Perhaps there could be a heal-on-kill for the poison lich form, though that steps on Makhleb . . .