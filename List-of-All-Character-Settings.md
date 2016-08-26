
## Combat settings
* `aim_fillers`: Actions to take to fill time while aiming. `combat-trainer` will interrupt the action list as soon as the best possible shot message is seen.
* `stances`: Custom stances to use for certain weapon skills. This is commonly used to prevent trying to parry with ranged weapons.
* `stance_override`: Ignores all stance logic and just sends "set stance \<stance_override\>"
* `skinning`: If you do not have a bundle, `combat-trainer` will attempt to use a bundling rope. If that fails, skins will be dropped to the ground. This setting has several sub-settings:
 * `skin`: Whether or not to skin dead mobs
 * `arrange_all`: Whether or not to use the arrange all command
 * `arrange_count`: The number of times to arrange before skinning (should be 0 to 5)
 * `tie_bundle`: Whether or not to use a tied (i.e. tight) bundle
 * `arrange_types`: A hash of of the form `Mob_noun: Skinning action verb`, used to override the standard `skin` verb for certain types of mobs
* `charged_maneuvers`: A hash of the form `WeaponSkill: ChargedManeuverName` of charged maneuvers to perform. There is a cooldown of 60 seconds; separate for each `ChargedManeuverName`
* `dance_threshold`: Number of enemies to dance with, if more appear than this the script will return to normal combat.
* `dance_skill`: Weapon skill to use while dancing
* `dance_actions`: Actions to use while dancing
* `manipulate_threshold`: Number of enemies in the room before manipulating. Leave blank to not manipulate (e.g. if you are not an empath).
* `training_abilities`: Non-weapon skills to practice while in combat. See [[training_abilities]] for details.
* `fatigue_regen_threshold`: The threshold below which your normal combat routine will be paused to regain fatigue
* `fatigue_regen_action`: The action to take to regenerate fatigue
* `summoned_weapons`: Weapon skills to train with summoned weapons (elemental or moonblade)
* `summoned_weapons_element`: The element to use for summoned (elemental) weapons.
 * The default element is stone/earth/earthen
 * Other possible elements are electric, fire/fiery, ice/icy
 * See https://elanthipedia.play.net/mediawiki/index.php/Elemental_weapon#Syntax for more information
* `buff_spells`: Buff spells to use while hunting. See [[buff_spells]] for details.
* `offensive_spells`: Offensive spells to use while hunting. See [[offensive_spells]] for details.
* `aim_fillers_stealth`
* `buff_nonspells`
* `dance_actions_stealth`
* `thanatology`: This contains settings related to Necromancer-specific actions. This setting has several sub-settings:
 * `necro`: Whether or not to use Necromancer-specific actions
 * `ritual_type`: The type of ritual to use when a mob dies - supported rituals are `preserve`, `dissect`, and `harvest`
* `weapon_training`
* `combat_trainer_target_increment`
* `combat_trainer_action_count`
* `dual_load`
* `is_empath`
* `use_stealth_attacks`
* `backstab`
* `ambush`
* `performance_monitor_weapons`
* `retreat_threshold`

## Hunting settings
* `escort_zones`
* `hunting_zones`
 * `duration` hunting timer in minutes. only enabled when training_manager_hunting_priority is False
* `training_manager_hunting_priority` Set to True/False - Will begin hunting if a skill in training_manager_priority_skills falls below threshold (currently 6/34). _This will disable the duration argument in hunting_zones._
* `training_manager_priority_skills` Set as a List - A list of skills that will send you off into your hunting_zones if a training_manager_priority_skill falls below threshold and training_manager_hunting_priority is True
* `hunting_info`

## Repair settings
* `repair_withdrawal_amount`

## Safe room settings
* `safe_room_id`: The room ID of your safe room
* `safe_room_take`: Items to take from the safe room
* `safe_room_give`: Items to drop in the safe room
* `safe_room_tip_threshold`: The amount of copper you must have before you will tip the empath on duty
* `safe_room_tip_amount`: The amount to tip the empath on duty if you are above the threshold
* `safe_room_empath`: The name of the empath on duty in the safe room. Leave blank to use the NPC empath (Dokt).

