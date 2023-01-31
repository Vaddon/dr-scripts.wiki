# The Basics

Auto mana is an optional value that may be set on a spell you've defined in your YAML that will make scripts that cast spells automatically use DISCERN to determine at what mana point a spell may be cast. For standard spells, this is pretty straightforward. A spell may be set in this manner by applying the `use_auto_mana` property to the spell in your YAML. Below is an example of what this setup might look like.

```yaml
ags: &ags
  Aggressive Stance: 
    use_auto_mana: true
```

# Symbiosis and Sorcery

### Introduction

As mentioned, the handling of regular spells with auto mana is straightforward. Symbiosis and sorcery spells, however, require a bit more complexity to get right. DISCERN doesn't provide the details needed to know exactly how much mana can be fed into a spell, but combat-trainer uses some specific logic to figure it out.

If you aren't familiar with Symbiosis and/or Sorcery, they are more advanced topics that a beginner can ignore. The official wiki has good information on both topics:
[Symbiosis](https://elanthipedia.play.net/Magical_research#Symbiosis)

[Sorcery](https://elanthipedia.play.net/Sorcery)

### How Do I Use It?

Thankfully, the actual usage of auto mana for symbiosis and sorcery spells isn't any more complicated than with regular spells. Just set the `use_auto_mana: true` property on the spell and combat-trainer will take care of the rest.

Please note that if you are using a script other than combat-trainer for magic training, auto mana is not currently supported for symbiosis and sorcery spells.

### Okay, but How Does it Work?

Each time combat-trainer prepares a standard auto mana spell, common-arcana checks how long it's been since the the discern data has been updated and updates if the elapsed time exceeds the update requirement (as determined by `check_discern_timer_in_hours`). Discern data is stored in each character's `discern` user variable.

For symbiosis and sorcery auto mana spells, common-arcana short circuits this logic and sets two important values in the discern data: `min` and `more`. Min reflects the minimum mana required to prepare a given spell. More is initially set to 0 the first time the spell is discerned. Once the min value is present, common-arcana will no longer discern the mana cost of this spell and just utilize the more value to determine the total mana that should be utilized by the spell, both for the initial prep and any cambrinth or harness that should be included.

So what makes more increase from 0? Each time combat-trainer casts a symbiosis or sorcery spell, the script checks how much experience was gained from casting the spell and compares it to the yaml variable `symbiosis_learning_threshold` (default value is 2). If the experience is equal to or more than the threshold, no changes will be made. If the spell fails to reach the specified threshold, however, then the script will increase `more` by 1. The next time the spell is prepared, common-arcana will provide new mana and cambrinth values based on the new more value. This will repeat until the threshold is reached or the spell backfires, in which case combat-trainer will reduce more by 1 and stop increasing it for this session.


