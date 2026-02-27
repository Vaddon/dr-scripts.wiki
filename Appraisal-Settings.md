## Description
Trains Appraisal outside of combat by running tasks from `appraisal_training` top-to-bottom until Appraisal mindstate reaches ~30 (then it stops).

Supported training modes:
- Zills (low-rank filler)
- Gem pouches (including auto-sorting)
- Gear (appraises your equipment list)
- Bundle (quick appraise)
- Art (runs `study-art` to use the Crossing art gallery route)

> If you practice combat, at 76 ranks you can appraise in combat! This is far more efficient!

---

## Settings

### appraisal_training (required)
The script runs this list from top to bottom and stops when Appraisal mindstate hits ~30.

```yaml
appraisal_training:
- zills
- pouches
- gear
- bundle
- art
