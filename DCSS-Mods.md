# DCSS Mods [DRAFT]

## Motivation

- Promote increased collaboration between fork authors and the vanilla dev team.

- Prevent the splintering of crawl into numerous individually featureful but
  mutually incompatible forks.

- Provide players with convenient access to the changes that they want, mixing
  and matching desired features.

- Lower the barrier of entry to beginners wanting to try their hand at
  customizing the game: no compilation or tools other than a text editor will be
  necessary.

- Modding API will be officially supported, so little to no extra effort will be
  required to maintain compatibility with vanilla crawl.

- Support for runtime mods provides an incentive against hard-coded rules and
  ad-hoc checks, which will (slowly) promote a higher-quality codebase.

- Mods will motivate cleaning up and documenting the various Lua APIs crawl already has.

- Mods are more easily shared with others; changes are not tied to a particular
  fork.

- Fork owners can implement their desired changes as part of their own "base"
  mod where appropriate, benefiting from the same advantages as mod authors.


## Non-goals

- Mods are not intended to replace or supplant forks. There will always be
  alterations that require changes to the game's C++ code, and it will be a
  while before mods are powerful enough to provide the same kinds of changes.

- Mod distribution is not a goal of this project.

- Conversion of vanilla crawl's current set of species, spells, etc. to
  a "base" mod is not a goal of this project; the focus is on adding
  easy-to-use extensibility, not refactoring existing code.

## Challenges

### Scoring with online play

Since mods will be able to drastically alter how easy or difficult it is
to obtain a high score, games using mods won't be scored together with
regular games. Games with mods could be scored separately, similar to
how seeded games are scored.

## Proposed design

- Mods have a human readable ID, separate to the human readable name. This will
  be used for namespacing new species, backgrounds, etc.

- The set of mods in use is per-save, and cannot be changed after starting a
  game. A save contains a list of mods, which must be available to resume
  playing.

  - It may be worthwhile allowing at least adding mods to a save, for
    performance reasons, but this is not an initial goal.

- Since mods may alter data that is used before game startup (e.g. species and
  backgrounds), mods will be enabled/disabled via a "Mods" item on the main
  menu, and not per game. Enabling/disabling mods will require a reload of all
  mods, since mods may modify other mods.

- Mods will be distributed as a single zip file. Installation should be as
  simple as placing this file in a `mods/` directory and restarting crawl.
  For ease of mod development, an unzipped folder should work as well.

- Mods will have two major mechanisms by which they can modify the game:

  - **Altering game data**: during startup, mods will be able to modify data
    that is currently fixed at compile time, including species, backgrounds,
    spells, items, tiles, and more.

  - **Altering gameplay**: during the course of a game, mods will be able to 
    respond to various events via handler functions, including events
    specifically designed to permit mods to override vanilla crawl behaviour.

### Rough mod structure

- `mod-name-v0.1.0/`: directory (or zip file) containing all data
  - `info.json`: contains metadata: author, description, dependencies, etc.
  - `data.lua`: contains game data modifications
  - `main.lua`: contains runtime scripting modifications
  - `tiles/`: directory containing tile images
  - `des/`: contains vaults

## Initial goals

- Basic infrastructure for loading mods from the filesystem, and menus for
  listing, enabling, and disabling mods.

- Add Lua environment and support for loading `data.lua`.

- Add APIs permitting the declaration of new species and backgrounds.

- Implement several popular species from various forks using the new APIs, and
  gather feedback. Likely candidates include Faerie Dragons, Oni. 

    - A complete implementation of these species will require the addition of
    runtime hooks.

- Add support for adding and overriding tiles at runtime.

- Add support for modifying existing species and backgrounds.

### Implementation details

- During startup, a Lua environment will be created, and the game data
  modification stage from each mod will be run in this environment. Once
  this stage is complete, the Lua environment will be discarded.

- Mods will be loaded in a stable order determined by listed dependencies.

- When loading an existing save with only a subset of currently enabled mods,
  the game data must be reloaded before the save can be played, and again before
  returning to the main menu. This is a consequence of disallowing the addition
  of mods after the game has started.

