The release tournament scoring has been unchanged for a very long time. The
details of the scoring formula are long and [expected reading for the audience
of this revision](https://crawl.develz.org/tournament/0.24/). If you don't have the time the big problem is the points
system strongly favors very high playtime/day, as well as a particular
playstyle (streak nemelex choice combos and then win a bunch of high-value
parked characters before grinding out as many combos as you can).

The wide variety of scoring possibilities in the tournament aims to create a
"festival atmosphere" where players can get on the board in many ways, the
proposed new system tries to capture that atmosphere while avoiding the
pigeon holing at the high end.

# Draft New Scoring System

## Overview

The **overall score** of a player is determined by taking the [harmonic
mean](https://en.wikipedia.org/wiki/Harmonic_mean) of the player's rank in each
of several ranking categories. The **overall standings** are determined by the
overall score: smaller is better. Players are ranked in the following
categories, sponsored by some of the DCSS Gods. For scoring clarity, last place
in each category will be ranked ∞ with the definition 1/∞ = 0 used in the
harmonic mean calculation. A player ranked ∞ in every category gets the overall
score of ∞ and will tie for last place in the overall standings.

Collectively the categories measure winning, while playing diverse combos and
high quality games, while experiencing the breadth of crawl. They are
organized into sub-headings based on this (the sub-headings do not affect
score).

### Winning...

- **Winning**: The Shining One values perserverence and courage in the face of
  adversity. In this category, TSO will rank players 1 if they win two distinct
  character combos, 2 for winning their first combo, and ∞ otherwise.
- **Win rate**: Cheibriados believes in being slow and steady, and will
  recognize players who are careful enough to excel consistently. This category
  ranks players by their adjusted win percentage, calculated as the number of
  wins divided by the number of games played plus 1.

### ...With Diverse Combos...

- **Streak Length**: Jiyva is ranking players by their *streak length*. Jiyva
  favours the flexibility of a gelatinous body—the length of a streak is
  defined as the number of distinct species or backgrounds won consecutively
  (whichever is smaller).  Every game in a streak must be the first game you
  start after winning the previous game in the streak. This will always be the
  case if you play all your games on one server.
- **Nemelex' Choice**: Nemelex Xobeh wants to see players struggle against
  randomness and will rank players who perservere with one of several combos
  randomly chosen and announced throughout the tournament. The first 8 players
  to win a given Nemelex' choice combo earn a point in this category and
  Nemelex will rank players by their score in this category.
- **Combo High Scores**: Dithmenos is ranking players by the combo high scores
  they can acquire and defend from rivals. A combo high score gives 1 point in
  this category; a winning high score 2 points; and a species or background
  high score 5 points.

### ...and High Quality Games...

- **Best High Score**: Okawaru is all about winning, and will
  rank players based on their best high score.
- **Lowest Turncount Win**: The Wu Jian Council favours the unquestioned
  excellence and efficient combat of the Sifu. The Council will rank players
  based on their lowest turn count win.
- **Fastest Real Time Win**: Makhleb wants to see bloodshed as quickly as
  possible and will rank players accordingly, ranking players according to
  their fastest win.
- **Lowest XL Win**: Vehumet values ruthless efficiency, and will recognize
  the players who win at the lowest XL. Waiting around for an ancestor to
  return from memory is inefficient, so games where Hepliaklqana is worshipped
  do not count in this category. For the purposes of this category,
  players who have not won and players who have won only at XL 27 are both
  ranked ∞.
- **Tournament Win Order**: Makhleb will also rank those speed demons who are
  the fastest to win a game in the tournament. This category is ranked by the
  finish datetime of a player's first win in the tournament.
- **Tournament All Rune Win Order**: This category is ranked by the finish
  datetime of a player's first all rune win in the tournament.

### ...While Experiencing the Breadth of Crawl

- **Exploration**: Ashenzari wants players to explore the dungeon and seek out
  runes of Zot. In this category, players earn 3 points per distinct rune of
  Zot collected and 1 point each for distinct branch entry and end floor
  reached.
- **Piety**: Elyvilon thinks it's important to evaluate what all the gods have
  to offer. Elyvilon will award 1 point per god championed (\*\*\*\*\*\* piety)
  and an additional point for a win after chapioning that god. Two gods (Gozag
  and Xom) do not have the usual \*\*\*\*\*\* piety system; to get the points
  for these gods, you must never worship another god during the game.
- **Unique Harvesting**: Yredelemnul demands that players kill as many distinct
  uniques and player ghosts as possible, and will rank players based on the
  number of such kills.
- **Ziggurat Diving**: Xom is entertained by a player's descent into madness,
  and will rank players by the number of Ziggurat floors they reach in a single
  game. Exiting a Ziggurat from the lowest floor counts as "reaching a floor"
  for scoring in this category, and an unlimited number of Ziggurats in a
  single game count. For example: completing two Ziggurats counts as 56 floors.
- **Banner score**: The other DCSS gods are too busy with divine affairs to
  rank an entire category, but every DCSS god reward players for certain
  achievements with tiered bannners. See the section "Banners" for how to score
  points in this category. This category is ranked by a player's total banner
  score.

## Clans

The **overall clan score** of a clan is the harmonic mean of the clan's rank
in several categories, as well as the player ranks of its members in some
categories. The **overall clan standings** are determined by the overall clan
score: smaller is better. Clans are ranked in the following categories,
related to the individual categories.

Collectively the clan scores emphasize the same things as the individual
scoring, but are computed to encourage collaboration, coordination, and
specialization among clan members.

### Winning...

- **Clan Wins**: Clans are ranked by the number of distinct combo wins Wins in
  this category are capped at twelve, with at most `12 / (clan size)` (rounded
  up) wins per member counted.

### ...With Diverse Combos...

- **Clan Nemelex' Choices**: The clan is awarded points in this category in
  the same way as the indvidual Nemelex' Choice using all of the members'
  games: one point to each of the first eight *clans* to win a Nemelex combo.
  Note: multiple clan members may win a Nemelex combo to deny other individuals
  Nemelex points, but this will not affect clan Nemelex scoring.
- **Clan Combo High Scores**: The clan is awarded points in this category in
  the same way as the individual Combo High scores category using all of the
  members' games.  (A combo high score gives 1 point in this category; a
  winning high score 2 points; and a species or background high score 5
  points.)
- **Streak Length**: Clans are ranked in this category based on the streak of
  their best player, calculated according to the individual Streak Length
  category.

### ...and High Quality Games...

Clans are ranked in these categories based on their best player. The clan
ranking is separate from the individual ranking; if Clan A has the no. 1 and
no. 2 real-time players, and Clan B has the  no. 3, then Clan A's clan
real-time rank is 1 and Clan B's clan real-time rank is 2.

- **Best High Score**
- **Low Turncount Win**
- **Fastest Real Time Win**

### ...While Experiencing the Breadth of Crawl

- **Clan Exploration Score**: The clan is awarded points in the same way as the
  individual Exploration category using all of the members' games.
- **Clan Piety Score**: The clan is awarded points in the same way as the
  individual Piety category using all of the members' games.
- **Clan Unique Harvesting**: The clan is awarded points in the same way as the
  individual Unique Harvesting category using all of the members' games.
- **Ziggurat Diving**: Clans are ranked in this category based on the Ziggurat
  Dive of their best player.
- **Clan Banner Score**: The clan is awarded banners and banner points based on
  all of the members' games. Banner points are awarded in the same way as the
  individual banner points with one exception: the clan award for Cheibriados'
  banner is based on an indvidual member's streak.

## Banners

While not every god has time to undertake a full category ranking, no one
wanted to neglect the tournament altogether. Each god is offering a banner to
recognize achievement they value. Each banner has a tier, and awards 5, 10, or
20 points according to the tier achieved. Unless specified, all banner criteria
are scored over the course of the entire tournament.

Some banners are more challenging than others, but ultimately the relative
ranking is what matters and players looking to distinguish themselves in this
category will need to impress the entire pantheon.

### Explorer (Ashenzari)

- Tier 1: enter a rune branch
- Tier 2: collect 5 distinct runes 
- Tier 3: collect all 17 runes

### Heretic (Beogh)

- Tier 1: Abandon and mollify one god
- Tier 2: Abandon and mollify 3 gods in 3 different games
- Tier 3: Abandon and mollify 9 gods in 9 different games

### Slow & Steady (Cheibriados)

- Tier 1: Reach experience level 9 in two consecutive games. 
- Tier 2: Collect a rune in two consecutive games.
- Tier 3: Achieve a two-win streak. 

### Politician (Dithmenos)

- Tier 1: Steal a combo high score that was previously of at least 1,000
  points.
- Tier 2: Steal a combo high score for a previously won combo.
- Tier 3: Steal a species or background high score that was previously of at
  least 10,000,000 points.

### Pious (Elyvilon)

- Tier 1: Champion a god.
- Tier 2: Champion 5 gods.
- Tier 3: Champion 13 gods.

### Nature's Ally (Fedhas)

- Tier 1: Enter the Crypt.
- Tier 2: Get the golden rune.
- Tier 3: Enter Tomb for the first time after picking up the Orb of Zot, and
  then get the golden rune

### Avarice (Gozag)

- Tier 1: Find 1000 gold in a single game.
- Tier 2: Find the silver rune.
- Tier 3: Find the iron rune before entering Pandemonium or any branch of the
  dungeon containing any other rune. This means that
  only Temple, Lair, Orc, Elf, Depths, Abyss, Hell, and Dis can be entered.

### Inheritor (Hepliaklqana)

- Tier 1: Enter the Lair of Beasts while worshipping a god from a faded altar,
  having worshipped no other gods.
- Tier 2: Collect a rune while worshipping a god from a faded altar, having
  worshipped no other gods.
- Tier 3: Win a game while worshipping a god from a faded altar, having
  worshipped no other gods.

### Gelatinous Body (Jiyva)

- Tier 1: Reach experience level 9 with at least 5 distinct species and at
  least 5 distinct backgrounds.
- Tier 2: Get a rune with at least 5 distinct species and at least 5 distinct
  backgrounds.
- Tier 3: Win with at least 5 distinct species and at least 5 distinct
  backgrounds.


### Lord of Darkness (Kikubaaqudgha)

- Tier 1: Reach the last level of the Orcish Mines without having entered the
  Lair. 
- Tier 2: Reach the last level of the Depths without having entered the Lair. 
- Tier 3: Win a game without having entered the Lair, the Orcish Mines, or the
  Vaults.

### Spiteful (Lugonu)

- Tier 1: Become the champion of Ru (the first step towards betraying Ru).
- Tier 2: After becoming the champion of Ru, abandon Ru and become the champion
  of a different god.
- Tier 3: After becoming the champion of Ru and abandoning Ru, become the
  champion of Ru again.

### Speed Demon (Makhleb)

- Tier 1: Reach D:15 in 27 minutes.
- Tier 2: Find a rune in 81 minutes.
- Tier 3: Win the game in 3 hours.


### Nemelex' Choice

- Tier 1: Reach experience level 9 with a Nemelex' choice combo. 
- Tier 2: Get a rune with a Nemelex' choice combo. 
- Tier 3: Win a given Nemelex' choice combo. (Awarded even if you're not in the
  first 8.)

