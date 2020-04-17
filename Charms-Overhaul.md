
Deflect Missiles was left as is after the removal of RMsl with the hopes of a
coming charms revision. That was a while ago, in the interleaving time several
forks have experimented with a variety of "permabuff" systems. These reduce
MaxMP to have a charm on, which possibly drains MP when the effect happens;
spell failure and power are factored in when the spell effect happens somehow.
Ultimately, these begin to feel much more like items. This points me (ebering)
in a direction: remove the remaining charms that pose "tedious optimal" issues,
and re-introduce them as items.

The natural slots for these items are amulets and scarves, so this will
naturally meander into those as well.

## The current state of things

### The "bad" charms

Bad charms are charms that are optimally cast out of or just before entering
combat with no downside other than the mp cost. These are:

- Shroud of Golubria: This could become a wizardly amulet
- Excruciating Wounds: If this prevented unwielding and had a downside other than
  noise (something like -Wiz or even -Cast)
- Deflect Missiles: This could become a wizardly amulet
- Ring of Flames (rC-- is not enough of a restriction, nor is the brief cloud
  surround after it expires): Remove, or preserve as a (randart?) amulet
- Infusion (1 mp is a limit on usefulness, but once cast one starts swinging
  and stops casting): Remove, rip to a real one
- Battlesphere: Could work as an amulet, see below

### The "good" charms

These are worth keeping, though some are borderline:

- Song of Slaying (noise ramp up and reset. might not be in the best place but
  is at least workable)
- Swiftness (not an all the time spell that requires some thinking about when
  to use it)
- Ozo's Armour (breaks on movement, limits to lighter armor, again requires
  some thinking not an always on charm)
- Death's Door (def. not always on)

### Amulets and Scarves

These are natural target for moving charm effects to: Repel Missiles already
did very well as a scarf. Amulets aim to impose a swap penalty, the best of
these implement a "don't activate until full hp or mp". Others need some work
or removal. For the purposes of this overhaul, all scarf cloak and amulet egos
are on the table for shuffling.

Amulets:

- Acrobat
- Faith
- Spirit
- Gourmand
- Harm
- Inacc
- MP Regen
- Rage
- Reflection
- Regen

Scarves:

- Resistance
- Spirit Shield
- Cloud Immunity
- RMsl

Cloaks:

- rPois
- Invis
- MR+

## Revision direction

There are too many amulets, and not enough scarves. Some of the amulets (Harm
is the big sore spot here) have awkward swap preventions that in practice don't
disincentivize tactical swapping. Others are just old ID screws.

The desire to preserve some of the "bad" charms as items provides a wealth of
new possible amulet egos. These two issues can be addressed simultaneously.

Additionally, a few other rough edges can be smoothed out: invisibility is far
and away the best cloak ego.

### The removals

Charms:

- Shroud of Golubria
- Deflect Missiles
- Ring of Flames
- Infusion
- Battlesphere

Amulets:

- Inacc (id screw only, sometimes cool on (un)rands)
- Gourmand (remove food)
- Reflection (reflection is a "fun" effect, but +1-6 sh without a wind-up would
  make this a no-brainer swap in the proposed revision)
- Harm (\*Drain is not sufficient disincentive for tactical swapping; Harm as
  an ego is more interesting on slots with delay)
- Acrobat(?) (Could go either way, good swap penalty, but compared to faith,
  regen, spirit, or mp regen it's hard to compete)
- Rage (Making amulets a "mostly wizardly" slot. Could come back as a scarf.)

Scarves:

- Cloud Immunity (too niche, but the niches are really good so there are
  incentives for carrying one or scurrying back to one in stash)

Cloaks:

- Invis (no brainer best cloak ego; Invis is very strong, and would do fine on
  a scarf)

### Revised Charm spells

Excruciating wounds: add -Wiz (or -Cast) and prevent weapon swapping for the
  duration.

### New amulet egos

All of the following amulets are intended as wizardly items, hated by Trog,
and their effects scale with skill (for now just through the old spellpower
formulas).

In common they all become active when the player is at full MP; when the effect
is dismissed, they drain MP (equal to the old spell level) and do not activate
again until the player returns to full MP.

- Amulet of Golubria: Creates a shroud, power is adjusted to be at the current
  spellower; dismisses when the shroud collapses.
- Amulet of Deflection: "DMsl": gives missile deflection scaling between RMsl
  and DMsl with old DMsl spellpower. Dismisses when old DMsl would. Interaction
  with RMsl scarf: replace while active.
- Amulet of Battle: Spawns a battlesphere when danger is present. Dismisses if
  the battlesphere is killed or runs out of charges (not on battlesphere
  timeout). The staff of battle uses a similar effect, but without the MP
  dismissal and taking a different slot remains a good unrand.
- *Vague sketch, maybe a bad idea* Amulet of Flames: RoF's effect (rF++, rC--,
  clouds, fire enhancer), effects of spellpower and dismissal conditions tbd.
- *sketch* Amulet of Thorns: gives spines (scaling w/ Charms) that
  dismiss on sufficiently hard melee hit

### New scarf egos

Some of the old amulet egos come back here, where they fit better.

- Harm
- Invis (Invis is strong enough on its own to compete against cloak ac)
- Rage (more about shuffling +Rage, could also remove rage amulets)
- Gourmand (ha, really just remove gourmand)
- Acrobat(?) (If this moves off an amulet, maybe it works better as a cloak?
  Otherwise cloak egos are a bit thin).

### New Cloak egos

Cloak egos end up relatively thin in this shuffle. Maybe that's ok, as the
cloak slot has become a trade between ac (and a bit of resist) and a fancy
effect. If not, some ideas:

- Acrobat (here instead of a scarf)
- Add a few more single resist egos: rC+, rCorr?

### Resultant spell and ego list

Wizardly items indicated in italics.

Amulets:

- Faith
- Regen
- MP Regen
- Spirit
- *Golubria*
- *Deflection*
- *Battle*
- *Flames* ?
- *Thorns* ?

Scarves:

- RMsl
- Spirit
- Harm
- Invis
- Rage
- Resistance
- Acrobat (?)

Cloaks:

- rPois
- MR+
- Acrobat (?)
- rC+ (?) rCorr(?)

Charms spells:

- Song of Slaying
- Swiftness
- Ozocubu's Armour
- Spectral Weapon
- Excruciating Wounds
- Death's Door


### Change to Skald start

The skald book starts to get a bit thin, adding Swiftness is reasonable, for a
4 spell book. Additionally, Skalds can start with an amulet of Golubria. If the
loss of Infusion makes the start too weak (even with a shroud available from
turn 0) the starting weapon plus can be increased.
