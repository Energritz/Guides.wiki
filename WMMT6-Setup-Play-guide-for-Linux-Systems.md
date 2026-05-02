
**Pre-Requisites**
* A Linux system, Duh!
* Working Steam install aka can already play games with proton.
* A Working game controller detected by OS/Steam, kb is for noobs. steamdeck users rejoice!
* If you have a distro that has a "gaming" package, to help playing games easier, make sure you have it installed.
* Some command line and patience.

Please note, there are many linux systems, you may or will likely have to tailor this guide
to your distro (Linux OS), however most commands in linux do generally work across distro's.
The likely issue you will run into is package managers on distro's will have different commands
to update packages etc.

I personally use CachyOS (Arch Linux), so this guide will be based off that.


We will be using steam to run everything in the guide, if you are currently running wmmt6 outside of steam
using wine, you may have to adjust the guide to make this work with wine, it will be up to you to config this yourself.

Ok so lets open up steam

lets add a non-steam game, add TekP Client.

Next you will need to change the compatibility, you can do this by right clicking the tekp tile in the library.

Go to compatibility, and select Proton 9.0-4. You can try other versions or proton like Proton Experimental or 
Proton-GE.

(I use Proton 9.0-4 because when the background video loads after loading the game, the game crashes for me, i know
this is likely a video codec i don't have, however since i don't know a version that works, 9.0-4 loads placeholder video
and the game runs, the video doesnt functionally affect the game)

**== Optional section ==**

If you want other proton versions, install ProtonUp-Qt via your package manager.
ProtonUp-Qt is a very handy app that lets you download various Proton versions for Steam, Lutrus and others.

once you have ProtonUp-Qt or already have it installed, run the app. A small window will appear, with current versions of proton layers installed.

Make sure steam is selected in the drop down menu for "Install for:" what can be selected here depends on what you have installed.
Like Steam, Lutris and others etc.

Next click the "Add version" button on the bottom left. 

On the next window, you will see 2 drop down menus.

The top menu is the Proton Layer type you can use, this includes Proton-GE and others!

For the top menu, select for example GE-Proton

The bottom menu is the version of that layer, it should choose the most current version unless you choose a version.

Once you have done that click the "Install" button on the bottom, wait for it to download and install.

Close and restart steam after install. Your version should now be listed in the list of proton versions available.

* You are welcome to choose whatever version you like, however whether the game will launch or not is another matter.
* You can also assign a proton version to specific games with the "Show game list" button, set and reload steam.

**=====**

Assuming you chose steams own version, you can now launch TekP.

Hopefully TekP window pops up, may have to wait a bit if it's the first launch.

Once TekP has launched, setup your controller config and keybinds and settings etc.

In settings, for game location, you will have to navigate to the install location, for me this was Z: drive. Yours maybe different.

* For this reason, try not have the game located several folders deep... Most common things be found in Z:/home/[Username]/

At this point you shouldn't have to modify other settings, and click save settings.

Now **DO NOT LAUNCH THE GAME** yet, we will need to add a firewall rule for Maxiterminal that runs when you launch the game.
otherwise you will be stuck at checking... in the boot menu.

* This assumes your distro has a firewall running, with either iptables or ufw. If your distro uses iptables, you will need to
adjust the following rule to add it for iptables. CachyOS uses ufw for firewall rules.

Now open up the terminal/cli/console app, yes most people are scared of it, but we are only adding 1 line here.

do the following command: `sudo ufw allow in proto udp to 225.0.0.1 port 50765`

* You maybe prompted to enter your password when entering this command, will need to do this.
* once you enter the command, if a new line appears the command was successfull, if not it will display an error message.
* if a error message appears you will need to look into it for your distro.

Once done, close out of the terminal/cli/console app then save any settings in TekP, close it and reload it.

You should now be good to go, click launch game.

* If the game gets stuck at checking...  at any point in the boot menu, close the game and TekP. wait for a few seconds. reload TekP and play.

* If you encounter game warning errors, you can ask in your providers support channel or check the troubleshoot guide (if available)

* If you want to help contribute to this guide, help with errors etc, make a [new issue](https://github.com/Energritz/Guides/issues) and ill look into it.