Welcome to the pkc-mms-rando wiki!

# Accessibility

This project is currently only accessible to people who are passingly familiar with Java and also able to build existing pokemon crystal disassemblies.

In order to create a ROM, the following need to be carried out:
1. Clone a pret/pokecrystal style repository
2. Clone the source code for this project and edit hard-coded file paths to those of the cloned pokecrystal repository
3. Compile this project
4. Run this project
5. Build the custom ROM

In order to create a ROM that has also been randomised by the universal pokemon randomiser, it gets more complicated:
1. Clone pret/pokecrystal or Dabomstew/pokecrystal-speedchoice
2. Either build this repository or obtain an already built ROM of this repository
3. Clone the source code for this project and edit hard-coded file paths to those of the cloned pokecrystal repository
4. Compile this project
5. Run this project
6. Build the custom ROM
7. Create a patch file from the vanilla ROM to this new ROM (I use LunarIPS)
8. Randomise the vanilla ROM using UPR
9. Patch the randomised ROM

# Features

The code in this repository is capable of:
* replacing the majority of tiles on Routes with water or grass
* randomising map blocks to other blocks with the same collision values
* randomising music pointers
* randomising sfx pointers
* randomising warps

# Current Development Goals

1. Make the code command line-friendly (so recompiling is not required to access different features)