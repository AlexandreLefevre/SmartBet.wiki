# Diagramme DB

![](https://cdn.discordapp.com/attachments/712412081152065607/713880062344167495/schemadb.PNG)

## User
- email: unique, String.
- password: String.
- pseudo : String, unique.
- tokenEmail : String.
- isEmailVerify : Boolean.
- nom : String.
- prenom: String.
- ville: String.
- nationalite: String.
- description: String.
- dateNaissance: Date.
- joueurSC2: Boolean.
- divisionSC2: String.
- raceSC2: String.
- joueurLOL: Boolean.
- divisionLOL: String.
- roleLOL: String.
- joueurVL: Boolean.
- divisionVL: String.
- joueurCSGO: Boolean.
- divisionCSGO: String.
- joueurRL: Boolean.
- divisionRL: String.

## Tournois
 - name: String.
 - nbr_participants_max: int.
 - jeux: String.
 - division: Array.
 - description: String.
 - auteur: String.
 - participants: Array d'objet.(id des utilisateurs)

## Explication

Pour notre projet, nous avons utiliser une base de données noSQL (voir [technologies utilisées](https://github.com/AlexandreLefevre/SmartBet/wiki/Technologies-utilis%C3%A9es))

Nous avons avons créé 2 collections USER et TOURNOIS qui vont reprendre toute les informations nécessaire pour notre site.
 - La collection tournois reprend toutes les information nécessaire à la création d'un tournois.
 - La collection user reprend toutes les informations personnelles d'un utilisateur du site. (informations privées et sur les jeux vidéos auxquels il joue)

Le lien entre les 2 collections se fait via les utilisateurs.

Dans tournois nous n'utilisons que l'id de l'utilisateur pour avoir un minimum de données et dès lors optimiser notre base de données.

lien entité-association : 
 - 1 et 1 seul user peux être auteur d'un tournois.
 - Plusieurs users peuvent être participants d'un tournois.