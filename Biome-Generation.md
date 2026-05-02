# Introduction
Biomes generate using five noise maps. The five maps are called continentalness, temperature, humidity, erosion, and weirdness. We will break down what these values do and what we have for ranges for each set in this post. We will also go over generation for biomes here as well.

# How Generation Works
1. First terrain is generated this is through biome config files and the desired ranges for each biome.
2. Once that the terrain is placed foliage tiles are placed.
3. Then object are placed for trees then plants.

# Constant Ranges
## Biome Continental Range
Also known as continentalness, this noise value controls the distance inland a given biome is. The noise generates a noise map for each tile then using a constant variable the type of terrain is decided with other noise variables in mind. Below are the exact values of the noise for continentalness.

- Biomes with low elevation would have low values.
- Biomes with high elevation would have low values.

| Dictionary Name | Dictionary Value | Config Versions |
| --- | --- | --- |
| min_continentalness | -1.0 | 1.0+ |
| deep_ocean | -0.98 | 1.0+ |
| ocean| -0.96 | 1.0+ |
| coastal_ocean | -0.94 | 1.0+ |
| beach | -0.90 | 1.0+ |
| coast | -0.15 | 1.0+ |
| inland | 0.20 | 1.0+ |
| midland | 0.50 | 1.0+ |
| mountains | 0.80 | 1.0+ |
| max_continentalness | 1.0 | 1.0+ |

## Biome Temperature Range
This range controls the biomes temperature maps, cold biomes being negative values hot biomes being positive values.
- Arctic biomes would have low values.
- Deserts would have high values.

| Dictionary Name | Dictionary Value | Config Versions |
| --- | --- | --- |
| min_temperature | -1.0 | 1.0+ |
| freezing | -0.65 | 1.0+ |
| cold | -0.35 | 1.0+ |
| warm | 0.0 | 1.0+ |
| hot | 0.35 | 1.0+ |
| burning | 0.65 | 1.0+ |
| max_temperature | 1.0 | 1.0+ |

## Biome Humidity Range
This range controls the biomes wetness maps negative values being dry and positive values being wet.
- Deserts would have low values.
- Jungles would have high values.

| Dictionary Name | Dictionary Value | Config Versions |
| --- | --- | --- |
| min_humidity | -1.0 | 1.0+ |
| arid | -0.65 | 1.0+ |
| dry | -0.35 | 1.0+ |
| temperate | 0.0 | 1.0+ |
| wet | 0.35 | 1.0+ |
| saturated | 0.65 | 1.0+ |
| max_humidity | 1.0 | 1.0+ |

## Biome Humidity Range
This range controls the biomes how steep the terrain should be, on a 2D scale this would be mainly used for biomes like mountains or plains.
- Mountains would have low values.
- Plains would have high values.

| Dictionary Name | Dictionary Value | Config Versions |
| --- | --- | --- |
| min_erosion | -1.0 | 1.0+ |
| mountains | -0.65 | 1.0+ |
| cliffs | -0.35 | 1.0+ |
| hills | 0.0 | 1.0+ |
| uneven | 0.35 | 1.0+ |
| flat | 0.65 | 1.0+ |
| max_erosion | 1.0 | 1.0+ |

## Biome Weirdness Range
This range controls the biomes variation, for example not all biomes may have a specific type, oak forests may have maybe like oak mushroom forest. So this value is mainly used to control separation of the biomes to allow better generation separation between different kinds of biomes with the other four ranges being the same or similar.

- Mainly used for separation of similar biomes.

| Dictionary Name | Dictionary Value | Config Versions |
| --- | --- | --- |
| min_weird | -1.0 | 1.0+ |
| vary_unweird | -0.65 | 1.0+ |
| unwierd | -0.35 | 1.0+ |
| normal | 0.0 | 1.0+ |
| wierd | 0.35 | 1.0+ |
| vary_weird | 0.65 | 1.0+ |
| max_weird | 1.0 | 1.0+ |



# Modding
## Biome Files
Folder location: ``saves/<save_folder>/mods/<namespace>/biomes/file.json``

Custom biomes can be generated or even base game files configured using a simple json format. The Dictionary Names above are used for the values. Keys control the min and max range where the biome can generate. The version allows for config files to be updated if the value changes or file is missing.
There is also a assigned terrain type value which is the tile used for generation.

### Example Config
```json
[
	{
		"key": "version",
		"value": 1.0
	},
	{
		"key": "tile_name",
		"value": "sand"
	},
	{
		"key": "min_continentalness",
		"value": "coastal_ocean"
	},
	{
		"key": "max_continentalness",
		"value": "midland"
	},
	{
		"key": "min_temperature",
		"value": "hot"
	},
	{
		"key": "max_temperature",
		"value": "max_temperature"
	},
	{
		"key": "min_humidity",
		"value": "min_humidity"
	},
	{
		"key": "max_humidity",
		"value": "max_humidity"
	},
	{
		"key": "min_erosion",
		"value": "min_erosion"
	},
	{
		"key": "max_erosion",
		"value": "max_erosion"
	},
	{
		"key": "min_weirdness",
		"value": "min_weird"
	},
	{
		"key": "max_weirdness",
		"value": "max_weird"
	}
]
```
