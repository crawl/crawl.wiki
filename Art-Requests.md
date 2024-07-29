A non-comprehensive list of tiles that we could use, either replacing current ones or newly existing. Submitting pull requests with them is the most appreciated means of submission so that they don't get lost, compared to using Tavern or the reddit or the Discord.

Please note the edit date on this page. This is likely to become out of date, so compare it to the state of the repo (in [rltiles](https://github.com/crawl/crawl/tree/master/crawl-ref/source/rltiles)) before going too wild.

# Players
* The Coglin species could use a non-placeholder player tile. Masculine & feminine variants might be nice.

# Monsters
* Rakshasas and Mara being tiger-people is an antique, exoticizing D&D-ism, and should be replaced by high-contrast ornate fanged and furry humanoids. Their current tiger tiles may be used elsewhere, later.
  * While a Rakshasa tile submission currently exists and is waiting for other demon changes, Mara doesn't need to look at all like a Rakshasa anyway: references images include [[1]](https://upload.wikimedia.org/wikipedia/commons/e/e8/040_Calling_the_Earth_to_Witness_%289013210701%29.jpg) and [[2]](https://upload.wikimedia.org/wikipedia/commons/7/75/Battle_with_Mara.jpg).

* Wendigos having antlered deer heads is a deeply inaccurate horror trope and should be replaced with a frostbitten bloodied-ghoul style of head.

* Juggernaut simulacra and spectrals are notably higher in danger and speed than the other form of giant-humanoid simulacra and spectrals, and should have their own unique tiles.

* Demons have no distinct tiles at all when raised as spectrals or simulacra, and a few steps of each for the three demon summoning tiers (and winged variations for simulacra) would help with using Death Channel, Sculpt Simulacrum, and Yred in extended.

* Creeping infernos are using placeholder tiles.

* Orcs should look slightly varied from each other with the 0.32 Beogh flavour overhaul indicating they come from all sorts of base species. New art for their heads and arms between each type would thus be appreciated.

### Future monsters

Most of these have no inherent guarantee to exist, but have a reasonable chance of being done, and if the tiles are quite good they may live for a while in rltiles' unused and player folders.

* Two variants of one feminine oni, for Erolcha reflavouring plans- the current pre-Lair Branches one looking somewhat drunk and dishevelled, and a future-timeline professional version where she sobered up and works as a proper torturer for the Hells.

* A sinuous, flowing, flying squid, flying the way skysharks fly.

* Much looser conceits: a Peri, a Fravashi, a holy albatross, a yaktaur scribe (for casting Sigil of Binding).

# Items
### Evokers

* Tin of Tremorstones and Sack of Spiders need inert versions.

### Unrands

* The artefacts Brilliance, Gloves of the Gadgeteer, and the toga "Victory" could use new floor tiles. Brilliance and the Charlatan's orb could use new equipped tiles.

# Dungeon features

### Walls and floor
* Pandemonium and Zot could do with different stone wall tiles (of a variety of different hues) compared to the rest of the game.
* Alistair's Party Mansion, Maxwell's Workshop, and Yara's Duelist Academy all lack distinct tiles.

### Decor
* Caches of meat and mystic cages could use new tiles. The former can try to integrate some of the flavour line contents in [database/decorlines.txt](https://github.com/crawl/crawl/blob/master/crawl-ref/source/dat/database/decorlines.txt).

* Future types of reasonable future potential decorations: oven hearths set into relatively standard stone and metal walls, fountains of ectoplasm, 

# Effects

* Clouds are mostly palette swaps of a few bases with a lot of overlap between the each of them, and would heavily benefit from a few more bases to work with (with multiple density tiles like other clouds use).
   * Further differentiation needs in decreasing relevancy: thin mist versus steam, noxious fumes versus poison gas, flames versus forest fire spreading flames, degeneration versus purple smoke versus translocational energy, and salt versus fluffiness. 
   * Full replacements include tiles for Acidic Fog and Holy Flames.
   * The multiple types of smoke from scrolls of fog are missing density tiles entirely, also.

# GUI

### Spells

* Gell's Gavotte, Permafrost Eruption, and Hellfire Mortar have placeholder UI tiles at present.

* Hoarfrost cannons and hellfire mortars are using placeholder tiles. The former should be somewhat crystalline, while the latter can still use a stone dragon motif but should more obviously resemble a mortar.

A couple dozen monster spells are left that could use tiles also. You can use `?/s spell` in-game to list all of the spells. Many monster spells have duplicate icons, or use the generic paw 'monster spell' icon. Note that tiles that are just question marks are mostly spells not fully removed yet or player abilities that are incidentally implemented as spells, with neither state being visible in-game outside of this look-up.

### Invocations

* Yred's new abilities in the 0.32 rework (Light the Black Torch, Hurl Torchlight, Fathomless Shackles) have placeholder UI tiles at present.

### Mutations

Most player mutations are missing tiles or are sharing placeholder ones. In-game, type `?/u mut` to list all of the mutations with their tiles (if any). Note that some may need multiple levels- check [mutation-data.h](https://github.com/crawl/crawl/blob/master/crawl-ref/source/mutation-data.h) to confirm which mutations have which levels of spells.

* There are four types of placeholder mutations icons currently, for non-innate good mutations, non-innate bad mutations, Jiyva mutations, and Demonspawn mutations. As a result, getting in mutation tiles for innate mutations with no icons at all is the higher priority for the sake of visual consistency and evenness on the menu.