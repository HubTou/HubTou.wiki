# Installing a Luanti/VoxeLibre server on FreeBSD

## Installing Luanti
[Luanti](https://www.luanti.org/) (previously called *minetest*) is available from the FreeBSD ports collection.

Unless noted otherwise, all the instructions provided are to be executed with *root* privileges.
```Shell
pkg install luanti
luanti --version
```

The last command produces the following output:
```
Luanti 5.10.0 (BSD)
Using LuaJIT 2.1.1728714540 (OpenResty)
Built by Clang 18.1
Running on FreeBSD/14.1 amd64
BUILD_TYPE=Release
RUN_IN_PLACE=0
USE_CURL=1
USE_GETTEXT=1
USE_SOUND=1
STATIC_SHAREDIR="/usr/local/share/luanti"
STATIC_LOCALEDIR="/usr/local/share/locale"
```

## Installing the VoxeLibre game
[VoxeLibre](https://content.luanti.org/packages/Wuzzy/mineclone2/), one of the best Minecraft clone available, is not in the port collection.

If you have a window manager on your FreeBSD system, just launch *luanti* and install *VoxeLibre* from the "content" tab.

Otherwise, execute the following commands:
```Shell
cd /usr/local/share/luanti/
mkdir games
cd games
# fetch the latest available version from https://git.minetest.land/VoxeLibre/VoxeLibre/tags
fetch https://git.minetest.land/VoxeLibre/VoxeLibre/archive/0.87.2.tar.gz
tar vxzf 0.87.2.tar.gz
rm 0.87.2.tar.gz
luanti --gameid list
```

The last command produces the following output:
```
voxelibre
```

## Installing the VoxeLibre-Plus mod
[VoxeLibre-Plus](https://git.minetest.land/VoxeLibre/VoxeLibre-Plus) is the "official" modpack for VoxelLibre.

It goes beyond Minecraft compatibility and thus is optional.

```Shell
cd /usr/local/share/luanti/
mkdir mods
cd mods
fetch https://git.minetest.land/VoxeLibre/VoxeLibre-Plus/archive/master.tar.gz
tar vxzf master.tar.gz
rm master.tar.gz
```

## Installing the minetest-mapserver Web server
[minetest-mapserver](https://github.com/minetest-mapserver/mapserver) is a must-have realtime map server for Luanti.

In order to install it, you'll need a Go compiler and [rollup.js](https://rollupjs.org/), a JavaScript module bundler.

### Installing the Go compiler
The Go language compiler is (of course!) in the FreeBSD ports collection.
```Shell
pkg install go
go version
```

The last command produces the following output:
```
go version go1.21.13 freebsd/amd64
```

### Installing the rollup tool
```Shell
pkg install npm
npm install --global rollup
npm ls -g
```

The last command produces the following output:
```
/usr/local/lib
├── corepack@0.29.3
├── npm@10.9.0
└── rollup@4.25.0
```

### Installing the minetest-mapserver Web server
Following the [build instructions](https://github.com/minetest-mapserver/mapserver/blob/master/doc/building.md), execute these commands:

```Shell
cd /tmp
# select the latest available version from https://github.com/minetest-mapserver/mapserver/releases
fetch https://github.com/minetest-mapserver/mapserver/archive/refs/tags/v4.9.1.tar.gz
tar vxzf v4.9.1.tar.gz
cd mapserver-4.9.1/public
rollup -c rollup.config.js
cd ..
go build
install -o root -g wheel -m 755 mapserver /usr/local/bin
mapserver -version
```
Note that in order for VoxeLibre blocks to be correctly supported, you'll need to copy or link its colors.txt file (/usr/local/share/luanti/games/voxelibre/tools/colors.txt) in the same directory where the mapserver runs, that is to say your world folder (the one with the *world.mt* and *map.sqlite* files). But we'll see that later...

## Installing the mapserver mod
The [Mapserver mod](https://github.com/minetest-mapserver/mapserver/blob/master/doc/mod.md) is the complementary mod for the minetest-mapserver tool.

It enables the mapserver to show current players with their positions and current time in your server, and (optionally) to be able to craft additional map objects such as:
* POI: Point of interest
* Label: A street or city label
* Border: A border for cities or regions 

```Shell
cd /usr/local/share/luanti/mods
# fetch the latest available version from https://github.com/minetest-mapserver/mapserver_mod/tags
fetch https://github.com/minetest-mapserver/mapserver_mod/archive/refs/tags/3.1.tar.gz
tar vxzf 3.1.tar.gz
rm 3.1.tar.gz
mv mapserver_mod-3.1 mapserver_mod
```

## Creating a Luanti/VoxeLibre server

### Create a system account and directory
First, we create a new, unprivileged, system account to run the server (or one of them) and own its files:
```Shell
adduser -w random -M 0750 -f - << EOF
luanti::::::Luanti server owner::/bin/sh:
EOF
```

### Configure the server
Then we initialize the server configuration:
```Shell
cd ~luanti
cp /usr/local/etc/minetest.conf voxelibre.conf
cat /usr/local/share/luanti/games/voxelibre/minetest.conf >> voxelibre.conf
chown luanti voxelibre.conf
```

And we edit it to our liking.

Be peculiarly sure to set the following parameters in the Server section:
```
#    Name of the player.
#    When running a server, clients connecting with this name are admins.
#    When starting from the main menu, this is overridden.
#    type: string
# name =

### Serverlist and MOTD

#    Name of the server, to be displayed when players join and in the serverlist
.
#    type: string
# server_name = Luanti server

#    Description of server, to be displayed when players join and in the serverl
ist.
#    type: string
# server_description = mine here

#    Domain name of server, to be displayed in the serverlist.
#    type: string
# server_address = game.minetest.net

#    Homepage of server, to be displayed in the serverlist.
#    type: string
# server_url = https://minetest.net

#    Automatically report to the serverlist.
#    type: bool
# server_announce = false

#    Send names of online players to the serverlist. If disabled only the player
 count is revealed.
#    type: bool
# server_announce_send_players = true

#    Announce to this serverlist.
#    type: string
# serverlist_url = servers.minetest.net

#    Message of the day displayed to players connecting.
#    type: string
# motd =

#    Maximum number of players that can be connected simultaneously.
#    type: int min: 0 max: 65535
# max_users = 15

#    If this is set, players will always (re)spawn at the given position.
#    type: string
# static_spawnpoint =
```

Eventually review settings in the *Networking*, *Server Security*, *Client-side Modding*, *Server Gameplay* and *Mapgen* sections (and everything else if you are motivated).

And set this:
```
disallow_empty_password = true
```

### Initial server launch
Create start and a stop scripts for the server:
```Shell
cat > startvl << EOF
#!/bin/sh
export HOME=/home/luanti
export LOGFILE=/dev/null
cd $HOME
nohup luantiserver --gameid voxelibre --config voxelibre.conf > ${LOGFILE} 2>&1 &
echo $! > voxelibre.pid
EOF

cat > stopvl << EOF
#!/bin/sh
export HOME=/home/luanti
cd ${HOME}
if [ -f voxelibre.pid ]
then
        PID=`cat voxelibre.pid`
        kill -TERM ${PID}
        rm voxelibre.pid
else
        echo "Luanti/VoxeLibre server doesn't seem to be running?"
fi
EOF

chmod 755 startvl stopvl
chown luanti:luanti startvl stopvl
```

Then:
* ⚠️ **switch to your newly created luanti account**,
* execute the *startvl* script,
* wait a minute,
* execute the *stopvl* script.

The server log is located in "*.minetest/debug.txt*".

Check if you find error messages inside. If yes, fix them. If no, continue...

Get into your "*.minetest/worlds/world*" directory, and edit your *world.mt* file to change the *load_mod_* directives to true.

If you only installed the 2 mods we discussed so far, there you'll find:
```
load_mod_mcl_more_recipes = false
load_mod_mcl_more_blocks = false
load_mod_mcl_modpack_ver = false
load_mod_mcl_end_portal_bucket = false
load_mod_mcl_extra_structures = false
load_mod_mcl_amethyst_extras = false
load_mod_mcl_crimson_extras = false
load_mod_mcl_copper_stuff = false
load_mod_mapserver = false
```

## Creating the companion minetest-mapserver
From the previous "*.minetest/worlds/world*" directory, execute the following instructions:
```Shell
ln -s /usr/local/share/minetest/games/voxelibre/tools/colors.txt .
mapserver -createconfig
export MS_URL = "http://127.0.0.1:8080" # set this according to your config
export MS_KEY = "ZJoSpysiKGlYexof"  # set this according to your config

cat >> /home/luanti/voxelibre.conf << EOF

# Mapserver settings
secure.http_mods = mapserver_mod
mapserver.url = ${MS_URL}
mapserver.key = ${MS_KEY}
mapserver.enable_crafting = true
EOF
```

If you want the Web server to bind to a different TCP port than 8080 (which is usually scanned by a lot of people), change the port number to what suits you in the *mapserver.json* file.

You also need to put the final values for your server's IP address, port and autogenerated key in the *MS_URL* and *MS_KEY* variables above...

Then let's create *startms* and *stopms* scripts in the HOME directory:
```Shell
cd

cat > startms << EOF
#!/bin/sh
export HOME=/home/luanti/.minetest/worlds/world
export LOGFILE=/home/luanti/mapserver.log
cd $HOME
nohup mapserver > ${LOGFILE} 2>&1 &
echo $! > mapserver.pid
EOF

cat > stopms << EOF
#!/bin/sh
export HOME=/home/luanti/.minetest/worlds/world
cd ${HOME}
if [ -f mapserver.pid ]
then
        PID=`cat mapserver.pid`
        kill -TERM ${PID}
        rm mapserver.pid
else
        echo "Minetest-Mapserver doesn't seem to be running?"
fi
EOF

chmod 755 startms stopms
chown luanti:luanti startms stopms
```

## Servers launch!
We're now ready to launch the servers:
```Shell
cd ~luanti
./startms
./startvl
```

The scripts are to be launched in the order indicated, though it would probably be better to merge them in order to avoid human errors...

You can point your favourite Web browser to the mapserver URL, and your Luanti client to your server's IP:port address. 
You'll now be able to prepare the server to welcome its first players, before announcing the server availability to the world!

And probably you'll want to add additional mods.

## Other mods that VoxeLibre server owners have been installing
Here are a few of those I've seen, with a personal appreciation of their usefulness:
* Server administration:
  * [j_mute](https://content.luanti.org/packages/j45/j_mute/) - Mute players that are spamming ❤️
  * [notices](https://content.luanti.org/packages/Lone_Wolf/notices/) - Adds chatcommands server staff can use for announcements ❤️❤️
  * [eXtended Ban 2 (xban2)](https://content.luanti.org/packages/kaeza/xban2/) - Tempbanning and better banning by keeping track of usernames and IP addresses ❤️❤️
* Gameplay:
  * [Protector Redo (protector)](https://content.luanti.org/packages/TenPlus1/protector/) - Lets players craft special blocks to protect their builds or disable PVP in areas ❤️❤️
* Comfort:
  * [Playtimes](https://content.luanti.org/packages/Neuromancer/playtimes/) - /playtimes command lets users see the playtimes & last login time for all users on the server ❤️
  * [Sethome](https://content.luanti.org/packages/Minetest/sethome/) - Set a home position you can teleport back to anytime

## Other mods that I want to try on my servers
Here's a list of those I noticed:
* Server administration:
  * [Chat Log](https://content.luanti.org/packages/AntumDeluge/chatlog/) - Save chat history
  * [Inventory Admin](https://content.luanti.org/packages/Impulse/inventory_admin/) - Enables admins to manage the inventory of players
  * [Serverguide](https://content.luanti.org/packages/AiTechEye/serverguide/) - The serverguide
* Gameplay:
  * Economy (choose one of):
    * [BitChange](https://content.luanti.org/packages/Krock/bitchange/) - Money items for your world
    * [Currency](https://content.luanti.org/packages/mt-mods/currency/) - Provides shops, barter tables, safes, and multiple denominations of currency, called "Minegeld" ❓
  * Player factions (choose one of):
    * [Equipes](https://content.luanti.org/packages/Zughy/parties/) - Rejoin your friends and create a team!
    * [Playerfactions](https://content.luanti.org/packages/mt-mods/playerfactions/) - A simple mod which allows player created factions
  * Misc.:
    * [PVP Toggle](https://content.luanti.org/packages/Impulse/pvp_toggle/) - Enables you to choose whether you want to PVP or not
    * [Server Shops](https://content.luanti.org/packages/AntumDeluge/server_shop/) - Shops intended to be set up by server administrators
    * [Trading](https://content.luanti.org/packages/ROllerozxa/trading/) - Trade items with other players
* Comfort:
  * [Bed Notifications](https://content.luanti.org/packages/Bob64/bed_notify/) - This adds chat messages that tell other players when a player leaves or enters a bed and when players can sleep
  * [Chat Translator](https://content.luanti.org/packages/Droog71/chat_translator/) - Translates chat messages in Minetest using LibreTranslate
  * [Inventory Pouches](https://content.luanti.org/packages/Impulse/inventory_pouches/) - Adds inventory pouches
  * [VoxeLibre /sit and /lay](https://content.luanti.org/packages/rudzik8/mcl_cozy/) - Sit and lay using chat commands in VoxeLibre (ex. MineClone2) or Mineclonia
* ...

## Server maintenance
Monitoring the servers availability, restarting them if they crash, making backups are beyond the intended scope of this post.

# Installing a Lua/Luanti development environment on FreeBSD
As I intend to do some mod development for Luanti/VoxeLibre, here are some Lua tools that can be helpful.

## Installing Lua, its packages manager and a linter
They all are in the FreeBSD ports collection, as well as [many other Lua packages](https://www.freshports.org/search.php?stype=name&method=match&query=lua&num=100&category=&orderby=category&orderbyupdown=asc&search=Search&format=html&branch=head):
```Shell
pkg install lua54
pkg install lua54-luarocks # the packages manager
pkg install lua54-luacheck # a Lua linter
luarocks54 list
luacheck -v
```

The [Luanti Modding Book](https://rubenwardy.com/minetest_modding_book/en/index.html) has detailed information about how to [configure LuaCheck for Luanti error checking](https://rubenwardy.com/minetest_modding_book/en/quality/luacheck.html).

---
[Comments for this post](https://github.com/HubTou/HubTou/discussions/1)