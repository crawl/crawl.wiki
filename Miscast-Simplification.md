# Current state

The gameplay usage of the internal `MiscastEffect` is pretty widespread, which presents an obstacle to simplifying miscasts. Here's the full set of usages

- arena testing
- Unrands:
  - Scythe of Curses (Necro)
  - Plutonium Sword (Tmut)
  - Spellbinder (Random spell school)
- Nemelex Wild Magic card
- Mummy Death curses
- God Wraths
  - Cheibriados!? (Random spell school)
  - Kiku (Necro)
  - Yred (Necro)
  - Trog (Fire)
  - Lugonu (Tloc)
  - Fedhas (Elemental school)
- Distortion unwield (Tloc)
- Passive God Wraths
  - Casting Necro under Kiku wrath (Necro)
  - Casting a Veh spell under Veh wrath (Conj)
- Spell miscasts
- Hell effects (Generic: Necro, Summon, Conj, Charm, Hex; Themed: Earth, Fire, Ice, Necro)
- Zot Traps
- Xom

To simplify spell miscasts all of these systems will need to be touched in some way or another. This wiki page is for brainstorming a plan for these things.

## Spell miscast mechanics

When casting a spell, the player rolls `spfl = random2avg(100, 3)` and compares this to their raw spell fail chance; the spell fails if `fail = max(chance-spfl, 0)` is nonzero, and the miscast occurs with `nastiness = lvl^2 * fail + 250`.

First, this results in an immediate increase in contamination of `2 * nastiness`. 

Then a `MiscastEffect` is fired, passing the spell level and the value of `fail`. This is used to determine the miscast severity as follows:
- `severity = ( ( lvl * fail * ( 10 + lvl ) / 7 ) * 150 ) / 100 `
- A saving throw checking `random2(40) > severity` is rolled twice, and on success the miscast stops.
- Otherwise, `severity = min( random2( severity / 100 ), 3)` is set, and the miscast is dispatched to the spell school, which does things based on severity.

### Miscast Behavior by school

#### Conjurations

[[/images/miscasts/conjurations.png]]

#### Hexes

[[/images/miscasts/hexes.png]]

#### Charms

[[/images/miscasts/charms.png]]

#### Summonings

[[/images/miscasts/summoning.png]]

#### Necromancy

[[/images/micscasts/necro.png]]

#### Translocations

[[/images/miscasts/tloc.png]]

#### Transmutations

[[/images/miscasts/tmut.png]]

#### Fire Magic

[[/images/miscasts/fire.png]]

#### Ice Magic

[[/images/miscasts/ice.png]]

#### Air Magic

[[/images/miscasts/air.png]]

#### Earth Magic

[[/images/miscasts/earth.png]]

#### Poison Magic

[[/images/miscasts/poison.png]]

