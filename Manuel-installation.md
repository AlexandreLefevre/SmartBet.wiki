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

Pour la mise en ligne du site, nous sommes passé par la plateforme Amazon. Nous avons choisi d'héberger notre site sur Amazon pour la gratuité et la simplicité d'utilisation. 

https://docs.aws.amazon.com/fr_fr/AmazonCloudFront/latest/DeveloperGuide/Introduction.html

### un site Web statique hébergé sur Amazon - Amazon Web Services
### mise en place
 - lancer une ec2 sur aws.

Amazon Elastic Compute Cloud (Amazon EC2) est un service Web fournissant une capacité de calcul redimensionnable dans le cloud. Il est conçu pour faciliter l'informatique à l'échelle d'Internet pour les développeurs.

 - clone des fichiers de notre projet.
 - lancer le front et le back en demon.
 - utilisation l'adresse ip du serveur pour pouvoir accèder à notre le site en ligne.

![1](https://cdn.discordapp.com/attachments/712412115620724786/715125511713718363/Capture_decran_70.png)

![4](https://cdn.discordapp.com/attachments/712412115620724786/715126413081968700/Capture_decran_73.png)

![5](https://cdn.discordapp.com/attachments/712412115620724786/715126654166368296/Capture_decran_75.png)

![78](https://cdn.discordapp.com/attachments/712410324325630033/715234472035090514/unknown.png)