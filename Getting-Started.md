# Getting Started

## How to Create a NovoAtlas Dimension

1. Create or find a grayscale height map. To create maps, I would highly recommend using [WorldPainter](https://www.worldpainter.net/), as it is purpose-built for Minecraft map making and has an option to export a height map. You can also get heightmaps of Earth from a variety websites, here's a few that I've found (though not tested with NovoAtlas):
  * https://tangrams.github.io/heightmapper/
  * https://visibleearth.nasa.gov/images/73934/topography
  * https://heightmap.skydark.pl/ (Requires a Mapbox API key)
2. Create a copy of the map and paint over it with whatever colours you like. each colour corresponds to a different biome. do not mix or blend the colours. Save this image with 8-bit RGBA encoding. 
3. Create a datapack and add these images to it, you can either copy the example datapack or make one from scratch yourself.

The easiest way to create a NovoAtlas datapack is to copy an Avila example back from this repo's [releases page](https://www.github.com/TheDeathlyCow/novoatlas/releases) and replace the height and biome maps with your own. Remember that the height map and biome map images must all have *exactly* the same dimensions, using images with varying dimensions is not supported and will probably result in strange behaviour. 

> [!NOTE]
> All of the example datapacks use the custom dimension `avila-example:avila` for the world. To go to this dimension once you've created a world, enable cheats and use the command `/execute in avila-example:avila run tp @s ~ ~ ~` teleport there!  

## Modifying a NovoAtlas Dimension

> [!IMPORTANT]
> Modifying dimensions requires that you already know how to configure datapacks. If you have never done this before, the [Minecraft Wiki](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) has a basic overview (there are also tutorials on YouTube).

You can of course, create or modify a NovoAtlas by yourself too. This is mainly done through the new datapack registry `novoatlas/map_info`. The full format of map info objects can be found on the [[formats page|Formats]]. The height map and biome map images have separate registries, `novoatlas/heightmap` and `novoatlas/biome_map` respectively. 

Once you have your map info, you will need to create or modify a dimension. The actual generation of the map is done with a custom chunk generator and custom biome source. The format of these objects can be found on the [[formats page|Formats]].

## Examples

<details>
<summary>A custom dimension definition</summary>

```json
{
    "type": "minecraft:overworld",
    "generator": {
        "type": "novoatlas:image_map",
        "map_info": "avila-example:avila",
        "settings": "minecraft:overworld",
        "underground_density_function": "novoatlas:caves",
        "enable_carvers": true,
        "biome_source": {
            "type": "novoatlas:color_map",
            "map_info": "avila-example:avila",
            "default_biome": "minecraft:the_void"
        }
    }
}
```

</details>

<details>
<summary>Map info definition</summary>

```json
{
    "starting_y": 6,
    "horizontal_scale": 1,
    "vertical_scale": 1,
    "height_map": "avila-example:avila",
    "surface_biomes": {
        "map": "avila-example:avila",
        "biomes": [
            {
                "biome": "minecraft:plains",
                "color": "#6D923D"
            },
            {
                "biome": "minecraft:beach",
                "color": "#C4B058"
            }
        ]
    }
}
```

</details>
