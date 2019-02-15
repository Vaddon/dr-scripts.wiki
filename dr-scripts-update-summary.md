**2019-1-16 to 2019-2-15 update summary**

* go2.lic now kills textsubs while moving and restarts it after it finishes moving, drastically lowering CPU load while travelling. You should be able to use a higher ;go2 --typeahead amount on lower end systems now. Textsubs now also takes into account your guild before adding subs not relevant to yours.

* All divination tools are now supported in astrology.lic instead of just bones. The formatting in your yaml is now
```
 divination_tool:
   name: charts
   container: backpack
   tied: false
```

* The heal-herb.lic script was merged into heal-remedy

* combat-trainer.lic will now close fissure unconditionally when it is killed and you are a WM with one in the room.

* Protection was added for casting trabe-chalice and getting a 'This pattern can only be cast with full preparation' due to lag, it will wait a second and try again.

* The fz alias was updated to show all matches. Run setupalias again to refresh the alias.

* Snipe messaging was added to the hunting-buddy room check flag so you won't attempt to hunt if you watch someone snipe in the few seconds checking if anyone else is in the room and you fail to see who did it.

* learned.lic now shows hourly TDP gain

* lockbox.lic was added to train with the training lockboxes from HE. It supports worn ones also.

* Some safeguards were added to prevent triggering scripts from lnet messages.

* use_stealth_ranged: YAML setting was added to also train stealth with snipe/poach instead of just melee only.

* Support for resuming knitted crafts was added to sew.lic, and also sew now works in a caravan if someone who's name starts with My is even *LOGGED INTO THE GAME* (Nice bug Simu)

* It is now possible to toggle hiding for ferries with the bescort_hide YAML setting, and also toggle the ability to withdraw fare if you don't have it with bescort_fare_handling. Hide defaults to true, getting fare defaults to false for now.

* sew.lic returns to your the room you started it in if you have to return to the society to buy pins, and it no longer spams tapping your pins between each action.

* crafting_training_spell usage was fixed in the tinker.lic script.

* ;learned reset had some safeguards added to not reset skill ranks to 0 immediately, doing it with scripts that checked skill would get thrown off if they checked it before a pulse happened.

* Starlight management is now possible in combat for trainers. The aura_frequency: yaml setting turns it on and determines how often you check your aura. https://github.com/rpherbig/dr-scripts/wiki/Trader-Tutorials explains how to set it up.

* An App Pouch: XXX training_ability was added to retreat and appraise your gem pouch in combat.

* A script loading order problem in dependency that was going on for a month after equipmananger was added to afk.lic was fixed.

**2018-10-24 to 2019-1-16 update summary**


* climbing options were added to shard for 250-540 ranks, teaches faster than climb practice.

* casting a non-native mana type spell in combat will now automatically stow your hands first in case of a backlash, so you do not lose your weapon. This is tracked automatically.

* the default saferoom_health_threshold was upped to 7.

* boggle_blast.lic was added for the HE game.

* journal.lic was added to use an epistemic journal (2017 HE gift), preferably used as an after: in combat. Set journal_noun: to something else if its not a journal.

* the gate of souls hunting areas are now supported by bescort and golden_aiket, red-gold_atiket, supple_firecat were added as hunting areas.

* fixes were added for the change of ammo dropping at feet.

* performance.lic pauses for 30 seconds if your stamina is too low to play.

* the HE egg gift is now supported in combat-trainer, add warhorn: egg to your yaml to use it to increase spawn in your room.

* almanac.lic was added to use your almanac automatically every 10 minutes. unless one of the almanac_no_use_scripts re running. The defaults are at https://github.com/rpherbig/dr-scripts/blob/master/profiles/base.yaml#L1161

* tinker.lic was added for tinkering.

* carve picks up items on the ground now.

* a fix was added to work around tap not working for items in wyvern packs and hitman backpacks.

* Almanac usage was added to training_abilities in combat. Add it like Almanac: 120

* Flee was also added to training_abilities: to learn athletics in combat.

* clerk-tools.lic was added to hand off crafting tools to the clerk.

* stop_on_low is now configurable with stop_on_low_threshold: in your yaml.

* afk.lic now picks up anything in your feet if you try to move and get stopped.

* spell casting using cambrinth handles having 0 arcana now

* various stealing fixes.

* hunting-buddy.lic handles moving back to the original room if a WM familiar drags now.

* moonwatch.lic doesn't get paused with ;pa now.

* healme.lic handles adaptive cure now.

* the wicked_burrow_climbing mining area was fixed.

