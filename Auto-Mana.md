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

Please note that if you are using a script other than combat-trainer or crossing-training for magic training, auto mana is not currently supported for symbiosis and sorcery spells.

### Okay, but How Does it Work?

When a spell is a Symbiosis or Sorcery spell and has the use_auto_mana property set to true on it, some special logic in common-arcana 