- Species and background data will be moved to a `vector`, to permit runtime
  extension.

- When a game begins (whether a new game or from loading a save), the
  runtime scripting stage from each enabled mod will be loaded into a shared Lua
  environment, where they can register event handlers. They will be isolated
  from each other with `setfenv()`.

- During gameplay, various events will be fired from C++, causing previously
  registered event handlers to be called. These handlers will have full access
  to crawl's Lua APIs.


## Subsequent steps

- Add the ability for mods to access and modify data for built-in species and
  backgrounds.

- All tiles are currently baked into tilesheets. Support will be needed
  for overriding / adding tiles at runtime.

- Add similar APIs for extension of abilities, spells, items, as needed by mod
  authors.


## Prior Art

- Factorio: the design of this mod system is fairly similar to Factorio's.


## Proposed data extension API

Data modifications will be made via a `crawl.game_data` table, with subtables for
specific data types:
```lua
crawl.game_data.species
crawl.game_data.backgrounds
crawl.game_data.abilities
crawl.game_data.spells
crawl.game_data.gods
crawl.game_data.monsters
... etc.
```

These tables will be indexed by a string ID, using the mod's name as a
namespace. The base species, backgrounds, etc. will be namespaced with `base:`.
For example, the vanilla Hill Orc race would be `"base:hill-orc"`.

## Proposed runtime scripting API

### Goals

- Provide a mechanism for mods to override vanilla behaviour and add their own
  custom behaviour, at named extension points.

- Mods should be able to explicitly override other mods' behaviour. To facilitate this:
    - mod APIs should encourage the grouping of functionality in discrete units.
    - mods should be capable of raising events and exposing an API.

### Basic event handler use

#### Add an event handler
```lua
crawl.on_event("event-name::optional-event-subtype", function (event, args...)
    -- do stuff here
end)
```

Event handlers attached to `event-name` will also be called after those handlers
attached to the the more specific `event-name::optional-event-subtype`.

#### Raise a custom event
```lua
-- in mod A:
local value = crawl.raise_event("event-name", { event data })

-- in some other mod:
crawl.on_event("mod-a:event-name", function (event)
    return 42
end)
```

#### Use API provided by another mod
```lua
-- get reference to other mod's exported API:
local other_mod = crawl.mods["mod-name"].api

-- use it:
other_mod.some_function(...)
```
### Events

- Some events will have both `-before` and `-after` versions. 
    - `before` events are for modification and overriding default behavior.
    - `after` events will not permit modification, and are purely for
      observation.

### Event handler chaining

It's expected that event handlers from multiple mods can be attached to the
same event, responding the event in turn, and in the case of `before` events,
modifying the event in turn.

Consider a hypothetical mod that forces the player to arrive at the bottom of
the abyss. There are two likely contenders for how such a handler could be
written, to permit chaining of handlers:

#### 1. Modify table parameter directly

```lua
    crawl.on_event("traverse-level-before", function (event)
        if event.to.branch == "base:abyss" then
            event.to.depth = 5  -- always enter abyss at depth 5
        end
    end
```

#### 1) Return value, call subsequent handlers with new parameters
```lua
    crawl.on_event("traverse-level-before", function (from, to)
        if event.to.branch == "base:abyss" then
            return { depth = 5 } -- always enter abyss at depth 5
        end
    end
```

### Namespacing

Namespacing is somewhat awkward but prevents collisions between mods choosing
the same names for things.

It might be a good idea to show in the game UI which mod provides something if
there are collisions between readable names.

### Conflict detection

Event-handler-based conflict detection is not a goal, since it is not
technically feasible:
 - For the vast majority of events, it will be reasonable to have more than one
   mod attach an event handler.
 - If more than one handler is attached, it is not viable to call all handlers
   and see if they return conflicting data, since event handlers run imperative
   code, and this strategy precludes layering event handlers.

### Overriding mods

This section contains a set of ideas that may or may not be implemented. Actual
requirements will likely become clearer in due course.