* tons of new textsubs were added for things like mining/lumberjacking, OM strength/capacity

* Syamelyo Kuniyo spell support was added.

* combat-trainer should be less spammy on flying mobs now.

* Multiple hometown settings are now supported for things such as safe_room to make it easier to switch between hometowns. An example https://github.com/rpherbig/dr-scripts/commit/492e351e9b4dad2b384ac8bb6ece580d6764c527

* 2 new recipes were turned on for alchemy workorders

* scripts walkingastro.lic pauses during are now configurable with walkingastro_no_use_scripts:, and it is now more aggressive about trying to observe.

* lang and theren hometowns now use the riverhaven crafting societies.

* the Astro: training_ability now observes and predicts to increase combat astrology learning for people with over 120 ranks.

* get2.lic was added, a wrapper around go2 that handles it hanging.

* more WM familiars were added to the default ignore_npc: list in base.yaml.

* bead carving should work again in theurgy.lic

* titlecheck.lic was added to track updates to your title list.

* moon mage study messaging for crocs is fixed.

* coordinator.lic was added, another alternative to training-manager.lic for advanced users.

* lots of behind the scene reworking and refactoring of scripts.




**20180916 to 20181021 update summary**

* combat-trainer now supports some handling of Trader magic, notably training armor skills with Regalia. It will also no longer flail uselessly if you run out of starlight mid-fight. See https://github.com/rpherbig/dr-scripts/wiki/Trader-Tutorials for details.

* a broken cave_troll hunting room was fixed

* jail-buddy no longer collects dust bunnies in jail

* a bunch of low level riverhaven hunting areas were added, heggarangi frogs, zombie goblins, scarlet crayfish, wildland goblins, black bears/arbelogs, wild boar/boobrie, swamp trolls and lesser slaughs, and hulking black barghest.

* level-up.lic doesn't error anymore if you are a moon mage limited by a quest to level

* ferries now have better logic about hiding so you dont miss one, and you now hide on the gondola too

* trade.lic now works with a hometown that isn't crossing, there was an error before

* bloodvines_hib hunting zone was vastly expanded and remapped

* ignored_npcs: now has a default list of things like wm familiars to ignore so you don't appraise them in combat. If you had this setting before be sure to add everything from https://github.com/rpherbig/dr-scripts/commit/4b6c3394e9f85aec29397294d321b5a6d267c002 to your list

* abandoned tunnels in p5 were added as a mining target

* 'swimming' gearset support was added to the faldesu so you can define a gearset that removes armor to swim it easier

* sanowret crystal usage in necro guildhalls was fixed

* astrology.lic now observes heavens instead of sky, much to the delight of anyone whos name starts with sky. Sorry people named heavens.

* outdoorsmanship.lic stops releasing symb now on script exit because it could be called multiple times in a row and release a researched symb

* stack.lic can now query all scrolls by mana type, stack help gives the syntax

* hometown: Hibibblebery (Hibarnhvidar)now redirects people trying to craft to shard in places where there is no crafting halls

* performance.lic wont try spamming playing zills during a climb practice now that we added some practice targets to athletics.lic

* lots of back end work was done to support newer lich versions

* if you use cycle_armors: please add a default_armor: line to your yaml, being the one you want to wear when all others are mindlocked.

* sanowret_no_use_scripts: was added, it defaults to all crafting scripts and combat-trainer. if you are a thief you may want to consider removing combat trainer from the list by cut and pasting that section from base.yaml into your own and removing that line.

* stamping support was added to shape.lic, and more bow support was added for things like laminating, lighting and cable-backing

* blood dryad hunting area was added

* a fix was added for people who use barb combos where they didn't finish the analyze actions before the mob died that has been a long standing issue


**20180821 to 20180916 update summary**

* Hunting zones added to Riverhaven and Ratha. Sandsprites HZ fixed to avoid sending you to Aesry.  Entries for hunting zones organized by nearby town added to base_hunting as a reference.

* Support for WM Familiars dragging you out of combat on stun.  stop_on_familiar_drag: true/false added. When true, will stop the hunt when a familiar drags you from combat when stunned. False means it will return you to the room drug from

* ;walkingastro added, which trains Astrology while moving around and doing other things.

* Alchemy now supported in Ratha

* Several destinations in Ratha tagged for go2 (tdp training, guilds, crafting societies, Onsuwayo)

* ;bescort support for the Haven/Throne Ferry

* ;smartlisten now lets you listen to foreign magic types unless you are a barb/thief

* ;favors support for Hibarnhvidar added

* setting craft_max_mindstate: added to ;workorders.  Defines the mindstate above which it will stop doing workorders.

