# Index
* [B](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#b)
* [C](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#c)
* [D](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#d)
* [E](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#e)
* [H](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#h)
* [I](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#i)
* [J](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#j)
* [L](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#l)
* [M](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#m)
* [O](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#o)
* [P](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#p)
* [R](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#r)
* [S](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#s)
* [T](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#t)
* [X](https://github.com/rowan-vr/CustomAdvancements/wiki/Types:-Advancements#x)

# B

## BlockBreak
```yaml
    type: BlockBreak
    value: OAK_LOG,ACACIA_LOG,SPRUCE_LOG
    amount: 10
```
`type`: BlockBreak

`value`: List of blocks separated with `,` that qualify for this advancement to be broken, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of block names. Can be `any` to accept any block or be prefixed with `!` to not qualify those blocks but qualify all others

`amount`: The amount of the qualified blocks must be broken

## BlockPlace
```yaml
    type: BlockPlace
    value: OAK_LOG,ACACIA_LOG,SPRUCE_LOG
    amount: 10
```
`type`: BlockPlace

`value`: List of blocks separated with `,` that qualify for this advancement to be placed, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of block names. Can be `any` to accept any block or be prefixed with `!` to not qualify those blocks but qualify all others

`amount`: The amount of the qualified blocks must be placed

## BlocksTravelled
```yaml
    type: blockstravelled
    value: 
    amount: 10
```
`type`: blockstravelled

`value`: will be ignored

`amount`: the amount of blocks that must be travelled

## BreedEntity
```yaml
    type: breedentity
    value: !CHICKEN,PIG
    amount: 10
```
`type`: BreedEntity

`value`: List of entity types separated with `,` that qualify for this advancement to be bred, see [EntityType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for list of entity type names. Can be `any` to accept any entity or be prefixed with `!` to not qualify those entities but qualify all others

`amount`: The amount of qualified entities that must be bred

## Brew
```yaml
    type: brew
    value: NIGHT_VISION
    amount: 1
```
`type`: Brew Potion

`value`: List of PotionEffect types that should be the result of this brewing operation, see [PotionEffectTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html) for list of effect types. Can be `any` to accept any statistic or be prefixed with `!` to not qualify those effect types but qualify all others

`amount`: The amount of things to be smelt to get these resulting items.
# C

## Chat
```yaml
    type: chat
    value: Welcome
    amount: 10
```
`type`: chat

`value`: What must be included in the said message to be count, can be 'any' to count all messages

`amount`: Amount of times a message must be sent

## CraftItem
```yaml
    type: craftitem
    value: COOKIE,COMPAS
    amount: 10
```
`type`: CraftItem

`value`: List of items separated with `,` that qualify for this advancement to be crafted, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of item names. Can be `any` to accept any item or be prefixed with `!` to not qualify those items but qualify all others

`amount`: The number of items that must be crafted

## Consume
```yaml
    type: consume
    value: COOKIE,COOKED_COD
    amount: 10
```
`type`: Consume

`value`: List of items separated with `,` that qualify for this advancement to be consumed, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of item names. Can be `any` to accept any item or be prefixed with `!` to not qualify those items but qualify all others

`amount`: The number of items that must be consumed

## CatchFish
```yaml
    type: catchfish
    value: SADDLE,COD
    amount: 10
```
`type`: CatchFish

`value`: List of items separated with `,` that qualify for this advancement to be caught with a fishing rod, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of item names. Can be `any` to accept any item or be prefixed with `!` to not qualify those items but qualify all others

`amount`: The number of items that must be caught with a fishing rod

# D

## DamageTaken
```yaml
    type: damagetaken
    value: DROWNING
    amount: 500
```

`type`: DamageTaken

`value`: List of causes separated with `,` that qualify for this advancement to be taken by the player, see [DamageCause](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) for list of item names. Can be `any` to accept any cause or be prefixed with `!` to not qualify those causes but qualify all others

`amount`: The number of damage taken by the player

## DamageDealt
```yaml
    type: damagedealt
    value: COW,PIG,PLAYER
    amount: 500
```

`type`: DamageTaken

`value`: List of entity types separated with `,` that qualify for this advancement to be damaged by the player, see [EntityType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for list of entity type names. Can be `any` to accept any entity or be prefixed with `!` to not qualify those entities but qualify all others

`amount`: The number of damage dealt by the player

# E

## ExecuteCommand
```yaml
    type: executecommand
    value: "/coolcommand"
    amount: 1
```
`type`: ExecuteCommand

`value`: List of commands separated with `,` that qualify for this advancement to be executed by the player. Can be `any` to accept any entity or be prefixed with `!` to not qualify those commands but to qualify all others. Make sure to include the / in the value!

`amount`: The number of times the player must execute this command

## Enchant
```yaml
    type: enchant
    value: KNOCKBACK-1,DURABILITY-2
    amount: 2
```
`type`: Enchant

`value`: List of enchantments that qualify formatted as `ENCHANT-LEVEL`, see [Enchantments](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) for list of material names. Can be `any` to accept any enchantment.

`amount`: The number of items to be enchanted.

# H

## Harvest
```yaml
    type: harvest
    value: SWEET_BERRIES
    amount: 10
```
`type`: Harvest (A 'harvest' is when a block drops an item (usually some sort of crop) and changes state, but is not broken in order to drop the item. [From spigot javadoc])

`value`: List of item types separated with `,` that qualify for this advancement to be broken, see [ItemTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of item types names. Can be `any` to accept any block or be prefixed with `!` to not qualify those items but qualify all others.

`amount`: The amount times such an item should be harvested.

# I

## Impossible _(since v1.2.2)_
```yaml
    type: impossible
    value: 
    amount: 100
```
`type`: Impossible

`value`: Will be ignored

`amount`: The total number of progress that must be granted to this advancement via /ca grantimpossible for the player

# J

## Join
```yaml
    type: join
    value: 
    amount: 10
```
`type`: Join

`value`: Will be ignored

`amount`: The number of times the player must join

# K

## KillEntity
```yaml
    type: killentity
    value: COW,PIG,PLAYER
    amount: 500
```

`type`: KillEntity

`value`: List of entity types separated with `,` that qualify for this advancement to be killed by the player, see [EntityType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for list of entity type names. Can be `any` to accept any entity or be prefixed with `!` to not qualify those entities but qualify all others

`amount`: The number of entities killed by the player

# L

## Leave
```yaml
    type: leave
    value: 
    amount: 10
```
`type`: Leave

`value`: Will be ignored

`amount`: The number of times the player must leave

# M

## Money [Requires Essentials]
```yaml
    type: money
    value: 'gain'
    amount: 10000
```
`type`: Money

`value`: Either `gain` to count the money gained, `spend` to count the money lost, or `reach` to reach a specific amount.

`amount`: The amount of money gained, spend, or reached

# O

## Obtain Item _(since v1.2.2)_
```yaml
    type: obtainitem
    value: OAK_PLANKS,DARK_OAK_PLANKS,SPURCE_PLANKS
    amount: 128
```
`type`: ObtainItem

`value`: The items will be counted for the amount of items you need to obtain, in this example the player needs 128 planks in their inventory that are either OAK_PLANKS, DARK_OAK_PLANKS or SPURCE_PLANKS. This has to be a list of items separated with `,`. See [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for a list of item names. Can be `any` to accept any item or be prefixed with `!` to not qualify those items but qualify all others

`amount`: The number of items the player needs to have in their inventory to complete this advancement

# P

## PlayTime
```yaml
    type: playtime
    value: 'any'
    amount: 100
```
`type`: PlayTime

`value`: The world name (the name of the directory, not the dimension name) the player must play in, can be `any` to accept any world

`amount`: The number of minutes played in the said world


# R

## RaidFinish [Requires 1.14 or later]
```yaml
    type: raidfinish
    value: 
    amount: 10
```
`type`: RaidFinish

`value`: will be ignored

`amount`: The number of raids the player must finish

## RideEntity
```yaml
    type: rideentity
    value: HORSE
    amount: 200
```
`type`: RideEntity

`value`: List of entity types that can be ridden, see [EntityTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for list of entity types. Can be `any` to accept any statistic or be prefixed with `!` to not qualify those entity types but qualify all others

`amount`: The amount of blocks that must be ridden.

## Region Stay _(Since v1.2.0)_
```yaml
    type: regionstay
    value: home,house
    amount: 60
```
`type`: RegionStay

`value`: List of regions which qualify for this advancement separated by a comma

`amount`: The amount of seconds which the player needs to stay in this region to complete this advancement

# S

## ShearSheep
```yaml
    type: shearsheep
    value: RED,ORANGE
    amount: 10
```
`type`: ShearSheep

`value`: List of dye colors separated with `,` that qualify for this advancement to be sheared by the player, see [DyeColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html) for list of dye color names. Can be `any` to accept any color or be prefixed with `!` to not qualify those colors but qualify all others

`amount`: The number of sheep's sheared by the player

## Statistic
```yaml
    type: statistic
    value: PIG_ONE_CM
    amount: 10000
```
`type`: Statistic

`value`: List of statistics separated with `,` that qualify for this advancement to be counted, see [Statistic](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Statistic.html) for list of stistic names. Can be `any` to accept any statistic or be prefixed with `!` to not qualify those statistics but qualify all others

`amount`: The amount the statistic should be increased with

## Smelting
```yaml
    type: smelting
    value: IRON_INGOT,GOLD_INGOT
    amount: 2
```
`type`: Smelting

`value`: List of material types that should be the result of this smelting operation, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of material names. Can be `any` to accept any statistic or be prefixed with `!` to not qualify those statistics but qualify all others

`amount`: The number of things to be smelt to get these resulting items.

# T

## Taming
```yaml
    type: taming
    value: WOLF
    amount: 2
```
`type`: Taming

`value`: List of animal types that should be tamed, see [EntityTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for list of Entity Types. Can be `any` to accept any statistic or be prefixed with `!` to not qualify those statistics but qualify all others

`amount`: The number of animals to be tamed.


# X

## XPChange
```yaml
    type: xpchange
    value: 'spend'
    amount: 1000
```
`type`: XPChange

`value`: Either `gain` to count the XP gained, `spend` to count the XP lost, or `reach` to reach a specific amount.

`amount`: The amount of XP gained, spend, or reached

## XPLevelChange
```yaml
    type: xplevelchange
    value: 'spend'
    amount: 1000
```
`type`: XPLevelChange

`value`: Either `gain` to count the XP levels gained, `spend` to count the XP levels lost, or `reach` to reach a specific amount.

`amount`: The amount of XP levels gained, spend, or reached

