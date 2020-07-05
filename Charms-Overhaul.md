
Deflect Missiles was left as is after the removal of RMsl with the hopes of a
coming charms revision. That was a while ago, in the interleaving time several
forks have experimented with a variety of "permabuff" systems. These reduce
MaxMP to have a charm on, which possibly drains MP when the effect happens;
spell failure and power are factored in when the spell effect happens somehow.
Ultimately, these begin to feel much more like items. This points me (ebering)
in a direction: remove the remaining charms that pose "tedious optimal" issues,
and re-introduce them as items.

The natural slots for these items are amulets and scarves, which got a good shuffle in 0.25 and hopefully won't need to be touched further.

## The current state of things

### The "bad" charms

Bad charms are charms that are optimally cast out of or just before entering
combat with no downside other than the mp cost. These are:

- Shroud of Golubria: This could become a charm item
- Excruciating Wounds: If this prevented unwielding and had a downside other than
  noise (something like -Wiz or even -Cast)
- Deflect Missiles: Got removed in 0.25, sweet freedom
- Ring of Flames (rC-- is not enough of a restriction, nor is the brief cloud
  surround after it expires): Remove, or preserve as a (randart?) charm item
- Infusion (1 mp is a limit on usefulness, but once cast one starts swinging
  and stops casting): Remove, rip to a real one
- Battlesphere: Could work as a charm item, see below
- Spectral Weapon: The melee version of Battlesphere
- Not a Charm But: Darkness. Hard to figure an item version that isn't just robe of the night.
- Not a Charm but: Invisibility. See Darkness? Has a good brake in the form of Contam so maybe it can be left alone.

### The "good" charms

These are worth keeping, though some are borderline: perhaps they can become single school so that Charms as a skill is only for items. For these dual school spells if the single school version is too strong they can gain a level bump.

- Song of Slaying (noise ramp up and reset. might not be in the best place but
  is at least workable). Hardest to move out of the Charms school.
- Swiftness (not an all the time spell that requires some thinking about when
  to use it).
- Ozo's Armour (breaks on movement, limits to lighter armor, again requires
  some thinking not an always on charm).
- Death's Door (def. not always on). 

## Revision direction

The current state of these notes has some charms spells remain as active spells, and moves others to items. This leaves "Charms" in an awkward place; moving the remaining charm spells out of the school (by single schooling them) and making "Charms" a magic skill for driving passives granted by items. In this direction, limiting charms to a single slot seems a bit too tight for a single skill; however Shields does that and it's fine.

### The removals

Charms:

- Shroud of Golubria
- Ring of Flames
- Infusion
- Battlesphere
- Darkness

### Revised Charm spells

Excruciating wounds: add -Wiz (or -Cast) and prevent weapon swapping for the
  duration.

### New item type: charms (use the amulet slot, possibly others)

To distinguish wizardly items and keep them in particular item categories,
introduce a new item type: the charm, that gets equipped in the amulet slot (?).

Charms are wizardly items, hated by Trog,
and their effects scale with skill (for now just through the old spellpower
formulas).

In common they all become active when the player is at full MP; when the effect
is dispelled, they drain MP (equal to the old spell level) and do not activate
again until the player returns to full MP.

- Charm of Golubria: Creates a shroud whose deflection strength scales on
  spellpower, power is adjusted to be at the current
  spellower; dispelled when the shroud collapses.
- Charm of Iskenderun: Spawns a battlesphere when danger is present. Dispells
  if the battlesphere is killed or runs out of charges (not on battlesphere
  timeout). The staff of battle uses a similar effect, but without the MP on
  dispell and taking a different slot remains a good unrand.
  - I'm not sure that Battlesphere would work very well as something tied to a general piece of equipment - after the spell targeting changes the number of characters that would use it is much smaller, so it'd be a pretty narrow effect. If it's removed as a spell it could probably remain exclusive to the staff of battle (and could be removed as a monster spell too? I don't think it's a great monster spell regardless). - kate
- Charm of Battle: Spawns a spectral weapon when danger is present. Dispells
  if the spectral weapon is killed. SW scaled as in old spectral.
- *Vague sketch, maybe a bad idea* Charm of Flames: RoF's effect (rF++, rC--?,
  clouds, fire enhancer), has a chance of counting as an enhancer for fire
  spells (above the enhancer cap) dispelled on casting a
  non-fire spell.
- *sketch* Charm of Thorns: gives spines (scaling w/ Charms) that
  dismiss on sufficiently hard melee hit.

Charms: 

- *Golubria*
- *Battle*
- *Flames* ?
- *Thorns* ?

Charms spells:

- Song of Slaying
- Swiftness
- Ozocubu's Armour
- Excruciating Wounds
- Death's Door

### Change to Skald start

The skald book starts to get a bit thin, adding Swiftness is reasonable,
results in a 3 spell book (Song, Swift, Ozo's;) EW could be added. Additionally, Skalds can start
with a charm of Golubria. If the loss of Infusion makes the start too weak
(even with a shroud available from turn 0) the starting weapon plus can be
increased.

### Change to magical staves

Currently they scale on school + evo; consider changing to school + charms, so
that charms is the school of "interact with wizardly items".
