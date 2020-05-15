# Explications

Nous avons séparés nos fichiers en 2 grandes parties "front" et "server" qui correspondent respectivement à la partie front-end et la partie backend/serveur du projet.

## Front

Pour la partie front nous retrouvons plusieurs parties :

* Image
* node_modules
* src 

La partie image reprend les images des logos ou autre image que nous utilisons sur le site.

La partie node_modules contient tout les différents modules que nous avons installés et que nous utilisons.

La partie src reprend plusieurs parties qui contient :

1. La partie components avec lui même différentes parties : footerComponent - headerComponent - middleware - pages - CSS - reducers

Le footerComponent contient le code avec le footer de notre page web. (1 fichier)
Le headerComponent contient le code avec le header de notre page web. (1 fichier)
Le middleware contient le code qui permet de mettre en place notre middleware. (1 fichier)
Les fichiers pages contiennent toutes les différentes pages du site qui sont séparées en un fichier distinct chacune ou en 2 pour certaines pages qui le permettaient pour éviter de nous retrouver avec des fichiers avec trop de ligne de code dans certains cas. (15 fichiers) 

2. Le CSS contient nos différents style que nous avons utilisé celui est très léger étant donné que nous sommes parties sur un stylé très épuré et simple. (1 fichier)

3. Le reducers qui contient le code de notre rootReducer pour l'initialiser. (1 fichier)

4. Nous retrouvons aussi les fichiers App - App.test - index - serviceWorker - setupTest qui sont des fichiers indispensables avec par exemple nos différentes routes dans le fichiers App. 

Et toujours dans front nous avons encore 2 fichiers package-lock.json et package.json qui contiennent les différents modules et versions de ceux-ci qu'on a installé et qu'on utilise. 

## Server

Pour la partie server nous retrouvons plusieurs parties :

* node_modules
* src 
* test

La partie node_modules reprend les différents modules utilisés pour la réalisation et le fonctionnement du projet.

La partie test reprend les différents tests unitaires réalisés. (1 fichier)

La partie src reprend plusieurs parties : 

1. models
Cette partie reprend 2 fichiers tournoi.model et user.model dans lesquels ont défini les données et la structure que les tournois et les users auront dans la bdd.

2. routes
Cette partie reprend les fichiers qui permettent de créer les tournois, créer un user, et d'update les données des users. Ils contiennent chacun leur get, post, put et delete les messages d'erreurs en fonction des erreurs qui peuvent se faire si l'utilisateur oublie des données ou autre. Ceux ci sont tous router dans un index. (4 fichiers) 

3. Nous retrouvons ensuite les fichiers config - index - util
Config contient les logs du gmail pour google analytics. (le fichier est dans le gitignore donc ces données ne sont pas en ligne) 
Index contient la connexion à la DB et les autorisations aux différentes requêtes et origines.
Util contient la config d'email envoyé pour vérifier l'email de l'utilisateur avec nodemailer.

Nous retrouvons aussi le package-lock.json et package.json comme pour le fornt. 

Nous avons aussi un gitignore qui contient les différents fichiers qui ne doivent pas être mis sur le github. 

![](https://scontent.fbru2-1.fna.fbcdn.net/v/t1.15752-9/96824795_168774477871912_8810089813819523072_n.png?_nc_cat=109&_nc_sid=b96e70&_nc_ohc=ZF69xj9jlEgAX8be8FR&_nc_ht=scontent.fbru2-1.fna&oh=fbbff7c9e9953712099e05c84ac11330&oe=5EE44995)