Je continue mon exploration du modding Minetest+VoxeLibre avec l'idée générale de faire un jeu, modpack ou serveur d'inspiration médiévale-fantastique, une sorte de **Dungeons & Crafts**. Les zombies (et les [creepers](https://minecraft.fandom.com/fr/wiki/Creeper) !) n'ont, en effet, jamais été à mon goût dans Minecraft, raison pour laquelle j'ai adoré le [mod The Lord of the Rings](https://lotrminecraftmod.fandom.com/wiki/The_Lord_of_the_Rings_Minecraft_Mod_Wiki).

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

Il n'est peut-être pas nécessaire de faire un jeu à part entière dérivé de VoxeLibre, mais de se contenter de proposer un modpack fonctionnant par dessus.  Je ne suis pas encore assez avancé pour le savoir...

## Premiers pas en Lua et en modding Minetest
J'ai commencé par écrire un mod permettant d'afficher la position du joueur en cas de mort.
Ca existait déjà, mais c'est un problème qui me concernait en tant que joueur (surtout quand on meurt souvent et qu'on doit rapidement retourner sur les lieux pour récupérer son matériel avant qu'il ne disparaisse) et qui est suffisamment simple pour servir de premier projet.

J'ai tout de même profité de l'occasion pour expérimenter certains mécanismes indispensables sur des projets plus importants :
* la modularité du code,
* la traduction des chaînes de caractères affichées dans plusieurs langues,
* la [gestion des configurations](https://github.com/minetest/minetest/blob/master/builtin/settingtypes.txt) par l'interface utilisateur, qui est directement prévue dans Minetest !

#### Assistance par IA générative
J'ai pu assez rapidement aboutir à quelque chose de fonctionnel, d'autant que j'ai pas mal expérimenté l'IA générative de Google, [Gemini](https://gemini.google.com/app), pour assister le processus de codage, plutôt que des recherches générales sur moteurs de recherche et sites de développeurs type [Stack Overflow](https://stackoverflow.com/) comme je le faisais avant.

J'ai été bluffé par ce qu'un outil de ce type peut dire d'un sujet ultra niche tel que le codage de mods, qui plus est pour un jeu "marginal" tel que Minetest et dans un langage encore assez confidentiel tel que Lua (au [22ème rang sur GitHub au premier trimestre 2024](https://innovationgraph.github.com/global-metrics/programming-languages)).

Toutefois, quand on lui demande des exemples d'utilisation de certaines fonctions de l'API de modding Minetest, ou de certaines structures de données, l'outil essaie systématiquement de répondre au lieu de dire qu'il ne sait pas, et produit des choses farfelues...

L'expérience est quand même plutôt concluante, bien que le code proposé soit rarement directement opérationnel :-)

#### Le langage Lua
L'apprentissage de [Lua](https://fr.wikipedia.org/wiki/Lua) est assez rapide car ce langage, prévu pour être embarqué dans d'autres applications, est volontairement dépouillé... Après Python, ça fait bizarre de revenir à un langage où chaque bloc de code doit être terminé par une directive *end*. J'ai eu  l'impression de revenir à la programmation Pascal du milieu des années 80 !

Quelques liens intéressants : 
* le livre [Programming in Lua](https://www.lua.org/pil/contents.html), le PIL, disponible gracieusement dans sa première édition, celles plus récentes étant commercialisées.
* le [manuel de référence de la version 5.4](https://www.lua.org/manual/5.4/) (la dernière disponible), avec notamment la description de ce qui existe dans la [bibliothèque standard](https://www.lua.org/manual/5.4/manual.html#6).
* un [site de tutoriels](https://www.tutorialspoint.com/lua/index.htm) plutôt clairs.

#### Mods côté serveur ou côté client
In fine, je n'ai pas encore publié ce premier mod sur GitHub, ni sur la [base de données de contenus Minetest](https://content.luanti.org/), car je l'ai testé sur une partie mono-joueur hébergée en local et que les choses sont différentes quand on joue sur des serveurs, ce qui est quand même beaucoup plus intéressant !

Au final, il vaut mieux que je refactorise mon code en deux mods séparés pour distinguer les fonctionnalités accessibles aux joueurs de celles contrôlées par les opérateurs de serveurs. notamment parce que : 
* le processus d'installation des mods clients et serveurs diffère : 
  * celui des mods serveurs (en mono-joueur ou pour les opérateurs de serveurs) est automatisé par l'interface homme-machine,
  * l'[installation des mods clients](https://wiki.minetest.net/Installing_Client-Side_Mods) est manuelle et se fait dans un répertoire différent.
* la plupart des serveurs n'ont et n'auront pas le mod que j'ai écrit, et qu'il faut que je fasse cette séparation de fonctionnalités si je veux en préserver quelques unes : 
  * exemples de fonctionnalités contrôlables par le joueur : 
    * affichage de la localisation de la dernière mort,
    * gestion de l'historique des morts.
  * exemples de fonctionnalités contrôlables par un opérateur de serveur : 
    * capacité de se téléporter sur la localisation d'une mort,
    * utilisation de coffres ("death chests") ou mécanismes similaires stockant l'inventaire du joueur au moment de son trépas.

La documentation sur l'[API de mods côté clients](https://github.com/minetest/minetest/blob/master/doc/client_lua_api.md) est disponible dans le code source de Minetest mais elle reste succincte et [l'API n'est pas encore stabilisée](https://wiki.minetest.net/Mods#Client-Side_Mods).

Le forum Minetest a également une [section dédiée aux mods côté clients](https://forum.minetest.net/viewforum.php?f=53&sid=bd86016b88e682defcb0c7be810995eb), qui ne sont pas couverts dans le [livre du modding Minetest](https://rubenwardy.com/minetest_modding_book/en/index.html), et il y a enfin un exemple de mod côté client, le [mod preview](https://github.com/minetest/minetest/tree/master/clientmods/preview), dans le code source de Minetest...

## La génération de cartes et les biomes associés
Minetest a une chouette [API pour la génération du terrain et des biotopes associés](https://rubenwardy.com/minetest_modding_book/en/advmap/biomesdeco.html) (appelés "biomes" dans Minecraft et Minetest), mais les mécanismes disponibles ont quelques inconvénients pour le projet envisagé.

Il y a néanmoins un choix de [générateurs de terrains](https://wiki.minetest.net/Map_generator) et de [biomes](https://wiki.minetest.net/Biomes) assez large, avec [pas mal d'options](https://wiki.minetest.net/Map_generator_features) disponibles.

Le générateur dit "v7" (c'est un nom, pas un numéro de version => ça n'implique pas qu'il est meilleur que les autres disponibles) qui est aujourd'hui celui par défaut dans Minetest a notamment l'inconvénient de générer des montagnes irréalistes (avec un look franchement venu d'un autre monde), quelques îles flottantes même quand on ne sélectionne pas l'option ad-hoc, et pas mal de falaises parfaitement droites.

Les [générateurs "valleys" et "carpathian"](https://wiki.minetest.net/Map_Generator_Evolution) me semblent plus intéressants.

Le générateur "carpathian" produit des terrains beaucoup plus réalistes, avec des montagnes assez élevées et escarpées (par endroits) et une absence quasi totale d'îles flottantes. Je ne lui ai pas vu de défauts à ce stade, hormis un qui semble partagé par tous les générateurs : la dissémination de portails du Nether et des coffres associés, qui peuvent perturber l'équilibre initial du jeu.

Le générateur "valleys" est également plus réaliste. J'étais initialement assez emballé par sa fonctionnalité d'eau qui coule dans une direction, mais finalement ca ne m'a pas tant convaincu que cela à l'usage.

#### La génération de cartes (mapgen) en lua
Minetest, ici aussi, prévoit que l'on puisse proposer ses propres générateurs de cartes, dits *mapgens*.

La [base de données de contenus Minetest](https://content.luanti.org/) en donne plusieurs exemples :
* [Example Lua mapgen](https://content.luanti.org/packages/ROllerozxa/lvm_example/),
* [Biome generator for Lua mapgens](https://content.luanti.org/packages/Gael%20de%20Sailly/biomegen/) - car les biomes standards ne sont plus utilisables dès que l'on utilise un *mapgen* spécifique,
* [Valleys Mapgen](https://content.luanti.org/packages/Gael%20de%20Sailly/valleys_mapgen/),
* [Mapgen with Rivers](https://content.luanti.org/packages/Gael%20de%20Sailly/mapgen_rivers/).

Mais le principal hic avec ces *mapgens* est que les biomes sont répartis par affinité en fonction de critères de chaleur et d'humidité, plutôt qu'en fonction de la carte pré-établie de votre monde médiéval-fantastique préféré : [Terre du Milieu](http://lotrproject.com/map/#zoom=3&lat=-1701.5&lon=1500&layers=BTTTTTTTT), monde de [Greyhawk](https://www.aidedd.org/atlas/index.php?map=G), etc.

#### La génération de cartes d'après un plan
D'où l'idée, comme le faisait le [mod The Lord of the Rings](https://lotrminecraftmod.fandom.com/wiki/The_Lord_of_the_Rings_Minecraft_Mod_Wiki) cité en début d'article, d'utiliser une carte pré-établie pour "guider" la génération de terrain, avec potentiellement un paramètre ou une carte supplémentaire pour gérer l'élévation du terrain, au-delà de la seule répartition des *biomes*.

Ici encore, cela existe déjà, bien que de façon plus expérimentale : 
* [realterrain v.0.1.0](https://github.com/bobombolo/realterrain)
* [Geo Mapgen](https://github.com/gaelysam/geo-mapgen)
* [world2minetest](https://github.com/fyrk/world2minetest)

#### La fourniture de points d'intérêt clés-en-main
Qui dit carte dit points d'intérêts : villes, villages, châteaux et curiosités diverses.

Ces choses sont généralement bien trop complexes pour être fournies sous forme de *schematics*, mais trop locales pour être fournies dans une carte d'ensemble.

Il manque donc un mécanisme pour importer des cartes partielles pré-éditées et les "coller" proprement avec le terrain généré algorithmiquement autour.

Et également un espace sur la base de données de contenus pour échanger ces cartes partielles plutôt que [via le forum](https://forum.luanti.org/viewforum.php?f=12), mais ce serait un excellent moyen d'impliquer la communauté Minetest avec ces contenus générés par les utilisateurs (UGC en V.O.).

#### The long and winding road...
Ces points d'intérêt ne sont pas généralement pas isolés les uns des autres, mais reliés par des routes, des chemins, des ponts, des tunnels, pour permettre le passage des populations, du commerce ou des combattants.

Il serait donc intéressant de pouvoir générer des routes entre les principaux points d'intérêt de la carte.

Quelques mods proposent cela : 
* [pathv7 redo! (Mapgen V7 only)](https://content.luanti.org/packages/Emojiminetest/pathv7/), bien que, comme le nom l'indique, il ne fonctionne qu'avec le générateur de terrain "v7",
* [Streetbuilder](https://content.luanti.org/packages/heger/streetbuilder/), peut-être un peu trop moderne pour ce que j'envisage.

## Et les habitants et monstres dans tout ça ?
🚧 TODO

### Populations et factions
### Personnages non joueurs
### Bandits
### Faune
### Monstres

---
[Commentaires sur cet article](https://github.com/HubTou/HubTou/discussions/5)