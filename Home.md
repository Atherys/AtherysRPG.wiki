# AtherysRPG

The AtherysRPG plugin aims to completely rework the way player progression works in Minecraft, by enhancing it with various RPG elements and mechanics. 

In order for someone to make full use of this plugin, they should really consider what they want out of an RPG experience. This is because working with the AtherysRPG plugin majorly consists of making and tweaking configurations. Most features are implemented such that they attempt to blend in seamlessly with the overall gameplay of a vanilla Minecraft server, with very few commands requiring to be used by the actual player. 

Each of the different cornerstones of the RPG plugin is explained in the below articles:

* [Damage](https://github.com/Atherys-Horizons/AtherysRPG/wiki/Damage)
* [Attributes](https://github.com/Atherys-Horizons/AtherysRPG/wiki/Attributes)
* [Items](https://github.com/Atherys-Horizons/AtherysRPG/wiki/Items)
* [Mobs](https://github.com/Atherys-Horizons/AtherysRPG/wiki/Mobs)
* [Skills](https://github.com/Atherys-Horizons/AtherysRPG/wiki/Skills)

## General Overview

In general, the RPG plugin implements the following basic gameplay loop:

1. Players earn experience ( by killing mobs, as quest rewards ( see: AtherysQuests ), or by whatever other means implemented by the server administrators )
2. Players spend this earned experience on Attributes or Skills ( the same experience is used for both. This present the player with the choice of either improving their attributes, or picking up more skills, which may not be as powerful due to the player's underdeveloped attributes )

Through their use of custom RPG items, players may additionally boost their character's attributes. See more in the Items article. 

## Installation

1. Install AtherysCore ( drag and drop the jar into your mods folder )
2. Install AtherysSkills ( same as AtherysCore )
2. Install AtherysRPG ( same as AtherysCore )
3. Done! 

## Commands & Permissions
| Aliases                   | Permission                    | Description                                                         |
|---------------------------|-------------------------------|---------------------------------------------------------------------|
| `/attributes`, `/attribs` | `atherysrpg.attributes.base`  | View own attributes                                                 |
| `/attributes reset`       | `atherysrpg.attributes.reset` | Reset own attributes ( and refund experience spent on attributes )  |
| `/experience`, `/xp`      | `atherysrpg.experience.base`  | View own experience                                                 |
| `/skills`                 | `atherysrpg.skills.base`      | Displays own skills                                                 |
| `/skills pick`            | `atherysrpg.skills.pick`      | Unlocks a new skill, if you have a link to it and enough experience |
| `/skills remove`          | `atherysrpg.skills.remove`    | Removes a skill from own list of skills                             |
| `/skills reset`           | `atherysrpg.skills.reset`     | Reset own skills and returns the spent experience                   |

### Admin Commands

| Aliases                                                | Permission                      | Description                                 |
|--------------------------------------------------------|---------------------------------|---------------------------------------------|
| `/attributes add <player> <attributeType> <amount>`    | `atherysrpg.attributes.add`     | Add attributes to another player            |
| `/attributes remove <player> <attributeType> <amount>` | `atherysrpg.attributes.remove`  | Remove attributes from another player       |
| `/attributes enchant <attributeType> <amount>`         | `atherysrpg.attributes.enchant` | Add attributes to the currently held item   |
| `/experience add <player> <amount>`                    | `atherysrpg.experience.add`     | Add experience to another player            |
| `/exerience remove <player> <amount>`                  | `atherysrpg.experience.remove`  | Remove experience from another player       |
| `/spawnitem <item> [player] <quantity>`                         | `atherysrpg.spawnitem`          | Spawn an item as configured |

## Configuration