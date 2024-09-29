# Refused and Rejected Concepts List

This is a list of often-suggested concepts that will deliberately never be designed for various reasons.

This list is incomplete.

## General
#### __Adding early acid spells to Alchemy__
* Alchemy's non-poisonous spells mostly have significant limitations on their usage, and more straightforward access to damage that nearly no monsters resist offsets how limitations of resistance or terrain and downsides forms a core part of the school's identity compared to other elements in exchange for accessing many different debuffs without needing to involve Willpower.
   * High-level spells can be partially or unreliably resisted (like the level 9 spells are and Fulsome Fusillade is), but that's because it's rare for most non-Vehumet species and backgrounds to cast them for most of most three rune wins.
#### __Brand Armour scrolls__
* We don’t really have that many armour brands that actually do anything beyond fill a gap in one’s defences, so using it to reroll body armour brands to cover whatever one’s missing after earlygame is mostly just tedium. Also, it’d defeat the purpose of the ponderous ego rarely appearing with extra high enchantment.
* Also, branding aux slots is much closer to free benefits than the choice of branding a weapon and having to stick with a given brand.
#### __Bringing back hunger__
* The flavour of eating food didn’t really make up for the inherent busywork of inventory juggling, while using it as a shared limitation and clock for so many different actions works out much worse than being able to finely adjusting each of those means separately.
* 0.32's caches of food are meant to essentially solely serve as decoration, and don't interrupt this current state of affairs.
#### __Choosing Draconian colour__
* Dr isn't meant to be eight separate subspecies, but to introduce variety and challenge in adapting to one's colour of scales.
* (_Addendum 1_: reverting back to 0.31 Draconian breath behaviour is extremely undesired, as breathing on every single last enemy past earlygame is tedious busywork compared to the interest of its current state as a renewable strong consumable.)
* (_Addendum 2_: Choosing demonspawn mutations is also something that will never be done, on the same lines of emphasizing adaptation.)
#### __Commands for individual monsters__
(_"give", "take", or assigning tasks like "follow me", "attack" to single allies_)
* Introduces far too much micromanagement. Most of the successful and appreciated ally designs are the ones with the most straightforward and direct behaviours, and rarely overlap with each other well, which this would defeat.
#### __Containers__
(_like sacks or bags_)
* 52 item slots maps reasonably to consistent references on a keyboard across all the different item sub-menus, and with many characters already dying with unused items, making people cart around indefinitely more just invites indefinite cognitive load for little gain.
   * There’s a [pull request to go to 62](https://github.com/crawl/crawl/pull/3357), which may be looked at in the future for the sake of Evocations and Throwing, but pressing beyond this is extremely implausible on a number of implementation and interface fronts.
* (_Addendum 1_: This also extends to hiding rewards in chests or barrels- it’s already a fair bit of work to deliberate through a vault’s rewards already, and if a vault needs to make anything stand out, there’s more than enough options to do so as is.)
* (_Addendum 2_: adding more slots and then removing item sets without any compensation otherwise would heavily homogenize midgame and endgame by letting them have access to the best of all given consumables and evokers that drop in a run.)
#### __Differing types of physical weapon damage__
(_e.g., skeletons weak to maces and strong vs daggers as in D&D_)
* This mostly adds complication without any kind of noticeable effects. If the effect is strong enough to change player behaviour at all, then memorizing which is best and swapping weapons constantly is entirely unideal- the sole version of this that functions is hydras, and they function solely _because_ they're unique in that regard.
#### __Evocations-only god__
* This was tried out with Pakellas, who only survived the single version of 0.18. As the [original commit removing Pakellas mentions](https://github.com/crawl/crawl/commit/e213fbe9c8345be16549d0715d7deb1c3d1282dc), it's both very narrow and very polarizing to take consumables that each character is already supposed to have a reasonable interest in and make them freely available plus extra powered from very early on as gods inherently provide. As of 0.32, the overlap between Evocations and other consumables has widened, but there are also substantially less total evokable items since then, which would make such a god have very little variety to work with between games.
   * (Addendum: While there are thematic connections to make for a variety of various secondary supports, each of them are troubled in their own fashion. Alchemy or up-and-coming "mechanical"-themed spells would overlap with other spell-supporting gods while also producing the exact same "altering a spell for every character incidentally changes the balance of a spell" issues that beplagues Kikubaaqudgha. Shapeshifting talisman gameplay struggles with higher level build and character variety, and making a god lean on that without substantially more talisman work would encounter the same issues Evocations has.)
#### __Extended explicit numerical feedback__
(_e.g. for stealth or Will or piety or damage dealt to monsters each turn, or in-game monster defenses_)
* More numbers displayed lead to more cognitive load for all (but especially new or casual) players. We attempt to display numbers only where it is crucial (such as one's own HP, MP, AC, EV). Showing plain numbers needs a lot more context (e.g. for damage done to monsters, we'd need to announce current monster HP, it'd happen for every aux attack and every cloud and every enemy every turn, etc), and while one can use any number of simulators or debug mode or spoiler look-ups to see precise numbers, it's not nearly as useful to let people focus over for getting better compared to just playing the game and learning positioning / threat assessment / consumables and invocations use.
* Displaying information graphically (such as for piety, Will, stealth) has its own issues (is the scale linear or logarithmic etc.) but we hope it strikes a sufficient balance between the needs of new and seasoned players.
#### __Hive's return__
* Spider's Nest covers the mechanical space of many types of fast + frail debilitating insects plus a berserk-inducing monster. Many killer bee vaults already exist throughout Lair and the later Dungeon that are either much smaller (so the floor's not solely featuring fighting bees) or that integrate regular floor spawns (so there's variety in what one fights supplemented by intermittent swarms of bees). Hive was even removed before the entirety of hunger was cut. As such, there's no real mechanical benefit to making Hive be a full branch again besides nostalgia or jokes.
    * (Portal vaults based on internal time limits, like the old Hive portal proposal, can be done without being tied to Hive flavour.)
#### __Holy magic school__
* While Necromancy is intertwined with Kikubaaqudgha and Yredelemnul in differing aspects, the inherent limitations of Necromancy (limited past the early game to directly kill individual threats without an undead army or other fighting skills, only a few higher level spells work against Zot threats andextended) make it much safer to provide directly. In contrast, holy effects would struggle early-on (as there's few unholy threats in the first few floors, Lair, or Shoals) and overwhelm the other damage schools in extended. Undead creatures also have substantially more presence and less flavour concerns than holy ones, which enables substantially more effects to use them across those two gods' abilities and the spellschool than the three holy gods already present, who already rely heavily on a mix of debuffs shared with Hexes / Alchemy and overlapping abilities between one another (e.g. Purification versus Vitalisation).
   * For the most part, characters investing in Invocations to gain more reliable-if-limited degrees of power already covers much of what we'd want to cover for cleric themes, and it helps Crawl's flavour for this to be more obvious for worshippers of gods outside the holy / unholy dichotomy like Nemelex, Qazlal, and Uskayaw.
   * Healing access is one of the most powerful effects in the game, and what is already available for such (Ely, TSO, Makhleb, Maw Form, Vampiric Draining, vampiric weapons, Oni potion doubling, Vine Stalker biting) already serve as some of the strongest options one can get at their given appropriate sections of the game. Letting all magic users get even more access to it than the presented limited options would heavily upend balance.
#### __Ice bridges__
* There’s enough ways to cross water or make enemies drown as is without adding fragile terrain manipulation in a game that still heavily supports console play.
#### __Player ghosts dropping their original equipment / inventory__
* Obviously sets up an immense amount of spoilers and unfun scumming potential.
#### __Removing the Ecumenical Temple__
* It serves as an important milestone for new and veteran players alike, and creates flavour (there are animosities among the gods, but they are of the standard Greek or Norse types, not of the monotheistic types).
* (_Addendum_: this also applies to the opposite, of guaranteeing every god in Temple or putting all altars in a much earlier range than the current overflow altar range of D:3-10. With the multitude of revisions to many gods providing many reasonable and differentiated generalist choices for builds, it’s substantially better for run variety if one can be tempted by the faded altar or any given early overflow altar to get the more immediate power rather than forcing the same gods every time.)
#### __Selling items in shops__
* This just leads to tedious drudgery, and there’s far more gold in lategame than any non-Gozag character could ever manage. Early Dungeon shops being too expensive to buy much from is a feature (in letting one plan far in advance), not a bug.
#### __Throwing potions / dipping weapons into them__
* Many newcomers and even many experienced players already struggle to parse and use all of their consumables at the appropriate times already without adding a lot more ways to use all of them. There is a large degree of useful clarity in consumables having single purposes when they're already otherwise quite complicated compared to the classical mechanic defaults.
* Evaporate was extremely strong for its level and relied on inventory weight, inventory limitations, and the presence + production of substantially more useless potions than in the present. It also competes heavily with the restrained and heavily-differentiated main player uses of clouds now (scroll of poison, Mephitic Cloud, Cigotuvi's Putrefaction, Freezing Cloud). The themes of such may be revisited in future Alchemy spells (and has already started with Fulsome Fusillade), but the specific usage of potions as bombs is extremely unlikely to come back.
* Preventing allies from dying already functions fine enough with Martyr's Knell, several god options, and just standing in front of the monsters yourself.
#### __Two-headed player species__
* Amulet choice is deliberately more involved than rings are (with the default being two rings versus one amulet slot, after all). Simultaneous religions would require a complete rewrite of every god's code, which presume players can only have one worshipped god. Both would also introduce significant interface burdens, and dual-gods would be in particular extremely difficult to balance on top of that.

## Broadening gimmick access
#### __Dual-wielding for all__
* It’s far too difficult to balance two-handed weapons, dual-wielding, one-handed weapons with shields, and one-handed with orbs without multiples of these options losing out in the end, as happens in most other games. Coglins are specifically balanced around presuming they will always dual-wield, and thus they don’t have to impact the balance of other weapon configurations nearly as much, which is how several other games handle this.
#### __Enchanting randarts__
* Mountain dwarves being able to do it gives them a little more of an interesting niche compared to Minotaurs, and being able to upgrade passable body armour randarts with low enchantment works out _because_ it's not the normal way one can repeatedly change one's body armour over the course of the game.
####  __Paralysis removal__
* Formicids being immune to paralysis is a small but usefully consistent part of compensation for their overall major limitations.
* Paralysis is interesting because it is impossible to respond to after being paralyzed, thus instead pressuring one's positioning prior- to paralysis in the same way high damage rolls already work for the game. A old elaborate defence of paralysis can be seen [here](https://crawl.develz.org/tavern/viewtopic.php?p=150027#p150027).
#### __Restoring saves after death__
* Felids have required multiple balance passes and are balanced specifically around having their back-up lives. It would dilute its distinction from other species and require immense balance efforts for every species that gets it to share back-up lives any further.
* In general, Crawl being a traditional roguelike with heavy online statistics tracking makes it undesirable to canonize and expedite explicit savescumming. If one wants to do this offline or play Explore mode instead, then they may do so as they wish.

## Narrowed gimmick access
#### __Cooking, crafting__
* Either is a passable design space and theme for a new god if it’s abstracted away from the inventory like Nemelex’s cards are, as many gods represent the largest parts of flexible mechanical complexity and flavour in Crawl. Using it solely in a god context allows regulating it with heavy piety costs (and thus only renewing it by clearing new floors), preventing the bulk of grinding such spaces inherently suggest.
    * Adding it on top of most characters is extremely unlikely to work out overall- Crawl constantly drops items that nearly all don't actually look at the players' build, runs are meant to vary with item luck, and a large part of getting better at Crawl is adapting to what's provide outside of a given singular plan. Every character being able to convert enemies / floor items into any meaningful buffs would heavily flatten runs through continued access to those same uses of the same resources. (Meanwhile, as long as there's some useful randomization, gods already directly compete with one another to provide the most consistent power of any major character choice in the game.)
    * Outside of a god, enchant weapon / armour and brand weapon scrolls covers about the maximum Crawl is interested in approaching this space, and which covers reasonably straightforward notions of using them immediately for power or holding them for later, better equipment. For nearly all characters and runs, Crawl isn't an infinite sandbox as crafting otherwise tends to keep its value in.

***

## __Bring back X monster / player species__
* The standards for monsters and species have steadily risen over time as more lasting designs have been hammered out for hundreds of monsters and dozens of species over nearly two decades. The majority of removed monsters and replaced player species had anti-synergistic designs, overly complicated mechanics, or simply were completely vanilla and endured solely for flavour reasons than anything that stood out. If a new straightforward gimmick or two is decided upon for a monster as Crawl still needs plenty more of, or a new species that solves enduring god and player species concerns, then reusing the names / tiles / flavours of removed monsters / species may end up explaining and covering for this, but there's no particular reason to always choose such over other ideas.

## __I want X fantasy cliche__
* Crawl tries to regularly vary its cliches, suiting the large number of different influences on a varied contributor and developer front over nearly two decades. We have death yaks, not dire wolves or dire bears; playable octopuses and plant-symbiotes and cats, not halflings or forest elves or catgirls; plus, the most standard introductory fighters include minotaurs and gargoyles. We may lean on traditional fantasy motifs as is useful for providing some immediately recognizable reference points (c.f. the continued presence of playable merfolk and half-demons and kobolds), but there isn't any reason to try to specifically go for such beyond whatever helps sell a total package of aptitudes, resistances, and gimmicks.

***

One may check the original devwiki’s [won't do page](https://crawl.develz.org/wiki/doku.php?id=dcss:planning:wont_do) or the inbetween state of the [2021 Won't do list](https://github.com/crawl/crawl/wiki/Won't-Do-(2021)) for historical reference.