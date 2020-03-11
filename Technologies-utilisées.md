# Choix Technologiques
## Back-end
### Node.js
Avant Node.js, JavaScript était uniquement utilisé pour le développement frontend (côté client). Il était nécessaire d'utiliser un autre langage de programmation pour la partie backend (côté serveur). En pratique, vous étiez obligé d'avoir deux équipes de développeurs, une pour le frontend et une autre pour le backend. Avec la popularité croissante de Node.js, le mythe du développeur fullstack est devenu réalité. Aujourd'hui, il est possible de coder les deux parties d'une application web en JavaScript. C'est un gain de temps pour le développeur et une économie d'argent pour l'entreprise.

Node.js est une plateforme logicielle libre en JavaScript intégrant un serveur HTTP. Son fonctionnement est basé sur une boucle événementielle lui permettant de supporter de fortes montées en charge.

L’utilisation de Node.js en tant que serveur web permet de traiter un gros volume de requêtes simultanément de manière efficace. Cette performance élevée s’explique par une conception asynchrone (modèle non bloquant) permettant d’éviter les attentes. Ainsi, plusieurs requêtes peuvent être lancées en parallèle. Les résultats sont traités au fil de l'eau.

- Fullstack JavaScript

## Front-end
### React JS
C’est LA fonctionnalité qui fait la différence par rapport aux autres frameworks. Grâce à l’utilisation d’un serveur Node, le code va pouvoir être généré côté client ET côté serveur (un peu comme du PHP donc… tout en gardant les avantages du Javascript !) à la différence des autres frameworks JS traditionnels (Backbone.js, AngularJS, Ember.js, etc.) qui de manière native exécutent le code seulement côté client (dans le navigateur). Jusqu’à présent il était obligatoire de faire passer un bot (service gratuit ou payant) pour qu’il crée des fichiers HTML référençables.

ReactJS crée son propre DOM virtuel où sont rattachés vos composants. Cette approche vous donne énormément de flexibilité et des performances exceptionnelles, car ReactJS calcule quel changement dans le DOM a besoin d’être fait, et change juste LA PARTIE qui a besoin d’être mise à jour. De cette façon, ReactJS évite des opérations coûteuses dans le DOM.

ReactJS utilise une syntaxe spéciale appelé JSX, qui permet de mixer l’HTML et le Javascript. Ce n’est pas obligatoire – vous pouvez toujours écrire votre app ReactJS en Javascript natif – mais nous vous suggérons très fortement d’essayer cette nouvelle syntaxe car elle vous permet d’écrire vos composants très facilement. Être capable de mettre une touche de HTML dans vos fonctions de rendu sans avoir à concaténer vos chaines, c’est fantastique ! Et après quelque temps cela devient très naturel.

- Le JSX est une syntaxe JS qui autorise les citations en HTML et l'utilisation du balisage HTML lors du rendu des sous-composants. Il favorise l'élaboration d'un code lisible par la machine et offre la possibilité de constituer des composants en un seul fichier vérifié au moment de la compilation.

- La rapidité du rendu fait partie des fonctionnalités-phares de React et lui donne un avantage certain sur Angular.

## DB
### MongoDB
Un des gros avantages de MongoDB est qu’il est possible de déployer les nouvelles fonctionnalités en  peu de temps : 
Au fil des expériences, nous avons vu MongoDB évoluer à un rythme dingue. À l’heure actuelle, vous pouvez facilement utiliser MongoDB. Certains utilisateurs trouvaient qu’il fallait beaucoup de temps pour développer une application avec MongoDB. Mais aujourd’hui la communauté MongoDB s’est bien développée et prospère.

Le support proposé par MongoDB est de très bonne qualité. Ils sont toujours pertinents et répondent de manière très rapide. Précis et concis ils ont toujours un raisonnement exact pour votre problème. La fonctionnalité la plus appréciable est que pratiquement toutes les langues sont prises en charge par MongoDB pour le développement d’applications. Ce qui a facilitera le travail si vous faites partie d’une équipe internationale et que certains de vos développeurs et ne sont pas habitués à MongoDB.

Avec l’intégration de Spark, MongoDB propose de nouveaux horizons pour l’analyse qui sont incroyable. Nous avons besoin de plus de telles fonctionnalités pour l’analyse.

 Il est possible de récupérer simplement des documents, et ce ultra rapidement. En essayant d’utiliser MongoDB comme un système relationnel on peut s’exposer et avoir des problèmes, mais si vous apprenez comment il est destiné à être utilisé, vous aurez très peu de souci au niveau de la performance.

Avec tous les résultats de nos tests de performance, nous sommes assez satisfaits. La sécurité est améliorée avec la communication https entre les nœuds de jeux de réplicas. Même ici, vous avez un accès de niveau utilisateur comme une base de données relationnelle, mais les données peuvent être beaucoup plus développées qu’une base de données relationnelle. Avec MongoDB, les performances obtenues étaient phénoménales et nous ont aidés à supprimer l’utilisation du serveur de mise en cache.

- Le support proposé par MongoDB est de très bonne qualité.
- Sécurité et performance durable.