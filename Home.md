# Rapport groupe 17
Réalisé par : CROMPTON Glenn, FOUREAU Emmanuel, DELESTIENNE Damien
# Projet McCrew
## R1 : Description du projet
### Introduction

Dans le cadre du cours de développement orienté web, nous allons réaliser un site web qui répond aux besoins d’un client. Nous avons pensé à travailler avec l’équipe du McDonald’s de Nivelles, car la communication au sein de l’équipe n’est pas bonne. Les crew’s ne sont jamais mis au courant des nouveautés, mais aussi des changements. Il est aussi ennuyeux de voir quels sont les horaires de la semaine, car il faut se déplacer jusqu’au restaurant à chaque fois.

***
L’équipe a accepté de collaborer bénévolement dans le but de créer un site web interne à l’entreprise, pour aider la communication entre les travailleurs (ou Crew’s). 
### Description globale
Le site web aura différents comptes utilisateurs comprenant des comptes « Managers » et des comptes « Crew’s », ils auront différents droits au niveau du site web. Ces comptes seront tous créés par les managers pour empêcher quelqu’un qui ne travaille pas au McDonald’s de se créer un compte.

Sur la première page se trouveront les annonces pour que les travailleurs ne les ratent pas en arrivant sur le site. La page sera composée de différentes annonces toutes faites par les managers, quand une annonce sera faite, un mail sera envoyé à tous les travailleurs pour qu’ils soient mis au courant des nouveautés. Les annonces seront utiles pour :
* Annoncer le début des nouvelles campagnes (nouveaux burgers, frites, etc) 
* Annoncer les changements de procédure au sein du McDonald’s 
* ...

Il y aura un onglet de champ de discussion qui sera ouvert à tous. Tout le monde pourra y discuter, y laisser un message mais aussi répondre aux messages fait par ses collègues.

Le dernier onglet sera l’onglet des « horaires », il servira quant à lui aux managers pour mettre les horaires en ligne toutes les semaines une fois qu’ils sont prêts, et pour les crew’s à les télécharger et de pouvoir les avoir n’importe quand.

Tous les membres de l’équipe seront évidements capables de gérer leur compte personnel, de changer leur mot de passe, de mettre à jour leur adresse mail, etc…

Nous devons donc créer un site facile d’utilisation, intuitif et capable d’assurer une meilleure communication au sein du McDonald’s.

## R2 : User Stories
1. En tant qu’utilisateur, je veux pouvoir me connecter pour accéder au site.  
   * L’utilisateur aura accès à un écran de login possédant deux champs de textes pour son email et son mot de passe ainsi qu’un bouton « se connecter » et « mot de passe oublié ».  Comme ceci :![ecran login 1](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/login1.png)
   * Lorsque l’utilisateur clique sur le bouton se connecter, l’application va vérifier en base de données si ses informations s’y trouvent et sont correctes. 
   * Pour ce faire, il faut effectuer une requête de type _POST_ à l’url suivant :  _localhost:8000/api/token_
   * Si les informations sont bonnes, l’utilisateur se connecte au site et accède directement à la page d'accueil suivante : _localhost:3000/home_ , sur laquelle se trouve aussi une barre de navigation.
   * Si les informations ne sont pas correctes, l’utilisateur revient simplement sur une nouvelle page de login sur laquelle se trouve un message. Comme ceci :
   
   ![login failed](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/login2.png)

2. En tant qu’utilisateur, je veux pouvoir accéder à la page des annonces afin de les consulter.
   * L’utilisateur pourra accéder à la page des annonces grâce à la barre de navigation qui l’emmènera à l’url suivant _localhost:3000/announcements_.
   * Une fois sur la page des annonces, l’utilisateur aura une liste de toutes les annonces qui s’offrira à lui :
   ![annonces](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/annonce1.png) 
   * Pour charger toutes les annonces, il faut effectuer une requête à la base de données : _GET localhost:8000/api/notice_.
   * Pour pouvoir consulter une annonce, l’utilisateur n’aura qu’à cliquer dessus. Cela aura pour effet de l’emmener sur une page qui contient juste l’annonce en question, se trouvant à l’url suivant _localhost:3000/announcements/`#id`_
   ![annonce](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/annonce2.png)
   * Pour charger l’annonce, il faut effectuer une requête à la base de donnée de la sorte : _GET localhost:8000/api/notice/`#id`_

3. En tant qu’utilisateur de type manager, je veux pouvoir ajouter des utilisateurs afin d’ajouter tous les membres de mon équipe.
   * Pour pouvoir ajouter un utilisateur, l’utilisateur devra se rendre sur la page de gestion manage profiles _localhost:3000/ManageProfiles_ sur lequel il trouvera un bouton pour ajouter un utilisateur. 
   * Une fois que l’utilisateur aura cliquer sur ce bouton, un formulaire apparaîtra pour qu’il crée un utilisateur :
   ![addcrew](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/adduser.png)
   * L’utilisateur devra compléter les informations et ensuite cliquer le bouton envoyer.
   * Lorsque l’utilisateur clique sur le bouton créer, une requête POST est effectuée à la base de donnée via l’url suivant : _locahost:8000/api/users_
   * Une fois l’utilisateur créé, le formulaire disparaît et l’utilisateur est ajouté dans la liste.
