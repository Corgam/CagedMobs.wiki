Some people might say that Caged Mobs mod is too overpowered. Luckly one of the Caged Mobs' feature comes to rescue. To solve that problem, we just need to change some configs options. By doing so, modpack authors can play with the capabilities of the mod: whitelist or blacklist entities from use and items from being produced. For people with not enough RAM, Client Config can help to reduce lag.

# **Table of Contents**

***

* [Server Config](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-%28Configs%29#server-config)
    * [Disable hopping cages]()
    * [Entities blacklist]()
    * [Entities whitelist]()
    * [Item drops blacklist]()
    * [Item drops whitelist]()
    * [Need more control?]()
* [Client Config](https://github.com/Corgam/CagedMobs/wiki/Modpacks-support-%28Configs%29#client-config)
    * [Disable environment rendering]()
    * [Disable entities rendering]()
    * [Disable growth rendering]()
    * [Disable upgrades' particles]()

# **Server Config**

***

### Disable hopping cages

`hoppingCagesDisabled` is a value, by default set to `false`. If set to `true` it disables Hopping Cages' automatic harvest, making them work the same as the non-hopping variant.

### Entities blacklist

`entitiesList` is a list of strings in a `modid:name` format, by default it's empty. To blacklist a mob put it's modid:name inside the list. Players will not be able to put entities from this list into cages nor sample them. To switch this list into a whitelist, set the `entitiesListInWhitelistMode` value to `true`.

Example use: with `["minecraft:pig", "minecraft:cow","minecraft:rabbit"]` as a value of `entitiesList`, vanilla pig, cow and rabbit will be blacklisted and players will not be able to sample them and put inside the cages.

### Entities whitelist

`entitiesListInWhitelistMode` is a value, by default set to `false`. If set to `true` the `entitiesList` list will be treated as a whitelist (only entities inside `entitiesList` will be available to sample and imprison).

Example use: when `entitiesListInWhitelistMode` value is set to true and `entitiesList` contains `["minecraft:pig", "minecraft:chicken"]` all entities will be blacklisted except vanilla pig and chicken.

### Item drops blacklist

`itemsList` is a list of strings in a `modid:name` format, by default it's empty. To blacklist an item put it's modid:name inside the list. Items in this list will not be able to be produced from cages, even if they are present in one or more recipes. To switch this list into a whitelist, set the `itemsListInWhitelistMode` value to `true`.

Example use: when `itemsList` contains `["minecraft:iron_ingot", "minecraft:gold_ingot", "minecraft:wither_rose"]` iron ingot, gold ingot and wither rose will not drop from any cage recipe.

### Item drops whitelist

`itemsListInWhitelistMode` is a value, by default set to `false`. If set to `true` the `itemsList` list will be treated as a whitelist (only items inside 'itemsList' can drop from caged mobs).

Example use: when `itemsListInWhitelistMode` value is set to true and `itemsList` contains `["minecraft:iron_ingot"]` only iron ingots could be obtained from caged entities.

### Need more control?

Are you still missing something that would make your life easier while adding Caged Mobs to your modpack? Some option or config that is missing? Write your ideas and feedback on my [Discord Server](https://discord.gg/V4ezDH45SZ)!

# **Client Config**

***

### Disable environment rendering

`disableEnvsRender` is a value, by default set to `false`. If set to `true` it disables environments rendering inside cages (no blocks render).

### Disable entities rendering

`disableEntitiesRender` is a value, by default set to `false`. If set to `true` it disables entities models rendering inside cages (no mobs render).

### Disable growth rendering

`disableGrowthRender` is a value, by default set to `false`. If set to `true` it disables rendering of different growth stages of entities and keeps the size of the entity inside the cage always the same (full grown). Useful for taking screenshots.

### Disable upgrades' particles

`disableUpgradesParticles` is a value, by default set to `false`. If set to `true` it disables the particles that cage upgrades emit.