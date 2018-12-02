## The Problems With Current Labs

Labs disable autoexplore and force the player to manually solve a maze, something not related to the kind of gameplay crawl tries to provide. There are spoilery aspects to navigating the maze efficiently and to using teleport in the portal. Once these aspects are known to an experienced player, they solve the maze with very little thought and often with great annoyance at having to play this mini-game unrelated to either tactical combat or strategy. The most interesting aspect of current labs is the the fight with a single powerful monster, the minotaur. 

## New "Arena" Portal

There is a branch called [labrework](https://github.com/crawl/crawl/commits/labrework) that implements a new portal more styled as an "arena". From the description in the first commit of the branch:

> This commit is the first in a series to redesign the portal to be a
> gauntlet of arena fights where the player chooses their path. The new
> portal emphasizes this decision, giving the player information about the
> risk they'll face and rewards they'll get. The portal is similar to
> Ziggurats in terms of having progressive rooms with thematic monster
> sets, but adds a distinct choice aspect.

> Each of the possible paths takes the player through a series of
> randomized arena subvaults that have one of two difficulty tiers. Each
> arena subvault will having a small group of thematic monsters and a
> small amount of loot. All possible paths that could be taken will lead
> to the same exit subvault that has boss fight with the minotaur and a
> loot pile on the exit stairs.

> The number of arena subvaults in each path will be small, usually two
> but it could be three or four on some maps. The vaults will will be
> accessed via transporters that prevent backtracking by simply walking
> out of the vault, and the arenas will not have diggable walls.
> Allowing or disallowing teleport is one aspect under consideration for
> this portal, but currently teleports are allowed.

> Before choosing a path, the player will be able examine all arenas in
> each path to see available monsters and loot. At least one early exit
> will be provided at the beginning of the portal before any path is
> taken.

This is a complete implementation with three working main maps:

A map with two branching paths:

![gammafunk_lab_arena_branching](https://i.imgur.com/j6cUXp1.png)

A map with two longer paths:

![gammafunk_lab_arena_hard_choices](https://i.imgur.com/JsJ1Igo.png)

A map offering a choice between a longer, easier path and a shorter, harder one:

![gammafunk_lab_arena_shortcut](https://i.imgur.com/d3DvuHI.png)

You can see an album with screenshots of these maps with sample monsters and loot [here](https://imgur.com/a/EkiMjqA). See [here (lab.lua)](https://github.com/crawl/crawl/blob/labrework/crawl-ref/source/dat/dlua/lab.lua#L177) in for the list of possible monster sets for each difficulty tier. See the sections described at the top of [lab.des](https://github.com/crawl/crawl/blob/labrework/crawl-ref/source/dat/des/portals/lab.des), for comment descriptions and vaults for the arenas, the exit vaults, and the main maps.

## Major Remaining Issues

There will be more play-testing, balancing, and additions of new arenas and monster sets, as well as possibly new maps before this is merged. However there are a few major issues that need a decision, ideally before merging by definitely before release.

### Portal Name and Theme

The new portal is not a labyrinth or maze in the conventional sense. It does feature a choice of paths, a fight with the minotaur at the end of every map, and uses the current lab stone and metal wall tiles. However the new layouts are straightforward "paths" that don't meet most people's idea of a labyrinth. Additionally a few of us have talked about trying alternate "boss" fights to the minotaur or even replacing it entirely, since it's a conventional melee monster that only gets distinction from the equipment it has or picks up. We could have a randomized "boss" fight that's a bit more similar to the arena vault fights which proceeded it. Any of these changes would dilutes the "Labyrinth" theme even more. So would consider either:

1. Keeping the current name since it's not too much a source of confusion. The layouts are certainly somewhat suggestive of a maze due to the path choosing aspect. Might be wise to retain the minotaur 100% of the time if we do this.

2. Using a portal name like "Arena" or "Gauntlet" that better describes what the portal now is. "Arena" seems a more apt description to me since the layout features a series of arenas. However "Gauntlet" better describes how the player has to proceed through a difficult path, and most people will think "Arena" to imply one large arena. Either of these new names work with alternate boss battles aside from the minotaur.

## Teleport

Using teleport is very good on the current portal since it will tend to give access to other arenas that the player didn't choose. On the current map, a random teleport also has very good odds of landing you in an area that grants this access. There is risk entailed in doing this, since you might end up in a dangerous arena, but you could just teleport out again.

Teleport scrolls are limited and the player may not have many when they encounter this portal, but use of teleport does feel like cheating the map. Sources of infinite teleports like the ring of teleportation and the teleportitis mutation are even worse, particularly the ring as it's a common item. To address this we could do any of the following

* _Disable use of teleport in the portal._ Prevent teleport by any means, allowing other translocations to work normally. We could communicate this the same way Sprint maps do, but marking teleport as useless and printing a message and aborting if the player attempts to read the scroll. This is the approach I favor since it's pretty straightforward. The downside is that it introduces a major exception for one specific portal.
* _Allow use of teleport scrolls but disable teleportitis and the ring of teleportation._ This is what we do for the Abyss. This would have normal teleport work normally, and make an exception for the kinds that are more abusive. It would continue to allow "gaming" the portal with teleport, and players would frequently try to burn a few teleport scrolls to access other arenas.
* _Try to have teleport behave in a way that prevents abuse._ This is complicated and spoilery, but the current Labyrinth portal does have special teleport rules as well, so I'll include it. We could have teleport refuse to take you back to "earlier" areas you've had access to using a mix of vault flags and markers that set state variables. It would only allow you to teleport back into your current area or forward along your. . 
* _Do nothing and just allow arbitrary teleport._ Overall, teleports would be hugely useful in the portal but not without risk, so we could just allow them all to work normally. Teleport scrolls are limited, which limits the amount of extra arenas you can visit. Most games don't generate the ring of teleportation before the lab portal is found, and this portal would give a use case for the ring. This does mean, of course, you'd want to carry the ring around in case a Lab generated. Monsters that teleport you and use of (probably non-permanent) teleport traps in certain paths would become factors that could be use in arenas and map layouts.

I favor just disabling teleport since it best keeps the intent of the portal and is straightforward in terms of implementation and player communication.

## Other Considerations

These aren't as critical to get consensus on right now but are other significant issues to consider.

### Map Layouts

I think the new portal works better when the paths are fully revealed to the player before the choice is made, both because it makes the path choice more meaningful and because it allows more overall map variation. They drawbacks to this are the space required and there being less of a feel of "surprise". It's certainly possible to have map variants that don't reveal all arenas ahead of time. At each point in the path they would present one or two fully revealed arena vault choices along with an exit. This would have a similar feel to the Ziggurat portal. My current approach is to allow both kinds of maps.

### Arena Subvault Size

The current arena subvaults have a 9x9 square inner area that gives a nice amount of room for variation. However this size requires granting visual access for each arena from two or three sides to see all the way into the vault. The vaults could be reduced to 7x7 and be structured so that they can be fully revealed to the player using only one side. This would more limit what you can do inside the arenas and require a bit of restructuring and use of transparent stone inside the existing arenas. The benefit would be that we could more compactly chain vaults together. This could help enable a more "mazey" feel to the layout, if we're sticking with the labyrinth theme.

### Idea: "Spectator" Flavor Monsters

An idea from regret-index's own "Gauntlet" portal design. Have monsters contained in transparent walled as "spectator boxes" observing the arena combat. These monsters could be neutral alignment or just normal hostiles, but unless they are something like durable summons they should be something like player species monsters that are easy to differentiate when looking at e.g. objstat monster output. There could be special monster speech messages for this portal, and there could be messages triggered e.g. when the player enters the portal or even when the player kills all monsters in an arena (using monster death markers). If teleport remains enabled for the new portal, the spectator areas would be `no_tele_into`.

Beyond implementing the monster speech, one challenge with this idea is where to place the spectator monsters so that it properly feels like they're observing the arenas. It could be difficult to find space for this with current layouts.