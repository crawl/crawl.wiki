The release tournament scoring has been unchanged for a very long time. The
details of the scoring formula are long and expected reading for the audience
of this revision. If you don't have the time the big problem is the points
system strongly favors very high playtime/day, as well as a particular
playstyle (streak nemelex choice combos and then win a bunch of high-value
parked characters before grinding out as many combos as you can).

The wide variety of scoring possibilities in the tournament aims to create a
"festival atmosphere" where players can get on the board in many ways, the
proposed new system tries to recapture that atmosphere while avoiding the
pigeon holing at the high end.

# Overview

- There are (number and type to be determined) scoring categories.
- Ranks for each scoring category (1st through nth) are computed and the top
  players in each category displayed on the tournament homepage.
- A player's overall rank is determined by ordering players by something like:
  - `sum(category ranks)`
  - `weighted_harmonic_mean(category ranks)`.
  - `median(category ranks)`.
  - etc.
- Clans are ranked the same way, where a clan's category rank is a function of
  its members category ranks. The best choice here is to use the best rank of
  the players in the clan, since clans are meant to encourage specialization
  somewhat. An exception could be made for certain categories that make sense
  to rate an entire clan on.

# Possible Categories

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

As many as possible categories: Streak length* (here because it takes more than
one game), Nemelex Choice, Combos won or Combo highscores, Number of wins,
Runes collected.

Ideally near the top end the categories will have minimal ties (there will of
course be a big tie at the bottom of any category) so that the overall ranking
differentiates nicely. Banners can be used to soak up achievements with a high
tie possibility. Minimizing (it's too much to eliminate) cross-category loading
is also important. Finally it's probably a good idea to not have too many
categories, to make "overall competition" possible.

# A draft set of categories

Based on the above considerations, here is a draft set of categories with
details about how to score them when it's not immediately obvious

1. Streak length (Cheibriados' category)
1. Number of Nemelex Choice wins (unclear if the cap on wins that count should
   be kept)
1. Number of Combo High Scores (a high score gives 1pt in this category;
   winning high scores 2pts, species or background high score 5pts) (Dithmenos'
   category)
1. High score (Wu Jian's category)
1. Low turncount (Okawaru's)
1. Real time win (The next three collectively are Makhleb's)
1. Time of a player's 1st win
1. Time of a player's 1st 15 rune win
1. Banner score

This gives nine categories for individual scoring: three rewarding lots of
play; two that once finished can't be repeated; three that can be contested
with "one good run"; and one "X factor" (the banner score). A player's overall
rank is the harmonic mean of their rank in each category.

Clans are ranked on the clan combo high scores, clan Nemelex wins, and clan
banner score (use the best player banner score for each banner), as well
as an overall ranking that is the harmonic mean of the clan categories and the
best player rank from high score, turncount, real time, and streaking.

## Banner score

Banners provide a way of rewarding a variety of achievements and progress that
are not directly comparable and hard to score in a way that does not result in
ties. The following are adapted from the old tournament banners and also
incorporate some of the ways of earning points that are lost in the category
system.

Some of the banners overlap with the categories above. In those cases the
category is "sponsored/evaluated by" the god in question, and the banner is
cosmetic. 

### Explorer (Ashenzari)

Worth 0-51 points, 3 points per distinct rune of Zot discovered. Tier 1: 1
rune, Tier 2: 5 runes, Tier 3: all 17. This banner would be a good place to
soak up branch entry/ending points, with a reduction in rune points.

### Heretic (Beogh)

Worth 0-41 points. 2 point per applicable god abandoned and mollified. Tier 1:
one god, Tier 2: 9 gods, Tier 3: 21 gods.

### Slow & Steady (Cheibriados)

Worth 0 points. Cosmetic banners per the old tournament.

### Politician (Dithmenos)

Worth 0 points. Cosmetic banners per the old tournament.

### Pious (Elyvilon)

Worth 0-50 points. 2 points per god championed. Tiers similar to Heretic (with
Tier 3 at 25). (No points for GOD_NO_GOD here, that's Trog's department.)

### Nature's Ally (Fedhas)

Worth 0-50 points. Same as old tournament, 5, 10, 50 points for the tiers.

### Avarice (Gozag)

Worth 0-50 points. Same as old tournament, 5, 10, 50 points for the tiers.

### Inheritor (Hepliaklqana)

Worth 0-20 points. Enter lair with a faded altar god 5 points, get a rune with
a faded altar god 10 points, win with a faded altar god 20 points.

### Gelatinous Body (Jiyva)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Lord of Darkness (Kikubaaqudgha)

Worth 0-50 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Spiteful (Lugonu)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Speed Demon (Makhleb)

Worth 0 points. Cosmetic banners per the old tournament.

### Nemelex' Choice

Worth 0 points. Cosmetic banners per the old tournament.

### Conqueror (Okawaru)

Worth 0 points. Cosmetic banners per the old tournament.

### Prophet (Qazlal)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Ascetic (Ru)

Worth 0-50 points. Same as old tournament, 5, 10, 50 points for the tiers.

### Lorekeeper (Sif Muna)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Vow of Courage (TSO)

Worth 0-50 points. Same as old tournament, 5, 10, 50 points for the tiers.

### Brute Force (Trog)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Graceful (Uskayaw)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

### Ruthless Efficiency (Vehumet)

Worth 0-50 points. Same as old tournament, 5, 10, 50 points for the tiers.

### Unnamed "Grand Master" themed Wu Jian banner

Worth 0 points. Cosmetic banners for personal highscore of 1 million, 9
million, and 27 million.

### Descent into Madness (Xom)

Worth 0-? points. 1 pt per Zig floor completed on a single character, with a
logarithmic step-down calibrated so that the first Zig is worth 27 points and
the second half that. Cosmetic tiers for entering a zig, reaching the 10th
floor, and finishing the first zig. (Could consider moving this to a category)

### Harvest (Yredelemnul)

Worth 0-73 points. 1 point per Unique killed. Cosmetic tiers per the old
tournament.

### Angel of Justice (Zin)

Worth 0-20 points. Same as old tournament, with 5, 10, 20 for the tiers.

