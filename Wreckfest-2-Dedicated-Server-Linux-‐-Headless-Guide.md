## Information and about this guide

This Guide is based off a Ubuntu Server 24.04 edition, please adjust accordingly for your distro.

- This Guide mostly follows a reddit thread for WF1 linux server setup, the only differences
are whats needed for WF2 vs WF1 to run.
- og source: https://www.reddit.com/r/Wreckfest/comments/xa9tqd/installing_wreckfest_server_on_linux/

- Note: The default save location for the server is used in this guide, you can optionally set your own directory.
however i tried and did not get it to work. you can set the save folder on the start up command
"Wreckfest2.exe --server --save-dir=" if you know how to set it up under wine linux.

**Pre-Req:**
- You know how to use cli linux.
- You will have pre-configured the server config files, server_config.scnf  server_privilege.sprv ready to go.
- copying those 2 files into the server.

## Server Software and Setup

**Update the Linux server if fresh installed and reboot** (assumes only root account)

`apt update && apt upgrade -y`

`reboot`

**Create a non-root account** (assumes you are root and have not done this already, else skip)

We are going to call the username server, because its going to run the server. (change to your liking)

`adduser server`

Follow the instructions.

**Give non-root user access to sudo**

`usermod -aG sudo server`

Once done, exit/logout of root, and login with the user account.

**Install steamcmd and software libraies**

`sudo apt install software-properties-common`

`sudo dpkg --add-architecture i386`

`sudo apt update`

`sudo apt install lib32gcc-s1 steamcmd`

**Install Wine**

`sudo apt install wine winbind`

**Install vnc**

`sudo apt install tightvncserver`

**Install tmux**

`sudo apt install tmux`

## Configuring the server

**Make the server directory**

`mkdir ~/wf2server`

**Run steamcmd and download the game**

* ~~At the time of making this guide the actual dedicated server software does not allow clients to connect properly, so the actual game needs~~
~~to be installed, this is roughly 15Gb, make sure you have the drive space for it.~~

* As of Game Update #1, the Dedicated server functions correctly, the actual server data size is ~800MBs.

steamcmd +force_install_dir ~/wf2server +@sSteamCmdForcePlatformType windows +login Anonymous +app_update 3519390 validate +quit
( This is all one line, copy it and paste it in the cli)

* ~~Since the game requires to be purchased you will need login with your steam credentials to download the game. replace "Yoursteamaccounthere"~~
~~with your acutual account name, You will be prompted to enter your password and steam guard code if you have it.~~
No longer required, Anonymous now works.

**Configure ufw firewall**

We are going to add general steam ports and the game port.

Confirm ufw is installed

`sudo ufw status`

On a fresh install this should return inactive.

If not installed, install it with `sudo apt install ufw`

enter the following each one at a time:

`sudo ufw allow 22`

`sudo ufw allow 30100`

Once done, enable the firewall.

`sudo ufw enable`

Follow the prompts and type y and enter, when it asks.

## Server startup and post configuration

**Start the WF2 Server to setup initial configuration**

Change into the WF2 server folder

`cd ~/wf2server`

run `tmux`

once in tmux run `vncserver`

Once vnserver runs note the number it displays

e.g New 'X' desktop is localhost:1

You will need change this for the startup command DISPLAY=:? . change the ? to the number vncserver gave you.

In our case it was 1, so we will use 1 for the command.

Start the server, enter the following command:

`DISPLAY=:1 wine .\\Wreckfest2.exe --server`

~~The Server will now start, you wont see any text in the window as that's how it works ( at the time of this guide is written )~~

You can view the server console, follow the section "viewing the server console" at the bottom of this guide.

You can check the server cpu usages, once it settles it will be low usage. 

If you want to check the usage, detach from the tmux session. Crtl+B then D, or you can kill the server with Crtl+C

running the server would have setup the directory we need for the 2 server config files.

Detach from the tmux session. (if you didnt check usages)

You can re-attach the session with `tmux attach-session` if you need to.

**Copy the 2 Server files into this directory**

Copy the 2 files onto the server, how you do this is up to you.

save them in the WF2 server directory.

Once you have copied the files into the server, we need to move them to the save directory for the server.

We need to copy each file. enter each line. You should still be in the server directory.

`cp server_config.scnf ~/.wine/drive_c/users/server/AppData/Local/'Wreckfest 2'`

`cp server_privilege.sprv ~/.wine/drive_c/users/server/AppData/Local/'Wreckfest 2'`

the files are now in the default save directory for the server, when the server runs it should load these config files.

**Start the server**

Change back into the WF2 server directory.

`cd ~/wf2server`

Re-attach the tmux session from before. 

`tmux attach-session`

You maybe able to press up arrow and command below will appear, you can hit enter.
if not you will need to copy paste it again or type it in again.

`DISPLAY=:1 wine .\\Wreckfest2.exe --server`

Server will now load with your config with your admin access.

13. Run Game and search for your server with what your called it.

if it does not show up, which can happen, you can connect to it directly via IP option in game

enter the server IP Address followed by the port ( IP:30100 ) and connect. If it worked you will be in your server lobby.

Enjoy!

## Viewing the Server Console

If you wish to view the console, do the following.

for the vncserver, make sure the password for it, is very strong.

Do `ss -tulpn` in the console and look for ports open from 590x.\

x = the port number which can vary from 0-9.

Add `sudo ufw allow 590x` to allow connections for the vncserver.

use a vnc client and connect to the vncserver via IP:590x.

enter the password you set before, and a console window will appear.

* The colors will be weird and washed out, there is currently no method to fix this

the console is interactive and you can type things into it.

## Additional Steps

If this is a planned long term server, I recommnend to secure your linux server.
there is linux server hardening guides on the net that can get your started.

* If you want to help contribute to this guide, help with errors etc, make a [new issue](https://github.com/Energritz/Guides/issues) and ill look into it.