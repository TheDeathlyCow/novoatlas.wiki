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

### Color Map Biome Source
- `{}` **biome_source**: The parent tag in the novoatlas chunk generator. 
  - `"` **type**: Must be set to `novoatlas:color_map` for the NovoAtlas biome source to apply.
  - `"` **map_info**: A resource location of the map info object to use (should almost always be the same as the generator).
  - `"` `{}` **default_biome**: The biome to use when outside the bounds of the map.  

### Extra Information

- Dimension definition (vanilla generator and biome source formats): https://minecraft.wiki/w/Dimension_definition
- Noise settings definition: https://minecraft.wiki/w/Noise_settings

## Map Info Format