- Some mods may wish to run before/after all others.

- Support decorating other mods' handler functions, like python?
```lua
crawl.override_event_handler("mod-name:event", function (orig_handler, event, args...)
    if some_condition then
        orig_handler(event, args)
    end
end)
```

- Ability to override event handler invocation order?
```lua
crawl.on_event("event", handler, {
    before = "other-mod-1",
    after = { "other-mod-2", "other-mod-3" },
})
```

## Example mod code, based on features from prominent forks

These code snippets are intended to showcase how a modding API could be used to
implement various features fork authors have shown interest in. It's
specifically intended to demonstrate the viability of the event handler
approach, rather than demonstrate any particular set of events that could be
attached to.

### General examples

- Felids can wear scarves.
```lua
crawl.game_data.species["base:felid"].wearable_armour.scarves = true
```

- Adjusting spell level, power cap, schools:
```lua
crawl.game_data.spells["base:summon-lightning-spire"].level = 5
crawl.game_data.spells["base:freeze"].power_cap = 50
crawl.game_data.spells["base:freezing-cloud"].spell_schools = { "base:ice", "base:air" }
```

- Removing spells, items
```lua
crawl.game_data.spells["base:summon-guardian-golem"] = nil
crawl.game_data.items["base:amulet-of-harm"] = nil
```


### Bcrawl

Source: https://github.com/b-crawl/bcrawl/

- Vaults does not require any runes to enter.
```lua
crawl.game_data.branches["base:vaults"].required_runes = 0
```

- Dungeon is shortened to 12 floors.
```lua
crawl.game_data.branches["base:dungeon"].depth = 12
```

- v1.5.3: Orc doesn't spawn Stone Giants except from vaults.
```lua
crawl.game_data.branches["base:orc"].monster_spawn_rates["base:stone-giant"] = nil
```

- v1.9: Hell branches are 2 levels deep and can't be left without their rune.
```lua
crawl.on_event("traverse-level-before", function (from, to)
    if is_hell_branch(from.branch) and to.branch == "base:vestibule"
            and not you.runes[branch_rune(from)] then
        mpr("Go get the rune first!")
        return false -- prevent traversal
    end
end)
```

- v1.13: Each time you enter the Abyss increases the depth of your next entry.
```lua
local abyss_entry_depth = 0

crawl.on_event("traverse-level-before", function (from, to)
    if from.branch ~= "base:abyss" and to.branch == "base:abyss" then
        abyss_entry_depth = abyss_entry_depth + 1
        return { branch = "base:abyss", depth = abyss_entry_depth }
    end
end)
```

- Archaeologists start with a crate and a dusty tome. The tome reveals itself to be a random skill manual at XL 3, and when the manual is finished, the crate unlocks and gives the player a related artifact.
```lua
crawl.game_data.items.misc['bcrawl:tome'] = { ... }
crawl.game_data.items.misc['bcrawl:crate'] = { ... }
crawl.game_data.backgrounds['bcrawl:archaeologist'] = {
    ...
    starting_equipment = {
        { item = 'bcrawl:tome', quantity = 1 },
        { item = 'bcrawl:crate', quantity = 1 },
    },
    ...
}
```

- v1.3: To replace traps, when taking stairs there's a 4% chance of being teleported onto the lower floor.
```lua
crawl.on_event("traverse-level-after", function (from, to, direction)
    if direction == "down" and rng.gameplay.roll("4%") then
        do_random_teleport()
    end
end)
```

- Hill Orcs use Fighting as their skill for all weapons.
```lua
crawl.on_event("override-skills-for-action", function (action)
    if action == "melee-attack" or action == "ranged-attack" then
        return { "base:fighting" }
    end
end)
```

- The 'Ring of Insulation' gives rElec.
```lua
crawl.game_data.items.jewellery['bcrawl:ring-of-insulation'] {
    "type" "ring",
    "effects" = {
        {
            "type" = "resistance",
            "resistance" = "electricity",
            "delta" = 1,
        },
    }
}
```

### Bloatcrawl 2

