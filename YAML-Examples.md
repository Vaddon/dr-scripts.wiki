# Specific YAML Configurations

## Items that transform into weapons
```
weapon_training:
  Heavy Thrown: steel katavdar
  Large Edged: steel katavdar

gear:
- :name: katavdar
  :is_leather: false
  :is_worn: false
  :transforms_to: tailband
  :transform_verb: turn
  :transform_text: With a flick
- :name: tailband
  :is_worn: true
  :transforms_to: katavdar
  :transform_verb: turn
  :transform_text: With a flick
```