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

> [!NOTE]
> NovoAtlas will replace the `final_density` and `initial_density_without_jaggedness` density functions in the provided noise settings' noise router with its own density functions that read from the heightmap to determine noise values. The `initial_density_without_jaggedness` will be fully replaced, and the `final_density` will use the minimum density value of the heightmap and the original final density function. As of writing, there is currently no way to get around this; if this causes problems for you, then feel free to [raise an issue](https://github.com/TheDeathlyCow/novoatlas/issues) so that I know it's worth spending time to fix. 

### Color Map Biome Source
- `{}` **biome_source**: The parent tag in the novoatlas chunk generator. 
  - `"` **type**: Must be set to `novoatlas:color_map` for the NovoAtlas biome source to apply.
  - `"` **map_info**: A resource location of the map info object to use (should almost always be the same as the generator).
  - `"` **default_biome**: The biome to use when outside the bounds of the map.  

### Extra Information

- Dimension definition (vanilla generator and biome source formats): https://minecraft.wiki/w/Dimension_definition
- Noise settings definition: https://minecraft.wiki/w/Noise_settings

## Map Info Format

- `{}`: The root tag.
  - `"` **height_map**: The resource location of the height map to use, must be a black and white image in the registry `novoatlas/heightmap`. 
  - `"` **fluid_height_map**: Optional. The resource location of the fluid height map to use, must be a black and white image in the registry `novoatlas/heightmap`. If not specified, the world's regular sea level will be used.
  - `I` **starting_y**: Tells the game how high the lowest block in the heightmap should be. I.e., the elevation that a black pixel on the heightmap represents in-game.
  - `{}` **surface_biomes**: A biome color provider containing information about the surface biomes. See below for format.
  - `{}` **cave_biomes**: An optional compound containing information about the cave biomes. If left empty, no cave biomes will generate.
    - `[]` **layers**: A list of biome layer entries that describes what cave biomes to generate (roughly) at each y-level. See below for format.
  - `I` **surface_range**: Optional integer, defaults to `16`. The depth below the surface of the heightmap that cave biomes should begin spawning, if any cave biomes are specified.
  - `{}` **scaling**: A scale configuration compound
    - `F` **vertical_scale**: An optional positive float that multiplies the heightmap values, allowing for the height to be increased or decreased. Useful for 16-bits-per-color images. Defaults to `1.0`.
    - `F` **horizontal_scale**: An optional positive float that multiplies the size of the map. When specified as a float, will use `nearest_neighbor` interpolation. Defaults to `1.0`.
    - `{}` **horizontal_scale**: The horizontal scale can alternatively be specified as an optional compound, allowing for configuration of the interpolation strategy.
      - `F` **value**: A positive float that multiplies the size of the map.
      - `"` **interpolation**: The interpolation strategy, to allow for smooth blending between pixel values. Must be one of `nearest_neighbor`, `bilinear`, or `bicubic`.

> [!NOTE]
> The cave biomes layers list will only use the first entry in this list to match a given y value.

### Biome Layer Entry format

- `{}`: The root tag.
  - `{}` **y_range**: The range at which to place this layer.
    - `I` **min**: Optional integer, the minimum y-range to place this layer at. Must be strictly less than **max**.
    - `I` **max**: Optional integer, the maximum y-range to place this layer at. 
  - `{}` **biomes**: A biome color provider containing information about this layer's biomes. See below for format.

> [!TIP]
> Having a layer use the special biome type `novoatlas:surface_biome` in its color provider will cause the generator to place the surface biome at that (x, z) position in the layer. 

### Biome Color Provider Format

- `{}`: The root tag. 
  - `"` **map**: The resource location of the biome map to use, must be a colour image in the registry `novoatlas/biome_map`.
  - `[]` **biomes**: A list that maps colors in the biome map image to actual biomes. Each color may ONLY APPEAR ONCE in this list! List entries are of the following format:
    - `{}`: The root tag.
      - `"` **biome**: The resource location of the biome this color maps to. 
      - `I` `"`: An 8-bit RGB color value, may be either an integer or a string. If an unquoted integer, then must be a decimal representation of the RGB color value. If a quoted string, then it must be a `#`-prefixed RGB color hex code. More formally, this string must match the regular expression `#[0-9a-fA-F]{6}`. That means a string must be of the form `#XXXXXX` where `X` is a hexadecimal digit.
