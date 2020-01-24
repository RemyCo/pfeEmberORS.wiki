# Welcome to the pfeEmberORS wiki!

## Installation Guide : 

### With use of OSRM :

Pour notre projet, nous avons du réalisé un *POC, un Proof of Concept* permettant de faire connaître au client le bon fonctionnement d'une application de calcul d'itinéraire cyclable sur le territoire Angevin. Nous en avons fait deux, le premier utilisant donc OSRM. 

- Création d'un POC avec Ember.js en utilisant OSRM : [[Proof of Concept OSRM]]

### With use of OpenRouteService :

Cependant, nous nous sommes rendu compte (voir [[Comparaison moteurs de recherche d'itinéraires]]) qu'OSRM ne permet pas d'avoir des fonctionnalités poussés tels qu'un changement de profil, ou bien même de choisir l'itinéraire le plus court ou le plus sécurisé. Nous sommes donc passé sur un autre moteur d'itinéraire cyclable, *OpenRouteService* :

- Création d'un POC avec Ember.js en utilisant OpenRouteService : [[Proof Of Concept OpenRouteService]]

*Comment déployer le projet sur mon ordinateur pour le tester ?*

Pour cela, suivez le tutoriel suivant : [[Installation POC sur ordinateur]]. Cela va permettre d'installer le projet avec le Back-end OpenRouteService, et le Front-End Ember.js

## Exploration of the different routing machines : 

### Exploration OSRM :

![OSRM_Logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSAEbJBxYRp3ngN2ndLV6yEc6vsNg2JneHW0m1P6UygiZcm_uZ5&s)

Nous avons exploré comment modifier et créer un nouveau profil sur OSRM. Voici donc nos travaux :

- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker OSRM]]
- Tutoriel sur les requêtes OSRM : [[Requetes OSRM]]
- Exploration pour la création de nouveau profil : [[Exploration profil OSRM]]

### Exploration Graphhopper :

![GraphHopper_Logo](https://www.graphhopper.com/wp-content/uploads/2017/01/graphhopper-logo.png)

Nous avons exploré comment modifier et créer un nouveau profil sur Graphhopper. Voici donc nos travaux :
 
- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker Graphhopper]]
- Exploration pour la création de nouveau profil : [[Exploration profil Graphhopper]]

### Exploration Valhalla :

![Valhalla_Logo](https://avatars1.githubusercontent.com/u/10232331?s=280&v=4)

Nous avons exploré comment modifier et créer un nouveau profil sur Valhalla. Voici donc nos travaux :
 
- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker Valhalla]]
- Exploration pour la création de nouveau profil : [[Exploration profil Valhalla]]

### Exploration OpenRouteService :

![OpenRouteService_Logo](https://openrouteservice.org/wp-content/themes/pursuit/assets/images/logo@2x.png)

Nous avons exploré comment modifier et créer un nouveau profil sur OpenRouteService. Ces grâce a ces travaux, nous avons décidé de continuer sur OpenRouteService. Voici donc nos travaux :
 
- Tutoriel pour l'installation d'ORS dans un conteneur Docker : [[Docker OpenRouteService]]
- Exploration pour la création de nouveau profil : [[Exploration profil OpenRouteService]]

## Deployment of the Application : 


Déploiement d'Ember.js : [[Déploiement Ember]]

## Authors : 

- [Rémy Coquard](https://github.com/RemyCo)
- [Maxence Bouet](https://github.com/Maxence-Bouet)
- [Emilien Tetu](https://github.com/emilienTETU)
- [Adrien Izydorczyk](https://github.com/AdrienIzy)
- [Alex Manceau](https://github.com/AlexManceau)