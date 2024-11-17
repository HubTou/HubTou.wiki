# Installing a Luanti/VoxeLibre server on FreeBSD

## Installing Luanti
[Luanti](https://www.luanti.org/) is available from the FreeBSD ports collection under its former *minetest* name.
```Shell
# cd /usr/ports/games/minetest
# make install clean
# minetest --version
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

## Installing the VoxeLibre game
[VoxeLibre](https://content.luanti.org/packages/Wuzzy/mineclone2/), the best Minecraft clone available, is not in the port collection.

If you have a window manager on your FreeBSD system, just launch *minetest* and install *VoxeLibre* from the "content" tab.

Otherwise, execute the following commands:
```Shell
# cd /usr/local/share/minetest/
# mkdir games
# cd games
# # fetch the latest available version from https://git.minetest.land/VoxeLibre/VoxeLibre/tags
# fetch https://git.minetest.land/VoxeLibre/VoxeLibre/archive/0.87.2.tar.gz
# tar vxzf 0.87.2.tar.gz
# rm 0.87.2.tar.gz
# minetest --gameid list
```

The last command produces the following output:
```
voxelibre
```

## Installing the VoxeLibre-Plus mod
[VoxeLibre-Plus](https://git.minetest.land/VoxeLibre/VoxeLibre-Plus) is the "official" modpack for VoxelLibre.

It goes beyond Minecraft compatibility and thus is optional.

```Shell
# cd /usr/local/share/minetest/
# mkdir mods
# cd mods
# fetch https://git.minetest.land/VoxeLibre/VoxeLibre-Plus/archive/master.tar.gz
# tar vxzf master.tar.gz
# rm master.tar.gz
```

## Installing the minetest-mapserver Web server
[minetest-mapserver](https://github.com/minetest-mapserver/mapserver) is a must-have realtime map server for Luanti.

In order to install it, you'll need a Go compiler and [rollup.js](https://rollupjs.org/), a JavaScript module bundler.

### Installing the Go compiler
The Go language compiler is (of course!) in the FreeBSD ports collection.
```Shell
# cd /usr/ports/lang/go
# make install clean
# go version
```

The last command produces the following output:
```
go version go1.21.13 freebsd/amd64
```

### Installing the rollup tool
```Shell
# cd /usr/ports/www/npm
# make install clean
# npm install --global rollup
# npm ls -g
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

The lines with "for VoxeLibre compatibility" comments are optional. Moreover they do not seem to change the binary produced...

```Shell
# cd /tmp
# # select the latest available version from https://github.com/minetest-mapserver/mapserver/releases
# fetch https://github.com/minetest-mapserver/mapserver/archive/refs/tags/v4.9.1.tar.gz
# tar vxzf v4.9.1.tar.gz
# cd mapserver-4.9.1
# mv colors.txt colors.txt.OLD # for VoxeLibre compatibility
# cp /usr/local/share/minetest/games/voxelibre/tools/colors.txt . # for VoxeLibre compatibility
# cd public
# rollup -c rollup.config.js
# cd ..
# go build
# install -o root -g wheel -m 755 mapserver /usr/local/bin
# mapserver -version
```

The last command produces the following output:
```
Mapserver version: dev
OS: freebsd
Architecture: amd64
```

## Installing the mapserver mod
The [Mapserver mod](https://github.com/minetest-mapserver/mapserver/blob/master/doc/mod.md) is the complementary mod for the minetest-mapserver tool.

It enables the mapserver to show current players with their positions and current time in your server, and (optionally) to be able to craft additional map objects such as:
* POI: Point of interest
* Label: A street or city label
* Border: A border for cities or regions 

```Shell
# cd /usr/local/share/minetest/mods
# # fetch the latest available version from https://github.com/minetest-mapserver/mapserver_mod/tags
# fetch https://github.com/minetest-mapserver/mapserver_mod/archive/refs/tags/3.1.tar.gz
# tar vxzf 3.1.tar.gz
# rm 3.1.tar.gz
# mv mapserver_mod-3.1 mapserver_mod
```

# Installing a Lua/Luanti development environment on FreeBSD
🚧 TODO

---
[Comments for this post](https://github.com/HubTou/HubTou/discussions/1)