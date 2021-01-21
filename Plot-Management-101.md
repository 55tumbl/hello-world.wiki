Any mod that aims at adding or modifying things that depend on other things that happened somewhere else will at some point have to deal with plot variables. We will go over Plot variables, Conditionals and Transitions, look at some ways the games use to access or modify plot variables, and finish with a small example of a quest.

## Plot variables

* Plot variables are global variables that are always accessible by the game.
* Plot variables are systematically stored in all saved games, although some of the vanilla ones may be stored in the player profile instead.
* Plot variables are typically of type `Bool` or `Int`, but can also be `Float`.
* Plot variables are referred to via their index (a positive integer). Plot variables of different types can use the same index, e.g. `Plot Bool 1234` and `Plot Int 1234` are distinct.
* Plot variables are not declared anywhere, but start to exist once they are assigned a value different from the default. By default, any plot `Bool` is FALSE, and any Plot `Int` or `Float` is equal to 0.
* In the game files, plot variables of type `Bool` are often referred to as `State`.

Plot variables are used for a large number of different things in the games. Notably to record the advancement of missions and assignments, and all story-related choices made by the player. But also for many other things, like deciding which items are available in a shop, which codex entries are available, the state of ongoing or past dialogs, etc. Some plot variables are read in your save file when importing into the next game.
 
Of course, figuring out which plot variable corresponds to what is generally quite useful, but not always trivial. One of the utility tools of ME3Explorer is the **Plot Database**. This is a manually created list of known plot variables in all 3 games. In the figure below, we can see that `Plot Bool 757` will be TRUE if Legion's loyalty mission was concluded with the destruction of the Heretics, while `Plot Bool 759` will be TRUE instead if the Heretics were rewritten. We can also see that, for the vast majority of players, `Plot Int 485-487` end up taking the value of 3 at some point or another. The Plot Database is a good starting point, but it should be clear that this list is _very_ far from being exhaustive. One should also be aware that sometimes multiple plot variables are used for the same thing, for no apparent reason.

![](https://i.imgur.com/pyz00p2.png)

Since plot variables are used for many different things in the games, there are many types of objects that include a built-in system to check and/or modify plot variables. How it works precisely depends on the type of object. Very often, these make use of Conditionals and Transitions.

## Conditionals

* Conditionals are functions that return TRUE or FALSE, depending on a sometimes complex combination of plot variables.
* They can sometimes take an additional input parameter (or argument), for example to check whether `Plot Int 1234` is larger than a certain value.
* Conditionals are referred to via their index (a positive integer), which should not be confused with the index of the related plot variable(s).

All conditional functions for the main game (excluding those added by DLCs) can be found in the following files, under the group name `BioAutoConditionals`. Each conditional is named with the letter `F` followed by its index.

    Mass Effect 1:
    Mass Effect 2:
    Mass Effect 3:

For example, in the figure below, we see a part of the definition of a planet where a small N7 assignment takes place in ME2. This object has a property `` with the value of `1237`. Hence, Shepard will be able to land on that planet if the Conditional 1237 returns TRUE.

Looking at the corresponding conditional function `F1237` in **Package Editor**, we see that it will return TRUE if `Plot Bool 4456` is TRUE (the assignment is available), AND `Plot Bool 1234` is FALSE (the assignment has not yet been completed). 

In this other example, the conditional function `F1234` does take an input parameter (or argument), and will return TRUE if `Plot Int 1234` is larger than the provided parameter.

## Transitions

## Accessing and modifying plot variables

## Example: Garrus' Loyalty mission in ME2




