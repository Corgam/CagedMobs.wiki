Caged Mobs uses vanilla data pack system, with predefined json files to add all supported entities and environments. You can create and share your own data packs to add new or alter the mod. As a mod developer, you can also add built-in support for Caged Mobs by using your mod's data foler.

### **Table of Contents**
***

* Entities
* Environments


### **Entities**

***

`
    {
	"type": "cagedmobs:mob_data",
	"entity": "minecraft:pig",
	"samplerTier": 1,
	"environments": ["farm"],
	"growTicks": 1100,
	"results": [
		{
			"chance": 0.8,
				"output": {
					"item": "minecraft:porkchop"
				},
				"output_cooked": {
					"item": "minecraft:cooked_porkchop"
				},
				"minAmount": 1,
				"maxAmount": 3
		}
	]	
    }
`

### **Environments**
***