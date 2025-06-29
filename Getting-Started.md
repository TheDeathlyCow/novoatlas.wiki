# Getting Started

## How to Create a NovoAtlas Dimension

The easiest way to create a NovoAtlas dimension is to copy an Avila example back from this repo's [releases page](https://www.github.com/TheDeathlyCow/novoatlas/releases) and replace the height and biome maps with your own. Remember that the height map and biome map images must all have *exactly* the same dimensions, using images with varying dimensions is not supported and will probably result in strange behaviour. 

> [!NOTE]
> All of the example datapacks use the custom dimension `avila-example:avila` for the world. To go to this dimension once you've created a world, enable cheats and use the command `/execute in avila-example:avila run tp @s ~ ~ ~` teleport there!  

## Modifying a NovoAtlas Dimension

> [!IMPORTANT]
> Modifying dimensions requires that you already know how to configure datapacks. If you have never done this before, the [Minecraft Wiki](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) has a basic overview (there are also tutorials on YouTube).

You can of course, create or modify a NovoAtlas by yourself too. This is mainly done through the new datapack registry `novoatlas/map_info`. The full format of map info objects can be found on the [[formats page|Formats]]. The height map and biome map images have separate registries, `novoatlas/heightmap` and `novoatlas/biome_map` respectively. 

Once you have your map info, you will need to create or modify a dimension. The actual generation of the map is done with a custom chunk generator and custom biome source. The format of these objects can be found on the [[formats page|Formats]].

### Image Map Chunk Generator
- `{}` **generator**: The parent tag in a custom dimension. 
  - `"` **type**: Must be set to `novoatlas:image_map` for the NovoAtlas generator to apply. 
  - `"` **map_info**: A resource location of the map info object to use. 
  - `"` **settings**: A resource location of the noise settings to use. Usually, you will want this to be something like `minecraft:overworld`. 
  - `"` **underground_density_function**: A resource location of a density function to use. Can be any density function, but using one of `novoatlas:caves`, `novoatlas:no_cave_entrances`, or `novoatlas:no_caves` is recommended. 
  - `{}` **biome_source**: The biome source to use. Can be any biome source, but using the color map biome source (format below) is highly recommended.
  - `T/F` **enable_carvers**: Optional boolean, defaults to `true`. A simple toggle for whether to disable *all* carvers (the old type of caves).

### Color Map Biome Source
- `{}` **biome_source**: The parent tag in the novoatlas chunk generator. 
  - `"` **type**: Must be set to `novoatlas:color_map` for the NovoAtlas biome source to apply.
  - `"` **map_info**: A resource location of the map info object to use (should almost always be the same as the generator).
  - `"` `{}` **default_biome**: The biome to use when outside the bounds of the map.  

### Extra Information

- Dimension definition (vanilla generator and biome source formats): https://minecraft.wiki/w/Dimension_definition
- Noise settings definition: https://minecraft.wiki/w/Noise_settings

## Map Info Format

## Advanced: Custom Density Functions
