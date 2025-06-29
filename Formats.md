# Formats

This page documents the exact formats of each of the new datapack registries and types introduced by NovoAtlas.

## Dimension Generators

### Image Map Chunk Generator
- `{}` **generator**: The parent tag in a custom dimension. 
  - `"` **type**: Must be set to `novoatlas:image_map` for the NovoAtlas generator to apply. 
  - `"` **map_info**: A resource location of the map info object to use. 
  - `"` **settings**: A resource location of the noise settings to use. Usually, you will want this to be something like `minecraft:overworld`. 
  - `"` **underground_density_function**: A resource location of a density function to use. Can be any density function, but using one of `novoatlas:caves`, `novoatlas:no_cave_entrances`, or `novoatlas:no_caves` is recommended. 
  - `{}` **biome_source**: The biome source to use. Can be any biome source, but using the color map biome source (format below) is highly recommended.
  - `T/F` **enable_carvers**: Optional boolean, defaults to `true`. A simple toggle for whether to disable *all* carvers (the old type of caves).

> **Implementation Detail:** NovoAtlas will replace the `final_density` and `initial_density_without_jaggedness` density functions in the provided noise settings' noise router with its own density functions that read from the heightmap to determine noise values. The `initial_density_without_jaggedness` will be fully replaced, and the `final_density` will use the minimum density value of the heightmap and the original final density function. 

> As of writing, there is currently no way to get around this; if this causes problems for you, then feel free to [raise an issue](https://github.com/TheDeathlyCow/novoatlas/issues) so that I know it's worth spending time to fix. 

### Color Map Biome Source
- `{}` **biome_source**: The parent tag in the novoatlas chunk generator. 
  - `"` **type**: Must be set to `novoatlas:color_map` for the NovoAtlas biome source to apply.
  - `"` **map_info**: A resource location of the map info object to use (should almost always be the same as the generator).
  - `"` `{}` **default_biome**: The biome to use when outside the bounds of the map.  

### Extra Information

- Dimension definition (vanilla generator and biome source formats): https://minecraft.wiki/w/Dimension_definition
- Noise settings definition: https://minecraft.wiki/w/Noise_settings

## Map Info Format