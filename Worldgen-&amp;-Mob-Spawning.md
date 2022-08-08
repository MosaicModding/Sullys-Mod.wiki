As of Minecraft 1.19 the Worldgen and Mob Spawning is defined via Json files. <br/>

## Ore generation
Ore generation is split into 3 files Configured Feature files, Placed Feature file and Biome Modifier files <br/>

### Jade Ore
- Configured Feature files: <br/>
• Here is the `Jade Ore` Feature itself defined, you can find the file [here](https://github.com/Uraneptus/Sullys-Mod/blob/1.19.x/src/generated/resources/data/sullysmod/worldgen/configured_feature/jade_ore.json). <br/>

- Placed Feature files: <br/>
• Here is defined how `Jade Ore` is placed in the world, so things like the spawn range etc, you can find the file [here](https://github.com/Uraneptus/Sullys-Mod/tree/1.19.x/src/generated/resources/data/sullysmod/worldgen/placed_feature/jade_ore.json). <br/>

- Biome Modifier files: <br/>
• Here is defined in which Biomes `Jade Ore` can generate, you can find the file [here](https://github.com/Uraneptus/Sullys-Mod/blob/1.19.x/src/generated/resources/data/sullysmod/forge/biome_modifier/jade_ore.json). <br/>
• This Biome Modifier makes use of the `jade_generates_in` tag to define the Biome `Jade Ore` can spawn in. <br/>
You can read more about Biome Tags [here](https://github.com/Uraneptus/Sullys-Mod/wiki/Tags#biome-tags).

## Mob Spawning
For Mob Spawning only Biome Modifiers are used

### Tortoise Spawning
- A Biome Modifier is used to define how the `Tortoise` will spawn in the world, you can find the file [here](https://github.com/Uraneptus/Sullys-Mod/blob/1.19.x/src/generated/resources/data/sullysmod/forge/biome_modifier/tortoise.json). <br/>
• This Biome Modifier makes use of the `tortoises_spawn_in` tag to define the Biome in which the `Tortoise` can spawn. <br/>
You can read more about Biome Tags [here](https://github.com/Uraneptus/Sullys-Mod/wiki/Tags#biome-tags).

### Lanternfish Spawning
- A Biome Modifier is used to define how the `Lanternfish` will spawn in the world, you can find the file [here](https://github.com/Uraneptus/Sullys-Mod/blob/1.19.x/src/generated/resources/data/sullysmod/forge/biome_modifier/lanternfish.json). <br/>
• This Biome Modifier makes use of the `lanternfish_spawn_in` tag to define the Biome in which the `Lanternfish` can spawn. <br/>
You can read more about Biome Tags [here](https://github.com/Uraneptus/Sullys-Mod/wiki/Tags#biome-tags).