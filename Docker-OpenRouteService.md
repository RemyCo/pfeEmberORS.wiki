# Docker OpenRouteService

Pour la suite de ce Tutoriel, soyez sûr que Docker est installé sur votre machine.

⚠️ Attention : Un script permettant d'automatiser cette installation est disponible à le fin de cette page. Cependant, les instructions suivantes vous permettront de comprendre ce que fait le script.

## Versions des logiciels testées

Nous pouvons assurer que le projet fonctionne avec les versions suivantes :

|Programme      |Version                                                             |
| --- | --- |
|  docker           | 19.03.5, build 633a0ea                                       |
|  git            | 2.18.0                                       |

## Téléchargement d'ORS :

Pour commencer, vous devez cloner le git Docker OpenRouteService sur votre machine. 

Lancez :
<pre><code class="docker">
  git clone https://github.com/GIScience/openrouteservice.git
</code></pre>

Ensuite, allez dans le répertoire Docker de OpenRouteService : 
<pre><code class="docker">
  cd docker
</code></pre>

## Utilisation de notre propre lieu :

Puisqu'il s'agit du code de base, le lieu défini par défaut pour la recherche d'itinéraire est Heidelberg, en Allemagne. Il faut donc changer ceci pour mettre Angers-Loire-Métropole comme endroit de notre calcul d'itinéraire.

Le fichier Angers Loire Métropole à été récupéré à la main grâce au site *BBBike*, et est disponible en fin de ce wiki. Il s'agit du fichier *Angers-Loire-Metrepole.osm.pbf*

Ce fichier doit être enregistré au : 
<pre><code class="pathr">
  docker/data/Angers-Loire-Metropole.osm.pbf
</code></pre>

Dans le dossier data, vous pouvez supprimer le fichier heidelberg.osm.gz

Ensuite, il faut dire au Docker que nous voulons utliser ce fichier. Ainsi, il faut remplacer le fichier *docker-compose.yml* dans le ficher docker.
<pre><code class="pathr">
  docker/docker-compose.yml
</code></pre>

Vous devez  le remplacer par le docker-compose.yml disponible en fin de wiki.

## Lancement du Docker :

Une fois fini, vous pouvez lancer le docker. 

<pre><code class="pathr">
docker-compose up -d
</code></pre>

Attention, OpenRouteService va maintenant créer un réseau de maillage entre toutes les différentes routes. *Ce processus peut prendre du temps*, proportionnel à la vitesse de votre processeur.


## Automatisation de l'installation Docker :

Un script à été développé pour permettre d'aller plus vite dans l'installation de ce conteneur Docker. Il se trouve, avec les fichier dont il a besoin, dans le fichier zip appelé InstallORS.zip, disponible en bas de page.

Fichier Zip : [Script d'installation](https://drive.google.com/file/d/1xobUhSmWuRrT4axvPKQhMuiw40o8yKHk/view?usp=sharing)
