Some people might say that the Caged Mobs mod is too overpowered. Luckily one of the Caged Mobs' features comes to the rescue. To solve that problem, we just need to change some configs options. By doing so, modpack authors can play with the capabilities of the mod: whitelist or blacklist entities from use and items from being produced. For people with not enough RAM, Client Config can help to reduce lag.

# **Table of Contents**

***

* [Server Config](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#server-config)
    * [Disable hopping cages](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-hopping-cages)
    * [Single-use samplers](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#single-use-samplers)
    * [Cages speed](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#cages-speed)
    * [Entities blacklist](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#entities-blacklist)
    * [Entities whitelist](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#entities-whitelist)
    * [Item drops blacklist](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#item-drops-blacklist)
    * [Item drops whitelist](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#item-drops-whitelist)
    * [Disable DNA Samplers](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-dna-samplers)
    * [Disable Spawn Eggs](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-spawn-eggs)
    * [Need more control?](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#need-more-control)
* [Client Config](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#client-config)
    * [Disable environment rendering](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-environment-rendering)
    * [Disable entities rendering](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-entities-rendering)
    * [Disable growth rendering](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-growth-rendering)
    * [Disable upgrades' particles](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-and-configs#disable-upgrades-particles)

# **Server Config**

In single player, server config file is generated in the specific world save folder.
In the multiplayer, it is located in the configs folder.
***

### Disable hopping cages

`hoppingCagesDisabled` is a boolean value, by default set to `false`. If set to `true` it disables Hopping Cages' automatic harvest, making them work the same as the non-hopping variant.

### Single-use samplers

`singleUseSamplers` is a boolean value, by default set to `false`. If set to `true` all samplers will become single-use, meaning they will break after one use (extracting DNA into the cage) and need to be crafted again.

### Cages speed

`cagesSpeed` is a double value, by default set to 1.00. It sets the speed of all cages. The bigger the value the faster the cages will work. The value needs to be in the range between 0.01 and 100.00.

### Entities blacklist

`entitiesList` is a list of strings in a `modid:name` format, by default it's empty. To blacklist, a mob put its modid:name inside the list. Players will not be able to put entities from this list into cages nor sample them. To switch this list into a whitelist, set the `entitiesListInWhitelistMode` value to `true`.

Example use: with `["minecraft:pig", "minecraft:cow","minecraft:rabbit"]` as a value of `entitiesList`, vanilla pig, cow, and rabbit will be blacklisted and players will not be able to sample them and put inside the cages.

### Entities whitelist

`entitiesListInWhitelistMode` is a boolean value, by default set to `false`. If set to `true` the `entitiesList` list will be treated as a whitelist (only entities inside `entitiesList` will be available to sample and imprison).

Example use: when `entitiesListInWhitelistMode` value is set to true and `entitiesList` contains `["minecraft:pig", "minecraft:chicken"]` all entities will be blacklisted except vanilla pig and chicken.

### Item drops blacklist

`itemsList` is a list of strings in a `modid:name` format, by default it's empty. To blacklist an item put it's modid:name inside the list. Items in this list will not be able to be produced from cages, even if they are present in one or more recipes. To switch this list into a whitelist, set the `itemsListInWhitelistMode` value to `true`.

Example use: when `itemsList` contains `["minecraft:iron_ingot", "minecraft:gold_ingot", "minecraft:wither_rose"]` iron ingot, gold ingot and wither rose will not drop from any cage recipe.

### Item drops whitelist

`itemsListInWhitelistMode` is a boolean value, by default set to `false`. If set to `true` the `itemsList` list will be treated as a whitelist (only items inside 'itemsList' can drop from caged mobs).

Example use: when `itemsListInWhitelistMode` value is set to true and `itemsList` contains `["minecraft:iron_ingot"]` only iron ingots could be obtained from caged entities.

### Disable DNA Samplers
`disableSamplers` is a boolean value, by default set to `false`. If set to `true`, all samplers are disabled, requiring the player to use only the spawn eggs.

### Disable Spawn Eggs
`disableSpawnEggs` is a boolean value, by default set to `false`. If set to `true`, the ability to use spawn eggs on mob cages is disabled, requiring the player to use only the samplers.

### Need more control?

Are you still missing something that would make your life easier while adding Caged Mobs to your modpack? Any option or config that is missing? Write your ideas and feedback on my [Discord Server](https://discord.gg/V4ezDH45SZ)!

# **Client Config**

***

### Disable environment rendering

`disableEnvsRender` is a value, by default set to `false`. If set to `true` it disables environments rendering inside cages (no blocks render).

### Disable entities rendering

`disableEntitiesRender` is a value, by default set to `false`. If set to `true` it disables entities models rendering inside cages (no mobs render).

### Disable growth rendering

`disableGrowthRender` is a value, by default set to `false`. If set to `true` it disables rendering of different growth stages of entities and keeps the size of the entity inside the cage always the same (full-grown). Useful for taking screenshots.

### Disable upgrades' particles

`disableUpgradesParticles` is a value, by default set to `false`. If set to `true` it disables the particles that cage upgrades emit.