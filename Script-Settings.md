***
#### This is a WIP migration from [Elanthipedia](https://elanthipedia.play.net/Lich_script_repository), if you don't find your script listed below, check there! 
###### Please contact me, blackheart#7719 on Discord, if you have any questions, concerns, or you want to help and get involved!
***

# Script List
#### [Appraisal](https://github.com/rpherbig/dr-scripts/wiki/Appraisal-Settings) - Trains the appraisal skill.
#### [Athletics](https://github.com/rpherbig/dr-scripts/wiki/Athletics-Settings) - Trains the athletics skill.
#### [Buff](https://github.com/rpherbig/dr-scripts/wiki/Buff-Settings) - Buffs your character using waggle sets, many scripts utilize this!
#### [Buffother](https://github.com/rpherbig/dr-scripts/wiki/Buffother-Settings) - Buffs another player using the Buff script!
#### [Charge Holy Weapon](https://github.com/rpherbig/dr-scripts/wiki/Charge-Holy-Weapon-Settings) - Charges a paladin's holy weapon.
#### [Combat Trainer](https://github.com/rpherbig/dr-scripts/wiki/Combat-Trainer-Settings) - Primary combat trainer for dr-scripts.
***
### Adding Script Settings Pages
1. Keep it alphabetical!
2. Make sure you add all the script's settings within the page, to the best of your knowledge. A key to this is to check the setup or initialize for the script before adding. Mistakes will be made, not an issue, just correct them.
```ruby
def initialize
  some settings
end
```
```ruby
def setup
  some settings
end
```
3. Name the github wiki page, **Scriptname-Settings**. This should be automatic if you name the New Page appropriately. So, pick.lic's page would be named Pick Settings, and the system will automatically name it:    
`https://github.com/rpherbig/dr-scripts/wiki/Pick-Settings`
4. Follow the same formatting as the others being sure to include a short description!

```markdown
#### [Display Text](https://page-link) - Short description of the script.
```