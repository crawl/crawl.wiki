# Pie Throwing Killer Klowns

Killer Klowns are fairly boring and ineffective Zot monsters right now. Their defining characteristics are their speed, their af_klown melee, and their blinking. The af_klown melee effects are interesting effects but fairly conservative to avoid a "never melee this" situation:

* strong poison
* pain
* drain speed
* fire
* cold
* elec
* antimagic
* acid

But overall, these feel like just blinking meatbags that don't really live up to their relative rarity and special use in the Hall of Zot:5.

## Attack of the Pies

It'd be good to revamp Klowns with a ranged attack. The current plan is to give them a "Throw Pie" spell that inflicts a mix of damage flavors and status afflictions that don't check MR. The spell would require LOF and be a blockable projectile, like that of Iron Shot. It would be implemented as a natural ability flagged spell that is LOS range. Since there's overlap with this idea and that of af_klown, some or all of the former melee effects would be folded into this spell, and the attack flavor would be removed.

Each "flavor" of pie would correspond to a different type of attack. Below is a table of some proposed effects with weights:

| Type | Damaging? | Pie Flavor | Weight | Notes |
|------|-----------|------------|--------|-------|
| Fire | Yes | Strawberry | 10 | From af_klown |
| Cold | Yes | Blueberry | 10 | From af_klown |
| Elec | Yes | Cloudberry | 10 | From af_klown |
| Acid | Yes | Lemon | 10 | From af_klown |
| Drain | Yes | Blackberry | 10 | Replaces Pain from af_klown |
| Malmutate | No | Raspberry | 10 |  |
| Polymorph | No | Moon Pie | 4 | Restrict forms like tree, fungus? |
| Veritgo | No | Mountainberry | 10 | Add damage? |
| Fire damage then rF- | Yes | Cherry | 10 | rF- doesn't apply to fire damage done |
| Cold damage then -Potions | Yes | Currant | 10 |  |
| Weak | No | Orange | 10 | Add damage? |
| Sap  | No | Maple (get it?) | 10 | Add damage? |

Some effects I'm deliberately not including, since they're pretty they are already well-represented by Ancient Liches and they encourages players to take more extreme caution are things like Paralysis and Petrify. The polymorph effect is going to be similar to Petrify, especially if we allow Tree and Fungus forms. Like Petrify, it will be a tax on cancellation potions. This effect will have lower weight to prevent it from being something that doesn't happen for every Klown fight on-average.

## Cool-down

If the pie throwing is too nasty, it could have a cool-down. Styling it as a breath attack might be too weird, so we could go for the floating eye approach there. With the right balance of effects and a reasonable casting rate, this may not be necessary. Cool-downs for fast monsters also don't work quite as well in practice, but that's adjustable, of course.

## Positive Pies?

We could include a few positive effects in the set of pie effects as a fun way to thin out some of the nastiness. To be clear, we don't need these positive effects to balance the pies. Could focus on a few rarer positive statuses like:

* Cleave
* Swift
* Darkness
* QUAD DAMAGE (haha, probably not)
* Death's Door (mikee is insane)
* Look, this list is probably a mistake, but it sounds fun, right?

## Klowns with weapons?

Since they lose their af_klown melee and are humanoids with otherwise conventional melee, they could be allowed to use weapons. One positive aspect of them using weapons is that they're a bit less nerfed when they get berserked by moths of wrath.

## Regen

Killer klowns have regen, did you know that? Maybe they don't need to have regen.