## Description
Charges holy weapon if below 200 estimated remaining uses. Usable in Crossing or Shard Chadatru temples, or in a player-specified room using a holy icon. There is a large cooldown, and if too low circle & charisma, this could be bad. Best used independently on lower circle Paladins.

## Settings
```yaml
holy_weapon:
  weapon_name: serrated khopesh
  icon_name: shark icon
  icon_container: rucksack
  icon_room: 2866
```
| Setting        | Purpose                                                            |
|----------------|--------------------------------------------------------------------|
| holy_weapon    | Main setting which holds the others.                               |
| weapon_name    | Name of the weapon, must match the gear setting entry exactly, just like weapon_training does. This setting is required. |
| icon_name      | Name of the icon to get, optional.                                 |
| icon_container | Storage container holding the icon, not optional if using an icon. |
| icon_room      | Room to perform the ritual, not optional if using an icon.         |  
## Usage
You can automatically use this script by invoking it as a before/after for Training Manager, or in a subsection of T2.
#### Training Manager
```yaml
hunting_info:
- :zone:
  - goblin_shaman
  - goblins
  :duration: 20
  args:
  - d0
  before:
  - charge-holy-weapon
```
#### T2
```yaml
- skill: Large Edged
  start: 12
  scripts:
  - charge-holy-weapon
  - pray-chadatru
  - get2 buffroom
  - buff pre
  - hunting-buddy setup
  - safe-room
  - sell-loot Shard
  - restock
``` 