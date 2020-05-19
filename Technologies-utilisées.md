# Choix Technologiques

Au début de ce projet nous n'avions aucune connaissance dans la majorité des langages proposés pour le réaliser. Nous avons donc décidés d'utiliser des langages qui sont en plein essor actuellement et choisir des langages en liens qui pourraient nous permettre pour notre futur de réaliser des programmes, app, site web avec ces langages.

Nous sommes donc partis sur du FullStack JS avec React JS, Node.JS et mongoDB pour laquelle ses requêtes se font en JS.

## Back-end
### Node.js
Node Js est du javascript et comme nous avons tous eu cours en Js lors de notre première année et relativement bien aimé nous nous sommes dits que cela serait parfait. L’utilisation de Node.js en tant que serveur web permet de traiter un gros volume de requêtes simultanément de manière efficace. Cela est du à sa conception asynchrone (modèle non bloquant) permettant d’éviter les attentes. Ainsi, plusieurs requêtes peuvent être lancées en parallèles. Et comme nous manipulons pas de grandes données un système single thread est parfait. 
Le nombre de librairies open-source disponibles permettant de réaliser des tâches bien plus facilement, avec une communauté énorme voir la plus grosse communauté actuellement. 
Nous codons tous sur Visual Studio Code et celui-ci est basé sur Electron, une technologie elle-même basée sur Node.js

#### Avantages
- Facile à apprendre grâce à nos bases en Js.
- Utiliser du Node.js côté backend nous permet d'être en fullstack.
- Permet de traiter un gros volume de requêtes simultanément .
- Librairies Open-source, communauté active .
- Sa performance lié au moteur Javascript V8 est reconnu par les entreprises .


## Front-end
### React JS
Tout d'abord c'est du JS et cela nous permet d'être entre fullstack avec notre back qui est aussi du JS.
Le react.js nous permet de mettre à jour qu'une partie de notre site et non tout le site optimisant ainsi la rapidité et évitant de rafraîchir la page inutilement grâce à un DOM virtuel et intelligent. 
La rapidité est un point fort de React et lui donne un avantage certain sur Angular. React utilise des méthodes de réduction du nombre d'opérations sur le DOM, ainsi que d'optimisation et d'accélération du processus de mise à jour. Le DOM (Document Object Model) permet aussi la gestion de grande base de données associées à notre application web.
Il est plus simple que le react traditionnel et c'est un des frameworks les plus utilisés dans le monde.
La communauté qui utilise react.js est énorme et en cas de besoin on peut trouver des réponses facilement. 

#### Avantages
- Utiliser du React js côté frontend nous permet d'être en fullstack.
- Utilise une DOM virtuelle pour proposer une expérience fluide et rapide.
- Grande popularité -> Plus de librairies compatibles et de conseils dans le développement.


## DB
### MongoDB
Modèle de données basé sur des documents la recherche de ceux-ci et dans ceux-ci se fait assez aisément et rapidement.
Duplication directe, mongoDB est simple à initialiser. 
Disponible en permanence et analyse des données en temps réel de la base de données pendant les chargements.
MongoDB a une grosse communauté qui augmente de jour en jour et il est de plus en plus aisé d'avoir de la doc dessus et de prendre en main la bdd (OpenSource).

Avantages :
* la console mongo exécute du code JavaScript, ce qui est pratique pour insérer des données avec des fonctions JavaScript.
* Flexibilité de la bdd
* Plus proche des langages de programmation.

Négatifs : 
* Pas de clefs étrangères, cela nous oblige à contrôler l'intégrité des données dans la couche application.
* À cause de la dénormalisation, on est exposé à la redondance.

Mongo db est une base de données NoSQL orientés documents. Il n'y a pas d'association de clé à une valeur mais à un document. Ce document dont la structure est libre. Nous avons choisit une base de données orienté document justement pour la souplesse de leur structure. Nous n'avons pas besoin de pré-structuré toutes les données, nous pouvons simplement créer de nouvelles collection afin  d'y mettre des élément de type JSON.