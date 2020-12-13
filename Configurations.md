The AtherysRPG plugin provides several configurations which can be used to tweak the experience for players to no end. Here you will find annotated example configurations, with comments explaining the purpose of each configuration node:

# config.conf

This is the main AtherysRPG configuration file, and is responsible for tweaking the overall experience.

```python
# The maximum amount of any one attribute a player can have
attribute-max=99.0

# The minimum amount of any one attribute a player can have
attribute-min=0.0

# How much experience players are allowed to spend on attributes
attribute-spending-limit=100000.0

# How much is costs to add a single point of an attribute
attribute-upgrade-cost=100.0

# How mcuh experience palyers are allowed to spend on skills
skill-spending-limit=100000.0

# The maximum amount of unspent experience a player can have stored
experience-max=100000.0

# The minimum amount of unspent experience a player can have stored
experience-min=0.0

# The maximum amount of experience a player can spend overall.
experience-spending-limit=100000.0

# How much experience a player starts with
experience-start=0.0

# Definitions for damage type calculations. Refer to Damage article for more information
damage-production-calculations {
    "atherys:ballistic"="CLAMP(SOURCE_DEX, 1.0, 15.0)"
    "atherys:blunt"="CLAMP(SOURCE_CON, 1.0, 15.0)"
    "atherys:pierce"="CLAMP(SOURCE_DEX, 1.0, 15.0)"
    "atherys:slash"="CLAMP(SOURCE_STR, 1.0, 15.0)"
    "atherys:stab"="CLAMP(SOURCE_STR, 1.0, 15.0)"
    "atherys:unarmed"="CLAMP(SOURCE_INT, 1.0, 15.0)"
}

# Which damage type to deal if no damage type could be linked to the item held by the player
default-melee-damage-type="atherys:unarmed"

# Which damage type to deal if no damage type could be linked to the item held by the player ( for ranged damage, when the damage comes from projectiles like arrows )
default-ranged-damage-type="atherys:pierce"

# Whether to display the root skill when viewing the skill graph. Refer to Skills article for more information
display-root-skill=true

# How much damage to deal to the player when the source of the damage is envrionmental. Configured by damage type, refer to https://jd.spongepowered.org/7.3.0/org/spongepowered/api/event/cause/entity/damage/DamageTypes.html for possible values
environmental-damage-calculations {
    "minecraft:fall"="(20*(DISTANCE-3))*(1-SOURCE_DEX*0.004)"
    "minecraft:drown"="50"
    "minecraft:suffocate"="25"
    "minecraft:fire"="25*(100/(100+SOURCE_MAGICRES))"
    "minecraft:magma"="15*(100/(100+SOURCE_MAGICRES))"
    "minecraft:hunger"="35"
}

# Experession to calculate the maximum health of a player
health-limit-calculation="100.0 + SOURCE_CON * 1.5"

# Expression to calculate how much health a player regenerates per health regen tick
health-regen-calculation="1.33 * SOURCE_CON"

# How often to trigger the health regen tick. 1 tick = 20ms
health-regen-duration-in-ticks=1

# Map for assigning different damage-production-calculations to item types. If the player is holding an item of that type in their hand at the time of dealing the damage, the corresponding damage calculation will be used to calculate the final damage amount.
item-damage-types {
    "minecraft:air"="atherys:unarmed"
    "minecraft:diamond_axe"="atherys:slash"
    "minecraft:diamond_hoe"="atherys:blunt"
    "minecraft:diamond_pickaxe"="atherys:stab"
    "minecraft:diamond_shovel"="atherys:blunt"
    "minecraft:diamond_sword"="atherys:stab"
    "minecraft:golden_axe"="atherys:slash"
    "minecraft:golden_hoe"="atherys:blunt"
    "minecraft:golden_pickaxe"="atherys:stab"
    "minecraft:golden_shovel"="atherys:blunt"
    "minecraft:golden_sword"="atherys:stab"
    "minecraft:iron_axe"="atherys:slash"
    "minecraft:iron_hoe"="atherys:blunt"
    "minecraft:iron_pickaxe"="atherys:stab"
    "minecraft:iron_shovel"="atherys:blunt"
    "minecraft:iron_sword"="atherys:stab"
    "minecraft:stone_axe"="atherys:slash"
    "minecraft:stone_hoe"="atherys:blunt"
    "minecraft:stone_pickaxe"="atherys:blunt"
    "minecraft:stone_shovel"="atherys:blunt"
    "minecraft:stone_sword"="atherys:slash"
    "minecraft:wooden_axe"="atherys:blunt"
    "minecraft:wooden_hoe"="atherys:blunt"
    "minecraft:wooden_pickaxe"="atherys:blunt"
    "minecraft:wooden_shovel"="atherys:blunt"
    "minecraft:wooden_sword"="atherys:blunt"
}

# Map for assigning different damage-production-calculations to projectile types. For possible values, consult with https://jd.spongepowered.org/7.3.0/org/spongepowered/api/entity/EntityTypes.html
projectile-damage-types {
    "minecraft:arrow"="atherys:pierce"
}

# Expression to calculate how much magical damage will be mitigated based on the receiving entity's attributes. Magical damage is only dealt by skills
magical-damage-mitigation-calculation="1.33 * SOURCE_INT"

# Which items, when equipped in the player's main hand, will contribute to that player's attribute totals
mainhand-item-types=[
    "minecraft:iron_hoe",
    "minecraft:iron_sword",
    "minecraft:stone_hoe",
    "minecraft:bow"
]

# If using AtherysParties integration, this will limit the distance at which players in the same party will be awarded experience for a kill
max-reward-distance=30.0

# Which items, when equipped in the player's off-hand, will contribute to that player's attribute totals
offhand-item-types=[
    "minecraft:shield"
    "minecraft:shears"
]

# Expression to calculate how much magical damage will be mitigated based on the receiving entity's attributes.
physical-damage-mitigation-calculation="1.33 * SOURCE_CON"

# If keepInventory gamerule is active, this can be used to override it, in the case of a player-vs-player kill
players-keep-inventory-on-pvp=false

# Expression for calculating maximum resource amount a player can have. See Skills article for more information
resource-limit-calculation="100.0 + SOURCE_INT * 1.5"

# Expression for calculating how much resource a player will regenerate per tick. Tick duration is configured separately in the AtherysSkills configuration.
resource-regen-calculation="1.33 * SOURCE_INT"

# When casting a skill, this radius defined how far away another player must be before they stop seeing the skill casting messages
skill-message-distance=25.0
```