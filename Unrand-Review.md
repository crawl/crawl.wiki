## Goals

- Ensure that each unrand is *good* or *interesting*.
  - Specifically, a good unrand is one that at the very least a player already somewhat skilled to use it will prefer or give serious consideration to using. Some are so good that they might even tempt a player to re-skill to use them. This is ok, but we should be careful not to go too far in this direction.
  - An interesting unrand is one that has drawbacks but in such a way that its use requires a change in play style  to fit the item. This change might or might not be desired by a given player, but at least some play styles should be interested or tempted by the unrand.
  - Unambiguously bad items aren't interesting, and at best serve as newbie traps.

- Ensure that each unrand is *unique*.
  - Ideally this would mean mechanical uniqueness.
  - If an unrand is to be a "flavor" unrand, then it should probably be good and have a distinctive set of stats to accompany its flavor.
  - Make sure that we don't have so many flavor unrands that they get lost and become bland. I think crawl is in a good place for this right now, but it's something to watch out for.

- Fix technical and balance issues with existing unrands. 
  - Several unrands lack proper prompting for harming allies due to their spell effects.
  - Some don't trigger Okawaru penance when they should.
  - At least one needs the above and rebalancing, but there may be others that are too strong presently.

## Reworks
For unrands that need a rework of their central ideas due to being uninteresting or too weak.

### Completed in 0.22

- *Vampire's Tooth*: From a +4 dagger to a +12 quick blade, keeping the same 100% vampiric mechanic.
- *Mace of Variability*: Removed the variable plus gimmick, made it fixed enchant +7 and gave it chain of chaos on hit occasionally.
- *Thermic Engine*: Removed rF- and rC-.

### Completed in 0.23

- *Spriggan's Knife*: Loses Dex+4 and MR+ to de-stat-stick it some. Converts all stabs to sleep stabs.
- *Singing Sword*: Gains vorpal brand, sonic damage effect is on hit with the damage formula buffed and simplified.
- *Robe of Misfortune*: Now a +5 with {*Corrode *Contam *Drain *Slow Harm EV+5}
- *Sceptre of Torment*: Now a +7 eveningstar of pain that casts torment in 1 in 5 hits but spares the wielder.
- *Finisher*: (50-hd)/200 chance to instakill. Loses Str+3.
- *robe of Clouds*: +3 robe of Clouds {+Thunder rCloud rElec}. Lose the mist gimmick and flight in favor of cloud immunity and evocable storm clouds (5 MP, radius 2 flood fill lasting 8+r2a(8,2) turns).
- *skin of Zhor*: gains SInv and a one in seven chance per 10 auts to cast metabolic englaciation
- (new) *demon trident Rift*: +8 range 3 distortion demon trident with smite targeting.

### Completed in 0.24

- *storm bow*:
  - (kitchen_ace): In [PR 995](../pull/995) it is suggested that the storm bow gain piercing and piercer be removed. This is to differentiate storm from any old electric longbow.

### Completed in 0.25

- *the Elemental Staff* Make it an enhancer to all elemental schools. Implemented by sdynet
- *Bloodbane* and *Leech*:
  - (kate) Both are +8 demon blades - they've now been merged to have Leech's always-effective vampiricism and Bloodbane's */+Rage.
- *boots of the Assassin*:
  - (kate) The flavour for these doesn't really feel right on a pair of boots. Turned them into a hat (hood of the Assassin), although this does mean there are now no unrand boots, and a lot of unrand hats.
- *Maxwell's etheric cage*
  - (kate) Removed in trunk - feels like a very underwhelming effect, especially since MP regen is now just a standard amulet. Multiplying contamination received also isn't very relevant with the Haste spell removed.

### Completed in 0.26

- *salamander hide armour*: Now the armour gives the effect of the old ring of flames spell.

### Under Consideration

- *Morg*:
  - (ebering/mikee): Give it effective 1.5*Necro for its pain brand, and Harm. Remove the Int+5 and MR+. This is more in the 'interesting' direction than the 'good' direction, and considering the extent to which players dislike harm might even be bad.
  - (gammafunk): Give it either miasma cloud on hit or a chance to summon a scarab on kill. This is more decisively good, (depending on the scarab chance could easily become too good). Sticks out slightly less as there are other cloud and summon unrands.
  - (boris): Something wacky with lichform. Specifically, when wielded it gives you uncancellable untransformable lichform. Nothing happens to undead. The unwield penalty for living characters is severe (no penalty for undead). Three possibilities are:
    - Never unwield. This probably introduces all sorts of weird bugs, or is maybe too severe.
    - Fragile. Not clear if a fragile unrand is a good idea or not, but is an elegant solution to the previous.
    - Borg's permanent HP cost. Lose ~10% of MHP (maybe modulated by necro skill) on unwield.
  - (Lasty): Borg's Vile Clutch (full area like Devastator) on hit, but short duration.
  - other ideas: drain + pain (meh), +Cats (such flavor)
- *amulet of Vitality*:
  - (CanOfWorms): Have it grant Divine Vigour (i.e. extra HP/MP) using a Wyrmbane-like scaling mechanic. The variable would substitute for Invocations (or possible Invocations x 1.5 for a greater effect if necessary.) Could force the player to commit to wearing it by having the bonus reset if the amulet is unequipped.
  - (Lasty): A more extreme version of the original idea is to have it scale HP by a fairly large percentage, and penalize other defensive stats (AC/EV/SH) by a proportional amount.
  - (CanOfWorms): A necromancy themed effect: Whenever the player's HP drops to a sufficiently low amount (<30 HP?), the amulet has a chance of casting Death's Door.
- *Sword of Power*:
  - (kate): fire an energy bolt in the direction of your attack with chance to activate based on your HP%, and to only activate when actually swinging at a monster, not at empty space.
- *Maijin Bo*:
  - (ebering) Give it some form of spell vampirism.
- *Zephyr*: In a fine place, but we could make it a shortbow since we don't
  have any unrand shortbows.
- *shield of Resistance*: Buff to 2 pips, being a resist ego shield with a pip
  of MR isn't that exciting.

### New Ideas

- *runesmith gloves*: spectral weapon as a 2h only ego means losing out on a
  different brand; these gloves would spectralize anything wielded
- *shroud of Golubria* The spell was removed, freeing the name for some sweet unrand flavour. 
  - (ebering) A (robe/cloak/scarf) that does distortion effects on melee (hit/dodge) (can we find a way to flavour them as boots?)

### To Be Looked At
We don't have any specific ideas for these yet.

- *robe of Augmentation*
- *glaive of the Guard*
  - (kate) Decent but boring, could probably be removed? The glaive of Prune is another plain strong-but-boring unrand glaive, but it at least has much better flavour.
  - (ebering) Give it the spectral ego plus its elec ego? Spectral has good guard flavour...
- *cloak of Starlight*
  - (kate) Also decent but boring, could probably be removed? There are already two other good cloak unrands in cloak of the Thief and ratskin cloak.
- *captain's cutlass*

## Fixes and Rebalancing
These have a fine basic idea but may be too strong or have technical issues. 


### Completed in 0.23

- *Arc Blade*: Fix the bug pointed out by minmay, include proper handling of penance.
- Some god conduct application and ally prompt work.
- *storm bow*: Remove its flavour clouds.

### Completed in 0.26

- *ratskin cloak*: Nerf from `+Rats` to `*Rats` (rats on damage/hit)
- *cloak of the Thief*: Nerf from `+Fog` to `*Fog` (fog on
  damage/hit)