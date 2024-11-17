# Installing a Luanti/VoxeLibre server on FreeBSD

## Installing Luanti
[Luanti](https://www.luanti.org/) is available from the FreeBSD ports collection under its former *minetest* name.

Unless noted otherwise, all the instructions provided are to be executed with *root* privileges.
```Shell
pkg install minetest
minetest --version
```

The last command produces the following output:
```
Minetest 5.9.1 (BSD)
Using LuaJIT 2.1.1723681758 (OpenResty)
Built by Clang 18.1
Running on FreeBSD/14.1 amd64
BUILD_TYPE=Release
RUN_IN_PLACE=0
USE_CURL=1
USE_GETTEXT=1
USE_SOUND=1
STATIC_SHAREDIR="/usr/local/share/minetest"
STATIC_LOCALEDIR="/usr/local/share/locale"
```

Version 5.10.0 is not yet available in the ports collection.

## Installing the VoxeLibre game
[VoxeLibre](https://content.luanti.org/packages/Wuzzy/mineclone2/), the best Minecraft clone available, is not in the port collection.

If you have a window manager on your FreeBSD system, just launch *minetest* and install *VoxeLibre* from the "content" tab.

Otherwise, execute the following commands:
```Shell
cd /usr/local/share/minetest/
mkdir games
cd games
# fetch the latest available version from https://git.minetest.land/VoxeLibre/VoxeLibre/tags
fetch https://git.minetest.land/VoxeLibre/VoxeLibre/archive/0.87.2.tar.gz
tar vxzf 0.87.2.tar.gz
rm 0.87.2.tar.gz
minetest --gameid list
```

The last command produces the following output:
```
voxelibre
```

## Installing the VoxeLibre-Plus mod
[VoxeLibre-Plus](https://git.minetest.land/VoxeLibre/VoxeLibre-Plus) is the "official" modpack for VoxelLibre.

It goes beyond Minecraft compatibility and thus is optional.

```Shell
cd /usr/local/share/minetest/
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
Note that in order for VoxeLibre blocks to be correctly supported, you'll need to copy or link its colors.txt file (/usr/local/share/minetest/games/voxelibre/tools/colors.txt) in the same directory where the mapserver runs, that is to say your world folder (the one with the *world.mt* and *map.sqlite* files).

## Installing the mapserver mod
The [Mapserver mod](https://github.com/minetest-mapserver/mapserver/blob/master/doc/mod.md) is the complementary mod for the minetest-mapserver tool.

It enables the mapserver to show current players with their positions and current time in your server, and (optionally) to be able to craft additional map objects such as:
* POI: Point of interest
* Label: A street or city label
* Border: A border for cities or regions 

```Shell
cd /usr/local/share/minetest/mods
# fetch the latest available version from https://github.com/minetest-mapserver/mapserver_mod/tags
fetch https://github.com/minetest-mapserver/mapserver_mod/archive/refs/tags/3.1.tar.gz
tar vxzf 3.1.tar.gz
rm 3.1.tar.gz
mv mapserver_mod-3.1 mapserver_mod
```

## Creating a Luanti/VoxeLibre server
🚧 TODO

## Other mods that VoxeLibre server owners have been installing
Here are a few of those I've seen, with a personal appreciation of their usefulness:
* [j_mute](https://content.luanti.org/packages/j45/j_mute/) - Mute players that are spamming ❤️
* [notices](https://content.luanti.org/packages/Lone_Wolf/notices/) - Adds chatcommands server staff can use for announcements ❤️❤️
* [Playtimes](https://content.luanti.org/packages/Neuromancer/playtimes/) - /playtimes command lets users see the playtimes & last login time for all users on the server ❤️
* [Protector Redo (protector)](https://content.luanti.org/packages/TenPlus1/protector/) - Lets players craft special blocks to protect their builds or disable PVP in areas ❤️❤️
* [Sethome](https://content.luanti.org/packages/Minetest/sethome/) - Set a home position you can teleport back to anytime
* [eXtended Ban 2 (xban2)](https://content.luanti.org/packages/kaeza/xban2/) - Tempbanning and better banning by keeping track of usernames and IP addresses ❤️❤️

## Other mods that I want to try on my servers
Here's a list of those I noticed:
* [Trading](https://content.luanti.org/packages/ROllerozxa/trading/) - Trade items with other players
* 🚧 ...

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