The following topics are areas where crawl's UI can be unambiguously improved. Pull requests implementing ideas on this page are particularly welcome. If you are working on one of these for an upcoming release, move it to that release plan.

# Item interaction

## Item shortcuts in interaction screens

In the read dialog `?` selects the first scroll, ditto for `!` in quaff. These should be disabled. In the inventory screen, `?!/"=()]%}` all select the first item in the relevant category. This should instead scroll to the relevant category. In the discoveries `\` menu, which also includes autopickup toggles, item category keys currently select that category. This should be toggleable to only scroll to that category, and even without the toggle should scroll to the relevant category.

## Expand floor interaction

Reading, quaffing, and eating can now be done from the floor. MarvinPA did this a few versions ago. It would be nice to add this to wear, wield, and put-on (`w/W/P`); doing so should include a prompt or notice to the player that the removed item will be dropped if the inventory is full.

## Items under plants

Mantis bug [764](https://crawl.develz.org/mantis/view.php?id=764). Items under allied plants are invisible in console.

## `^` refers to last item picked up

For all commands that require an item from the inventory (read, quaff, put on, wear etc.), ^ should be the shortcut to mean "the item (of that sort) I've last picked up". For this to be useful, after pressing q (for example) we should print:

Quaff which potion? (Press ^ for [last potion].) if automenu is not used.
List the ^ at the very top of the screen if the menu is displayed.
The advantage of this system is that players have to press fewer letter keys, leading to less screen-keyboard focus switches.

## Force pickup with `;;`

The `;` command picks up autopickupable stuff at your location, provided there are no monsters nearby. If there are, only the contents are shown. Instead, if monsters are visible it should display the line and a second press of `;` should force the pick-up, regardless of the monsters. There should be a message to that effect. (`Things that are here: (Press ; to force pick-up.)`)

## Shortcuts for `R` and don't display a menu

When `R`emoving jewellery the screen should only show equipped jewellery and accept both item letters and `"<>` shortcuts for amulet, left, and right hand (or tentacle numbers for Octopode). This can probably be put in the message channel and not use a menu, like the prompt when replacing a jewellery item; in this case the prompt should only use the shortcuts.

## Wield weapon information screen

The display for `w` should look more like the spell information screen `I`. A mock-up would look something like this (you can tell its age and how long this has been desired):

```
Wield which weapon?

Weapon                 Accuracy     Damage     Speed         Brand          Other
-) Unarmed             Good         ##..       ########      Confuse    
a) +0,+4 dagger        Excellent    ###..      ######..      N/A
b) -1,-2 dagger "Gyu"  Excellent    ##...      ######..      Protection     Blink, SInv, rElec
c) +8,+8 scimitar      Fair         ######...  ###...        Flame
```

Accuracy, Damage, and Speed would be skill and stat adjusted. Speed can be displayed as a number, since we reveal those numbers. Damage is a random variable, bars are probably not the best, and something to indicate that this does not include brand damage is needed. Including ammo information for launchers would also be nice; throwing would need to be incorporated somehow, it's not immediately clear the best way to go about it. The solution would be applicable to slings for stones/bullets also.

The base damage and accuracy numbers are provided, and a spoiled player can look up the (complicated) formulas. Players regularly ask questions about "which weapon is better" and more regularly get misled by weapon plus, artifact status, &c. Some of this can be learned with experience, but the process is slowed by the game being obtuse here.

# Map, overview, and travel

## More verbose travel stop messages

Instead of “Sorry, I don't know how to get there.” print a reason, something like “Sorry, I don't know how to get there: reason why”. For example:

- travel exclusion on Lair:5.
- warning annotation on D:4: [here the actual annotation]
- can't find stairs up on D:5.
- can't reach stairs up on Orc:2.

## More verbose/accurate auto explore stop messages.

Instead of "Partially explored, couldn't reach some places" explain what can't be reached. There is some of this for runed doors and unvisited transporters, but not if auto explore failed to find all three stairs. Related mantis bugs [2748](https://crawl.develz.org/mantis/view.php?id=2748) [11831](https://crawl.develz.org/mantis/view.php?id=11813) [11764](https://crawl.develz.org/mantis/view.php?id=11764)

## Allow continuing autotravel with G in portal vaults

Currently all use of the inter-level travel command `G` is blocked in portal vaults to protect the player from accidentally leaving the level. There are still safe and useful uses though: continuing interrupted travel commands on the same level (issued via `X`, should be `G+return` as usual), and going to the nearest exit (could be `G+<` or `G+e`).

## Dungeon overview (`^O`)

### Differentiate between found and reachable altars

It can happen that you have all altars to some god are unreachable (because of fog, glass, water, lava). It would be good to display this on the Ctrl-O display, ideally with colours: unknown altar = darkgrey, reachable altar = white, all altars unreachable = lightgrey.

### Help screen

Currently there are no commands; but there is religion information in `^O` and it is communicated via colour code. This should be explained in a `?` help for `^O`. Later parts of this section talk about adding commands to `^O` which would of course require a help line.

### Allow travel

For altars and shops, this is highly desirable. Currently, after exploring the Temple, players will press Ctrl-O to check which gods are there, but then have to use Ctrl-F to move to the desired altar. Pressing `_` should ask for a letter (the initial of a god, with TSO being replaced by 1) and start travel to the nearest reachable altar. Pressing `$` should list the shops by floor and allow selection to start travel.

It might be useful to do the same for branches, but that's less necessary, because G is more convenient to use.

### Change level annotations from Dungeon Overview (Ctrl-O)

The level annotation (`!`) feature is great, but suffers from the fact that the annotation can be changed only on the level or through the `XG` interface, the latter does not show the current annotation. This leads to annotations becoming out of date.

Pressing `!` in the Ctrl-O screen should bring up a small dialogue (only five lines will be used, and all current annotations are still on-screen). That dialogue looks exactly like the Ctrl-G prompt, with the exception that Enter and . are shortcuts for the current level and that you are allowed to enter any level. (So you could annotate Elf:3 with `Don't die here again!` if you'd like to.) Once you've chosen a level, the game lists the current annotation (if any) and proceeds as with `!`.

# Messages

## Consistent use of interpunctuation and damage.

Melee and ranged attacks use `!` to indicate damage done. Spells do not. Melee damage includes an explicit `but do no damage` clause. Some spells have a separate message of `@monster@ appears unharmed`. This should be harmonized and made consistent. [PR 952](../pull/952)

## Enable searching in the manual and the message log

All scrollable screens accessed through `?` should be searchable through `^F` in game (yes they're text files but these aren't readily available to an online player). This should also be extended to the message log `^P`.

# Targeter

## Display relevant information when targeting

Progress has been made on this front, with hex chance displaying, needle chance, and pacification chance (or immunity) shown in the targeter. This should be generalized to display other resists and immunities as relevant.

## Allow `^x` from the targeter

The `^x` display allows setting a target, but once in a spell-targeting interface it's information is not available. From the targeter `^x` should display only monsters, and only those in range. There might be some difficulty for explosion-type spells (fireball, iceblast, e.g.) when it comes to setting the range but that's ok.

## Include the short monster status line in `^x`

This information is available on selection of the monster using `^x` or `xv`, but it should be available rapidly via `^x`.