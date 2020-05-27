Pour le projet nous avons réalisé un bon nombre de tests unitaires. Pour ce faire nous avons décidé d'utiliser des librairies et framework spécialisées dans le testing sous node js.

## Mocha

Mocha est un frame work de test Javascript fonctionnant sous node js et dans un navigateur, facilitant la mise en place de tests asynchrones. Permettant d'écrire des test de plusieurs manières différentes. 
 - BDD (écrit les étapes et le résultat attendu).
 - TDD (suite de tests)
 - ...

## chai

Librairie de test en java script utilisé avec Mocha pour gérer les assertions (tester qu'une valeur est bien égal à une autre).

## Chakram

Librairie de test en javascript, une extension de chai qui va nous permettre de tester les assertions http.

## Exemple de test unitaire 

smoke test :  
vérifie simplement que notre composant arrivé à réaliser son rendu sans problème.

![smoke](https://cdn.discordapp.com/attachments/712410324325630033/715311764178468904/smoke.PNG)

Test connexion user : 

On rentre les paramètres d'un user.
 - on vérifie que la réponse soit un objet 'user'
 - on vérifie que le statut de la réponse soit 200 (= réussite).
 - on vérifie que la réponse reprenne le mail et le mot de passe.

![](https://cdn.discordapp.com/attachments/712410324325630033/715314148900208761/unknown.png)

Test enregistrement user : 

On rentre les paramètres de la création d'un compte  (pseudo - email - mdp - vérification mdp).
 - on vérifie que la réponse soit un objet 'user'
 - on vérifie que le statut de la réponse soit 200 (= réussite).
 - on vérifie que la réponse reprenne le mail, le pseudo, le mot de passe et la vérification du mdp.

![](https://cdn.discordapp.com/attachments/712410324325630033/715314252528746496/unknown.png)

Test array division : 

On test que l'array division est initialement vide.

On rentre trois valeurs de division dans l'array ( argent - gold - platine )
 - on vérifie que la taille de l'array soit égal à 3.

![](https://cdn.discordapp.com/attachments/712410324325630033/715314316387287100/unknown.png)

## Exemple de test intégration

### Création de tournoi

Voici nos tests intégration sur la création de tournoi. 

![](https://media.discordapp.net/attachments/712410725108285482/713664785971019816/create_tournoi.PNG)

Nous testons ici premièrement que le tournoi se crée bien avec tous les paramètres que nous retrouvons dans le formulaire de création du tournoi. Nous avons donc mis un nom de tournoi pas encore utilisé dans la DB car celui-ci est unique et rentré tous les autres paramètres requis pour la création d'un tournoi. 
Nous avons ensuite le texte que nous attendons dans "expect" qui est envoyé lors de la création d'un tournoi et le "status" est envoyé dans ce cas 200. Ce test vérifie que la création de tournoi est validée quand tout ce passe bien.

![](https://cdn.discordapp.com/attachments/712410725108285482/713664799803703366/create_tournoi_fail.PNG)

Nous testons une création de tournoi ratée à cause du nom du tournoi qui est déjà utilisé. 
Le tournoi que nous essayons de créer utilise un nom déjà existant dans la DB et vu que celui est unique il est impossible de le créer. 
Nous avons ensuite le texte d'erreur que cette situation génère avec notre expect et le status de l'erreur que celle ci va renvoyer. 


### Création de compte

![](https://media.discordapp.net/attachments/712410725108285482/713664876190498878/post_succes_create_account.PNG)

Nous testons ici la création d'un nouvel utilisateur ou celui ci a bien renseigné toutes les informations correctement. 
Nous avons donc un email pas encore utilisé, un pseudo non utilisé, et les mot de passe rentrés sont les mêmes. 
L'expect avec le message que cette situation doit renvoyer et le statu 200 qui est celui attendu dans ce genre de scénario où tout ce passe correctement. 

![](https://media.discordapp.net/attachments/712410725108285482/713664864769540126/post_create_account.PNG)

Nous testons ici la création d'un nouvel utilisateur ou compte, mais où l'utilisateur n'a pas rentré les même mot de passe dans les 2 champs du formulaire. 
Comme vous pouvez le voir nous avons rentré 2 mot de passe différents pour ce test. 
Nous avons ensuite le message d'erreur attendu dans cette situation avec notre expect et le statu que cette situation renvoie, 404 dans ce cas. 

![](https://media.discordapp.net/attachments/712410725108285482/713664811032117278/fail_create_account_email_pseudo.PNG)

Nous testons ici que la création d'un nouvel utilisateur ne peut se faire que s'il utilise bien un email et un pseudo pas encore utilisé. 
Dans cet exemple, c'est le pseudo qui est déjà utilisé.
Nous avons donc le message d'erreur attendu via notre expect et le statut de l'erreur 409 pour cette situation. 
Nous n'avons pas séparé le message d'erreur juste pour l'email ou juste pour le pseudo pour raisons personnel mais nous pourrions très bien le faire pour donnés clairement à l'utilisateur ce qui ne va pas lors de sa création de compte.  

### Connexion au site 

![](https://media.discordapp.net/attachments/712410725108285482/713664853700771860/login_OK.PNG)

Nous testons ici la connexion d'un utilisateur sur le site qui a déjà créé son compte et vérifié son adresse email suite à cette inscription. 
Dans cet exemple tout est ok et l'utilisateur n'a pas réalisé d'erreur lors de sa connexion.
Le message renvoyé est donc que la connexion est réussie.

![](https://media.discordapp.net/attachments/712410725108285482/713664820586741880/get_login_emailveridy.PNG)

Nous testons ici la connexion d'un utilisateur sur le site qui a déjà créé son compte et qui n'a pas vérifié son adresse email suite à cette inscription. 
Le message renvoyé indiquera que l'email n'est pas vérifié et l'erreur reçu via le statu est une 403. 
Nous avons donc bien inscrit les données d'un compte ou l'email n'est pas encore vérifié. 

![](https://media.discordapp.net/attachments/712410725108285482/713664831361777674/get_login_fail_email.PNG)

Nous testons ici la connexion d'un utilisateur sur le site qui a déjà créé son compte et vérifié son adresse email suite à cette inscription. 
Cependant, nous avons mis une mauvaise adresse email et ça va donc correspondre à aucun utilisateur étant donné que l'adresse email est mauvaise dans ce test. 
Le message renvoyé sera donc qu'on a pas trouvé l'utilisateur avec une erreur 404. 

![](https://media.discordapp.net/attachments/712410725108285482/713664842942251028/get_login_failMDP.PNG)

Nous testons ici la connexion d'un utilisateur sur le site qui a déjà créé son compte et vérifié son adresse email suite à cette inscription. 
Cependant, dans cette exemple l'utilisateur a rentré son adresse email correctement mais n'a pas renseigné le bon mdp lié à cette adresse email.
Le message renvoyé sera donc que la connexion est refusée et que cela est à cause du mot de passe. 
L'erreur renvoyé sera une 404.


### Test coverage

![](https://media.discordapp.net/attachments/712410725108285482/713734645874688122/testcoverage.PNG)

Nous avons ici le résultat de notre code coverage dans les exemples ci-dessus nous vous avons montré nos tests unitaires basé sur notre API et les différentes fonctionnalités post, get mais nous réalisons aussi des put et autre test. 