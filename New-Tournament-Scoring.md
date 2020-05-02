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
  - `median(category ranks).
  - etc.
- Clans are ranked the same way, where a clan's category rank is a function of
  its members category ranks. The best choice here is to use the best rank of
  the players in the clan, since clans are meant to encourage specialization
  somewhat. An exception could be made for certain categories that make sense
  to rate an entire clan on.

# Possible Categories

- Time of 1st win (fastest win)
- Time of 1st 15 rune win
- Streak
- Number of Nemelex Choice wins
- High Score
- Low turncount
- Realtime (3 and 15 rune)
- Number of wins
- Banner score (award points for all banners awarded)
- Number of combos won
- (Weighted) runes collected
- # of combo high scores (possibly weighted by win status)
- per-spieces and per-background high scores
- Low XL stuff
