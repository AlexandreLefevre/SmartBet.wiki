# Backlog : 


## Priorité n°1 :

En tant qu’utilisateur, je veux une page d'accueil expliquant le site et son fonctionnement afin de comprendre l'intérêt du site et les différentes fonctionnalités de ce dernier.

## Priorité n°2 :

En tant qu’utilisateur, je veux pouvoir naviguer sur les différentes pages du site via un menu afin de ne pas devoir retourner sur la page d’acceuil pour naviguer sur les différentes pages du site.

## Priorité n°3 :

En tant qu’utilisateur, je veux avoir un onglet communauté qui m’explique le projet, qui me décrit la communauté des utilisateur de ce site et me propose d’investir dans celui ci afin de pouvoir soutenir le projet si celui ci me plait. 


## Priorité n°4 :

En tant qu’utilisateur, je veux pouvoir m’inscrire sur le site afin de pouvoir participer aux tournois proposés sur le site et profiter des différentes fonctionnalités du site web tel que participer à un tournois et en créer un nouveau.

Critères de réussite : L’utilisateur peut s’inscrire sur le site via un formulaire ou de se connecter si le compte a été préalablement créé. Les données de l’utilisateur s’enregistrent dès lors sur une base de données reliée à notre site.
Vérification si le mot de passe et la confirmation sont exacte.

Outil:

base de données (mongoDB).

Description :  

1) Relier une base de données au site web.
2) onglet Connexion/Enregistrement présent dans le menu.
3) l’onglet redirige vers une page Connexion.
4) la page connexion contient un formulaire permettant à l’utilisateur de se connecter sur le site. (nécessite d’avoir préalablement créé un compte et vérifier son adresse email)
5) un lien vers la page d’Enregistrement dans le cas ou l’utilisateur n’as pas encore créé son compte est disponible en bas du formulaire de connexion.
6) la page enregistrement contient un formulaire permettant à l’utilisateur de s'enregistrer. 

Formulaire CONNEXION:

Le formulaire de connexion reprend l’adresse mail et le mot de passe enregistré par l’utilisateur, un lien vers la page d’enregistrement et un bouton connexion pour vérifier les valeur introduite dans le formulaire.

![connexion](https://github.com/GillesTimothy/timot/blob/master/connection.PNG)

Formulaire ENREGISTREMENT :

Le formulaire d’enregistrement reprend le pseudo, l’email,le mot de passe, une confirmation du mot de passe et un bouton Enregistrement qui les données du nouvel utilisateur à la base de données.
Des liens vers les pages term&privacy et connexion sont présents. 

![enregistrement](https://github.com/GillesTimothy/timot/blob/master/enregistrement.PNG)

## Priorité n°5 :

En tant qu’utilisateur, je veux recevoir un mail de vérification suite à mon enregistrement afin de pouvoir valider mon inscription sur le site et que quelqu’un d’autre n’utilise pas mon adresse mail. 

pré-requis : US numéro 4.

## Priorité n°6 :

En tant qu’utilisateur, je veux pouvoir rester connecter sur le site même si je navigue entre les différentes pages afin de ne pas devoir me reconnecter a chaque fois que je choisis de m’inscrire à un tournois ou d'aller modifier mes données personnelles. 

pré-requis : US numéro 4.

## Priorité n°7 :

En tant qu’utilisateur, je veux pouvoir modifier mes données personnelles (pseudo - ville - nom - prénom - date de naissance - description) afin de pouvoir faire évoluer mon profil.

prérequis : être enregistré et connecté sur le site. US numéro 4.

## Priorité n°8 :

En tant qu’utilisateur, je veux pouvoir modifier mes données de jeux (jeux auquel je joue - niveau dans chacun des jeux - et mon rôle ou race pour ceux-ci) afin de pouvoir voir mon niveau sur mes différents jeux.

prérequis : être enregistré et connecté sur le site. US numéro 4.

## Priorité n°9 :

En tant qu’utilisateur, je veux un lien vers le serveur discord du site afin de pourvoir communiquer avec les différents utilisateurs pour pouvoir trouver des camarades de jeux, partager des astuces et autre conseil.


## Priorité n°10 :

En tant qu’utilisateur, je veux un onglet “tournois” qui affiche les tournois disponibles ainsi que la possibilité de choisir le jeu ou les jeux pour lesquels je veux voir les tournois afin de trouver le ou les tournois qui me correspondent.

pré-requis : US numéro 11.

## Priorité n°11 :

En tant qu’utilisateur, je veux pouvoir créer des tournois sur le site afin de pouvoir réaliser mes propres tournois.

Critères de réussite : Un formulaire permet d’encoder les différentes informations requisent pour la création du tournoi. Les données relatives au tournois créés s’enregistrent dans la DB(Nom du tournoi, date et heure, nombre max de participants, le jeu du tournoi, description du tournoi, les divisions autorisées au tournoi).

Outil:

base de données (mongoDB) 

Description : 

1) Un formulaire permet d’encoder les différentes informations requisent pour la création du tournoi.
2) La base de données enregistre les informations
nom du tournois - jeu - nombre max participant - les divisions qui peuvent participer au tournoi - description - IDcréateur - date et heure du tournoi.
Formulaire création tournois : 

