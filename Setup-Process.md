Here are the instructions for getting started using our scripts. We hope to automate some of these steps soon. These should all be onetime steps.

    ;repos download dependency.lic
        'dependency.lic' is the the script that will download and keep up-to-date all of the rest of our scripts
    ;trust dependency
        This lets the trusted script make files on your hard drive and download stuff from the internet - make sure you trust us before running this command
    ;dependency
    ;e migrate_scripts
        Warning, if you have a shared gemstone 4 and DR lich install this migration will screw up your gemstone setups. You can manually perform this step by adding dependency to your autostart list for any DR characters and removing autostarts for any of our scripts. Then you'll want to use ;e get_script('name of script') for each of our scripts
    ;e setup_profiles
        This made a new folder called profiles and copied in some default character profiles
        Profiles holds a collection of yaml files. Yaml is a flat file format for expressing data (like xml or json).
        base.yaml is data that will be loaded in for every character you run
        Yourname-setup.yaml is settings for a single specific character, specified by Yourname
        Yourname-otherthing.yaml are settings that will be imported if you provide an extra argument to a script. e.g. ;crossing-training otherthing
    We have some existing characters' config files in the same location as base.yaml. Make sure to rename the file to match your character if you'd like to use one:
        Barbarian: Sheltim-setup.yaml
        Bard: Thurmond-setup.yaml
        Cleric: Menacra-setup.yaml
        Empath: Selanas-setup.yaml
        Moon Mage: Mooselurk-setup.yaml
        Necromancer: Aevul-setup.yaml
        Paladin: Tekronn-setup.yaml
        Ranger: Etreu-setup.yaml
        Thief: Evissam-setup.yaml
        Trader: Cidemon-setup.yaml
        Warrior Mage: Torgro-setup.yaml
    Now you're ready to download and run any of our scripts. For each script you want (the full list is below), run:
        ;e get_script('script-name')
    You'll probably want to add some scripts you download to run automatically when you log in
        ;e autostart('script-name') will start it for all of your characters
        ;e autostart('script-name', false) will start it for only this character
        ;e echo(list_autostarts) will show you the files being autostarted on a given character
        ;e stop_autostart('script-name') will remove an autostarted file from the list
        ;e autostart(['drinfomon', 'common', 'spellmonitor']) to add many scripts at once
