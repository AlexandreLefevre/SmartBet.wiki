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
