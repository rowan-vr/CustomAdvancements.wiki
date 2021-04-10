Rewards can be both configured for one specific advancement or for when a player completes all advancements in a tree, see [tree configuration](https://github.com/TippieCodes/CustomAdvancements/wiki/Configurations%3A-Tree-configurations) and [advancement configuration](https://github.com/TippieCodes/CustomAdvancements/wiki/Configurations%3A-Advancement-configuration) for more information about that.

The rewards sections consists 2 keys, type and value:
```yaml
    rewards:
      message:
        type: message
        value: '&6&l50 BLOCKS BROKEN!!!'
      command:
        type: consolecommand
        value: give %player% golden_apple 1
```
### type
The type of the reward, see [reward types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Rewards) for a list of all default reward types.

### value
The value for this reward, see [reward types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Rewards) for the value belonging to the default types.

