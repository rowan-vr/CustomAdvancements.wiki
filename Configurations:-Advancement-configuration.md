A configuration for an advancement consists of multiple sections and values, the identifier of an advancement, in the example below `requirementadvancement` cannot have spaces and is used for the path of the advancement:
```yaml
  requirementadvancement:
    type: BlockBreak
    value: any
    amount: 50
    rewards:
      message:
        type: message
        value: '&6&l50 BLOCKS BROKEN!!!'
      command:
        type: consolecommand
        value: give %player% golden_apple 1
    requirements:
      quest:
        type: advancement
        value: example.welcome
      quest2:
        type: advancement
        value: example.breaktree
      quest3:
        type: permission
        value: customadvancements.tree.example
    display:
      name: Example with requirements
      item: STONE
      description: Example advancement that has requirements
      gui_location: '1:0'
      guiLocation: auto
      unit: blocks broken
```

### Type
This is the type of the advancement, see [advancement types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Advancements) for information about that.

### value
This is the value used for the advancement type, see [advancement types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Advancements) for information about that.

### amount
The number of times this type must be done to complete this advancement, for example for the BlockBreak advancement type how many blocks must be broken

### rewards
The rewards the player should be given upon completion of this advancement, see [rewards configuration](https://github.com/TippieCodes/CustomAdvancements/wiki/Configurations%3A-Reward-configurations) for information on how to configure that.

### requirements
The requirements the player must meet to activate this advancement, see [requirements configuration](https://github.com/TippieCodes/CustomAdvancements/wiki/Configurations%3A-Requirements-configuration) for information on how to configure that.

### display
The display settings for this advancement in the GUIs.

#### name
The display name of this advancement in the GUIs and commands.

#### item
The item this advancement should be displayed as, must be a value of the Spigot Materials enum, for all values see this [link](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

#### description
The description of this advancement, will be shown in GUIs

#### gui_location
This is the location of this advancement in the advancements GUI, this can be set to a value formatted as `page:index` for example `1:12` (this will put this advancement on the first page on the 13th slot) or to auto to put it on the first free slot in the GUI.

#### unit
The 'unit' of this advancement. For example, `blocks broken` or for a break sand blocks advancement `sand blocks broken`. Will be shown near the progress in the GUI. Example: `5/100 blocks broken`