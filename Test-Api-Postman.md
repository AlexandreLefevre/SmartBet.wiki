# GET Profil
![](https://media.discordapp.net/attachments/712410324325630033/714504132853104640/postman1.PNG?width=1195&height=671)
Grâce à une adresse mail ainsi que son mot de passe, on teste l'api afin de voir si elle nous renvoie toutes les informations de la table user de cet utilisateur.
# Put Profil
![](https://media.discordapp.net/attachments/712410324325630033/714509482562158712/postman6.PNG?width=1442&height=582)
Nous introduisons les différents paramètres que nous voulons changer et l'api retourne "Account updated" pour nous validé que le profil de l'utilisateur à été modifié.
# Post Create Account
![](https://cdn.discordapp.com/attachments/712410324325630033/714504141694566490/postman2.PNG)
Nous introduisons les différents paramètres requis (pseudo,email,password,password verify) et vu que le compte existe déjà, l'api nous renvoie "Le pseudo ou l'email est déjà utilisé"
# Post CreateTournament
![](https://media.discordapp.net/attachments/712410324325630033/714509078809935982/postman4.PNG?width=1443&height=637)
Nous introduisons les différents paramètres requis (name,division,nbr_participant_max,description) , l'api nous renvoie "tournoi created" pour nous validé qu'un tournoi est créé.
# Collection
Afin de ne pas devoir tout tester à la main, nous avons créer une collection qui reprend quelques un de nos test d'intégrations et donc des tests sur notre API. 

![](https://cdn.discordapp.com/attachments/712410324325630033/715209147133460500/batterietest.PNG)