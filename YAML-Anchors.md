# YAML Anchors
Anchors are an easy way to duplicate your content across your setup file. Use `&` to make an anchor and `*` to refer to it. The anchor(&) needs to appear above your reference(*).

*Anchor:* `&my_anchor`

*Anchor reference:* `*my_anchor`

## Example

You designate an anchor with the `&` character. The ampersand(&) acts as a label, referred to with the `*` character.

```yaml
safe_room: &my_safe_room 1234
crossing_training_sorcery_room: *my_safe_room
outfitting_room: *my_safe_room
```

The next time you update your `safe_room`, you don't have to update the other settings that refer to it!

## Another Example

You can use anchors to merge a set of values into another. You can merge a dictionary into another dictionary.

A dictionary looks like this:
```yaml
waggle_sets:
  spell_set1:
  spell_set2:
  an_empty_set_of_spells:
```

You can put attributes in dictionaries. Attributes: `name: Shadow` `noun: Moon` `book: true` `attributes_have_a: value`

```yaml
buff_spells:
  spell_1:
    mana: 12
  spell_2:
    mana: 3
    abbrev: spell2
  an_entry:
    in_a_dictionary: true
```

You can put anchors infront of those spells

```yaml
buff_spells:
  spell_1: &anchor1
    mana: 12
  spell_2: &another_anchor
    mana: 3
    abbrev: spell2
```

You can refer to those spells via the anchors.

```yaml
waggle_sets:
  spell_set1:
    << : *anchor1
  spell_set2:
    << : *another_anchor
    << : *anchor1
    some_other_spell:
      mana: 1
      abbrev: SoS
```

The above expands into:
```yaml
waggle_sets:
  spell_set1:
    spell_1: &anchor1
      mana: 12
  spell_set2:
    spell_2: &another_anchor
      mana: 3
      abbrev: spell2
    spell_1: &anchor1
      mana: 12
    some_other_spell:
      mana: 1
      abbrev: SoS
```

## Mechanical Lore Example

The script `;mech-lore.lic` uses the setting `hand_armor: gloves` to figure out how to remove your hand armor to not be hindered while braiding. You can use the anchor/reference system to make this easy. I've named the anchor 'hand_armor' because its the same as the setting that's using it.

```yaml
gear:
gear:                          
### Weapons                    
- :name: spike                 
  :adjective: throwing         
  :swappable: true             
- :name: shortbow              
  :adjective: Nisha            
  :is_leather: true            
  :is_worn: true               
- :name: crossbow              
  :adjective: battle           
  :is_worn: true               
### Armor                      
- :name: sipar                 
  :adjective: round            
  :is_worn: true               
- :name: &hand_armor gloves    
  :adjective: ring             
  :is_worn: true               
hand_armor: *hand_armor
```

## More Examples

https://github.com/rpherbig/dr-scripts/blob/master/profiles/Crannach-setup.yaml#L264

https://github.com/rpherbig/dr-scripts/blob/master/profiles/Crannach-setup.yaml#L309

https://github.com/rpherbig/dr-scripts/blob/aebd500279e7dbf1d56e3f92c1214308be7eee56/profiles/Crannach-setup.yaml#L9

https://github.com/rpherbig/dr-scripts/blob/aebd500279e7dbf1d56e3f92c1214308be7eee56/profiles/Crannach-setup.yaml#L391