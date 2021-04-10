# Index
* [B](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#b)
* [C](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#c)
* [D](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#d)
* [E](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#e)
* [H](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#h)
* [J](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#j)
* [L](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#l)
* [M](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#m)
* [P](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#p)
* [R](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#r)
* [S](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#s)
* [X](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#x)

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

`amount`: The amount of qualified entities that must be breed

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
    value: coolcommand
    amount: 1
```
`type`: ExecuteCommand

`value`: List of commands separated with `,` that qualify for this advancement to be executed by the player. Can be `any` to accept any entity or be prefixed with `!` to not qualify those commands but qualify all others

`amount`: The number of times the player must execute this command

# H

## Harvest
`TBD`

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

