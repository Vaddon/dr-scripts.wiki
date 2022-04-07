# Brand new installs

Download the all-in-one lich5 installer http://bit.ly/WinLich5

Double click lich.rbw and a pop-up will appear, enter your login information, choose your character. I'd encourage you to tick "Save this infor for quick game entry" but up to you.

that should be all, no autostarts are needed, dependency will auto-start, and auto-install. Wait till that finishes. Don't do anything until that finishes.

# Migrating from lich4 to lich5

Uninstall ruby, ruby4lich, etc... reboot. 
Download the installer above, run it. Don't copy anything into the new lich5 directory yet.
On first-run, it'll detect you're playing DR, and will perform first-time install stuff. Wait till the install completes.

* in theory you can copy your lich.db3 file and it'll just work. This has worked for me well, but I can't discount problems either.

# Copy the following files to their respective lich5 locations

1. entry.dat
2. character yamls
3. Do you want your log files? Copy those over, or just back them up somewhere nice and safe.
4. Character settings in lich. 
* Copy over your autostarts (remember we use `;e autostart` and not `;autostart` [Read the autostart sections here.](https://elanthipedia.play.net/Lich_script_repository))
* redo your go2 typeaheads if you use that feature
* redo your scroll stacker data (I haven't figured out how to copy this over without copying your whole DB over, sorry...)