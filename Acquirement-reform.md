Scrolls of acquirement are very spoilery items. In order to know what the best acquirement choice is, the player needs to know spoilers to determine how likely a desirable result is for each category given the skill training of their character. This internal acquirement logic isn't something we'd like to display in-game. While some of the acquirement generation logic could be simplified in order to reduce the amount of spoilers, it's probably not feasible to fully do this as long as acquirement uses the player character's data to improve the quality of the generated item.

This page proposes to mostly remove acquirement spoilers by having the scroll present a set of fully generated items as choices instead of asking for a choice of item categories. There are various choices we need to make in implementing this approach, as outlined below. Balance will be an important consideration, since we're letting players easily avoid bad acquirement items (RIP scrolls of disappointment).

## Number of choices

There are currently 8 acquirement categories, and presenting 8 items is fairly bad for UI and especially bad for balance. We'd like to avoid making the scroll more rare, so choosing a limited set of categories for which to generate items is an approach that addresses both problems. 

### Always present categories

For food and gold, it would probably be best to always have these categories in acquirement. Food is necessary 

## Menu

