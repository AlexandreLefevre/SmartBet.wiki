Vous trouverez ci-dessous la doc que nous avons généré avec Postman. 

## Documentation Postman
Nous avons génerez la doc de certaines requêtes avec postman. Nous avons donc une page avec une partie de doc sur notre API.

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