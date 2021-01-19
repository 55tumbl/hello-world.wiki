On the menu: Plot Variables, Transitions and Conditionals.

## Plot variables

* Plot variables are global variables that are always accessible by the game.
* Plot variables are systematically stored in all saved games, although some may be stored in the player profile instead.
* Plot variables are typically of type `Bool` or `Int`, but can also be `Float`.
* Plot variables are referred to by their index (a positive integer). Plot variables of different type can use the same index, e.g. `Plot Bool 1234` and `Plot Int 1234` are distinct.
* Plot variables are not declared anywhere, but start to exist once they are assigned a value different from the default. By default, the plot `Bool` are `FALSE`, and the Plot `Int` and `Float` are equal to 0.

Plot variables are used for a large number of different things in the game. Notably to 

