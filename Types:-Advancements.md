# Index
* [B](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#b)
* [C](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#c)
* [D](https://github.com/TippieCodes/CustomAdvancements/wiki/Types:-Advancements#d)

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

`value`: List of items separated with `,` that qualify for this advancement to be crafted, see [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for list of item names. Can be `any` to accept any block or be prefixed with `!` to not qualify those items but qualify all others

`amount`: The number of items that must be crafted

`WIP`
