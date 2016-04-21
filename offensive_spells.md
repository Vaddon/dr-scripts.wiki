Offensive spells to use while hunting.

Supported options:
* `skill`: The skill this spell trains; `combat-trainer` prioritizes skills with lower field exp
* `name`: The spell name
* `abbrev`: The spell abbreviation, or spell name if it does not have an abbreviation
* `mana`: The amount to harness (via attunement)
* `expire`: Text which will trigger recasting the spell
* `harmless`: Indicates the spell is can be cast while dancing
* `cast`: Custom action to output instead of 'cast'
* `after-message`: Action to take after the spell has been cast
* `after-matches`: Text to watch for which indicates completion of the action

## Basic example
This would prep Fists of Faenella (FF) with 12 mana harnessed. The spell would be cast repeatedly until your Targeted Magic skill is locked:

    - skill: Targeted Magic
      name: Fists of Faenella
      abbrev: FF
      mana: 12

## Recast when an expiration message is seen
This would prep Devolve (DE) with 14 mana harnessed. The spell would only be cast again when `which evaporate quickly into the air` is seen:

    - skill: Debilitation
      name: Devolve
      abbrev: DE
      mana: 14
      expire: which evaporate quickly into the air
      harmless: true