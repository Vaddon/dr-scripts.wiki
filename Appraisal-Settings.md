## Description
Trains Appraisal outside of combat. It supports many ways of training, stationary to movement based options available (though not in every town).

###### If you practice combat, at 76 ranks you can appraise in combat! This is far more efficient! 
## Settings
Trains the list from top to bottom.
```yaml
appraisal_training:
- zills
- pouches
- gear
- bundle
- art
```
| Setting          | Purpose                                                       |
|------------------|---------------------------------------------------------------|
| zills            | Trains will zills                                             |
| pouches          | Trains with a pouch on you.                                   |
| gear             | Goes through your gear list, appraising items.                |
| bundle           | Appraises bundle if you have one.                             |
| art              | Travels to appraise art, this is only in the Crossing, you WILL run here! |
### Yaml Settings
The main setting required, this is an array that defaults to just art within the base.yaml.
```yaml
appraisal_training:
```
If using pouches, you are required to have two settings for obvious reasons:
```yaml
full_pouch_container: <name>
gem_pouch_adjective: <adj>
```
### Argument Settings
#### Appraise Focus
You can appraise focus an item, requires 200 Appraisal.
| Argument         | Purpose                                                       |
|------------------|---------------------------------------------------------------|
| focus            | Climb both undergondola and wyvern cliffs                     |
| item             | Item to use appraise focus with.                              |
## Usage
### Appraise Focus
`;appraisal focus item`
You can automatically use this script by invoking it as a before/after for Training Manager, or in a subsection of T2.
#### Training Manager
```yaml
crossing_training:
- Appraisal
```
#### T2
It's not recommended to have a subsection devoted entirely to Appraisal.
```yaml
- skill: Athletics
  start: 10
  scripts:
  - go2 roomnum
  - appraisal
``` 