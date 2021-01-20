Any mod that aims at adding or modifying things that depend on other things that happened somewhere else will at some point have to deal with plot variables. We will go over Plot variables, Conditionals and Transitions, look at some other ways the games use to access or modify plot variables, and finish with a small example of a quest.

This can also be useful if you are looking to edit your save files and willing to dig to find the relevant variables to modify.

## Plot variables

* Plot variables are global variables that are always accessible by the game.
* Plot variables are systematically stored in all saved games, although some of the vanilla ones may be stored in the player profile instead.
* Plot variables are typically of type `Bool` or `Int`, but can also be `Float`.
* Plot variables are referred to via their index (a positive integer). Plot variables of different types can use the same index, e.g. `Plot Bool 1234` and `Plot Int 1234` are distinct.
* Plot variables are not declared anywhere, but start to exist once they are assigned a value different from the default. By default, any plot `Bool` is FALSE, and any Plot `Int` or `Float` is equal to 0.
* In the game files, plot variables of type `Bool` are often referred to as `State`.

Plot variables are used for a large number of different things in the games. Notably to record the advancement of missions and assignments, and all story-related choices made by the player. But also for many other things, like deciding which items are available in a shop, the state of ongoing or past dialogs, etc. Some plot variables are read in your save file when importing into the next game.
 
Of course, figuring out which plot variable corresponds to what is generally quite useful, but not always trivial. One of the utility tools of ME3Explorer is the **Plot Database**. This is a manually created list of known plot variables in all 3 games. In the figure below, we can see that `Plot Bool 757` will be TRUE if Legion's loyalty mission was concluded with the destruction of the Heretics, while `Plot Bool 759` will be TRUE instead if the Heretics were rewritten. We can also see that, for the vast majority of players, `Plot Int 485-487` end up taking the value of 3 at some point or another. The Plot Database is a good starting point, but it should be clear that this list is _very_ far from being exhaustive.

![](https://i.imgur.com/pyz00p2.png)

## Conditionals

## Transitions

## Other ways to access or modify plot variables

## Example: Garrus' Loyalty mission in ME2




