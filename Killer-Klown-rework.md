# Pie Throwing Killer Klowns

Killer Klowns are fairly boring and ineffective Zot monsters right now. Their defining characteristics are their speed, their af_klown melee, and their blinking. The af_klown melee effects are interesting effects but fairly conservative to avoid a "never melee this". Overall, Klowns feel like just blinking meatbags that don't really live up to their relative rarity and special use in the Hall of Zot:5.

## Attack of the Pies

It'd be good to revamp Klowns with a ranged attack. The current plan is to give them a "Throw Pie" spell that inflicts a modest amount of nonresistable damage and a debuff that doesn't check MR. This is a spell they would cast infrequently, significantly less so than e.g. a breath attack. It would require LOF and be a blockable projectile, like that of Iron Shot. It would be implemented as a natural ability flagged spell that is LOS range.

Each pie "flavor" would be associated with a specific effect in terms of the hit message. Below is a table of some proposed effects with weights:

| Type       | Weight | Pie Flavor | Notes | 
|-----------:|-------:|------------|-------|
| Veritgo    |     10 |       Plum | |
| -Potions   |     10 |      Lemon | |
| Drain Stat |     10 |  Raspberry | |
| Silence    |     10 |  Blueberry | |
| rF-        |      5 |     Cherry | |
| Polymorph  |      2 |   Moon Pie | Restrict poly to bat, hog, wisp |

Since there's not need for Klowns to have two specialized attack flavors and since the effects on af_klown are generally well represented by other monsters, ak_klown would be removed.

Some effects I'm deliberately not including are Paralysis and Petrify, since they're pretty they are already well-represented by Ancient Liches and they encourages players to take more extreme caution are things like Paralysis and Petrify. This is already the case since we include Polymorph

## Cool-down

If the pie throwing is too nasty, it could have a cool-down. Styling it as a breath attack might be too weird, so we could go for the floating eye approach there. With the right balance of effects and a reasonable casting rate, this may not be necessary. Cool-downs for fast monsters also don't work quite as well in practice, but that's adjustable, of course.

## Klowns with weapons?

Since they lose their af_klown melee and are humanoids with otherwise conventional melee, they could be allowed to use weapons. One positive aspect of them using weapons is that they're a bit less nerfed when they get berserked by moths of wrath.

## Regen

Killer klowns have regen, did you know that? Maybe they don't need to have regen.