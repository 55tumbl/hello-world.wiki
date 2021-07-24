In the first game of the trilogy, a lot of information is stored in the 2DA tables that can be found towards the bottom of the Engine.u or Engine.pcc file.

![](https://i.imgur.com/c09o5Xu.png)

Figuring out the organisation of the data in those tables might require a little bit of digging and poking around, as it is not always trivial. But we'll assume here that the reader knows exactly what they want to modify. For testing purposes, the values in the 2DA tables can be edited directly in Engine.pcc. But this is not a good option for distributing the mod. Fortunately, the game still has a system to incorporate updates of the 2DA tables (row replacements or additions) via DLC files. So we will see here how to take advantage of that system.

The three main steps consist in:
1) Creating the necessary package files and exports in those files.
2) Filling those files with the juicy modifications that we want to make.
3) Properly informing the game that it has to take these files into account.

We'll detail and illustrate those steps by creating a simple mod that tells the player where Earth is, and where it isn't. This will hopefully make taking Earth back slightly easier when push will come to shove.

## **STEP 1. Creating the necessary package files and exports.**

**1a) We create a new DLC Starter Kit using Mod Manager.**

![](https://i.imgur.com/ayGPIT9.png)
![](https://i.imgur.com/e6BS0pd.png)

**1b) We create our new 2DA DLC package file.**
The easiest way to do so (at least when writing this guide) is to start from an existing 2DA package file.

- For ME1 (original game), all the 2DAs are duplicated in separate files in the 2DA directory. So we can just copy 

- For LE1 (legendary edition), the 2DA tables for the Bring Down the Sky DLC are still in separate files in the main CookedPCConsole folder. They are named BIOG_2DA_UNC_something_X.pcc (where "something" is the group of 2DA tables, e.g. "GalaxyMap").