# Exploration profil OSRM

Le client nous a demandé de créer des profils différents en fonction des demandes. Les profils demandés sont "chemin le plus rapide", et "chemin le plus sécurisé"

## Exploration : 

Dans la requête envoyée à notre serveur nous pouvons renseigner un profil particulier (driving,biking ou footing) selon notre mode de transport. Après plusieurs recherche nous avons remarqué que ce profil n'avait pas d'impact sur la réponse reçue. 

La prise en compte de plusieurs profils différents pour OSRM n'est pas supportées pour le moment. Il nous faudra donc créer plusieurs profils au moment de l 'extraction des données d'OSM et appeler la bonne requête en fonction du profil. 
