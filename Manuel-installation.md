## Téléchargement des outils

1. Téléchargement éditeur de texte Visual Studio code.
2. Téléchargement de node.js.

![1](https://cdn.discordapp.com/attachments/712410725108285482/714140216960483378/node.PNG)

## Téléchargement des ressources

1. Télécharger le code contenu dans notre github.

![4](https://github.com/GillesTimothy/timot/blob/master/download.PNG)

2. Installation des modules

Depuis le terminal dans visual studio code.

`npm install`

## Mise en place de la bdd

Création d'un compte chez atlas MongoDB et créer un cluster, cela ce fait rapidement et de manière direct sur le site ils vous aiguillent et aident à le créer. 

Vous devrez ensuite créer un user : 
![](https://media.discordapp.net/attachments/712412081152065607/715126205631823912/brad.PNG)

Vous devrez ensuite ajouté les ip adresses pouvant s'y connecter vous pouvez choisir toutes les adresses ou seulement des adresses en particulier : 
![](https://media.discordapp.net/attachments/712412081152065607/715126219879743549/bradip.PNG)

Une fois le cluster créer le user et configuré les ip vous pourrez connect votre db à votre app. 
![](https://media.discordapp.net/attachments/712412081152065607/715126877391552592/brad3.PNG)

Vous arriverez sur une page tel que celle-ci : 
![](https://media.discordapp.net/attachments/712412081152065607/715127768328962178/brad4.PNG?width=677&height=677)

Vous devrez utiliser l'URL donné pour le mettre dans le fichier index.js du server à la ligne 13. Vous devrez insérer le mdp que vous avez enregistré à la place de <password> dans l'url. 



## Mise en ligne du site