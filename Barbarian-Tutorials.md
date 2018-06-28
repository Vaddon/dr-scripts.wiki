# Combat Training
Training a Barbarian in DR-Scripts is pretty straight forward. Train all the weapons evenly, maintain stealth training (because it's easy), and climb the ladder. For a nearly-capped Barbarian example YAML, please check out [Chuno's](https://github.com/rpherbig/dr-scripts/blob/master/profiles/Chuno-setup.yaml) on the Github. 
## Weapons
The biggest question to begin with is how to train your weapons. There are 3 basic options:
1. Train all weapons in a single hunt (my personal recommendation). 
You're going to level/circle slowly anyway, so there's no reason to rush it. The benefit of being a Barb at higher circles is that you can train all weapons in a single hunt using whirlwind. Another addition I added was the ability to train weapons in the offhand while aiming, this has greatly increased our learning rates. An example of this power is:
```
   Parry Ability:   1### 56% very riveted  (29/34)     Small Edged:   1### 85% scrutinizing  (17/34)
     Large Edged:   1### 70% scrutinizing  (17/34) Twohanded Edged:   1### 67% very focused  (21/34)
     Small Blunt:   1### 38% scrutinizing  (17/34)     Large Blunt:   1### 30% scrutinizing  (17/34)
 Twohanded Blunt:   1### 83% analyzing     (18/34)          Slings:   1### 97% studious      (19/34)
             Bow:   1### 46% intrigued     (16/34)        Crossbow:   1### 25% scrutinizing  (17/34)
          Staves:   1### 11% scrutinizing  (17/34)        Polearms:   1### 43% scrutinizing  (17/34)
    Light Thrown:   1### 70% studious      (19/34)    Heavy Thrown:   1### 42% studious      (19/34)
        Brawling:   1### 78% analyzing     (18/34)  Offhand Weapon:   1### 76% riveted       (28/34)
   Melee Mastery:   1### 71% riveted       (28/34) Missile Mastery:   1### 69% very riveted  (29/34)
       Expertise:   1### 77% fascinated    (25/34)
```
2. Train 4 primary weapons (required for circling) in a main hunt, and train the other 11 in a second hunt.
3. Split the weapons into two hunts with 7 in one and 8 in the other.
This is how I originally did it, and I wish I hadn't. If doing this method, you should split your throwing weapons and loadables up so that you don't get such huge RTs. This may be a moot point with the new offhand training during aiming though.
## Stealth
Get [Panther](https://elanthipedia.play.net/Panther_Form), do not neglect stealth!
Early on the best way to train stealth is as a `training_ability`:
```
training_abilities:
  Stealth: 30
```
When you get 250 ranks of stealth or so, you'll hit minimum RT and be able to train with `use_stealth_attacks: true`. Both of these stop stealthing once you get above 31/34 stealth and just maintain that level over the rest of the hunt.
## Dual Load
Dual load is supported if you meet the [requirements](https://elanthipedia.play.net/Dual_load) using the below setting:
```
dual_load: true
```
## Expertise
This skill can be trained two ways with dr-scripts.

### Barbarian Analyze Combos
Four [analyze](https://elanthipedia.play.net/Analyze_command) combos are currently supported; we maintain the buffs and fill in with Analyze Flame, this helps maintain IF. Use `use_barb_combos: true` to automatically use them based on Expertise skill.
1. Flame (0 ranks)
2. Accuracy (50 ranks)
3. Damage (125 ranks)
4. Balance (600 ranks)


### Combat Manuevers
Combat Maneuvers in `training_abilities:`, is another method of training Expertise. This will use a maneuver on a timer based on the current weapon being held. 
```
training_abilities:
  Charged Maneuver: 30
```
## Whirlwinding
Whirlwind is supported if you meet the [requirements](https://elanthipedia.play.net/Whirlwind_(ability)). This is handled in DR-Scripts using `whirlwind_trainables`. We don't currently support two-handed whirlwinding. Two handers are used to maintain Barbarian Analyze Combos. You must use 1 handed templates for Whirlwinding. Turn combos on, turn weak attacks off (these override combos), and list all the weapons you want to use for whirlwinding in the `whirlwind_trainables` section:
```
use_barb_combos: true
use_weak_attacks: false
whirlwind_trainables:
  - Large Edged
  - Small Edged
  - Large Blunt
  - Small Blunt
  - Polearms
  - Staves
```
## Training While Aiming
This will train the lowest skill listed in the offhand. One of the benefits of Barbarians is that we can train large weapons in the offhand, so just put everything in there. Utilizes the setting `using_light_crossbow: true` which if set to true, opens up 'swinging' options in the trainer. 
> Remember, the weapons must be one handed and not a swappable weapon!
```
using_light_crossbow: true #only put true if true!
aiming_trainables:
- Tactics
- Brawling
- Small Edged
- Large Edged
- Small Blunt
- Large Blunt
- Light Thrown
- Heavy Thrown
- Staves
- Polearms
```
# Magic Training, Buffing, & Skill Recommendations
It is highly suggested that you aim for obtaining [Powermonger](https://elanthipedia.play.net/Powermonger) early as it gives the time remaining numbers for more accurate buffing, and helps maintain better levels of IF. Mastery's [Titan](https://elanthipedia.play.net/Titan) and [Tribalist](Tribalist ) are also imperitive as they give even more IF maintainance with their ability to lower the cost of our skills. Eventually you'll be at the point where you can maintain 5 berserks, 5 forms, and 3 meditations.

You can train magics a couple ways, they are:

## Magic Training
All of our skills are used in the `buff_nonspells` section. These skills are handled by doing the string on the timer. In the example below, the string `roar quiet wail` will be executed every 60 seconds.  You can literally put almost anything here and it will do that on the timer. `yell Chuno is my king: 30` is something I'm not opposed to. 👍 

Buff spells are also handled here. Using the `barb_buffs:` tag, you can list all of your abilities here. Most buffs are supported, some are not. Please see `lich/scripts/data/base-spells.yaml` for a list of supported Barb buffs. 
> Note that while Tsunami is listed, it isn't really supported at this time due to how it works with only held non thrown and non-ranged weapons.

```
buff_nonspells:
  roar quiet wail: 60
  barb_buffs:
  - Contemplation
  - Tenacity
  - Bastion
  - Python
  - Piranha
  - Eagle
  - Dragon
  - Monkey
  - Famine
  - Tornado
  - Earthquake
  - Wildfire
  - Landslide
```

## Barbarian Research
This is helpful early until you get more skills, and late when skills don't teach as well. This section only trains when the skill associated with it is below 30. This does incur a good sized RT (like 4-8 seconds), but you can research any skill in the `training_abilities` section:
```
training_abilities:
  Barb Research Warding: 120
  Barb Research Augmentation: 120
  Barb Research Debilitation: 120
```
# General Advice
If you feel like you are taking too much damage and having an issue climbing up, set `priority_defense: Parry Ability`, this should help. I actually run it all the time without an issue. Being a Weapons Primary, we drain quickly so this should be kept as capped as possible. 

It is imperative you train all weapons. Not doing so is a huge detriment to our guild. Lich is setup to do just that, take advantage of it. Don't be _that_ Barb!

