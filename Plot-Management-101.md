On the menu: Plot Variables, Transitions and Conditionals.

## Plot variables

* Plot variables are global variables that are always accessible by the game.
* Plot variables are systematically stored in all saved games, although some of the vanilla ones may be stored in the player profile instead.
* Plot variables are typically of type `Bool` or `Int`, but can also be `Float`.
* Plot variables are referred to via their index (a positive integer). Plot variables of different types can use the same index, e.g. `Plot Bool 1234` and `Plot Int 1234` are distinct.
* Plot variables are not declared anywhere, but start to exist once they are assigned a value different from the default. By default, any plot `Bool` is FALSE, and any Plot `Int` or `Float` is equal to 0.

Plot variables are used for a large number of different things in the games. Notably to record the advancement of missions and assignments, and all story-related choices made by the player. But also for many other things, like deciding which items are available in a shop, the state of ongoing or past dialogs, etc.

From a more technical perspective, the games use many different ways to access and modify the plot variables. We will go over some of those later.

Any mod that aims at adding or modifying things that depend on other things that happened somewhere else will at some point have to deal with plot variables. Thankfully, it's not very complicated.


