# Brand new installs

Download the all-in-one lich5 installer http://bit.ly/WinLich5

Double click lich.rbw and a pop-up will appear, enter your login information, choose your character. I'd encourage you to tick "Save this infor for quick game entry" but up to you.

that should be all, no autostarts are needed, dependency will auto-start, and auto-install. Wait till that finishes. Don't do anything until that finishes.

# Migrating from lich4 to lich5

* in theory you can copy your lich.db3 file and it'll just work. This has worked for me well, but I can't discount problems either.
* if you copy your lich.db3 file, note to remove drinfomon and dependency from autostarts.

# Copy the following files to their respective lich5 locations

1. entry.dat
2. character yamls
3. Do you want your log files? Copy those over, or just back them up somewhere nice and safe.
4. Character settings in lich. 
* Copy over your autostarts (remember we use `;e autostart` and not `;autostart` [Read the autostart sections here.](https://elanthipedia.play.net/Lich_script_repository))
* redo your go2 typeaheads if you use that feature
* redo your scroll stacker data (I haven't figured out how to copy this over without copying your whole DB over, sorry...)