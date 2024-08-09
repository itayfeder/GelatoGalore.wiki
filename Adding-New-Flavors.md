# How to add a new flavor
Gelato Galore allows other mod-makers, datapack makers, server owners and modpack makers to add new ice cream flavors! This feature allows mod makers to add ice cream in flavors from their mod, or modpack and server owners to create fun compatibility between mods.

To create a new flavor, you need a datapack and a resource pack. Specifically, you need the following files:
* **[Datapack, Required]** Flavor file. This file creates the basic flavor, and controls its color and effects.
* **[Datapack, Optional]** Recipe file, for the syrup's recipe.
* **[Resource Pack, Optional]** Lang file, for the flavor's name translation.

## The flavor file
The flavor file is a json file, that will be placed in the following folder `/data/<your ID>/gelato_galore/flavors/<yourflavor>.json`

The file can have the following entries:
| Entry | Required | Default Value | Description |
| --- | --- | --- | --- |
| name | True | - | The flavor's id. This id will be used in the recipe and translation names. |
| color | False | 0 | The flavor's color in a decimal format. This will control how the flavor looks like in the cauldron and on the ice cream.
| patternId | False | 0 (Plain) | The pattern that this flavor's ice cream will follow. The following patterns are supported:<br>**0**: Plain<br>**1**: Spots |
| patternColor | False | Same as 'color' | The pattern's color. Patterns can have different colors than their base color. The pattern color will have no effect if 'patternId' is 0. |
| requiredMods (V1.1 forward) | False | An empty list | A list of mod IDs. The flavor will only load if one of the mods in this list is loaded. By default, the flavor will load no matter the loaded mods. |
| effectInstance | False | null | This entry controls the effect that the ice cream will grant the player. The entry contains the following entries: 'effect', 'duration', and 'amplifier'. |
| effect | False | null | The effect that the ice cream will grant the player. This entry is placed inside the 'effectInstance' entry. |
| duration | False | 900 (45 seconds) | The duration of the effect that the ice cream will grant the player. This entry is placed inside the 'effectInstance' entry. | 
| amplifier | False | 0 | The level of the effect that the ice cream will grant the player. This entry is placed inside the 'effectInstance' entry. |

Below is an example of the flavor file for the chocolate flavor:
```
{
    "name": "chocolate",
    "color": 13269596,
    "effectInstance": {
	"effect": "minecraft:speed",
	"duration": 900,
	"amplifier": 0
    }
}
```

## The recipe
For the syrups recipe, you need a normal recipe file, which creates the `gelato_galore:syrup` item.
If the recipe's result is your flavor, you need to give it special NBT, like the following:
```
  "result": {
    "item": "gelato_galore:syrup",
    "nbt": "{Filling:\"gelato_galore:chocolate\"}"
  }
```

## The language file.
The language entry for flavors uses the same format: `flavor.<the flavor's name>`. For example:
```
{
    "flavor.chocolate": "Chocolate"
    "gelato_galore.ice_cream.chocolate": "Chocolate Ice Cream",
}
```