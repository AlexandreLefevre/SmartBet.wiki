## Présentation architecture

L'architecture du site est assez basique et simple d'utilisation, on retrouve un menu dans le haut de la page qui permet de se rendre dans les différents onglet du site.

![archi](https://github.com/GillesTimothy/timot/blob/master/archi.PNG)

A chaque onglet correspond une section de notre site.
* accueil : présentation du site et de ses fonctionnalités.
* communauté : information concernant la communauté et du discord reliée au projet.
* tournois : création et affichage des tournois créés sur le site.
* connexion/enregistrement : création d'un compte utilisateur et connexion.
* profil : données personnel de l'utilisateur (info personnelle-jeux-historique de tournois).

## Fonctionnement du site 

Afin de profiter de toutes les fonctionnalités mises à disposition de l'utilisateur, il est nécessaire de s'enregistrer sur le site. Dès lors, vous aurez accès au menu permettant la création de vos propres tournois ainsi que la possibilité de rejoindre des tournois créés.

![enrg](https://github.com/GillesTimothy/timot/blob/master/enregsitrement.PNG)

Une fois enregistré sur le site vous pourrez naviguer entre les différentes pages du site sans aucune restrictions.

La page communauté du site reprend un lien qui vous permettra de rejoindre notre communauté discord. Celle ci nous permettra d'avoir un canal de discussion pour les utilisateurs. Plus d'information dans l'onglet de notre wiki.

![commu](https://github.com/GillesTimothy/timot/blob/master/commu.PNG)

La page Tournois permet de visualiser l'ensemble des tournois créés sur notre site. Elle reprend également un lien vers une page permettant de créer son propre tournois.

Page tournois : 
![tournois](https://github.com/GillesTimothy/timot/blob/master/tournoisPage.PNG)

L'utilisateur a la possibilité d'afficher les tournois en fonction du jeu auquel il souhaite jouer.

Création de tournois : 
![creation](https://github.com/GillesTimothy/timot/blob/master/tournois.PNG)

Lors de la création d'un tournoi, l'utilisateur doit renseigner un nom(unique), le jeu sur lequel se déroulera le tournoi, un nombre de participant, une date ainsi qu'une description.

Une fois le nombre de participant nécessaire pour le tournoi atteint, les joueurs auront accès à une nouvelle page avec l'arbre du tournoi.

Pour finir, nous retrouvons également un menu profil. Reprenant les information personnel de l'utilisateur. Il se compose de 3 sous menu (profil - données jeux - historique).

Profil : 

La page profil reprend les données personnelles de l'utilisateur qui sorte du cadre du 'gaming'.

![pro](https://github.com/GillesTimothy/timot/blob/master/unknown%20(1).png)

Données jeux : 

La page données jeux reprend les jeux auxquels l'utilisateur joue, son classement ainsi que le rôle qu'il a dans ces différents jeux.

![donnes j](https://github.com/GillesTimothy/timot/blob/master/Capture%20d%E2%80%99%C3%A9cran%20(64).png)

Historique : 

L'historique reprend l'ensemble des tournois auquel l'utilisateur a participé, son classement ainsi que des information sur ce tournois.

![histo](https://github.com/GillesTimothy/timot/blob/master/Capture%20d%E2%80%99%C3%A9cran%20(63).png)

Les pages profils et données jeux sont modifiables en fonction des changement dans la vie de l'utilisateur, que cela soit pour son lieu de domicile ou son classement dans un jeu vidéo.

## Techniques de déploiement

Pour la mise en ligne du site, nous sommes passé par la plateforme Amazon. Nous avons choisi d'héberger notre site sur Amazon pour la gratuité et la simplicité d'utilisation. 

https://docs.aws.amazon.com/fr_fr/AmazonCloudFront/latest/DeveloperGuide/Introduction.html

### un site Web statique hébergé sur Amazon - Amazon Web Services
Notre site est disponible en ligne à l'adresse suivante : 

http://35.180.238.11/

## Choix du serveur 

![aws](https://cdn.discordapp.com/attachments/712412081152065607/715199923863158924/Capture.PNG)

## Explication du choix

https://aws.amazon.com/fr/websites/

 - Nombreuses plateformes prises en charge

Grâce à amazon web service, nous pouvons utiliser le système de gestion de contenu de notre choix, y compris WordPress, Drupal Joomla ou d'autres. AWS prend également en charge et fournit les kits SDK pour des plateformes connues comme Java, Ruby, PHP, Node.js ou encore .Net.

 - Des centres de données dans le monde entier

Les utilisateurs peuvent se trouver n'importe où dans le monde. Avec AWS, ils peuvent disposer, en quelques clics, d'un centre de données ou d’un CDN hébergeant votre site Web dans la zone géographique de votre choix. 

 - Évolutif dès le premier jour

Le trafic d'un site Web peut connaître des variations importantes. Des moments de calme du milieu de la nuit aux pics de trafic générés par les campagnes marketing et le partage sur les réseaux sociaux, AWS vous offre une infrastructure capable de s'adapter à vos besoins.

 - Modèles de tarification flexibles

AWS ne facture que les ressources que vous utilisez, sans frais d'avance ni contrat à long terme. Pour l'hébergement, AWS propose une tarification de paiement à l'utilisation ou une tarification mensuelle fixe. Pour notre part nous avons choisit l'option de la gratuité.

 - Surveillance continue

Avec AWS Config, nous pouvons surveiller et enregistrer en continu les changements de configuration de nos ressources AWS.

 - Beaucoup de documentation et facilité de mise en place

![ez](https://cdn.discordapp.com/attachments/712410324325630033/715241380892508170/ez.PNG)

## Explication configuration

### mise en place
 - Lancer une ec2 sur aws.

Amazon Elastic Compute Cloud ou EC2 est un service proposé par Amazon permettant à des tiers de louer des serveurs sur lesquels exécuter leurs propres applications web.

 - Clone des fichiers de notre projet.
 - Lancer le front et le back en demon.
 - Utilisation l'adresse ip du serveur pour pouvoir accèder à notre le site en ligne.

![1234](https://cdn.discordapp.com/attachments/712410324325630033/715243667820118077/Inkedunknown_LI.jpg)

![1](https://cdn.discordapp.com/attachments/712412115620724786/715125511713718363/Capture_decran_70.png)

![4](https://cdn.discordapp.com/attachments/712412115620724786/715126413081968700/Capture_decran_73.png)

![5](https://cdn.discordapp.com/attachments/712412115620724786/715126654166368296/Capture_decran_75.png)

![78](https://cdn.discordapp.com/attachments/712410324325630033/715234472035090514/unknown.png)