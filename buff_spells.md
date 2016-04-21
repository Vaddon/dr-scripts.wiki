## buff_spells
Buff spells to use while hunting.

Example, this setting would prep the Instinct spell (INST) with 10 mana harnessed, charge your cambrinth with 5 mana, charge it a second time with 5 mana, and recast when the spell has 1 minute left:

    Instinct:
      abbrev: INST
      recast: 1
      mana: 10
      cambrinth:
      - 5
      - 5

Supported options:
* `abbrev`: the spell abbreviation, or spell name if it does not have an abbreviation
* `recast`: the time remaining on a buff before recasting it; -1 means to let it fade
* `mana`: the amount to harness (via attunement)
* `cambrinth`: an array of charge amounts; [5, 5] would charge your cambrinth by 5 mana twice

## offensive_spells