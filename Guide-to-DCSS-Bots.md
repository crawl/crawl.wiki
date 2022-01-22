[DCSS](http://crawl.develz.org/) has several online bots available to look up information about game topics and online game statistics. The main bots are Sequell (LearnDB and online game tracking), Gretell (monster information), and Cheibriados (git commit lookup) and are accessible via Libera IRC. Additionally, there are relay bots available from WebTiles chat (beem), Discord (Cerebot), and Twitch chat (LomLobot).

## Resources to use before querying a bot

### Game information

Crawl has extensive in-game information that improves in quality and detail with each release. Use `?/` to look up information about monsters, items, spells, gods, statuses, etc from the game screen. In most cases

### Online game statistics and tracking

Online games are tracked from [CAO Scoring](http://crawl.akrasiac.org/scoring/index.html). To see CAO's statistics for your online games, visit the URL below after replacing `<name>` with your account name in all lower-case:

`http://crawl.akrasiac.org/scoring/players/<name>.html`

## Accessing the bots

* **IRC** You can query the bots from [Libera IRC] in the channel `#crawl` or by sending a PM to the bot itself. PMs to Sequell will have output unabridged. Changes to LearnDB can be made from `#crawl` or `#crawl-sequell`.

* **WebTiles chat** You can have beem join your WebTiles chat whenever you start a session. To get beem

* **Discord** You can query Cerebot in the [Roguelikes Discord](https://discord.gg/GBQaq4vsQS) and the [CUE server Discord](https://discord.gg/rfTtXW3). Please limit queries in the DCSS channels  and via Discord direct message

* **Twitch chat** You can have [LomLobot](https://twitch.tv/lomlobot) join your channel's chat if you stream games of DCSS. 

## Querying the bots

lookup up  
WebTiles game chat and sends queries to the IRC knowledge bots. If you see beem
spectating to a game's chat, you can type commands for any of the knowledge
bots Sequell, Gretell, or Cheibriados to have beem return the results.

This bot is available on the official servers CAO, CBRO, CPO, CUE, CWZ, and
LLD. If you need to find beem on your server, look for the user with the most
spectators, since the bot will automatically watch that game.

When you see beem in chat, type the following command to have beem
automatically watch your games on the current server:

    !subscribe

To prevent beem from watching your games, type:

    !unsubscribe

### Knowledge bot command examples

A quick guide to the types of knowledge bot commands that beem recognizes. This
is not an exhaustive list, just a series of quick examples with pointers to
where you can read for more information.

##### LearnDB lookup

  Look up topics in a user-contributed database of knowledge:

    ??sigmund
    ??singing_sword[2]

  Search within a topic or across topics:

    ??apropos_randart[minotaur]
    ?/moon

  See `??learndb` for other ways to read the topics. You can't edit/add LearnDB
  entries from beem; visit the
  [##crawl](http://webchat.freenode.net/?channels=##crawl) channel on Freenode
  to do that.

##### Monster lookup

  Look up monster statistics with the prefix `@??` for trunk or `@?` for the current stable version:

    @??the royal jelly

    @??orb_guardian perm_ench:berserk

  Gretell also has monster information from previous versions going back to 0.19:

    %0.19?cigotuvi's monster

##### List games and milestones

  Use `!lg` to see details from completed games, and `!lm` to see milestones
  from completed or in-progress games:

    !lg
    !lg . splat
    !lm . rune

  The variable `$p` is set to the player's name, and `$chat` is set to a string
  you can use to query for everyone in chat:

    !lg $p
    !lg $chat recent !boring s=name / won o=%

  See `??listgame_examples` for more examples and `??lg` and `??lm` for further
  details.

##### FooTV

  Watch ascii recordings of games played on servers that support them (all but
  cpo):

    !lm . orb -tv

  Load ttyrecs from a LearnDB entry:

    !learntv hilarious_deaths[27]

  See `??footv` and `??ttyrec` for further details.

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


##### Git commit lookup

  Look up commits in the official crawl github repository by commit or branch:

        %git 0a147b9
        %git stone_soup-0.17

  Search for the most recent commit matching a string:

        %git HEAD^{/Moon Base}

  Search for the n-th most recent commit matching a string:

        !gitgrep 2 moon troll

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