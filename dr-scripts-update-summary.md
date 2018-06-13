**20180605-20180612:**

* jail-buddy now attempts to collect dust bunnies while waiting for the judge to learn some outdoors.

* chained aim_filler actions were added, now it is is possible to grab a weapon offhand, lob it, attack with it, stow it, etc before firing with ranged weapons. example: https://github.com/rpherbig/dr-scripts/blob/master/profiles/Sarvatt-setup.yaml#L226

* conviction added to expreset

* attunement is now trained with perc mana while waiting for RtR pulses for moon mages.

* theurgy was fixed to carve again, it was broken for a few months because of a restock problem.

* crossing-repair.lic now takes a town argument so you can use it manually outside of your hometown.

* new weararmor script was added, the gearset you want to wear is an argument. for example, ;weararmor stealing

* smarttransfer now exits when someone has avoid !touch on.

* combat-trainer is smarter about not spamming commands when dancing and not engaged and when a pet is out.

* sew.lic (which workorders uses) now supports training magic while crafting when crafting_training_spells: is defined in your yaml. You do not want to use cambrinth usually, as it will slow down crafting. example: https://github.com/rpherbig/dr-scripts/blob/master/profiles/Sarvatt-setup.yaml#L548

* all crafts will gain magic training support in the next few days when the common-arcana update propagates to everyone.

**20180528-20180605:**

* broken out performance.lic script now exists, can set the instrument: in your yaml.

* steal now warns you and exits after 60 seconds if you are stuck in the junk yard.

* one instance of multiple go2's running at the same time and getting you stuck is fixed in jail-buddy.

* dirge and shard bead carving npcs were added to the find script (because they wander) for eventual inclusion in a mech lore bead carving update.

* pet buffing support was added to buff_spells:, see the yaml example updates in https://github.com/rpherbig/dr-scripts/commit/9c991b for how to use

* tie_gem_pouches: true yaml option was added

* ;rezz was rewritten to actually work and have a ton more features, see the lich script repository for how to set it up. https://elanthipedia.play.net/Lich_script_repository#rezz

* fix put in for people using bankbots that were getting sent into town by mistake even if they had sell_loot_skip_bank set

* when running ;pick, boxes that are too hard will be disposed of by default unless you have picking_box_storage: defined in your yaml. You may want to delete that setting if you prefer that.

* priority_weapons: was added to combat-trainer to prioritize learning some weapons over others.

* before: statements are no longer needed in your yaml if you use ETF.

* many new items were added to potential stealing targets, lower levels are much better off now and higher levels are too as new targets were opened up.

* you will no longer spam play/stop play/clean zills if you have Performance in crossing-training and have no cham cloth

* more rooms were added to the crossing thug hunting area

* support for the m'riss/lang balloon was added to bescort

* you can now specifiy multiple PC empaths and you will visit the closest one to your current location that is online when safe-room is run. example setting in https://github.com/rpherbig/dr-scripts/commit/07495065

* pick will no longer refill your ring unless you have 15 or under picks to save unnecessary trips to the npcs

* combat_spell_training_max_threshold: was added so you can prioritze debil/tm more and spend less time casting magic if you want.

* you can now train sorcery in combat_spell_training:, it will stow your items before casting and pull the back out in case your hands blow up, so you dont lose the item.

* shape and carve waggle sets were added.

* research will no longer skip training if you have <40% mana in crossing-training.
