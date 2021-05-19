# WIP -  Work in Progress - Not finalized - WIP


This page will go over the required steps and packages needed to install and run lich in WSL (Windows Subsystem for Linux).  It is a moderately technical exercise, and you should be comfortable following technical documents/instructions before trying this, as this guide will not duplicate instructions available on other sites (for example setting up WSL itself).


## Setup Windows Subsystem for Linux (WSL) environment

### Install WSL2
Instructions with some troubleshooting steps for installing WSL on windows are available from [microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

### Install your chosen Linux Distro from the windows store

It is recommended to go with [kali-linux](https://www.kali.org/docs/wsl/win-kex/), as this distro also provides win-kex, which provides access to a non-X based gui.  While a GUI is not required to run lich on linux, without it you do need to set up your login profiles on another PC which can run lich.

### Update your linux install

It is always best to ensure your linux install is up to date after deploying it.  As root run the following commands:
* `apt update`
* `apt upgrade`

## Install Lich

### Install pre-reqs

The following packages are needed either for lich/profanityFE, or the ruby gems required by lich/profanityFE.

build-essential ruby-dev sqlite3 libsqlite3-dev libncurses5-dev libgirepository1.0-dev libgtk2.0-dev openssl libssl-dev tmux git wget

Use the package manager of your linux distro to install these.  For kali-linux and other debian based distros this would be apt.  As root, run 

* `apt install build-essential ruby-dev sqlite3 libsqlite3-dev libncurses5-dev libgirepository1.0-dev libgtk2.0-dev openssl libssl-dev tmux git wget`

### Compile and install required ruby gems

As root, run the following commands

* `gem install rake`
* `gem install sqlite3 curses logger gtk2 fiddle dl time rexml stringio zlib drb resolv openssl `

### Download core lich

You should create a directory where lich and profanity will be stored.  The following assume you are in that directory

Download the latest zip file from lichproject.org, and unzip it.  You can check https://lichproject.org/download.html for the latest version if the below fails.

* `wget https://lichproject.org/download/lich-4.6.52.zip`
* `unzip lich-4.6.52.zip`

This should produce the following output:
```
$ unzip lich-4.6.52.zip
Archive:  lich-4.6.52.zip
   creating: lich/
   creating: lich/scripts/
  inflating: lich/scripts/alias.lic
  inflating: lich/scripts/lnet.lic
  inflating: lich/scripts/go2.lic
  inflating: lich/scripts/mapmap.lic
  inflating: lich/scripts/vars.lic
  inflating: lich/scripts/narost.lic
  inflating: lich/scripts/autostart.lic
  inflating: lich/scripts/infomon.lic
  inflating: lich/scripts/repository.lic
  inflating: lich/lich.rbw
   creating: lich/data/
  inflating: lich/data/spell-list.xml
  inflating: lich/data/gameobj-data.xml
```

### Download Profanity

* `git clone https://github.com/rcuhljr/ProfanityFE.git profanity`

### Setup login profiles

