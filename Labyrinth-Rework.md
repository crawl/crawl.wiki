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

You can see an album with screenshots of these maps with sample monsters and loot [here](https://imgur.com/a/EkiMjqA).

## Some Major Remaining Issues

There will be more play-testing, balancing, and the addition of new arenas, monster sets, and possibly new maps before this is merged, there are some major issues that need a decision. Some of these wouldn't prevent a merge.

### Portal Name and Theme

I've been calling this portal "Lab Arena", to differentiate it from the current Lab portal. However the portal is not really a maze in the conventional sense. It does feature a fight with the minotaur at the end of every map and uses the current lab stone and metal wall tiles, however its layout is pretty straightforward. I've talked about trying alternate "boss" fights to the minotaur, which dilutes the "Labyrinth" theme even more. Could consider either:

1. Keeping the current name since it's not too much a source of confusion. The layouts are certainly somewhat suggestive of a maze due to the path choosing aspect. Might be wise to retain the minotaur 100% of the time if we do this.
2. Using a portal name like "Arena" or "Gauntlet" that better describes what the portal now is. "Arena" seems a more apt description to me since the layout features a series of arenas. However "Gauntlet" better describes how the player has to proceed through a difficult path, and most people will think "Arena" to imply one large arena. Either name could work for the "spectator" flavor idea below, and either allow alternate boss battles aside from the minotaur.


#### Idea: "Spectator" Flavor Monsters

An idea from regret-index's own "Gauntlet" portal design. Have monsters contained in transparent walled as "spectator boxes" observing the arena combat. These monsters could be neutral alignment or just normal hostiles, but unless they are something like durable summons they should be something like player species monsters that are easy to differentiate when looking at e.g. objstat monster output. There could be special monster speech messages for this portal, and there could be messages triggered e.g. when the player enters the portal or even when the player kills all monsters in an arena (using monster death markers).

