Je continue mon exploration du modding Minetest+VoxeLibre avec l'idée générale de faire un jeu, modpack ou serveur d'inspiration médiévale-fantastique, une sorte de **Dungeons & Crafts**. Les zombies (et les creepers !) n'ont, en effet, jamais été à mon goût dans Minecraft, raison pour laquelle j'ai adoré le [mod The Lord of the Rings](https://lotrminecraftmod.fandom.com/wiki/The_Lord_of_the_Rings_Minecraft_Mod_Wiki).

J'ai parlé de modpack, car plutôt qu'un jeu à part entière, il est plus raisonnable d'envisager une succession de mini projets de mods, à réunir dans un modpack. Toujours l'approche Unix, en somme, diviser le problème en petites unités faisant très bien une tâche spécifique et construire sur le travail des autres.

Ci-après quelques liens pour me servir de documentation sur cette lignée de projets.

## Minetest+VoxeLibre ?
Après avoir esssayé différents jeux Minetest, celui qui me semble (de loin) le plus avancé pour construire quelque chose est [VoxeLibre](https://github.com/VoxeLibre/VoxeLibre). On y retrouve presque tous les mécanismes de Minecraft, mais aussi certaines de ses limites, telles que la profondeur maximale de minage à -64, ce qui est vraiment insuffisant pour bâtir des donjons dignes de ce nom ! (vous imaginez [la Moria](https://fr.wikipedia.org/wiki/Moria_(Terre_du_Milieu)) avec si peu de profondeur ?)

A un moment, il faudra sûrement envisager un fork de VoxeLibre pour modifier ces limites et retirer certaines caractéristiques du jeu n'ayant de sens que pour un clone se voulant fidèle à Minecraft : 
* profondeur maximale à -64
* nuages à +64
* dimensions Nether et End à désactiver (dans Minetest les dimensions sont justes des couches spécifiques du monde)
* mobs à rendre débrayables par configuration (squelettes et araignées éventuellement, mais creepers, endermen et autres spécificités à réserver à certains contextes)
* villageois à gros nez...
* absurdités telles que les armures en diamants à retirer
* ...

Il n'est peut-être pas nécessaire de faire un jeu à part entière dérivé de VoxeLibre, mais de se contenter de proposer un modpack fonctionnant par dessus, mais je ne suis pas encore assez avancé pour le savoir...

## Premiers pas en Lua et en modding Minetest

## Les biomes et leur génération