## Spellcasting settings
* `min_threshold`: Minimum amount of enemies for spell to cast
* `max_threshold`: Maximum amount of enemies for spell to cast
* `cambrinth`: The noun for the cambrinth you use
* `cambrinth_cap`: The maximum amount of mana your cambrinth can hold
* `held_cambrinth`: Whether or not you need to hold your cambrinth to charge it
* `stored_cambrinth`: Whether or not your cambrinth item is stored (false indicates worn)
* `prep_messages`: If you cast spells for training, make sure their prep messages are recorded here
* `cast_messages`: If you cast spells for training, make sure their cast messages are recorded here
* `prep_scaling_factor`: This scaling factor is multiplied by your discerned max mana for a spell. The mana to be removed is rounded up, so anything < 1.0 will always result in at least one mana removed.

## Khri settings
* `khri_preps`: If you use Khri for training, make sure their prep messages are recorded here
* `kneel_khri`

## Looting settings
* `lootables`: Nouns to pick up off the ground
* `trash_nouns`: Nouns that can be thrown away without warning

## Non-combat settings
* `dump_junk`: cleans room when 13 or more junk items have collected
* `exp_timers`: Cooldown timers between attempts to train a given skill
* `listen`: Whether or not you should attempt to listen to classes while training
* `safe_room`
* `hide_to_steal`
* `bin_stolen`
* `stealing_bag`
* `hand_armor`: Noun of any armor that needs to be removed when braiding
* `exit_on_skills_capped`: Whether or not `crossing-training` should exit the game when all skills are locked
* `crossing_training_sorcery`: Action to use when training sorcery
* `crossing_training_sorcery_room`: The room to use when training sorcery. MAKE SURE THIS ROOM IS LAWLESS: type `justice`.
* `crossing_training_requires_movement`: Skills which require movement as part of their training. This is used to avoid spamming the safe room with repeated entry/exit messages.
* `braid_item`
* `forage_item`
* `training_spells`: Spells to use when training magic skills. See [[training_spells]] for details.
* `train_with_spells`
* `training_nonspells`
* `crossing_training`
* `use_research`: Whether or not to use research when training magic skills. Requires `train_with_spells` to be true.
* `research_skills`
* `water_holder`
* `flint_lighter`

## Crafting settings
* `crafting_container`
* `forging_tools`: Tools used for Blacksmithing (Forging) work orders
* `knitting_tools`: Tools used for Tailoring (Outfitting) work orders
* `shaping_tools`: Tools used for Shaping (Engineering) work orders
* `work_order_disciplines`: Disciplines to train via workorders when training Trading
* `train_workorders`: Disciplines to train via workorders when training that skill
* `forge_container`
* `carving_tools`
* `forging_belt`
* `engineering_belt`
* `outfitting_belt`

## Mining settings
* `mining_rooms`: 
* `mining_skip_populated`: 
* `mining_buddy_rooms`: The list of rooms in which to attempt to mine
* `mining_buddy_mine_every_room`: Whether or not to mine every room possible (i.e. true means to ignore `mining_buddy_vein_list`, false means to use that list)
* `mining_buddy_vein_list`: Veins which indicate you should mine that room
* `mining_implement`: The implement to use when mining (typically a shovel or an axe)
* `mine_use_packet`: Whether or not to use a deed packet to store gathered material (i.e. false means to stow)
* `mine_while_training`: 

## Lockpicking settings
* `stop_pick_on_mindlock`
* `use_lockpick_ring`
* `lockpick_type`
* `harvest_traps`
* `picking_box_source`
* `picking_box_storage`
* `lockpick_dismantle`
* `lockpick_buffs`

## Sell loot settings
* `sell_loot_pouch`: Whether or not to attempt to sell your gem pouch
* `sell_loot_bundle`: Whether or not to attempt to sell your bundle
* `sell_loot_money_on_hand`: How much money to keep on hand after selling loot

## Misc settings
* `storage_containers`
* `gear`
* `gear_sets`
* `empath_healing`