### Conqueror (Okawaru)

- Tier 1: Achieve a personal high score of 1,000,000.
- Tier 2: Achieve a personal high score of 9,000,000.
- Tier 3: Achieve a personal high score of 27,000,000.

### Prophet (Qazlal)

Gnolls are ineligible.

- Tier 1: Enter the Lair of Beasts with Invocations as your highest skill.
- Tier 2: Win the game with Invocations as your highest skill.
- Tier 3: Over the course of the tournament, win with three different
  different gods and Invocations as your highest skill.

### Ascetic (Ru)

- Tier 1: Reach the Ecumenical Temple without using any potions or scrolls.
- Tier 2: Reach the last level of the Lair of Beasts without using any potions or scrolls.
- Tier 3: Collect a rune without using any potions or scrolls.
  This rune cannot be the slimy or abyssal rune: Ru requires you to undergo
  this sacrifice for longer.

### Lorekeeper (Sif Muna)

Can't be done as an Ash worshipper or a Gnoll.

- Tier 1: Reach the last level of the Lair as a non-formicid without raising any skill to 13.
- Tier 2: Win without raising any skill to 20.
- Tier 3: Win without raising any skill to 13.

### Vow of Courage (TSO)

- Tier 1: In a single game, kill Sigmund before entering the Depths.
- Tier 2: In a single game, get four runes before entering the Depths.
- Tier 3: In a single game, get six runes before entering the Depths.

