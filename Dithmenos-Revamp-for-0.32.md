This rework attempts to revitalize a god that is widely considered underperforming, but which nonetheless had several interesting thematic components to their kit, as well as the interesting mechanical niche of offering support to multiple backgrounds which varied depending on what the *player* themselves was specializing in.

I have attempted to preserve the spirit of what Dithmenos seemed to want to be doing (ie: a god of elusiveness and shadow-trickery), while overhauling almost every aspect of *how* it does this. Shadow mimic remains a core part of their kit (though is substantially overhauled in its specifics), while most everything else is outright new. Below is a complete list of the powers they now grant.

(Dithmenos is also no longer considered an evil god – merely a god of night and of things half-seen or imagined during it – and grants piety via exploration instead of killing.)

# Granted abilities and passives

## 1* Passive Noise Suppression

Like the former mutation, reduces all noise that occurs in the player's line of sight to 1/2. This means enemy shouts travel less far, and the player’s spell noise is also significantly less likely to attract monsters from a distance.

## 2* Passive Shadow Mimicry

Whenever the player casts a spell or performs a melee or ranged attack (excluding thrown darts and throwing nets), there is a chance for your shadow to manifest outside your body and perform an attack or spell of its own. Your shadow can appear up to 3 tiles away from the player, and will prefer to spawn non-adjacent if possible.

Weapon mimics use an unbranded +0 version of the base weapon you are wielding (or throw throwing weapons of the same time) with a damage bonus based on your XL. Unarmed combat characters receive an additional bonus based on their unarmed combat skill.

Melee mimics will prefer to appear on the opposite side of the target the player attacks, but will choose some other position or attack some other target if that is not possible. Ranged mimics will appear somewhere nearby, but again prefer to shoot at the player’s primary target unless that is not possible.

Spell mimics instead cast a ‘shadow spell’ that is based on the school of the spell which triggered them (if a spell has multiple schools, one is selected at random). These spells mimic something of the form of that school of magic, while doing non-elemental damage or otherwise being irresistable. These shadow spells are:

--------

### Fire: Shadowball
Like Fireball, but irresistible.

### Ice: Creeping Shadow
Like Ironbound Frosthearts’ Creeping Frost, except irresistible and with a somewhat smaller range.

### Earth: Shadow Shard
A single target, high damage projectile.

### Air: Shadow Tempest
Smite-targeted (but dodgeable) damage that strikes between 30-50% of all visible enemies + 1.

### Alchemy: Shadow Prism
Creates a Shadow Prism near a dense cluster of enemies, which operates very much like a Fulminant Prism, but is somewhat harder to hit and deals no damage to allies with its explosion.

### Conjurations: Shadow Beam
A penetrating beam that deal irresistible damage.

### Necromancy: Shadow Draining
A 3x3 damaging burst, centered on the shadow itself, which ignores enemy AC.

### Summoning: Shadow Puppet
A small ally with swoop/flank/constricting attacks whose base damage scales with spellpower. (Summon cap of 3)
	
### Hexes: Shadow Torpor
A penetrating beam that applies low-duration Slow to enemies. Ignores Will and always succeeds, though the duration is reduced by enemy HD versus spellpower.

### Translocations: Shadow Bind
Applies a short term Bind (ie: no movement) effect to a random number of enemies in LoS. Spellpower causes it to affect more enemies at once.

The spellpower of your shadow is based on a function of your XL and the level of the spell which triggered it. (Each spell level is worth 4 Xls)

--------

Your shadow will remain in place for a few turns after it appears, though will never act or move independently. Its health is based on a combination of your XL and invocations skill. The player can freely shoot through their own shadow and the shadow can likewise shoot through you.

The chance of shadow mimic triggering begins at 10% for attacks, rising to 20% at 6*. Spell mimic triggers 15% of the time, rising to 25% at 6*. Melee mimic additionally is guaranteed to trigger on the first attack every 15-30 turns (to make fishing for Shadowslip opportunities a little less risky).

## 3* Shadowslip

An activated ability that costs a modest amount of piety, as well as some HP. Usable only while the player’s shadow is on the field, it swaps places with it at instant speed and misdirects all nearby enemies about which of the two is which.

Enemies which were targeting the player at the time Shadowslip is used will be forced to target the shadow instead for several turns. This allows the player to attempt reliable distraction stabs (melee shadow positioning is specifically designed to facilitate this) as well as reposition quickly and/or escape while enemies are distracted.

The effect ends prematurely if the shadow itself is destroyed, so it is less reliable as a long-term distraction when facing dangerous adversaries.

## 4* Aphotic Marionette

An activated ability costing a greater amount of piety, this allows the player to grab hold of an enemy through their shadow and force them to unleash a barrage of spells as if it were the player casting them.

In a single action, the enemy will run through their known spells (in random order), attempting to cast each on random targets hostile to the player, and repeating spells only once all valid spells have been cast once. Creatures they summon this way will belong to the player and many beneficial effects that they would apply to themselves will be applied to you instead (such as Might or Invisibility). You are also fully protected from any damage they would cause (ie: if you force Nikola to repeatedly cast Chain Lightning).

A handful of spells are not eligible to be cast this way (either because they would be useless, harmful, or are currently broken in some fashion), but these are all clearly indicated with an ‘!’ when examining an enemy.

Can only ever be used successfully on given enemy a single time, period. (In some cases, such as an enemy having a single spell that is theoretically valid but which no enemy is in range of, using Marionette may have no useful effect. In those situations, most of the piety cost is refunded and you will able to try again another turn).

By default, attempts to cast 3 spells by the targeted enemy, though at very high levels of invocations, this number can be raised as high as 6.

## 5* Primordial Nightfall

Dithmenos’s new capstone ability, costing a large amount of piety. This instantly reduces the player’s LoS radius to 0, slowly expanding it back to its normal amount over a moderate duration. Since LoS is symmetric, this immediately prevents most enemies from casting most spells at you, offering a powerful defensive option, but it can also be used offensively to sneak up on a group of creatures without alerting them in advance, or to split a larger fight in half.

Cannot be reused until the effect has fully expired (so the player must endure some amount of time with almost-full LoS before they can hide themselves again).

(Note that even if enemies cannot ‘see’ you with LoS radius 0, they will still be able to perform attacks by bumping into you – and vice versa – though you both receive the same evasion bonus you would if you were invisible to each other.)