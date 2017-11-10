

# Whirlwind (SteelNeuron)
* Whirlwind does slightly lower damage than a normal attack (80%), with number of attacks compensated by attack speed.
* Whirlwind pins the enemy in place for one "turn" (measured in your movement speed).
 
These changes make whirlwind essentially useless as a spammable ability, since you might as well tab with better attack damage. However, it turns into a limited defensive tool by allowing you to deterministically gain one tile of distance, on the condition that you were not fighting in safe terrain (e.g. corridors). It goes back to the roots of the god which were meant to reward fighting in unsafe and difficult terrain, but doesn't do so by forcing you to repeatedly use a move-attack ability over and over. Thinking ahead, you can also use the pin ability to set up Wall Jump, but the recurring theme here is that it's definitely not necessary to play optimally in every fight. Lastly, it also helps Serpent's Lash by allowing you to stack the pin down time.

#### Wall Jump (SteelNeuron)
For wall jump, it may be best to either further limit the situations where wall movement can be used (e.g. only when trapped between a wall and a monster, allowing the player to set up an escape). Another approach would be to remove its restrictions and possibly increase its power level (e.g. in terms of either jump distance) but add a cool-down.

The next section describes how Heaven on Earth could be moved to Uskayaw if WJC is removed, and this could be done even if we keep and rework WJC, since the ability could ultimately be a better fit for usk. The ideas described here are just some quick brainstorming from the IRC discussion, and |amethyst has said he'll take a look at trying to implement some improvements. What he comes up with may be different from those described here.

#### Second Idea: Remove WJC, moving the abilities we like elsewhere
If a good redesign for WJC can't be implemented, we can remove the god and take two of the abilities that showed more promise, adapting them for other places in the game. 

Heaven on Earth could become a 6* ability for Usk, giving the player an option for spending built-up piety on something other than grand finale. It would be implemented like "fog + increasing slaying bonus", where activating it would increase Usk's piety decay so that piety gain from combat would be necessary to keep the status going.

Lunge might work in a variety of places, like on an unrand or on a different god. To make setting up usage less fiddly, we could simply require moving from non-adjacent to adjacent to a monster, but then are target monster has to be selected somehow, and cleave would probably have to be disabled for lunge attacks.