* Removed collecting in jail-buddy.  Several jails do not support this, and it can cause unintended errors.

**20180802 to 20180820 update summary**

* ;favor now turns in orbs at favor altars in different provinces instead of forcing you to return orbs in crossing, and getting/turning in favor orbs in shard is fully working. `use_favor_altars: true` is required, as well as some sort to of water holder defined as `water_holder: chalice` in your yaml for example. Shard only supports Kuniyo, Trothfang, Everild, Kerenhappuch, and Hodierna.

* ;theurgy now refills your `water_container:` with holy water when you run out

* ;learned has a reset argument now to reset the tracking

* you can now force all boxes to be disarmed careful via `lockpick_force_disarm_careful: true` in your yaml

* the t2 training script was added as an alternative to training-manager

* new khri are now supported, as well as `dual_load: true` for thieves

* thieves can now listen to warding classes with ;smartlisten

* stone carving workorders were fixed to pick up the rock after you redeem the deed

* successfully pleading innocent after being arrested in hib is working now

* riverhaven works for cloth crafting now that pins were added

* eluned and faenella altars were fixed for ;favors in zoluren

* restock is skipped in hunting-buddy if `sell_loot_skip_bank: true` is enabled

* ;pick was updated to allow storing harvested trap components. You need `component_container:` set in your yml.

* crossing-training was switched over to use athletics.lic instead of its own built in logic, it now works in multiple provinces.

* new rooms were added to forging for muspar'i and crossing

* the dark_fiends hunting area was added

* cleric requirements for 70-200 were fixed in ;circlecheck

* `climbing_rope_adjective:` was added to allow using different adjectives in ;athletics, it defaults to climbing


**20180725 to 20180801 update summary**

* favor altar support was added. You can now use any of the 39 aspects as a favor_god: and it is significantly faster than doing the puzzle at higher amounts of favors. Multi province favors will be there in the next week or so. hometown: Shard supports Kuniyo, Trothfang, Everild, Kerenhappuch, and Hodierna. You can enable it in training-manager with `use_favor_altars: true` in your yaml. It requires a water holder like a chalice sold at the clerics shop, and water_holder: chalice in your yaml also. It purchases a primer from the wandering vendors, then cleans the altar and offers the primer to get an orb.

* a bug causing combat-trainer to get stuck aiming and loading repeatedly was fixed.

* a `pet_on_hand:` option was added for pick.lic to keep a certain amount of pets then open the rest normally. Note that this requires adding the force option to pick pets if you want to make all of them without setting it, like ;pick pets 100 force.

* Crafting scripts now bail if the recipe is not available instead of getting hung, and warn you to upgrade your crafting book.

* jail-buddy and levelup were fixed to work on Ratha, and some crafting rooms were added there for forging.

* athletics.lic had an overhaul on what it decides to climb. multiple new climbing targets were added at various ranges and you will now stay in zoluren for higher levels of athletics. 290-425 now climb practices the segoltha bank in crossing, 425-599 now climb practice the rocks near arthelun and 600+ climbs the climbs in xalas for hometown: Crossing, and 850+ with `hometown: Shard` automatically switches to climbing wyvern mountain as well as the undergondola.

* sanowret-crystal.lic won't gaze then immediately stow a non-worn crystal. 

* astrology prediction targets are now customizable, so you can predict certain skills you don't care about without hampering your combat skills.

* skill-recorder now scans for skill updates every 30 seconds instead of 2

* metal masks were disabled from blacksmithing workorders, and multiple recipes that were invalid in base-recipes were fixed.

* MF and regalia cast messages were added to stop throwing a bput error.

**20180714 to 20180724 update summary**

* base.yaml now has a ton of new comments on what the settings actually do

* magic training via crafting_training_spells was added to both outdoorsmanship.lic and mech-lore.lic, reminder to populate spells in that with no cambrinth so they don't add RT. auto_mana does not work.

