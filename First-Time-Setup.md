## Getting started
Here are the instructions for getting started using our scripts. We hope to automate some of these steps soon. These should all be onetime steps.

1. `;repository download dependency.lic`
    * 'dependency.lic' is the the script that will download and keep up-to-date all of the rest of our scripts
    * If the repository is not available (it goes offline from time to time), you can download the same file from here, and continue the rest of the instructions (skipping any that mentions running `;repository`. - Note that in this case, until the repository is brought back online, the mapdb cannot be downloaded, and go2, which is needed for many scripts, will need to be acquired through other means.
1. `;trust dependency`
    * This lets the trusted script make files on your hard drive and download stuff from the internet - make sure you trust us before running this command. If you get an error saying trust is not supported anymore, you installed a newer ruby than v2.2 that doesn't support it and it's perfectly fine to ignore this error.  (Deprecated Ruby Feature - It is totally fine if the step fails.  You can move on.) 
1. `;dependency install`
    * This will take some time, you need to wait until you see `[dependency: Restarting Dependency in 2 seconds...]` before proceeding to the next step.
    * This downloads all of our scripts (and backs up any you had locally with the same name)
    * This made a new folder called profiles inside the script directory and copied in some default character profiles
    * Profiles holds a collection of YAML files.
    * See [[Introduction-to-Character-Settings]] for more information on what YAML files are.
1. Dependency is now set up and has downloaded all of our scripts, you do not need to use `;repository` to access any of our scripts, and you won't need to `;trust` any other scripts.
1. `;e use_lich_fork` use this command while in game to switch over to the fork with many fixes , including `;go2` ones specific to DR, fixing cleric and climbing issues, and adding other front end support such as genie.
1. `;repos download narost-glass.lic` (transparent) or `;repos download narost.lic` (opaque) - Provides a searchable map system which displays either Tsoran or Kythryn's maps, with the added ability to click a room for movement.
1. `;setupaliases` this will set up common commands that you can use, such as typing map to bring up narost, and cc to check your circle requirements.
1. If you are just coming back from a long time away, make sure monsterbold is set. run 'SET MONSTERBOLD`
1. We have some sample config files in the Lich/scripts/profiles/ directory, the same location as base.yaml. Make sure to rename the file to match your character if you'd like to use one:
    * Barbarian: SampleBarbarian-setup.yaml
    * Bard: SampleBard-setup.yaml
    * Cleric: SampleCleric-setup.yaml
    * Empath: SampleEmpath-setup.yaml
    * Moon Mage: SampleMoonMage-setup.yaml
    * Necromancer: Aevul-setup.yaml
    * Paladin: SamplePaladin-setup.yaml
    * Ranger: SampleRanger-setup.yaml
    * Thief: SampleThief-setup.yaml
    * Trader: Cidemon-setup.yaml
    * Warrior Mage: SampleWarriorMage-setup.yaml
1. You'll probably want to add some scripts you download to run automatically when you log in
    * `;e autostart('script-name')` will start it for all of your characters
    * `;e autostart('script-name', false)` will start it for only this character
    * `;e echo(list_autostarts)` will show you the files being autostarted on a given character
    * `;e stop_autostart('script-name')` will remove an autostarted file from the list
    * `;e autostart(['textsubs', 'roomnumbers'])` to add many scripts at once. This one is highly recommended for every person to run.
1. Type `;links` to see links to other helpful resources, including this guide.
