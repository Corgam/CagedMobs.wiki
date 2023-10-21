Caged Mobs uses a vanilla data pack system, with predefined JSON files to add all supported entities and environments. You can create and share your own data packs to add new content or alter the mod. As a mod developer, you can also add built-in support for Caged Mobs by using your mod's data folder.

For more examples look into the `.../src/main/resources/data` folder inside this Caged Mobs' repository.

# **Table of Contents**
***

* [Entities](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#entities)
    * [Results (loot table)](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#results)
    * [Adding or removing drops from an existing entity](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#adding-or-removing-drops-from-existing-entities)
    * [Waterlogged cage requirement for aquatic entities](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#waterlogged-cage-requirement-for-aquatic-entities)
* [Environments](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#environments)
* [Creating your own datapack](https://github.com/Corgam/CagedMobs/wiki/Datapack-support#creating-your-own-datapack)


# **Entities**

***
Entities JSON are used to add support for an entity, so it can be sampled with a DNA Sampler and put inside a cage.
As an example of how to add your own new entity, I will use an already-supported chicken from vanilla Minecraft:

```json
    {
	"type": "cagedmobs:mob_data",
	"entity": "minecraft:chicken",
        "conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "cagedmobs"
		}
	],
	"samplerTier": 1,
	"environments": ["farm"],
	"growTicks": 1200,
	"results": [
		{
			"chance": 0.5,
			"output": {
				"item": "minecraft:feather"
			},
			"minAmount": 1,
			"maxAmount": 2
		},
		{
			"chance": 0.8,
				"output": {
					"item": "minecraft:chicken"
				},
				"output_cooked": {
					"item": "minecraft:cooked_chicken"
				},
				"minAmount": 1,
				"maxAmount": 1
		},
		{
			"chance": 0.4,
			"output": {
				"item": "minecraft:egg"
			},
			"minAmount": 1,
			"maxAmount": 1
		}
	]
	
    }
```

Where:

* **type** - it represents the type of the recipe, leave it as "cagedmobs:mob_data" to add a new entity.

* **conditions** - used by Forge. The only thing that needs to be changed is the **modid** inside it. Replace it with the mod ID for which your entity JSON is written.

* **entity** - it shows the registry key path for the entity. The first part before the colon is a mod id and the second part is the entity registry key. In our chicken example "minecraft:chicken", "minecraft" is a mod id for vanilla Minecraft, and "chicken" is a registry key for the entities registry.

* **samplerTier** - it says which tier of DNA Sampler is needed to sample this entity. Currently, 3 tiers are supported. Tier 1 - Iron DNA Sampler, 2 - Diamond DNA Sampler, and Tier 3 - Netherite DNA Sampler. Our chicken is not picky, it can be sampled by tier 1.

* **environments** - is a list of cage environments in which this entity can live, for a full list of available environments look through environments jsons. For example, our chicken can only live in a "farm" environment. We can set two or more envionments by adding a comma: ["farm", "nether"].

* **growTicks** - how many ticks it will take to fully grow the entity inside the cage. Drops from our chicken can be collected after 1100 Minecraft ticks.

* **results** - is a list of drops (loot), which the entity can drop. Let's once again look at our chicken. It has 3 different items: a feather, chicken (as a meat) and an egg. Each of them has a percentage **chance** for a roll, a **minAmount** and **maxAmount** which represent the range of how many copies of a given item it will drop, and **output** representing the ItemStack object.

### Results

- To implement an alternative cooked item with **Cooking Upgrade** just add **output_cooked** field as in our chicken example above.

- If you want a drop to be only available with **Lighting Upgrade** add the **lightning** field with true value as in the creeper example below.

- The same goes for the **Arrow Upgrade**, add a field **needsArrow** with true value if you want the drop to be only available in cages with Arrow Upgrade, as in the creeper example below.

- For the item to roll a random durability value when dropped add the **randomDurability** field with true value to a specific loot object.

- For the item to contain NBT data, add a **nbtName** field with the name of the NBT and a **nbtData** with the value of the NBT to a specific loot object.

Example of a vanilla creeper:
```json
    {
	"type": "cagedmobs:mob_data",
        "conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "cagedmobs"
		}
	],
	"entity": "minecraft:creeper",
	"samplerTier": 2,
	"environments": ["cave"],
	"growTicks": 1200,
	"results": [
		{
			"chance": 0.75,
			"output": {
				"item": "minecraft:gunpowder"
			},
			"minAmount": 1,
			"maxAmount": 2
		},
		{
			"lightning": true,
			"chance": 0.05,
				"output": {
					"item": "minecraft:creeper_head"
				},
				"minAmount": 1,
				"maxAmount": 1
		},
		{
			"needsArrow": true,
			"chance": 0.005,
			"output": {
				"item": "minecraft:music_disc_13"
			},
			"minAmount": 1,
			"maxAmount": 1
		}
	]
    }
```

### Adding or removing drops from existing entities:
In some cases, you don't want to add a whole new entity, but instead, you just want to add a new loot to an already existing one.
It is also really easy to do it. Create a JSON recipe file of type cagedmobs:additional_loot_data. Here is an example, it adds a tallow item from Quark as a drop to an already existing pig recipe:

```json
    {
	"type": "cagedmobs:additional_loot_data",
	"conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "quark"
		}
	],
	"entity": "minecraft:pig",
	"results": [
		{
			"chance": 0.4,
			"output": {
				"item": "quark:tallow"
			},
			"minAmount": 1,
			"maxAmount": 3
		}
	]

    }
```

Where:

* **type** - it represents the type of the recipe, leave it as "cagedmobs:additional_loot_data".

* **conditions** - used by Forge. The only thing that needs to be changed is the **modid** inside it. Replace it with an ID of the mod from which the entity is from. You can also add multiple conditions, in case where you want to add a drop from one mod to the entity from another mod.

* **entity** - it shows the registry key path for an entity. The first part before the colon is a mod id and the second part is the entity registry key. In our example "minecraft:pig", "minecraft" is a mod id for vanilla Minecraft, and "pig" is a registry key for the entities registry.

* **results** - is a list of drops, which will be added to an already existing entity. Here we add one new drop: tallow from quark with a 40% chance of dropping with quantity from 1 to 3. You can also use cage upgrades here, as described in the section above.

* **removeFromEntity** (optional) - if set to true, instead of adding new loot, the JSON file will remove loot from an already existing entity.

### Waterlogged cage requirement for aquatic entities

In the new version of Caged Mobs, cages can be now waterlogged and all aquatic entities require a waterlogged cage to grow. If you want to add a custom entity that also requires a waterlogged cage, you can just simply add a "requiresWater" value set to true to the JSON file, as in the vanilla Cod example below:

```json
{
	"type": "cagedmobs:mob_data",
	"conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "cagedmobs"
		}
	],
	"entity": "minecraft:cod",
	"samplerTier": 1,
	"environments": ["sand"],
	"growTicks": 1200,
	"requiresWater": true,
	"results": [
		{
			"chance": 0.7,
				"output": {
					"item": "minecraft:cod"
				},
				"output_cooked": {
					"item": "minecraft:cooked_cod"
				},
				"minAmount": 1,
				"maxAmount": 1
		},
		{
			"chance": 0.05,
				"output": {
					"item": "minecraft:bone_meal"
				},
				"minAmount": 1,
				"maxAmount": 1
		}
	]
	
}
```

# **Environments**
***

Environments JSON are used to add a new cage environment for entities to live in.
As an example of how to add your own environment, I will use an already supported farm environment:

```json
    {
	"type": "cagedmobs:env_data",
	"conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "cagedmobs"
		}
	],
	"input": {
		"item": "minecraft:hay_block"
	},
	"render": "minecraft:hay_block",
	"growModifier": 1.0,
	"categories": ["farm"]
    }
```

Where:

* **type** - it represents the type of the recipe, leave it as "cagedmobs:env_data" to add a new environment.
* **conditions** - used by Forge. The only thing that needs to be changed is the **modid** inside it. Replace it with the mod ID for which your environment is written.
* **input** - it represents which item needs to be right-clicked on the cage to set up this environment. In our farm example, the player needs to right-click the cage with a hay block.
* **render** - specifies which block the cage needs to render on the floor of the cage.
* **growModifier** - modifies the growth rate of entities in the cage with this environment (1.0 by default). Bigger number = faster growth.
* **categories** - is a list of strings, which contains all the environment categories that the entity can live in. In other words, each entity recipe has a **environments** list, that specifies which environments an entity can live in.

# **Creating your own datapack**
***

If you want to experiment with creating your own datapacks you can find a lot of content on the Internet about it, but for people that want to just start creating them straight away, here is a short (non-comprehensive) description of how to do it.
Just keep in mind, that there might be better ways to do it. I recommend looking it up first for yourself.

1. First go to your Minecraft folder if you are on singleplayer and to your server folder if you want to create a datapack for a multiplayer server.

2. Next, find your saves folder, and inside of it find the folder for the world you want the datapack to work in. (For multiplayer just find the world folder).

3. Go to your datapacks folder and create a new folder with your datapack's name. 

    Here is how the file path should look like on singleplayer:
    `<Path to your Minecraft folder>\saves\<Your world folder>\datapacks\<Folder with your datapack's name>`

    And here is how it should look in multiplayer:
    `<Path to your server folder>\<Your world folder>\datapacks\<Folder with your datapack's name>`

4. Inside your datapack's folder create a new file and a new folder. The file should be called "pack.mcmeta" and the folder should be called "data".

5. Inside the pack.mcmeta file write:

```json
    {
	"pack":{
		"pack_format": 6,
		"description": "Your datapack's description."
	}
    }
```

For versions of Minecraft 1.17 and above, change the pack_format field to value 7.

6. Inside the "data" folder, create "cagedmobs" folder and in it create a "recipes" folder. You should have something like this:

    `data\cagedmobs\recipes`

7. In the recipes folder you can put your JSON files containing new entities, environments or additional loot. Another option is to subdivide the recipes folder into more folders, for example, one for entities, and one for environments, and put JSON files inside of them (the names of the JSON files SHOULD NOT contain any capital letters!).

In addition, here is a link from the official Minecraft wiki about datapacks:
https://minecraft.fandom.com/wiki/Tutorials/Installing_a_data_pack
