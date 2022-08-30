Here are some basics of training a Warrior Mage, arguably one of the easiest guilds in the game. 
# Combat Basics
### Stance
Let the combat trainer handle training your defenses, but set the YAML to prioritize Parry Ability, our strongest defense.
```yaml
stance_priority: Parry Ability
```
### Buffs
Buffing for Warrior Mages is pretty straight forward:
#### Maintain the following buffs always:
* **_Ethereal Fissure:_** Mana level for the room, elemental only for the element cast, useful early, falls off later with high attunement.  
* **_Manifest Force:_** Barrier spell all mages can use, deflects/wards against attacks. Runs out by timer or by attacks absorbed.  
* **_Substratem:_** Bonus Targeted Magic.  
* **_Swirling Winds:_** Evasion & Reflex buff, a single spell for two of the best climbing skills/stats in the game!  
* **_Tailwind:_** All Ranged weapons buffs, keep up.  
* **_Sure Footing:_** Parry buff and gives balance, very great for hunting at all stages.  
* **_Aegis of Granite:_** Bonus Shield Usage, Stamina, and Strength, once you get this the game changes.  
#### Situational:
* **_Veil of Ice:_** Very good when fighting casters that use TM.
* **_Mantle of Flame:_** The combination of MOF with some sort of +Defending & +Shield Usage Sorcery gives you the ability to uphunt very well. I use this combination as a HLC for all hunting.
* **_Ignite:_** Some people use it, but I don't. I have no need to kill faster, in PVE.
#### Not Useful:
* **_Zephyr:_** Not useful with 50 Strength  
* **_Y'ntrel Sechra:_** Buffs armors, useless, good for training!
# Summoning
You can train Summoning a few ways, but I recommend training with [Pathways](https://elanthipedia.play.net/Pathway_command) and [Elemental (Summoned) Weapons](https://elanthipedia.play.net/Elemental_weapon).  
### Pathways
Pathways are supported within combat-trainer only using the `buff_nonspells` section. The below YAML setting will use the pathway every 300 seconds.
```yaml
buff_nonspells:
  pathway focus damage: 300
```
### Summoning Weapons
Within combat-trainer, summoned weapons can be used for training both the weapon skills but also the Summoning skill.  
**_Warning: Summoning weapons takes charge, and if you use more than build during combat, you will sit and summon admittance during combat! You need to be aware of this and train appropriately!_**  
The `weapon_training:` section's weapons should match the type of weapon which is summoned. The list for that is on Elanthipedia linked above, but here is an example.  
You can utilize an ingot to improve the quality of the weapon, blank by default. Requirements are on Elanthipedia.  
```yaml
summoned_weapons_ingot: animite
```
Change the element of the weapon summoned, default is stone.  
```yaml
summoned_weapons_element: fire
```
Normal section for all weapons are listed, example:
```yaml
weapon_training:
  Small Edged: cutlass
  Light Thrown: bola
  Twohanded Blunt: maul           # Summoned
  Twohanded Edged: marauder blade # Summoned
  Large Edged: nimsha             # Summoned, turned from broadsword
  Large Blunt: mace               # Summoned, turned from hara
```
##### Note: This needs to be included for every weapon you will be using. You are able to turn weapons to alternate templates as shown below. 
```yaml
summoned_weapons:
- name: Twohanded Edged # Summons the default weapon
- name: Large Edged
  turn: true
- name: Large Blunt
  turn: true
- name: Twohanded Blunt
```
### Crossing Training
While not recommended (though this might help early, but haven't used it), if using Training-Manager:
```yaml
crossing_training:
- Summoning
```
# Magic Training
Most casters train the same way. As with most magic, if not all, casting the spell at 1 mana of minimum prep trains the skill completely, and bypasses any type of resistance. Most undead require this. Mana doesn't directly increase EXP gains. You can train to 1750 ranks of Targeted Magic with a 16 mana  Fire Balls, easily. Training warrior mages is varied though and you can do all sorts of things to fit your play style, but if you want the _easymode/mix-max_ way of training, align to Fire and run the following spells:
### Debilitation
Electrostatic Eddy is a very low-skill required AOE debil which will ultimately completely paralyze the engaged (or room) of enemies. It takes 80 skill to run effectively and auto-pilots the training of debilitation. You will never have to worry about debil moving, it will always be locked. Not only does this skill train debil, it also effectively decreases the ability, offensively and defensively of the critters you are fighting, making uphunting with weapons and buffs incredibly easy. 
```yaml
buff_spells:
  Electrostatic Eddy:
    recast: 0
    mana: 10
    cyclic: true
    expire: You release your connection to the
```
### Targeted Magic
Fire Ball is a very low skill required AOE and MULTISTRIKE Targeted Magic spell. Multi strike means that the spell will hit the same (or many) targets multiple times. AOE means it does this against all engaged. You will lock, and keep locked, Targeted Magic with this spell. Fire Ball does an AOE version of Fire Shards, basically.
```yaml
offensive_spells:
- name: Fire Shards
  mana: 2
  max_threshold: 1   # Use if only 1 target is in the room
- name: Fire Ball
  mana: 16
  min_threshold: 2   # Use if more than 1 target is in the room
```
### Augmentation/Warding/Utility
For these skills, as with all magic users, stick to spells that have no requirement while hunting. You don't want to use a required buff spell like Sure Footing while training, you will be casting at lower mana levels, especially later, effectively lowering their bonus and hindering your ability to hunt. Choose some good Analogous Pattern spells. I personally use GAF for Utility, MAF for Warding (this spell being recast during combat while high priority is fine to recast, since it falls off!), and EASE for Augmentation. These will last a very, very, very long time. Some guild spells will also work like ES.
Set them up to train in combat, which is the most efficient way. 
##### Note: You can train sorcery here as well!
```yaml
combat_spell_training:
  Utility:
    abbrev: AB
    symbiosis: true
    mana: 36
    cambrinth:
    - 36
  Warding:
    abbrev: ES
    symbiosis: true
    mana: 36
    cambrinth:
    - 36
  Augmentation:
    abbrev: EASE
    symbiosis: true
    mana: 36
    cambrinth:
    - 36
  Sorcery:
    abbrev: athlet
    symbiosis: true
    mana: 33
    camrbinth: 
    - 33
```
### Crossing Training
While not recommended, if using Training-Manager:
```yaml
crossing_training:
- Augmentation
- Warding
- Utility
```
## Example Warrior Mage YAMLs
[Zamecki](https://github.com/rpherbig/dr-scripts/tree/master/profiles/Samples/WarriorMage/Zamecki-setup.yaml)  
[Leustyin](https://github.com/rpherbig/dr-scripts/blob/master/profiles/Samples/WarriorMage/Leustyin-setup.yaml)  
[All WM Samples](https://github.com/rpherbig/dr-scripts/blob/master/profiles/Samples/WarriorMage) - A bit outdated, but may be easier to follow for newer users!  