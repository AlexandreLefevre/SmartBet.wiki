Vous trouverez ci-dessous la doc que nous avons généré avec Postman. 

# Documentation Postman
* Nous avons génerez la doc de certaines requêtes avec postman. Nous avons donc une page avec une partie de doc sur notre API.

![](https://cdn.discordapp.com/attachments/712410324325630033/715319294573150319/unknown.png)

Vous trouverez ci-dessous 2 exemples avec le POST de createTournament et le GET de la partie de profil.

![](https://cdn.discordapp.com/attachments/712410324325630033/715253776080044052/doc_api_2.PNG)
![](https://cdn.discordapp.com/attachments/712410324325630033/715255431626489886/api_doc_3.PNG)

# Apidoc
Nous avions essayé dans un premier temps de générer l'API doc depuis 'APIDOC' mais  ce fut sans succès nous vous laissons quand même ces quelques exemples de ce que nous avons essayé de faire.

### Exemple
Création d'un tournoi avec les paramètres suivant ( nom - jeu - nbr de participants - division - description ).

 - renvoie  `tournois created` en cas de succès.
 - renvoie  `ce nom de tournois est déjà utilisé` en cas d'erreur.

![apidoc1](https://cdn.discordapp.com/attachments/712410725108285482/714504284623863808/apidoc.PNG)

![api1](https://cdn.discordapp.com/attachments/712410725108285482/714504300381995028/api.PNG)

## user.js

### exemple
création d'un compte utilisateur avec les paramètres suivant ( email - mot de passe - vérification du mot de passe - pseudo )

 - erreur si les mots de passe ne correspondent pas.
 - erreur si l'email ou le pseudo est déjà utilisé.
 - renvoie `account created` en cas de succès.

![apidoc2](https://cdn.discordapp.com/attachments/712410725108285482/714505471205310464/apidoc2.PNG)

![api2](https://cdn.discordapp.com/attachments/712410725108285482/714505489094017124/api2.PNG)

## Explication
### @api
`@api {method} path [title]`

 - method: DELETE, GET, POST, PUT
 - path: Le chemin
 - title: Un simple titre

### @apiName
`@apiName name`

Définit le nom du bloc de documentation de méthode.
### @apiGroupe
`@apiGroup name`

Définit à quel groupe appartient le bloc de documentation de méthode.
### @apiParam
`@apiParam [(group)] [{type}] [field=defaultValue] [description]`

Décrit un paramètre transmis à votre méthode API.

 - group: Tous les paramètres seront regroupés par ce nom. Sans groupe, le paramètre par défaut est défini.
 - type: {Boolean}, {Number}, {String}, {Object}, {String[]} (array of strings), ...
 - field: Nom de domaine ( optionnel ).
 - description: description.

### @apiError
`@apiError [(group)] [{type}] field [description]`

 - group: Tous les paramètres seront regroupés par ce nom. Sans groupe, l'erreur par défaut 4xx est définie.
 - field: Identifiant de retour (code d'erreur renvoyé).

### @apiSucces
`@apiSuccess [(group)] [{type}] field [description]`

 - group: Tous les paramètres seront regroupés par ce nom. Sans groupe, le Success 200 par défaut est défini.
 - field: Identifiant de retour (code de réussite renvoyé).

### @apiSuccesExample
`@apiSuccessExample [{type}] [title]
                   example`

 - type: Format de réponse.
 - title: Titre court pour l'exemple.
 - example: Exemple détaillé, possibilité de plusieurs lignes.


# Description:  * La Tourette est une résidence de campagne dressée le long de l'avenue de la tour de guet, à proximité du parc de la Dodaine,  que Marguerite de Haynin, princesse-abbesse de Nivelles de 1604 à 1623, se fit ériger en dehors des murs de la Ville comme résidence de campagne à la fin du XVIe siècle. Au premier étage, remarquez la poutre centrale qui porte le blason de Marguerite de Haynin. * Il s’agit d’un édifice de style traditionnel, en briques rouges striées de bandeaux de pierre blanche, comportant un corps de logis carré de trois niveaux, éclairés par des fenêtres à meneau et traverse de pierre bleue, et une tourelle d'escalier semi-circulaire. * La Tourette fait l'objet d'un classement au titre des monuments historiques depuis le 5 novembre 1965.

### Informations supplémentaires
* Un portrait de l'abbesse, portant son habit, est exposé au Musée Communal d’Archéologie, d’Art et d’Histoire de Nivelles. 
* L’Office du Tourisme de Nivelles organise des visites guidées de cet édifice.
* Elle accueille depuis 2016 l'atelier d'un marionnettiste au deuxième étage.

My Puppet Project est une plateforme de formation en arts de la marionnette ouverte pour différents publics : étudiants en arts de la scène, Hautes écoles, enseignants, animateurs, artistes en herbe ou confirmés, artistes professionnels…. Forts d’une expérience de plus de 20 ans, elle défend une approche vivante et originale de la marionnette.

## Description:  * Nivelles (en néerlandais Nijvel, en wallon Nivele) est une ville francophone de Belgique située en Région wallonne dans la province du Brabant wallon, chef-lieu de l"arrondissement administratif et judiciaire de Nivelles. * Sa latitude est de 50° 35" N, pour une longitude de 4° 19" E et une altitude de 65 à 167 mètres * Une superficie de 6 060 hectares lui confère une densité de 429 habitants au kilomètre carré. Elle est située en aval par rapport aux campagnes environnantes.