![tournois](https://github.com/GillesTimothy/timot/blob/master/tournois.PNG)

Le formulaire de création de tournois reprend un nom, le jeu choisi, le nombre de participant, les divisions autorisées au tournoi ainsi qu’une description et la date et l’heure de celui-ci. Un bouton “créer le tournois” pour finaliser la création.

L’utilisateur a le choix entre les jeux suivant : starcraft2 - Rocket League - CSGO - League of Legend - Valorant.
L’utilisateur a le choix entre les nombres de participants suivant : 8-16-32-64.

prérequis : être enregistré et connecté sur le site. US numéro 4.

## Priorité n°12 :

En tant qu’utilisateur, je veux pouvoir m’inscrire et me désinscrire d’un tournoi afin de participer ou non à ce dernier.

pré-requis : US numéro 11, être enregistré et connecté sur le site. US numéro 4.

## Priorité n°13 :

En tant qu’utilisateur, je veux pouvoir me rendre sur la page du tournoi auquel je participe afin de connaître mon adversaire dans l’arbre du tournoi.

pré-requis : US numéro 10, 11, 12.

## Priorité n°14 :

En tant qu’utilisateur, je veux pouvoir mettre les résultats de mes matchs dans un tournoi afin de pouvoir avancer dans celui-ci.

pré-requis : US numéro 13.

## Priorité n°15 :

En tant qu’utilisateur, je veux pouvoir visiter le profil d’un autre utilisateur du site afin de savoir les jeux auxquels il joue et son niveau sur ceux-ci.

pré-requis : US numéro 8.

## Priorité n°16 :

En tant qu’utilisateur, je veux un site avec un design simple afin de pouvoir me retrouver facilement dans les différentes pages proposées.

## Priorité n°17 :

En tant qu’utilisateur, je veux que le site soit responsive afin de pouvoir me connecter dessus depuis n’importe lequel de mes appareils. 

## Priorité n°18 :

En tant qu’utilisateur, je veux pouvoir contacter les modérateurs par mail(affichée sur le site web) afin de ne pas rester coincé en cas de problème sur le site web et pouvoir rendre un feedback à ceux ci si je le souhaite.

## Priorité n°19 :

En tant qu’utilisateur, je veux pouvoir supprimer mon compte à tout moment afin qu’on ne puisse pas me retrouver sur le site et que mes données soient effacées.

pré-requis : US numéro 4.

## Priorité n°20 :

En tant qu’utilisateur, je veux un onglet historique qui enregistre mes performances dans les différents tournois auquel j’ai participé afin de garder une trace et de constater une  éventuelle évolution dans mon niveau de jeu.

pré-requis : US numéro 4.

## Priorité n°21 :

En tant qu’utilisateur, je veux pouvoir accéder au site RivalGaminG sur mon navigateur internet afin de pouvoir le trouver le site en faisant une recherche sur n’importe quel navigateur.

Critères de réussite : Un front-end basique du site est créé et affiche les différentes fonctionnalités qui vont être implémentées par la suite. Le site possède un nom de domaine et est accessible en ligne via une recherche simple.

Description : 

1) Mise en place de l’interface graphique du site web. Création d’un premier site  “vitrine” qui affichera les différents éléments du site.
2) Hébergement du site web sur OVH.
3) Nom de domaine “www.rivalgaming.com”.

Affichage :

![affiche](https://github.com/GillesTimothy/timot/blob/master/affiche.PNG)

