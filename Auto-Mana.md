### The Basics

Auto Mana is an optional value that may be set on a spell you've defined in your YAML that will make scripts that cast spells automatically use DISCERN to determine at what mana point a spell may be cast. For standard spells, this is pretty straightforward. A spell may be set in this manner by applying the `use_auto_mana` property to the spell in your YAML. Below is an example of what this setup might look like.

```yaml
ags: &ags
  Aggressive Stance: 
    use_auto_mana: true
```

### Symbiosis and Sorcery

As mentioned, the handling of regular spells with auto mana is straightforward. Symbiosis and sorcery spells, however, require a bit more complexity to get right. DISCERN doesn't provide the details needed to know exactly how much mana can be fed into a spell, but combat-trainer uses some specific logic to figure it out.

[Symbiosis](https://elanthipedia.play.net/Magical_research#Symbiosis)
[Sorcery](https://elanthipedia.play.net/Sorcery)