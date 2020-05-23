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

### création de tournoi

![](https://media.discordapp.net/attachments/712410725108285482/713664785971019816/create_tournoi.PNG)
![](https://cdn.discordapp.com/attachments/712410725108285482/713664799803703366/create_tournoi_fail.PNG)

### création de compte

![](https://media.discordapp.net/attachments/712410725108285482/713664864769540126/post_create_account.PNG)
![](https://media.discordapp.net/attachments/712410725108285482/713664876190498878/post_succes_create_account.PNG)
![](https://media.discordapp.net/attachments/712410725108285482/713664811032117278/fail_create_account_email_pseudo.PNG)

### connexion au site 

![](https://media.discordapp.net/attachments/712410725108285482/713664853700771860/login_OK.PNG)
![](https://media.discordapp.net/attachments/712410725108285482/713664820586741880/get_login_emailveridy.PNG)
![](https://media.discordapp.net/attachments/712410725108285482/713664831361777674/get_login_fail_email.PNG)
![](https://media.discordapp.net/attachments/712410725108285482/713664842942251028/get_login_failMDP.PNG)


### explication




