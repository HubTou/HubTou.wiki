A l'occasion d'un [article de Korben](https://korben.info/ghore-convertissez-markdown-html-github.html), je découvre [Mermaid](https://mermaid.js.org/intro/), un outil qui semble très intéressant pour intégrer des graphiques dans des [pages Markdown](https://docs.github.com/fr/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Une présentation en est faite sur [cette page](https://github.blog/developer-skills/github/include-diagrams-markdown-files-mermaid/).

Je suis particulièrement intéressé par les rendus de [cartes cognitives](https://mermaid.js.org/syntax/mindmap.html) et j'entrevois la [possibilité de faire des nuages de tags](https://search.brave.com/search?q=markdown+mermaid+like+tag+clouds&source=web). 

## Test rendu mindmap

```mermaid
mindmap
  root((Sujet racine))
    Branche 1
      Texte<br/>avec césure
      Texte avec icone
      ::icon(fa fa-book)
    Branche 2
      Feuille 1
      Feuille 2
    Branche 3
      Feuille 1
      Feuille 2
```

Je cherche encore comment faire les choses suivantes : 
* Mettre des liens dans les branches et feuilles
* Réussir à afficher des icones dans les branches et feuilles (on voit que ça ne fonctionne pas dans l'exemple ci-dessus, ce qui est dommage car il y en a un [catalogue](https://fontawesome.com/v5/search?o=r&m=free) plutôt sympathique)

[PlantUML](https://github.com/plantuml/plantuml) est un autre outil qui permet de [faire des cartes cognitives à partir de descriptions textuelles](https://plantuml.com/fr/mindmap-diagram), avec peut-être plus de flexibilité que Mermaid...

## Test rendu nuage de tags

Aucune des "solutions" suggérées par IA génératives ne fonctionne à date, du moins dans l'environnement GitHub qui m'intéresse.

Il faut que je fasse plus d'essais à l'occasion...

---
[Commentaires sur cet article](https://github.com/HubTou/HubTou/discussions/2)