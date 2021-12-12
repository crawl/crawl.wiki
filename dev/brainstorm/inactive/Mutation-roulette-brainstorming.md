# Choice points in designing a mutation roulette effect

Premise: it might be desirable to add back some kind of random mutation option that is more balanced than purple chunks.  This page lays out the main choice points in designing such an effect as I see them. Most of the following ideas are assuming 1 random mutation as a result of the effect (which doesn't need to be set in stone, but it's a convenient starting assumption).

1. Item
    1. Non-permanent item
        * basically the chunk model - crawl doesn't have any other decaying items. (Though I suppose one could be created.) (Possibly relevant exception: potions of blood.)
        * pros: limited time to make a decision, no backtracking/hoarding problem for chunks themselves, doesn't really take up an inventory slot.
        * cons: basically impossible to balance (if actual chunks), bad interaction with distribution of purple monsters (i.e. they get extremely common past a certain point, so just adjusting drop rates doesn't work very well). Makes it "optimal" (maybe) to farm/hoard purple monsters. If actual chunks, part of a system that is probably on its way out.
    2. Permanent item
        * potion of random mutation or orb of mutation or whatever
        * pros: easy to directly balance with drop rates. very simple / clean to implement, especially if it's a potion.
        * cons: takes up an inventory slot (or promotes backtracking), a bit boring(?).  (What would be optimal behavior with such an item?)
        * Other options: (i) build it in to an existing item.  One idea that has come up is acquirement, but this is a bad fit for acquirement for various reasons.  (ii) It's also possible to try to produce complex items that mutate but do other things (Implojin has one such proposal).
2. Dungeon feature
    1. Fountain-type feature
        * pros: easy-ish to balance with generation rates, could be cute in some vaults
        * cons: promotes backtracking (unless there's a timer or something), kind of nethacky.
    2. Purple stairs (hellmonk) - one down stairs on each level would give you a random mutation. Optional: it's one-way. Optional: if you leave the level it fades (probably needed if it is one way).  Could implement as a timed portal rather than stairs?
        * pros: easy to balance, leads to an interesting conduct.
        * cons: if it doesn't fade, promotes rather boring backtracking. May be a better fit for something with no upstairs, i.e. hellcrawl.
    3. Cloud type, generated on killing a purple monster (idea from SA poster "pathetic little tramp")
        * pros: basically same as chunks but without the item/food-related issues (this is why I think it's interesting).
        * cons: same balance issues as chunks.  Weird interaction with current mutation clouds (would need a new type), feels kind of nethacky. Would have to think about the result of standing in them for a while. Potential weird interactions with monster pathing.
3. Jiyva reform?
    * May be interesting, but it's not clear if anyone wants to take this on right now, and it wouldn't be quick or easy.