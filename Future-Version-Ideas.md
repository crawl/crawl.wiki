Features which might be considered for future versions but are not realistic targets for the next release. Features from here can be moved to development plans if interest is shown by devs or after further discussion/planning.

## Monsters ##
  - **Immobile monster redesign**: Deal with out-of-LOS attacks / completely safe attrition / completely ignoring almost all uses

## Spells ##
  - **Spellpower for charms**: Make spellpower influence the effectiveness of charm spells, not only the duration. For some spells (dmsl for example), make charms only affect duration and the secondary school affect effectiveness, like ozocubu's armour.
  - **Make hexes more usable** by temporarily reducing MR (monster only or also on the player?).
    - Monster-to-player hexes struggle with certain effects being so undesirable (paralysis, banishment) that more regular hexes get overshadowed with piled-on MR. Possibly try to make hexes more indirect in lethality, and possibly have some side effects for changing 
    - Perma-buffs? Alternatively, add more innate downsides to all buffs.
  - **New Poison school spells?**: Very old tavern thread https://crawl.develz.org/tavern/viewtopic.php?f=8&t=8006&p=109900

## Branches ##
  - **Labyrinths**: need to be less tedious (no map rot, linearize, permit auto explore)
  - Smoothen excessively sharp difficulty jumps between branches and their ends (Shoals, Elf, other branches?)
  - **Differentiate D and Vaults monster sets** more (remove orc bands?)
  - **Ziggurat variety**: 
    - Occasionally, scaled with depth, spread out monsters and loot around the border and start in the center to nerf mass-conjurations abuse
    - increase floor variety, increase other strategy viabilities
    - glass cage battle stage (ask dpeg)
  - **Portal vault ideas**:
    - Dragons Den portal vault? (nicolae)
    - early imp/demon portal vault
    - early ally portal vault (enter to find, or free after small battle, an ally which is noticeably stronger than you; have to support the ally to conquer rest of portal vault)
  - **Finite Pan** (why?): re-manage tedium of demonic rune search, dull infinite scumming issues, etc
  - Discuss: move demonic rune (Pan) to elven rune

## Vaults ##
  - **New vaults guide**: establish standards and use many more tips to avoid constant mistakes in "first vaults" submittals
  - **Cloud generator visibility**: Make (almost all?) cloud generators have some visual indicator for origin point (features, walls, other no-damage clouds)
  - Review and reduce collected (over)use in vaults of: **traps, fog machines, runed doors, liquids, grates, glass, feature re-tiles/re-colours, <del>vault monsters.</del>**
    - **Define acceptable and non-acceptable uses**? Reduction of one-shot minimal-benefit spoiler bloat as a general goal for editing old vaults and accepting new vaults alike?
  - **Dummy adjustments**: remove/mark branch entry dummies as extra, centralize differing branch dummies, adjust to higher volume of vaults and improving given branches (Zot minivaults? Elf?).
  - **Remove pan tags** and make DEPTH: actually work instead, for inter-branch coding consistency.
  - **Adjust vault placement code and level transparency** to reduce <del>loading time and</del> levels/given vaults veto'd due to placement code rather than vault design.
  - **Full all-vaults review** (Lair done for 0.21)
 
## Permanent and temporary allies ##
  - Smarter handling of missiles.
  - (Beogh) bless allies with random resistances.
  - (Beogh) Named follower menu, Recall named followers?

## Melee balance ##
  - **Nerf all weapon speed** to shut down weapon skill magic numbers. They all reach min delay at skill 27.
    - Note that thorough discussion ([thread](https://crawl.develz.org/tavern/viewtopic.php?f=8&t=5148)) showed that a lot of careful weapon stat re-balancing would be needed with this to not make two-hand weapons grossly overpower one-handed weapons.
  - **Increase the effect of stats**

### Balance tools ###
One of the first two is needed before any serious weapon and fighting rebalance. The rest would be convenient.
  - Allow player in the arena. Give it a save file and the player is controlled with autofight.
  - Document the in-game fight simulator. Maybe it's enough for the task but it's hard to use since it's completely undocumented.
  - Allow loading dump file into arena

## Sound ##
  - **Sound/music planning**: https://crawl.develz.org/tavern/viewtopic.php?f=19&t=7629&p=112077

## Interface ##
  - **Show relevant resists/vulnerabilities** of monsters when targetted (already done for silver missiles with chaotic monsters and Ely's healing with mindless ones).
  - **Furthered translations**
  - **More webtiles improvements** A lot has been done on the ui in 0.22 with the ui-overhaul

## Tiles ##
  - **Improve the monster panel** by making it similar to the console monster list (done for webtiles, not for local) Is this easy now post ui-overhaul?
  - **Dynamically configurable panels**
  - **Better map mode** (full screen with minimap in the corner, buttons for / constant display of stairs and portals, zoomable).

## Other ##
  - Try to teach tactics in tutorials?

## Gods ##
List compiled by dpeg.

  - Minor changes
    - **Okawaru gifts**: more rarely, better quality (no duds), temporary and duration can be increased (up to permanency) if used properly in battle
    - Lugonu piety revamp: give much bonus piety for desecrating altars to other gods (this can replace some of killing and/or corpse piety); wraths to add up
    - Dithmenos: discuss (1) xp gain for spotting monsters and (2) bonus piety for kills with unaware target (stabbing but also conjurations)

## Challenge Mode ##

GDD thread: https://crawl.develz.org/tavern/viewtopic.php?f=8&t=17835

Goal:

  - Pregenerate all game levels and distribute a modified turn-0 save with this information ("an ordinary save without the chr or you chunks" -- |amethyst) ("generate the levels in wizmode, forget all map_knowledge (might need to add a command for that), and then -edit-save in the non-wizmode character" -- |amethyst)
  - Generate dungeons with `crawl -generatedungeon -seed x` and load with `crawl -loaddungeon file.sav -seed x`
  - Potential problems: gozag shops, gozag goldgenerated, acquire any level items, portal timers, armour troves for felids (&c), 