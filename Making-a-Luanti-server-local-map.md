# Making a Luanti server local map

In order to test my mods on different [Luanti](https://www.luanti.org/) games, I'm playing on several Internet servers.

One of them was running the excellent [Minetest Mapserver](https://github.com/minetest-mapserver/mapserver) software to generate a global map, but recently decided to discontinue using it, as it was sometimes generating lag spikes.

When you play on a server where the players are quite spreaded out, a map is really useful.

Fortunately, with Luanti everyone can generate his own map on his client.

All you have to do is to follow these steps:

## 1. Enable local map saving
Get into your Luanti install directory and edit its *minetest.conf* file to have a line like this:
```
enable_local_map_saving = true
```

When you start playing on your servers, the map of the places you visit will now be saved into the *worlds/server_XXXXX_30000/map.sqlite* file.

## 2. Use a static mapping software

For the sake of simplicity, I will not use [Minetest Mapserver](https://github.com/minetest-mapserver/mapserver) which I have already described in another post, but the simpler [Minetest Mapper](https://github.com/minetest/minetestmapper).

### 2.1. Install Minetest Mapper
Install the binary provided with the [latest release](https://github.com/minetest/minetestmapper/releases) available.

### 2.2. Make a configuration file for your favourite server 
Then, as it's required by this software, create a fake *world.mt* file in your *worlds/server_**XXXXX_30000**/* directory with the following content:
```
backend = sqlite3
```
*XXXXX_30000* should be replaced with the Internet name and TCP/IP port of your server (you'll just find it in your *worlds* directory).

### 2.3. Create a map generation script
Then go into the directory where you have installed the Minetest Mapper and create a .cmd script like the following one if you are running under Windows:
```bat
.\minetestmapper.exe -i C:\Games\Luanti\worlds\server_XXXXX_30000\ -o XXXXX.png --colors C:\Games\Luanti\games\mineclone2\tools\colors.txt
```

Adapt the paths (*C:\Games\Luanti*) to where you installed Luanti, and *XXXXX_30000* as above.

A *colors.txt* file is also required. You'll get one that works correctly for VoxeLibre and Mineclonia games in the VoxeLibre game (thus the mineclone2 reference above as it was the former name of VoxeLibre). If you don't want to install the whole game, you can just grab the [colors.txt](https://git.minetest.land/VoxeLibre/VoxeLibre/src/branch/master/tools/colors.txt) file from their source code repository. 

Then run it once to test if it's functioning as intended.

### 2.4 Make shortcuts to the script and generated image on your desktop
You'll probably want to drag shortcuts to your generation script and generated image on your desktop, so you can re-generate and view the map whenever you want...

And, *voilà*, that's it!

Here's an [example of map](https://www.frbsd.org/xch/pavot.png) generated on [my main server](https://pavot.ca/mine/).

## 3. Next level, use a dynamic mapping software
If you want to have a map that automatically update, you'll have to use [Minetest Mapserver](https://github.com/minetest-mapserver/mapserver) and launch it every time you want to play on your favourite server...

### 3.1. Install Minetest Mapserver
Install the binary provided with the [latest release](https://github.com/minetest-mapserver/mapserver/releases) available.

### 3.2. Generate a configuration file for your favourite server
Get into your *mapserver* install directory, launch a terminal window here, then type:
```bat
.\mapserver -createconfig
```

Then edit the newly generated *mapserver.json* file and edit the following line like this:
```
"worldpath": "C:/Games/Luanti/worlds/server_XXXXX_30000",
```
Adapt the paths (*C:\Games\Luanti*) to where you installed Luanti, and *XXXXX_30000* as above.

:warning: Be sure to use *slashes* instead of *backslashes*!

If you want Nether and End maps too, modify the layers section like this:

```
	"layers": [
		{
			"id": 0,
			"name": "Ground",
			"from": -1,
			"to": 15
		},
		{
			"id": 1,
			"name": "Nether",
			"from": -1815,
			"to": -1811
		},
		{
			"id": 2,
			"name": "End",
			"from": -1695,
			"to": -1685
		}
	],
```
The values are expressed in mapblocks (1 mapblock = 16x16x16 nodes).

For VoxelLibre, the structure of the world is described [here](https://git.minetest.land/VoxeLibre/VoxeLibre/wiki/World-structure%3A-positions%2C-boundaries%2C-blocks%2C-chunks%2C-dimensions%2C-barriers-and-the-void).

### 3.3. Copy the colors.txt file used by the game in your favourite server
For example, for VoxeLibre:
```bat
copy C:\Games\Luanti\games\mineclone2\tools\colors.txt .
```

### 3.4. Launch the mapserver
Just type ".\mapserver", click on its icon or on a shortcut you made in a convenient place.

The first run can be a bit long because the "Initial rendering" will take place.

### 3.5. Enjoy your dynamic map
Just point your favourite browser to [http://127.0.0.1:8080/](http://127.0.0.1:8080/) if you haven't changed these parameters in the mapserver configuration.

And connect to your favourite server with your Luanti client.

---
[Comments for this post](https://github.com/HubTou/HubTou/discussions/6)