The requirements of an advancement, see [advancement configuration](https://github.com/TippieCodes/CustomAdvancements/wiki/Configurations%3A-Advancement-configuration) on how to configure advancements. The requirement section of an advancement consists of an unlimited amount of requirements, in the example below `advancement` and `bevip` are the identifiers.
```yaml
advancements:
 requirementadvancement:
    requirements:
      advancement:
        type: advancement
        value: example.welcome
      bevip:
        type: permission
        value: customadvancements.tree.example
        display_item: EMERALD_BLOCK
        display_name: VIP rank
        message: Have the VIP rank bought in the store
```

### type
The type of the requirement, see [requirement types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Requirements) for a list of all default types

### value
The value of the type see [requirement types](https://github.com/TippieCodes/CustomAdvancements/wiki/Types%3A-Requirements)

### display_item
The item that should be displayed in the requirements GUI

### display_name
The name that the displayed item should have in the requirements GUI

### message
What you must do to meet this requirement
