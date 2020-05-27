Afin d'assurer la sécurité de notre application web, il nous faut identifier les différentes menaces ainsi que les solutions qui doivent être misent en place. Nous les avons classé en trois catégories ( serveur - logiciel - base de données )
# Serveur
### vulnérabilités et menaces:
`deni service par saturation communication.(hardware, Ddos)`

inondation d’un réseau afin d'empêcher son fonctionnement

`capture du traffic http.`

La grande majorité des protocoles Internet font transiter les informations en clair, c'est-à-dire
de manière non chiffrée. Ainsi, lorsqu'un utilisateur
du réseau consulte sa messagerie via le protocole POP ou IMAP,
ou bien surfe sur internet sur des sites dont l'adresse ne commence pas par HTTPS,
toutes les informations envoyées ou reçues peuvent être interceptées. Afin de
récupérer les mots de passe circulant dans le flux réseau.

`acces non controlé, pénétration du système.`
### risques:
`crash du système`

`intégrité`
### solutions:
`communication https`

L'HyperText Transfer Protocol Secure (HTTPS, littéralement « protocole de transfert hypertextuel sécurisé ») est la combinaison du HTTP avec une couche de chiffrement comme SSL ou TLS.

HTTPS permet au visiteur de vérifier l'identité du site web auquel il accède, grâce à un certificat d'authentification émis par une autorité tierce, réputée fiable (et faisant généralement partie de la liste blanche des navigateurs internet). Il garantit théoriquement la confidentialité et l'intégrité des données envoyées par l'utilisateur (notamment des informations entrées dans les formulaires) et reçues du serveur. Il peut permettre de valider l'identité du visiteur, si celui-ci utilise également un certificat d'authentification client.

`hardening du serveur (uniquement des logiciel et service indispensable, mise à jour, système de protection firewall proxys IDS).`

`monitoring/logs`

Les erreurs , les problèmes et plus d'informations sont constamment enregistrés et enregistrés pour analyse.

`verification : Pentesting`

Un test d'intrusion est une méthode d'évaluation de la sécurité d'un système d'information ou d'un réseau informatique.


### mis en place:

 - Nous avons mis en place le protocol https pour notre site web.

***

# Logiciel
### vulnérabilités et menaces: 
`attaques par injection`

des qu'il y a un input utilisateur, un attaquant peut détourné son usage.

* buffer overflow -> écrit données plus importante que prévue
* injection de code -> JS ou SQL

Cross-site Scripting (XSS) : injecte un code JavaScript arbitraire dans un site Web ou une application Web qui est ensuite exécuté dans le navigateur d’une victime. Impact : Imputation de compte, dégradation.

Injection SQL est un groupe de méthodes d'exploitation de faille de sécurité d'une application interagissant avec une base de données. Elle permet d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système et pouvant en compromettre la sécurité.

* shell injection -> commande à l'OS

Injecte les commandes du système d’exploitation en tant qu’utilisateur exécutant l’application Web. Les variations avancées de cette attaque peuvent tirer parti des vulnérabilités de type élévation de privilèges. Impact : Système entier compromis.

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

Une technique utilisée par des fraudeurs pour obtenir des renseignements personnels dans le but de perpétrer une usurpation d'identité. La technique consiste à faire croire à la victime qu'elle s'adresse à un tiers de confiance — banque, administration, etc. — afin de lui soutirer des renseignements personnels

`action à l'insu de la victime.`

`défacement de site web.`

Modification non sollicitée de la présentation d'un site web, à la suite du piratage de ce site. Il s'agit donc d'une forme de détournement de site Web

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

### mise en place:

 - Aucune données n'est accessible en front -> tout en  backend.
 - Les librairies et framework sont à jour.
 - librairie frontend 'ant design' évite les failles xss par design.
 - mise en place d'un email de vérification de compte -> vérification si la personne à mentionné son propre email, pas un compte créé par robot.
 - mis en place de compte utilisateur sql à accès limité.

![mongo](https://cdn.discordapp.com/attachments/712410324325630033/714943023158395024/mongo.PNG)

1) certains utilisateurs peuvent LIRE et ECRIRE sur la base de données.
2) certains utilisateurs peuvent juste lire.

***

# Base de Données

**Il s'agit de la partie la plus importante niveau sécurité de notre projet, car nous récupérons et stockons des  info personnel de nos utilisateurs et devons leur certifier que ces données soient protégées.**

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

## Ip Whitelist
Atlas MongoDb nous permet de protéger l'accès à notre base de données grâce à une Ip Whitelist. Nous l'avons donc configuré avec nos ip respectives ainsi que l'adresse du site web.
![](https://cdn.discordapp.com/attachments/712410324325630033/714933111896539256/iplist.PNG)
## Rôle Potentiels
Nous avons mis en place plusieurs rôles qui pourront par la suite être administré aux employés de l'entreprise (nous avons tous les 3 tout les droits bien évidemment).
Premièrement le rôle de DataBaseManager qui à accès à toutes la base de données mais qui n'en est pas administrateur.
![](https://cdn.discordapp.com/attachments/712410324325630033/714934807133683773/db1.PNG)

Deuxièmement, le rôle d'Administrateur qui a accès à tout sauf modifier la db.
![](https://media.discordapp.net/attachments/712410324325630033/714935734473064557/db2.PNG)

Troisièmement, le rôle TournoiManager qui à tous les droits sur la partie tournoi.
![](https://cdn.discordapp.com/attachments/712410324325630033/714936847637282857/db3.PNG)

Dernièrement, le rôle UserManager qui à tous les droits sur la partie users.
![](https://cdn.discordapp.com/attachments/712410324325630033/714937353667477625/db4.PNG)

## Mot de Passe chiffré

Nous utilisons l'extension google Keeper qui permet de stocker ces mots de passes afin d'avoir des mots de passes ultra complexes et bien plus difficile à cracker.
![](https://cdn.discordapp.com/attachments/712410324325630033/714939283114295317/keeper.PNG)