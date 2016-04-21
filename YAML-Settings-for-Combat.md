## aim_fillers
Actions to take to fill time while aiming. `combat-trainer` will interrupt the action list as soon as the best possible shot message is seen.

## stances
Custom stances to use for certain weapon skills. This will prevent trying to parry with ranged weapons.

## skinning
If you do not have a bundle, combat-trainer will attempt to use a bundling rope. If that fails, skins will be dropped to the ground.

The `skinning` setting has several sub-settings:
* `skin`: Whether or not to skin dead mobs
* `arrange_all`: Whether or not to use the arrange all command
* `arrange_count`: The number of times to arrange before skinning (should be 0 to 5)
* `tie_bundle`: Whether or not to use a tied (i.e. tight) bundle

## charged_maneuvers

## dance_threshold
Number of enemies in the room before trying to kill one.

## dance_skill
Weapon skill to use while dancing

## dance_actions
Actions to use while dancing

## manipulate_threshold
Number of enemies in the room before manipulating. Leave blank to not manipulate (e.g. if you are not an empath).

## training_abilities

## fatigue_regen_threshold

## fatigue_regen_action

## summoned_weapons
Weapon skills to train with summoned weapons (elemental or moonblade)

## summoned_weapons_element
The element to use for summoned (elemental) weapons.

The default element is stone/earth/earthen. Other possible elements are electric, fire/fiery, ice/icy.

See https://elanthipedia.play.net/mediawiki/index.php/Elemental_weapon#Syntax for more information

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