Source: https://github.com/Hellmonk/bloatcrawl2/

Bloatcrawl 2's contributions are mostly new species and backgrounds, although
several have new abilities.

- Faerie Dragons are attuned to magic and their spells cost fewer magic points.
```lua
crawl.on_event("override-action-cost::cast-spell", function (costs)
    costs.magic_points = costs.magic_points - 1
end)
```

- Night Knights follow the shadowy god Dithmenos. 
```lua
crawl.game_data.backgrounds['bloatcrawl2:night-knight'] = {
    ...
    starting_god = 'base:dithmenos',
    ...
}
```

- Oni ... discover spells as they gain experience and ignore schools of magic.
```lua
crawl.game_data.backgrounds['bloatcrawl2:oni'] = { ... }

crawl.on_event("item-use-before::spell-book", function ()
    return false -- block action
end)

crawl.on_event("player-level-up-after", function ()
    if you.xl % 2 1 then
        give_random_spells()
    end
end)

crawl.on_event("override-skills-for-action::cast-spell", function ()
    return { "base:spellcasting" }
end)
```

- Entomologists .. start with Summon Butterflies.
```lua
table.insert(data.backgrounds['Bloatcrawl:entomologist'].starting_spells,
             "base:summon-butterflies")
```


### Stoat Soup

Source: http://www.montres.org.uk/about.html

- Ogres have a +1 Maces & Flails aptitude.
```lua
crawl.game_data.species['base:ogre'].aptitudes["base:maces-and-flails"] = 1
```

- You can still get that good mut set by eating purple chunks. Purple monsters start to "cool down" when first sighted, and if killed sufficiently much later aren't mutagenic.
```lua
local monster_seen = {}
crawl.on_event("monster-seen-after", function (mon)
    if gives_mutagenic_chunks(mon) and not monster_seen[mon.id] then
        monster_seen[mon.id] = current_time
    end
end)
crawl.on_event("monster-death-after", function (mon)
    if gives_mutagenic_chunks(mon) then
        -- check time, maybe replace mutagenic chunks with regular
    end
end)
```

- You are optionally warned before entering, or when forcibly transported to, the last level in a branch.
```lua
crawl.on_event("traverse-level-after", function (_, to)
    if to.depth == data.branches[to.branch].depth - 1 then
        mpr(...)
    end
end)
```

- Ozo's Armour ... runs out twice as fast if no monsters are in view, but twice as slowly if they are.
```lua
local prev_monsters_in_view = false
crawl.on_event("turn-finished", function ()
    ozo = durations["base:ozocubu-armour"]
    monsters_in_view = monsters_in_view()
    if ozo and monsters_in_view ~= prev_monsters_in_view then
        ozo.remaining_time = ozo.remaining_time * (monsters_in_view and 2.0 or 0.5)
    end
end)
```

- Engulf still gives a movespeed penalty.
```lua
crawl.on_event("status-change", function (status)
    if status == "base:engulf" then
        you.move_speed ...
    end
end)
```

- Some spells are now "permabuffs", which last forever rather than having to be recast.

Adjusting effect duration in a `cast-spell-after` hook is straightforward, but
there are many other per-buff tweaks that would need a variety of hooks. See
http://crawl.montres.org.uk/permabuffs.txt for more details.

- When you acquire or are (non-Xom) god gifted a weapon of distortion, or item that is *Contam or *Fragile, it is identified as such automatically.
```lua
crawl.on_event("item-seen-after", function (item)
    if item.source == "acquirement" or item.source = "god-gift" then
        -- check item for special properties, identify as such
    end
end)
```

- All magical staves do some kind of bonus damage in melee based on spell skills.
```lua
crawl.on_event("player-attack-melee", function (weapon, effect)
    if is_a_stave(weapon) then
        ...
    end
end)
```

- Formicids can use giant clubs without shields
```lua
crawl.on_event("wield-weapon-before", function (weapon)
    -- check if weapon is giant club while wielding shield, abort if so
end)
crawl.on_event("equip-armour-before", function (weapon)
    -- ditto
end)
```