Non-weapon skills to practice while in combat.

Supported keys:
* `Perc`: perceive
* `PercMana`: perceive mana
* `Perc Health`: perceive health
* `Astro`: predict weather
* `App`: appraise
* `App Quick`: appraise quick
* `App Careful`: appraise careful
* `Tactics`: random use one of weave, bob, or circle
* `Hunt`: hunt
* `Pray`: pray meraud
* `Scream`: scream concussive
* `Khri Prowess`: khri prowess
* `Stealth`: hide until hidden, then stalk

## Barbarian ONLY:  

Barb Meditate Research was introduced in Magic 3.1. This allows for the training of magic skills without the need for starting and stopping abilities.  

* `Research Augmentation` - Uses meditate research monkey to train Augmentation
* `Research Warding` - Uses meditate research skill to train Warding
* `Research Debilitation` - Uses meditate research skill to train Debilitation

## For each key, these sub-settings are deprecated and should not be used:
* `check`: The skill for which this key will gain experience. Used to de-prioritize skills which are already mindlocked.
* `cooldown`: The cooldown, in seconds, before this ability can be used again.

### Example (old)

    training_abilities:
      Hunt:
        :check: Perception
        :cooldown: 80

### Example (new)

    training_abilities:
      Hunt: 80