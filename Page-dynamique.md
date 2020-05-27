## Page dynamique

Notre site web à la demande de notre professeur et du client se doit de contenir des pages web dynamiques et outre la demande de ceux-ci avoir des pages dynamiques est souvent plus agréable pour l'utilisateur. C'est à dire des pages qui vont varier en fonction de l'utilisateur qui sera connecté sur le site et qui changeront au cours du temps. A l'inverse, une page web statique reste identique après chaque consultation.

## Explication
Nos pages sont dynamiques au niveau du frontend.

Nous utilisons un framework react avec les fonctions  setState.
Le render() permet de modifier la page et de la rendre dynamique a chaque fois qu'on change une information dans le state.

On récupère les requêtes xhr du back pour communiquer avec le serveur.

![setstate](https://cdn.discordapp.com/attachments/712410324325630033/715266151973781654/setstate.PNG)

![avantliste](https://cdn.discordapp.com/attachments/712410324325630033/715266161192992799/avantliste.PNG)

![apresliste](https://cdn.discordapp.com/attachments/712410324325630033/715266170718257332/apresliste.PNG)

![t](https://cdn.discordapp.com/attachments/712410324325630033/715267549461348372/Capture_decran_80.png)

## Autre exemple

Comme exemple concret de page dynamique dans notre site web, dès qu'un utilisateur est connecté il va pouvoir retrouver ses données personnelles sur les pages 'profil' et 'données jeux'. Les données présentes sur ces 2 pages sont introduites par l'utilisateur et peuvent être modifiées à tout moment.

![pageDy1](https://github.com/GillesTimothy/timot/blob/master/unknown%20(1).png)

On peut voir sur l'onglet 'données jeux' les informations personnels de l'utilisateur sur chacun des jeux auxquels il joue.

![pageDy2](https://github.com/GillesTimothy/timot/blob/master/unknown.png)

Alors que si on est sur le site sans être connecté, l'affichage indique qu'aucun des jeux n'est joué et par conséquent aucune information supplémentaire (ex : classement) n'est présente.

![pageDy3](https://github.com/GillesTimothy/timot/blob/master/Capture%20d%E2%80%99%C3%A9cran%20(64).png)