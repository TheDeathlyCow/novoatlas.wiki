# Getting Started

## How to Create a NovoAtlas Dimension

The easiest way to create a NovoAtlas dimension is to copy an Avila example back from this repo's [releases page](https://www.github.com/TheDeathlyCow/novoatlas/releases) and replace the height and biome maps with your own. Remember that the height map and biome map images must all have *exactly* the same dimensions, using images with varying dimensions is not supported and will probably result in strange behaviour. 

> [!NOTE]
> All of the example datapacks use the custom dimension `avila-example:avila` for the world. To go to this dimension once you've created a world, enable cheats and use the command `/execute in avila-example:avila run tp @s ~ ~ ~` teleport there!  

## Modifying a NovoAtlas Dimension

> [!IMPORTANT]
> Modifying dimensions requires that you already know how to configure datapacks. If you have never done this before, the [Minecraft Wiki](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) has a basic overview (there are also tutorials on YouTube).

You can of course, create or modify a NovoAtlas by yourself too. This is mainly done through the new datapack registry `novoatlas/map_info`. 