### Brute Force (Trog)

- Tier 1: Reach the last level of the Lair as a non-demigod without worshipping a god. 
- Tier 2: Find a rune as a non-demigod without worshipping a god. 
- Tier 3: Win a game as a non-demigod without worshipping a god.

### Graceful (Uskayaw)

- Tier 1: Enter the Temple in under 3000 turns. 
- Tier 2: Enter the third floor of the Elven Halls in under 9000 turns. 
- Tier 3: Enter the final floor of Gehenna in under 27000 turns.

### Ruthless Efficiency (Vehumet)

Waiting around for an ancestor to return from memory is inefficient, so games
where Hepliaklqana is worshipped do not count for this banner. 

- Tier 1: Reach the last level of the Lair as a non-formicid before reaching
  experience level 12, without worshipping Hepliaklqana.
- Tier 2: Find a rune before reaching experience level 14, without worshipping
  Hepliaklqana.
- Tier 3: Win the game before reaching experience level 19, without worshipping
  Hepliaklqana.

### Sifu (Wu Jian)

Turncount banners (different from Usk's) to be determined.

### Descent into Madness (Xom)

- Tier 1: Enter a Ziggurat.
- Tier 2: Reach the 10th floor of a Ziggurat.
- Tier 3: Exit a Ziggurat from its lowest floor.

### Harvest (Yredelemnul)

- Tier 1: Kill 27 distinct uniques over the course of the tournament. 
- Tier 2: Kill 54 distinct uniques over the course of the tournament. 
- Tier 3: Kill 73 distinct uniques over the course of the tournament.

### Angel of Justice (Zin)

- Tier 1: Enter either Pandemonium or any branch of Hell.
- Tier 2: Kill at least one unique pan lord and at least one unique hell lord
  over the course of the tournament.
- Tier 3: Kill all four unique pan lords, all four unique hell lords, and the
  Serpent of Hell (at least once) over the course of the tournament.

# Earlier Brainstorm Notes

*These notes are a part of the thought process that went into writing the above
draft, nothing in this section is a part of the new rules. It's kept for
context and as a source of further ideas.*

The choice of categories should reflect the diversity of ways of being good at
crawl or having fun with crawl. Some possibilities are below:

- Time of 1st win
- Time of 1st 15 rune win
- Streak length
- Number of Nemelex Choice wins
- High Score
- Low turncount
- Realtime (3 and 15 rune)
- Number of wins
- Banner score (award points for all banners awarded)
- Number of combos won
- (Weighted) runes collected
- number of combo high scores (possibly weighted by win status)
- per-spieces and per-background high scores
- Low XL stuff (rune or win)
- Zig floors completed (include megazigs!)

There are a lot of ties and overlap on this list, and an enormous number of
possible categories. The first observation is that there is a rough division
into "one good run" categories vs "as many as possible". The banner score and
combo high score don't require winning, and give newer and weaker players a
category to aim for.

One good run categories: Realtime, turncount, and high score wins, Zig floors
completed, low XL stuff.

As many as possible categories: Streak length\* (here because it takes more than
one game), Nemelex Choice, Combos won or Combo highscores, Number of wins,
Runes collected.

Ideally near the top end the categories will have minimal ties (there will of
course be a big tie at the bottom of any category) so that the overall ranking
differentiates nicely. Banners can be used to soak up achievements with a high
tie possibility. Minimizing (it's too much to eliminate) cross-category loading
is also important. Finally it's probably a good idea to not have too many
categories, to make "overall competition" possible.

Banners provide a way of rewarding a variety of achievements and progress that
are not directly comparable and hard to score in a way that does not result in
ties. The following are adapted from the old tournament banners and also
incorporate some of the ways of earning points that are lost in the category
system.

Some of the banners overlap with the categories above. In those cases the
category is "sponsored/evaluated by" the god in question, and the banner is
cosmetic. 
