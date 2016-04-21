## What is YAML?

YAML is a human friendly format that we use to store settings. It's got a website and everything (http://yaml.org/), but there are only a few things you actually need to know:

Indentation matters. Use two spaces for each level of indentation.

If you see a line like `train_with_spells: true`, that means that the `train_with_spells` setting is being assigned a value of `true`. This may also be referred to as a hash in which `train_with_spells` is mapped to `true`. Values can be true/false, numbers, text, hashes, or arrays (see below).

An array (or list) is a series of values. For example, this creates an array (named `lootables`) of item nouns:

    lootables:
    - bolt
    - arrow
    - coin
    - map
    - scroll

A comment is any line that starts with a `#`. They are ignored when our scripts read your settings file. Comments are entirely for your own benefit (e.g. to leave yourself a note).

Don't worry, it'll make more sense if you go look at a YAML file. Try taking a look at [some of these](https://github.com/rpherbig/dr-scripts/tree/master/profiles).

## Loading YAML files

YAML files are loaded in a predefined order. `base.yaml` is loaded first, then `YourCharacterName-setup.yaml`. If any arguments are given to a script (for example, `;combat-trainer BacktrainWeapons`), then `YourCharacterName-BacktrainWeapons.yaml` will be loaded last.

If the same setting occurs in multiple YAML files, then the last version of that setting is used. For example, you could define `dance_threshold` to be 1 in `YourCharacterName-setup.yaml` and then redefine it to be 0 in `YourCharacterName-BacktrainWeapons.yaml`.

`base.yaml` provides defaults for many (but not all) of the settings. You should never modify `base.yaml` directly; instead override settings in `YourCharacterName-setup.yaml` or `YourCharacterName-SomethingElse.yaml`. If you think something should be changed in `base.yaml`, please contact us in-game or [open a pull request](https://github.com/rpherbig/dr-scripts/pulls). We welcome all feedback and suggestions.

## Combat settings
* `aim_fillers`: Actions to take to fill time while aiming. `combat-trainer` will interrupt the action list as soon as the best possible shot message is seen.
* `stances`: Custom stances to use for certain weapon skills. This is commonly used to prevent trying to parry with ranged weapons.
* `skinning`: If you do not have a bundle, `combat-trainer` will attempt to use a bundling rope. If that fails, skins will be dropped to the ground. This setting has several sub-settings:
 * `skin`: Whether or not to skin dead mobs
 * `arrange_all`: Whether or not to use the arrange all command
 * `arrange_count`: The number of times to arrange before skinning (should be 0 to 5)
 * `tie_bundle`: Whether or not to use a tied (i.e. tight) bundle
* `charged_maneuvers`
* `dance_threshold`: Number of enemies to dance with, if more appear than this the script will return to normal combat.
* `dance_skill`: Weapon skill to use while dancing
* `dance_actions`: Actions to use while dancing
* `manipulate_threshold`: Number of enemies in the room before manipulating. Leave blank to not manipulate (e.g. if you are not an empath).
* `training_abilities`
* `fatigue_regen_threshold`
* `fatigue_regen_action`
* `summoned_weapons`: Weapon skills to train with summoned weapons (elemental or moonblade)
* `summoned_weapons_element`: The element to use for summoned (elemental) weapons.
 * The default element is stone/earth/earthen
 * Other possible elements are electric, fire/fiery, ice/icy
 * See https://elanthipedia.play.net/mediawiki/index.php/Elemental_weapon#Syntax for more information
* `buff_spells`: Buff spells to use while hunting. See [[buff_spells]] for details.
* `offensive_spells`: Offensive spells to use while hunting. See [[offensive_spells]] for details.

## Hunting settings
* `escort_zones`
* `hunting_zones`

## Repairing settings
* `repair_withdrawal_amount`

## Safe room settings
* `safe_room_id`: The room ID of your safe room
* `safe_room_take`: Items to take from the safe room
* `safe_room_give`: Items to drop in the safe room
* `safe_room_tip_threshold`: The amount of copper you must have before you will tip the empath on duty
* `safe_room_tip_amount`: The amount to tip the empath on duty if you are above the threshold
* `safe_room_empath`: The name of the empath on duty in the safe room. Leave blank to use the NPC empath (Dokt).

## Spellcasting settings
* `cambrinth`: The noun for the cambrinth you use
* `cambrinth_cap`: The maximum amount of mana your cambrinth can hold
* `held_cambrinth`: Whether or not you need to hold your cambrinth to charge it
* `stored_cambrinth`: Whether or not your cambrinth item is stored (false indicates worn)
* `prep_messages`: If you cast spells for training, make sure their prep messages are recorded here
* `cast_messages`: If you cast spells for training, make sure their cast messages are recorded here
* `prep_scaling_factor`: This scaling factor is multiplied by your discerned max mana for a spell. The mana to be removed is rounded up, so anything < 1.0 will always result in at least one mana removed.
* `khri_preps`: If you use Khri for training, make sure their prep messages are recorded here

## Looting settings
* `lootables`: Nouns to pick up off the ground
* `trash_nouns`: Nouns that can be thrown away without warning

## Non-combat settings
* `exp_timers`: Cooldown timers between attempts to train a given skill
* `listen`: Whether or not you should attempt to listen to classes while training
* `safe_room`
* `hide_to_steal`
* `hand_armor`: Noun of any armor that needs to be removed when braiding
* `exit_on_skills_capped`: Whether or not `crossing-training` should exit the game when all skills are locked
* `crossing_training_sorcery`: Action to use when training sorcery
* `crossing_training_sorcery_room`: The room to use when training sorcery. MAKE SURE THIS ROOM IS LAWLESS: type `justice`.
* `crossing_training_requires_movement`: Skills which require movement as part of their training. This is used to avoid spamming the safe room with repeated entry/exit messages.
* `braid_item`
* `forage_item`
* `training_spells`

## Crafting settings
* `crafting_container`
* `forge_hammer`
* `forging_tools`: Tools used for Blacksmithing (Forging) work orders
* `knitting_tools`: Tools used for Tailoring (Outfitting) work orders
* `shaping_tools`: Tools used for Shaping (Engineering) work orders
* `work_order_disciplines`: Disciplines to train via workorders when training Trading
* `train_workorders`: Disciplines to train via workorders when training that skill

## Mining settings
* `mining_buddy_rooms`: The list of rooms in which to attempt to mine
* `mining_buddy_mine_every_room`: Whether or not to mine every room possible (i.e. true means to ignore `mining_buddy_vein_list`, false means to use that list)
* `mining_buddy_vein_list`: Veins which indicate you should mine that room
* `mine_implement`: The implement to use when mining (typically a shovel or an axe)
* `mine_use_packet`: Whether or not to use a deed packet to store gathered material (i.e. false means to stow)

## Lockpicking settings
* `stop_pick_on_mindlock`
* `use_lockpick_ring`
* `lockpick_type`
* `harvest_traps`
* `picking_box_source`
* `picking_box_storage`

## Sell loot settings
* `sell_loot_pouch`: Whether or not to attempt to sell your gem pouch
* `sell_loot_bundle`: Whether or not to attempt to sell your bundle
* `sell_loot_money_on_hand`: How much money to keep on hand after selling loot