4. En tant qu’utilisateur de type manager, je veux pouvoir ajouter une annonce afin de la rendre visible par tout le monde.

5. En tant qu’utilisateur, je veux pouvoir accéder aux horaires afin de les télécharger.

6. En tant qu’utilisateur de type manager, je veux pouvoir ajouter un horaire afin de le rendre accessible à tout le monde.

7. En tant qu’utilisateur, je veux pouvoir accéder à mon profil afin d’y consulter mes données personnelles.

8. En tant qu’utilisateur, je veux pouvoir modifier mes informations personnelles afin d’y effectuer des changements si nécessaire.

9. En tant qu’utilisateur, je veux pouvoir cliquer sur un bouton mot de passe oublié lors du login afin de réinitialiser mon mot de passe.

10. En tant qu’utilisateur de type manager, je veux pouvoir supprimer des utilisateurs afin de faire des mise à jour de mon équipe.

11. En tant qu’utilisateur, je veux pouvoir consulter le chat afin d’y lire les messages.

12. En tant qu’utilisateur, je veux pouvoir poster un message dans le chat afin de discuter avec les autres membres.
 
## R3 : Choix technologique Front-End
  ### React

## R4 : Choix technologique Back-End
  ### Django
En ce qui concerne les technologies niveau serveur nous allons utiliser Django combiné à python. Nous avons fait ce choix car nous pensons que Django est le framework qui a le plus grand avenir devant lui. Certes, beaucoup de site utilisent encore du PHP avec Symphony mais nous pensons que de plus en plus de développeurs vont se tourner vers Django.

Alors pourquoi Django et non Flask ? Alors certes, Flask est beaucoup plus libre que Django mais Django offre plus de possibilités comme: un panneau administrateur, une interface de base de données, une architecture dossier pour notre application et  notre projet mais surtout un ORM. Les principales raisons de notre choix se sont portées tout d'abord sur l'ORM et Flask ne nous en offre pas un directement. Flask est plutôt conseillé dans le cas d’application utilisant une base de données non-relationnelle. Mais aussi, l'architecture de dossier que Django nous met à disposition est très intéressante.

## R5 : Architecture, fonctionnement du site et techniques de déploiement

## R6 : Diagrammes de classes
Nous avons décidé de ne pas réaliser de diagramme de classe tout simplement car pour nous ce n'est pas réalisable dans le cadre de notre projet. En effet, les seuls structures que nous avons sont nos tables de bases de données et donc le diagramme relationnel de notre base de données est suffisant.

## R7 : Justification base de données

## R8 : Diagramme base de données

![db diagramme](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/db.png)

## R9 : Documentation API Rest

Vous trouverez notre API Rest à ce lien : [https://glenn.juliencoppin.be/api/swagger/](https://glenn.juliencoppin.be/api/swagger/)

## R10 : Manuel d'installation


## R11 : Liens du projet

Lien vers notre site : [https://glenn.juliencoppin.be](https://glenn.juliencoppin.be) (Si vous voulez utiliser notre site, utilisez les identifiants suivants: 'g.crompton@students.ephec.be'  'Test1234=' )

Lien vers notre Trello : [https://trello.com/b/PRFwLd1b/site-web](https://trello.com/b/PRFwLd1b/site-web)

## R12 : Documents préparés pour les coaching

Voici le document pdf qui reprend tous les documents que nous avons préparés pour chaque coaching : [Préparation coachings](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Préparation%20pour%20les%20coachings.pdf)

## R13 : Testing
  ### Test d'API
Pour tester notre API, nous avons utilisé Postman. En effet, Postman nous permet de créer des collections dans lesquelles nous pouvons sauvegarder des requêtes munies de tests. Voici un exemple lorsque nous lançons notre collection de test: ![test postman](https://github.com/EmmanuelF-Ephec/Web2020/blob/master/Rapport/Images/Capture%20d’écran%202020-05-27%20à%2021.00.12.png)

  ### Tests unitaires
Au niveau des tests unitaires nous avons implémentés du snapshot testing. Le but étant de vérifier que lorsque que quelque chose est modifié dans le code, notre page reste la même dans sa globalité. Voici un exemple de lancement de tests : 
## R14 : Sécurité
  ### Analyse de sécurité

  ### Sécurité mise en place

## R15 : Mise en valeur

## R16 : Références
  ### Django
  ### React
  ### MySql

## R17 : Interactions avec le client

## R18 : Fonctionnement du groupe

## R19 : Réalisation et conclusions personnelles
  ### Damien

  ### Emmanuel

  ### Glenn
