# ATTENTION

There is currently an issue with a missing cert that comes with Ruby's package manager. If you see either of the following two errors when installing lich or running dependency for the first time please follow the [[instructions here|Solving-RubyGems-Error]] to resolve the error.

`--- Lich: error: Could not find a valid gem 'rest-firebase' (~> 1.1.0) locally or in a repository`

`Unable to download data from https://rubygems.org/ - SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed`

# ATTENTION

## Getting started
Here are the instructions for getting started using our scripts. We hope to automate some of these steps soon. These should all be onetime steps.

1. `;repos download dependency.lic`
    * 'dependency.lic' is the the script that will download and keep up-to-date all of the rest of our scripts
    * Do **NOT** download any other scripts from ;repository unless someone tells you to, some of them conflict with our scripts.
1. `;trust dependency`
    * This lets the trusted script make files on your hard drive and download stuff from the internet - make sure you trust us before running this command
1. `;dependency install`
    * This downloads all of our scripts (and backs up any you had locally with the same name)
    * Did this step not work? Scroll up to the ATTENTION section at the top of this page for help.
    * This made a new folder called profiles inside the script directory and copied in some default character profiles
    * Profiles holds a collection of YAML files.
    * See [[Introduction-to-Character-Settings]] for more information on what YAML files are.
1. Dependency is now set up and has downloaded all of our scripts, you do not need to use ;repos to access any of our scripts, and you won't need to ;trust any other scripts.
1. We have some sample config files in the Lich/scripts/profiles/ directory, the same location as base.yaml. Make sure to rename the file to match your character if you'd like to use one:
    * Barbarian: SampleBarbarian-setup.yaml
    * Bard: SampleBard-setup.yaml
    * Cleric: SampleCleric-setup.yaml
    * Empath: Selanas-setup.yaml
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
    * `;e autostart(['drinfomon', 'common', 'spellmonitor'])` to add many scripts at once