* sanowret-crystal was changed to not run during combat-trainer, all crafting scripts, and also fixed to not cause a large cpu hit if you are in a room where you can not use it (like Dokt's)

* cycle_armors was changed to take into account mindstates and stop swapping if locked, previously it just swapped on a timer. `cycle_armors_hysteresis: false` can be added if you want the old functionality

* combat teaching was added to combat-trainer. you can now set Teach: 60 (arbitrary number, 60 will try every minute) in your `training_abilities:` to teach a hunting_buddy if they are in the room. the default skill is evasion and `combat_teaching_skill:` is the setting to change it

* gpouch.lic was updated to allow selling pouches to a trader as well as just giving pouches to them to sell. 

* skill-recorder was updated to check if you are a thief with tunnel access to set a uservar allowing tunnel usage in both shard and crossing, the map was fixed up to accommodate that also.

* there were lots of stealing item fixes around the world where previously items would not be considered for stealing.

* vipers_and_serpent hunting area was added outside of riverhaven

* the default number of collects in outdoorsmanship.lic was changed to 4 to allow actually casting a spell

* athletics.lic now does the arthe dale pond until 50 ranks

* Atik'et anatomy chart was fixed to work in base-anatomy-charts, it was getting skipped before.

* new validation tests were added to validate.lic for dance_skill, and currency notation (1000 vs 1 gold for different options)

* all scripts besides common ones that set up flags now delete them on script exit instead of lingering around. Flags check a regex agaist every line that comes in to the game and that adds up.

* craft.lic no longer does forging workorders, that was a mistaken inclusion

* an issue with lowering summoned weapons in combat-trainer was fixed

* pauses added previously to first-aid.lic were removed

* performance.lic will no longer spam stop play, clean zills, start play if you don't have a cham cloth

* some spells in base-spells were corrected

* carve.lic switched back to another way to search for surface polish so you don't end up buying a bunch if you have a container you can not tap items in.

* all crafting magic routines were changed to release symb on exit

* smartlisten.lic was updated to not be paused if you ;pa

* shard gates wont get stuck spamming trying to go through them for citizens who are wanted

* Magnetic Ballista was changed to a Utility spell in base-spells, and an expire message so you can recast when it's down

* arrow and bolt vendors in hib were added to base-comsumables.yaml so they can be used by restock

* Ratha maps were cleaned up and should work better with go2 now


**20180704-20180714 changes:**
* remedy.lic now supports a buffing waggle set named remedy

* nexus.lic was added that walks to a nexus point you decide and sacrifices. see ;nexus help for the options.

* ;steal crowd-sourced data got a massive overhaul and more items should be available to steal.

* dragging over a climb with go2 was fixed.

* study-art now plays instruments directly instead of relying on crossing-training for zill support.

* all non-workorder crafting was gutted from crossing-training and it now uses craft.lic directly.

* combat-trainer had a number of fixes and improvements. combat lockpicking now works with whirlwinding and also with summoned weapons by lowering them to the ground, a fix was added for situations where you get searched out before backstabbing, spells can now have the use_stealth attribute to hide before casting, and various other bugfixes.

* theurgy now handles buying oil in hometown: Hib

* the frost_angiswaerd hunting area was added to base-hunting

* a script called gpouch was added to hand mass amounts of pouches to a trader to sell.

* also, a script called sell-pouch was added for a trader to use just to train trading skill, by calling it in a before: for example.

* shard athletics in athletics.lic got an overhaul with many more climbing spots at various ranks, instead of relying on people setting climbing_target. It also now swims in arthe dale instead of climbing the crossing walls for the first 30 ranks. This is just ;athletics not crossing-training, but it should be standardized soon.

* smoke.lic was added to train smoke images, it requires a lighter for now.

* performance.lic was changed to not clean zills during first aid, that was causing issues for some people.

* the repair npc in shard was switched to Ylono for both metal and leather, no need to go to 2 npcs.


**20180624-20180703 changes:**

* picking pet boxes in combat is now supported and used by adding `Locks: 100` to `training_abilities:` in your yaml, replacing 100 with however many seconds you want to between attempts.

* a fork of go2 was accepted which fixes the drag feature in dragonrealms. Also more info was added to ;go2 targets such as nexus info. 

* an option to leave combat if a skill drops too low `stop_on_low:` was added. As an example can leave to train combat if athletics drops below 1 mindstate.

* some non-workorder recipes in crossing-training were fixed.

* a `workorder_cash_on_hand:` yaml option was added to customize how much you take out, needed for some high volume recipes like tables. defaults to 5000 if not set.

* a bunch of cloth workorders were turned on for the ;workorders script for 401+ ranks when knitting starts getting hard to find, note that you will need to adjust your tools for this, adding `outfitting_tools:` to your yaml. Support for repairing sewing tools listed in that was also added.

* cleric-quest was fixed to always refresh stats for drinfomon when the script is run so it knows your proper level

* a bunch of new validate checks were added for things like Locks, crafting_training_spells

* a bunch of fixes were added to aiming_training (which trains things offhand while aiming loadables), Also a new setting using_light_crossbow: true was added, which will allow using melee offhand instead of just thrown with crossbow. Heavy crossbows lose aim if you hold a weapon.

* various missing recipes were added to base-recipes so they work with the crafting scripts.

* restock now allows defining hometown: per item so you take out the correct local currency if you are using items in multiple provinces.

* steal.lic was updated to not get stuck if you get a You haven't picked something to steal! message.

* a better elemental mana room was added to black_apes.

* links.lic was cleaned up, and the wiki intro page was also cleaned up. some guild specific guides to using lich were added to it also. https://github.com/rpherbig/dr-scripts/wiki and https://github.com/rpherbig/dr-scripts/wiki/DR-Scripts-Tutorials

* xalashar climbing was added to athletics.lic, callable with ;athletics xalashar

* buffing when using the forge.lic script (workorders does this) is supported now via a waggle set named forge:

* devour called in necromancer_healing: in your yaml (aka in a safe room) now properly waits for the buff duration before recasting if you need it, instead of spamming it constantly.

* sew.lic now buys straight pins if you don't have any at the start, needed after cloth workorders were added and people didn't have them.

* sell_loot_skip_exchange: true yaml setting was added to keep other currencies instead of exchanging them.

* sew.lic is now more defensive about crafting with other characters that have names that start with My in the room.

* craft.lic was added. It crafts 1 item and does exactly what crossing-training does without workorders. So you can use craft outfitting for example as a before: instead of doing a full workorder.

* performance training logic while using a textbook or compendium was moved out of crossing-training, so it works even just running first-aid on its own.

* nexus support was added to setupalias.lic, rerun the script to update your aliases.

* there were a substantial amount of commits refining and fixing up newer features in combat-trainer.


**20180612-20180623 changes:**

* this summary was added to ;links

* All crafting scripts had magic training added. You need a crafting_training_spells magic set in your yaml for it to work. Do not use cambrinth unless you want to slow down crafting. https://github.com/rpherbig/dr-scripts/blob/master/profiles/Sarvatt-setup.yaml#L548-L560

* ;truffenyi-commune-quest was fixed to work again.

* ;sorcery was changed to always cast 3 times when it's run instead of exiting when mana is under 45% so it trains better now. crossing-training uses this script.

* ;rezz was fixed to not break when someones body is just about to decay.

* shaping in crossing-training (not using workorders) was fixed, it was using balsa which was changed to maple a long time ago.

* higher level recipes were added to crossing-training non-workorder forging.

* ;validate no longer warns if conviction is a stop_on skill in your hunting_info.

* khri flight and unyielding (in addition to athleticism) now add 10% to your athletics uservar which go2 uses so you can use them to pass athletics checks in the map.

* some spell failure messages that were missing for traders were added so they will not time out

* collect in training_abilities won't try to retreat if already retreating

* ;athletics now runs ;performance in some cases such as climb_practice where you are not hiding and for the crossing walls.

* 4 tiers of blue ghast hunting areas were added.

* a bug was fixed where ;pick would always try to disarm careful scarab flea and teleport traps even if they were too hard.

* a few new recipes were added to base-recipes such as military fork, square shovel, a few different scissors and yardsticks, wood amulets and wood medallions.

* muspar'i auto empath support was added to ;safe-room, and the bank room number was fixed in base-town.yaml.

* buying from the shard alchemist will no longer fail in ;theurgy.

* silverwater_ladded climbing target was changed to not hide so you use ;performance while climb practicing.

* messaging was added to ;jail-buddy so it notices you are arrested by a shard gate guard. the citizen-only gates have guards that arrest you every time if you try to use them which go2 does if you have the Citizenship uservar set to Ilithi.

* the combat_training_abilities_target: yaml setting now affects more things, such as cycle armors and stealth instead of their xp targets being hard-coded.

* ;cleric-quest was fixed to be more rigorous about doing the level 3 eluned quest, you need to wait long enough after doing the previous tamsine level 2 one for it to work and it was failing in some cases if you did them too close together.

* magic_exp_training_max_threshold: yaml setting was added, it lets you adjust how high you want to train magics defined in combat_spell_training:, defaulting to 32/34 mindstate that it was hardcoded to previously.

* aiming_trainables was added to combat-trainer for training offhand weapons while aiming bows, crossbows, and slings. A weapon in the offhand requires the ability to use the weapon in the offhand, i.e., large weapons require weapon primary, so barbarians only, offhand only work with light crossbows not HX/arblests, etc. We do not check guilds, ranks, stats, that's too much. You are responsible for the settings and what your characters can handle. Example located here: https://github.com/rpherbig/dr-scripts/blob/master/profiles/Chuno-setup.yaml#L187-L197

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