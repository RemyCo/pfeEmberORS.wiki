# Welcome to the pfeEmberORS wiki!

## Installation Guide : 

Pour notre projet, nous avons du réalisé un *POC, un Proof of Concept* permettant de faire connaître au client le bon fonctionnement d'une application de calcul d'itinéraire cyclable sur le territoire Angevin. Nous en avons fait deux, le premier utilisant donc OSRM. 

- Création d'un POC avec Ember.js en utilisant OSRM : [[Proof of Concept OSRM]]

Cependant, nous nous sommes rendu compte (voir [[Comparaison moteurs de recherche d'itinéraires]]) qu'OSRM ne permet pas d'avoir des fonctionnalités poussés tels qu'un changement de profil, ou bien même de choisir l'itinéraire le plus court ou le plus sécurisé. Nous sommes donc passé sur un autre moteur d'itinéraire cyclable, *OpenRouteService* :

- Création d'un POC avec Ember.js en utilisant OpenRouteService : [[Proof Of Concept OpenRouteService]]

*Comment déployer le projet sur mon ordinateur pour le tester ?*

Pour cela, suivez le tutoriel suivant : [[Installation POC sur ordinateur]]. Cela va permettre d'installer le projet avec le Back-end OpenRouteService, et le Front-End Ember.js

## Exploration of the different routing machines : 

### Exploration OSRM :

![OSRM_Logo](data:image/png;base64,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)

Nous avons exploré comment modifier et créer un nouveau profil sur OSRM. Voici donc nos travaux :

- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker OSRM]]
- Tutoriel sur les requêtes OSRM : [[Requetes OSRM]]
- Exploration pour la création de nouveau profil : [[Exploration profil OSRM]]

### Exploration Graphhopper :

Nous avons exploré comment modifier et créer un nouveau profil sur Graphhopper. Voici donc nos travaux :
 
- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker Graphhopper]]
- Exploration pour la création de nouveau profil : [[Exploration profil Graphhopper]]

### Exploration Valhalla :

Nous avons exploré comment modifier et créer un nouveau profil sur Valhalla. Voici donc nos travaux :
 
- Tutoriel pour l'installation d'OSRM dans un conteneur Docker : [[Docker Valhalla]]
- Exploration pour la création de nouveau profil : [[Exploration profil Valhalla]]

### Exploration OpenRouteService :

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