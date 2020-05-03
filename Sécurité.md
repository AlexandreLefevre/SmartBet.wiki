Afin d'assurer la sécurité de notre application web, il nous faut identifier les différentes menaces ainsi que les solutions qui doivent être misent en place. Nous les avons classé en trois catégories ( serveur - logiciel - base de données )
# Serveur
### vulnérabilités et menaces:
`deni service par saturation communication.(hardware, Ddos)`

`capture du traffic http.`

`acces non controlé, pénétration du système.`
### risques:
`crash du système`

`intégrité`
### solutions:
`communication https`

`hardening du serveur (uniquement des logiciel et service indispensable, mise à jour, système de protection firewall proxys IDS).`

`monitoring/logs`

`verification : Pentesting`


### mis en place:
`actuellement le site n'est pas accessible en ligne.`
***

# Logiciel
### vulnérabilités et menaces: 
`attaques par injection`

des qu'il y a un input utilisateur, un attaquant peut détourné son usage.
* buffer overflow -> écrit données plus importante que prévue
* injection de code -> JS ou SQL
* shell injection -> commande à l'OS
* requête ORM

`authentification`

mauvaise gestion des mot-de-passe de la session, échange non/mal chiffré
* brute force ou test massif de mdp connu
* mdp faible
* procédure de recupération de mdp faible
* mdp transit ou stocké en clair
* récupération IDs de session ou des tokens d'authentification non invalidé.
### risques:
`perte de la session pour un compte utilisateur`

`redirection -> fishing.`

`action à l'insu de la victime.`

`défacement de site web.`

`déni de  service -> boucle infinie`
### solutions:
`sql injection`

* valider les input des utilisateurs.
* échappement des caractères spéciaux.
* compte utilisateur sql à accès limité.

`injection de contenu`

* framework qui évite les faille XSS "par desing".
* valider les données venant de requêtes http.
* librairies et framework utilisé à jour.

`authentification`

* authentification multifacteur.
* pas utiliser le mot de passe par default.
* vérification de la complexité du mot de passe.
* limité le nombre de tentative de  loggin et les loggers.
* générer les  IDs de session coté serveur de manière aléatoire avec suffisamment d'entropie.
* ne pas afficher les CRLs et les invaliders apres loggout, timeout ou inaction.
### mis en place:
***

# Base de Données
Partie la plus importante du point de vue de la sécurité. Car il s'agit des données personnelles des utilisateurs.
### vulnérabilités et menaces: 
`déni de service`

`accès non autorisé`
### risques:
`données inaxessible (disponibilité)`

`données corrompue (intégrité)`

`données volées`
### solutions:
`sécurisation de l'accès à la base de données.`
* isolation/pas accessible publiquement
* accès au serveur web via utilisateur non prvilégier
* firewall non spécialisé 
* authentification forte

`minimiser la valeur des données accessible au serveur web en utilisant un  autre stockage en complément.`

`sauvegarde`

`monitoring/login`
### mis en place: