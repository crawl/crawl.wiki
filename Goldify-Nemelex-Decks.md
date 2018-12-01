"Goldify" is perhaps not the correct name. Abilify is better. Nemelex's decks create an inventory management nightmare. This plan replaces them with three god abilities, and adjust's Nemelex's other abilities as appropriate.

## New Abilities

**Either**

* Draw Destruction
* Draw Summoning
* Draw Escape

**or**

* Draw One

These replace drawing from decks of the appropriate type. Learning towards "draw one" but that might be a lot of button presses. Going with separate abilities makes communicating cards in a deck a bit trickier but oh well.

## Card Changes

With decks reduced to abilities, the plain/ornate/legendary modifiers disappear. Normalize to determine card level entirely from invocations and piety:

```card_level = x_chance_in_y(power, 700) + x_chance_in_y(power, 1500)```

This formula could be simplified further, since power is

```(invocations * 9) + (piety * (invocations + 25)) / 27 + 150```

## Gift Changes

Instead of gifting decks, Nem will occasionally add new cards to a player's decks, up to a maximum of `MAX_DECK` cards each, using the same distribution of decks as for old deck gifts, and the ornate card distribution within each deck.

Players will know how many cards they have available in each deck.

## Ability Changes

* Triple Draw: no change
* Deal Four: no change. Might consider reducing piety cost since it will render the player without a deck of a certain type until the next gift. Include a prompt when dealing four from a deck with fewer than four cards but still allow it and include deck of punishment draws.

### Stack Five

The player selects a quantity of cards to pick from each of the three decks, totaling 5. These cards are then shown to the player and can be set in order. Once in order, they form a fourth deck, presented to the player in the Draw One and Deal Four menus along side the god given decks. If the player wishes to stack five again, the current stack is discarded.