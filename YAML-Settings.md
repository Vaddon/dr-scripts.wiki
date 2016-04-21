YAML files are loaded in a certain order. `base.yaml` is loaded first, then `YourCharacterName-setup.yaml`. If any arguments are given to a script (for example, `;combat-trainer BacktrainWeapons`), then `YourCharacterName-Argument.yaml` will be loaded last.

If the same setting occurs in multiple YAML files, then the last version of that setting is used. For example, you could define `dance_threshold` to be 1 in `YourCharacterName-setup.yaml` and then redefine it to be 0 in `YourCharacterName-BacktrainWeapons.yaml`.

## Combat
* aim_fillers
* stances
* skinning
* charged_maneuvers
* dance_threshold
* dance_skill
* dance_actions
* manipulate_threshold
* training_abilities
* fatigue_regen_threshold
* fatigue_regen_action
* summoned_weapons
* summoned_weapons_element

## Hunting
* escort_zones
* hunting_zones

## Repairing
* repair_withdrawal_amount

## Safe room
* safe_room_id
* safe_room_take
* safe_room_give
* safe_room_tip_threshold
* safe_room_tip_amount
* safe_room_empath

## Spellcasting
* cambrinth
* cambrinth_cap
* held_cambrinth
* stored_cambrinth
* prep_messages
* cast_messages
* prep_scaling_factor
* khri_preps

## Looting
* lootables
* trash_nouns

## Non-combat
* exp_timers
* listen
* safe_room
* hide_to_steal
* hand_armor
* exit_on_skills_capped
* crossing_training_sorcery
* crossing_training_sorcery_room
* crossing_training_requires_movement
* braid_item
* forage_item

## Crafting
* crafting_container
* forge_hammer
* forging_tools
* knitting_tools
* shaping_tools
* work_order_disciplines
* train_workorders

## Mining
* mining_buddy_rooms
* mining_buddy_mine_every_room
* mining_buddy_vein_list
* mine_implement
* mine_use_packet

## Lockpicking
* stop_pick_on_mindlock
* use_lockpick_ring
* lockpick_type
* harvest_traps
* picking_box_source
* picking_box_storage

## Sell loot
* sell_loot_pouch
* sell_loot_bundle
* sell_loot_money_on_hand