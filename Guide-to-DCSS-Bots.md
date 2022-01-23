[DCSS](http://crawl.develz.org/) has several online bots available to look up information about game topics and statistics for games played online. The main bots are:

* **Sequell** Provides access to LearnDB, a user-contributed database of game knowledge as well as online game tracking and statistics
* **Gretell** Monster information lookup for current and previous versions.
* **Cheibriados** Git commit lookup.

These bots are accessible via [Libera IRC](https://libera.chat/). Additionally, there are bots that relay commands to the IRC bots available from WebTiles chat, Discord, and for Twitch chat.

## Resources to use before querying a bot

Crawl has extensive in-game information that improves in quality and detail with each release. In most cases, you can find sufficient details in-game: 

* Use `x` then `v` to see details about on-screen monsters, items, and terrain.
* Use `i` to pull up inventory and  inventory items.
* Use `I` to see details about memorized spells. Use `M` and then `!` to see details about spells in your library.
* Use `a` then `*` then `!` to see details about your abilities.
* Use `A` to see details about your mutations.
* Use `^` to look up information about your current god.
* Use `?/` to look up information about any monsters, item, spells, god, statuses, and more.

### Online game statistics and tracking

Online games are tracked for all official servers from [CAO Scoring](http://crawl.akrasiac.org/scoring/index.html). To see statistics for your online games, visit the URL below after replacing `<name>` with your account name in all lower-case:

`http://crawl.akrasiac.org/scoring/players/<name>.html`

## Accessing the bots

* **IRC** You can query the bots from [Libera IRC](https://libera.chat/) in the channel `#crawl` or by sending a PM to the bot itself. PMs to Sequell will have output unabridged. Changes to LearnDB can be made from `#crawl` or `#crawl-sequell`.

* **WebTiles chat** If you play on official servers CAO, CBR2, CUE, CPO, CXC, or LLD, you can subscribe to **beem** to have it join your WebTiles chat whenever you start a session. To get beem, find an online user from the WebTiles lobby that already has the bot in their chat and type `!subscribe`. You can sort users by number of spectators in the WebTiles lobby, and beem will also join the chat of whichever user has the most spectators.

* **Discord** You can query Cerebot in the [Roguelikes Discord](https://discord.gg/GBQaq4vsQS) and the [CUE server Discord](https://discord.gg/rfTtXW3). Please limit bot queries in the DCSS channels to things you'd like to discuss with the channel. For arbitrary queries, use the dedicated bot channels (`#bot-commands` on Roguelikes Discord) or direct message Cerebot. Direct messages to Cerebot have the benefit of unabridged output.

* **Twitch chat** If you stream games of DCSS on Twitch, you can have [LomLobot](https://twitch.tv/lomlobot) join your channel's chat. Check the [About](https://www.twitch.tv/lomlobot/about) information on LomLobot's channel for more details.

## Querying the bots

### LearnDB

The LearnDB is a user-contributed knowledge database of topics, each of which can have multiple entries. Use the `??` prefix to look up a topic, adding an index in the form of `[n]` at the end to look up a specific entry:

    ??sigmund
    ??singing_sword[2]

Search for text within a topic by adding 

    ??apropos_randart[minotaur]

Use the `?/` to search the entire LearnDB:

    ?/moon

See `??learndb` for other ways to read the topics. You can only edit the LearnDB from the `#crawl` and `#crawl-sequell` channels on Libera IRC.

### Online game tracking and statistics

Use the `!lg` command to see details from completed games. For instance, your last game, and the last game where you died at XL 17 or higher:

    !lg
    !lg . splat

Use the `!lm` to see milestones from completed or in-progress games. For instance, the last time you found a rune:
    
    !lm . rune

For beem, Cerebot, and LomLobot, the variable `$chat` is set to a value containing the names of people in chat. For example, the win rates of chat players for non-quit games from the last two stable versions, sorted by win rate:

    !lg $chat recent !boring s=name / won o=%

For Cerebot and LomLobot, `$chat` will have every non-bot chat user who's sent a message in the last hour. For beem, it's every non-bot chat user.

See `??listgame_examples` for more examples and `??lg` and `??lm` for further details.

##### Morgues and in-progress game dumps

  Add `-log` to any `!lg` query, or use `!log`:

    !lg . splat -log
    !log . splat

  Look up dumps for in-progress games:

    &dump
    &dump . cbro trunk

##### Other Sequell commands

  Details on all games played and won for a player or nick. These accept any
  arguments for `!lg`:

    !won
    !gamesby elliptic

  Starting stats of a particular combo and aptitudes of a particular race or
  aptitudes of all races for a particular skill:

    !stats HEFi
    !apt HE
    !apt Summonings

  Look up progress towards various win achievements:

    !greatplayer gammafunk
    !greaterplayer gammafunk
    !greatrace Dr Dynast
    !greatrole Tm Dynast

  See `??sequell[2]` for the user-defined commands available and use `!help` to
  see documentation for commands with help documentation available.


#### FooTV

You can watch ASCII recordings of games played on servers that support them (all but cpo). Add `-tv` to any `!lg` or `!lm` query to watch playback on FooTV. For example, to watch the last time you picked up the Orb of Zot and to watch the last time you died in Zot:

    !lm . orb -tv
    !lg . zot -tv

Click the link shown in the output to watch playback in your browser. Use `-ttyrec` to a query to get the set of relevant ttyrec file URLs if you'd like to use a ttyrec player to watch them on your computer. See `??footv` and `??ttyrec` for further details.

##### Git commit lookup

Use `%git` to look up commits in the official crawl github repository by commit or branch or by search. For example

    %git 0a147b9
    %git stone_soup-0.17

Search for the most recent commit matching a string:

        %git HEAD^{/orb}

Use the `!gitgrep` to simplify searching for prior matches. For example, the Search for the n-th most recent commit matching a string:

        !gitgrep 2 moon troll

##### Monster lookup

  Look up monster statistics with the prefix `@??` for trunk or `@?` for the current stable version:

    @??the royal jelly

    @??orb_guardian perm_ench:berserk

  Gretell also has monster information from previous versions going back to 0.19:

    %0.19?cigotuvi's monster


### beem control commands

Use these commands from Webtiles chat to control beem. These commands can be
run from the WebTiles chat of any game where beem is listening, including your
own games.

- `!subscribe`

  Have beem watch your games automatically whenever it sees them. You only need
  to run this command once, since beem will remember your subscription. You can
  also run this command to resubscribe after having used the `!unsubscribe`
  command, and there's no limit to resubscriptions.

- `!unsubscribe`

  Prevent beem from watching your games. beem will leave your game's chat after
  you run this command. You can run `!subscribe` from any other game's
  chat where beem is listening to resubscribe.

- `!player-only [on|off]`

  If spectators are spamming too many DCSS bot commands in your game's chat,
  type `!player-only on` to have it only respond to you for these queries.
  You can toggle this setting on and off as much as you want. Note that beem
  will still respond to anyone for the beem control commands.