***
This is a WIP!
***
**Combat Trainer** is the default trainer for _dr-scripts_. If using **Training Manager** it is called by the **Hunting Buddy** script, or alternatively you can call it, as with all scripts, directly with `;combat-trainer <args>`. **Combat Trainer** is a central _**"Class"**_ which comprises several _**"Processes"**_. **Combat Trainer** has a process list that it cycles through, priority is top to bottom. 

### Process List
```
Setup
Spell
Pet
Ability
Loot
Manipulate
Trainer
Attack
```
```ruby
# Goes through each process calling each process's execute method.
@combat_processes.each do |process|
  @safety_process.execute(@game_state)
  break if process.execute(@game_state)
end
```
***
The settings will be sorted by these processes for organizational purposes.
***
# Processes
## Setup
## Spell
## Pet
## Ability
## Loot
## Manipulate
## Trainer
## Attack
