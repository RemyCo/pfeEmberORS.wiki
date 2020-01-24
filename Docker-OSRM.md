# Docker OSRM

Pour la suite de ce Tutoriel, soyez sûr que Docker est installé sur votre machine.

⚠️ Attention : Un script permettant d'automatiser cette installation est disponible à le fin de cette page. Cependant, les instructions suivantes vous permettront de comprendre ce que fait le script.

## Versions des logiciels testées

Nous pouvons assurer que le projet fonctionne avec les versions suivantes :

|Programme      |Version                                                             |
| --- | --- |
|  docker            | 19.03.5, build 633a0ea                                       |
|  git          | 2.18.0                                       |

## Téléchargement des fichiers OpenStreetMap

### Sous Ubuntu : 

Téléchargez les fichiers OpenStreetMap depuis Geofabrik(http://download.geofabrik.de/)

<pre><code class="wget">
  wget download.geofabrik.de/europe/france/pays-de-la-loire-latest.osm.pbf
</code></pre>

### Sous MacOS : 

Vous devez tout d'abord installer wget. Cependant, pour ceci, vous devez utiliser Homebrew. Pour être sûr que Homebrew est installé, faites : 

<pre><code class="brew_version">
  brew -v
</code></pre>

Si vous avez le message _'command not found: brew'_, c'est que Homebrew n'est pas installé. Pour ce faire, faites :  

<pre><code class="ruby">
 /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
</code></pre>

Une fois brew installé, il nous faut maintenant récupérer wget :

<pre><code class="brew_wget">
  brew install wget
</code></pre>

Téléchargez les fichiers OpenStreetMap depuis [Geofabrik](http://download.geofabrik.de/)

<pre><code class="wget">
  wget download.geofabrik.de/europe/france/pays-de-la-loire-latest.osm.pbf
</code></pre>


### Sous Windows : 

⚠️ Attention : Ceci n'a pas été testé.

Téléchargez les fichiers OpenStreetMap depuis [Geofabrik](http://download.geofabrik.de/)

<pre><code class="wget">
  powershell "& {$url='http://download.geofabrik.de/europe/france/pays-de-la-loire-latest.osm.pbf';$clnt=new-object 
  System.Net.WebClient;$clnt.DownloadFile($url,'%CD%/downloaded_file')}"
</code></pre>

## Installation des fichier dans un conteneur Docker

Pré-faites l'extraction avec le profil _'bicycle'_ et démarrez le routing engine HTTP server sur le port 5000. *Attention* : Cette demande peut prendre du temps, bien laisser le temps à l'extraction pour se faire. Attention à ne pas prendre un rayon trop important dans les données (Extraire les données de toute l'Amérique du Nord demanderait environ 70Go de RAM).

<pre><code class="docker-run">
  sudo docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-extract -p /opt/bicycle.lua /data/pays-de-la-loire-latest.osm.pbf
</code></pre>

Le flag _'-v "${PWD}:/data"'_ créé le répertoire _'/data'_ dans le le conteneur docker et permet que le répertoire actuel _'"${PWD}"'_ soit disponible. Le fichier _'/data/pays-de-la-loire-latest.osm.pbf'_ dans le conteneur fait référence à _'"${PWD}/pays-de-la-loire-latest.osm.pbf"'_ sur le client. Ces deux commandes peuvent aussi prendre du temps. 

<pre><code class="docker-run">
  sudo docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-partition /data/pays-de-la-loire-latest.osrm
  sudo docker run -t -v "${PWD}:/data" osrm/osrm-backend osrm-customize /data/pays-de-la-loire-latest.osrm
</code></pre>

Notez que _`pays-de-la-loire-latest.osrm`_ a une extension de fichier différente. Voici la commande pour lancer le conteneur Docker :

<pre><code class="docker-run">
sudo docker run -t -i -p 5000:5000 -v "${PWD}:/data" osrm/osrm-backend osrm-routed --algorithm mld /data/pays-de-la-loire-latest.osrm
</code></pre>

Pour faire des requêtes sur le serveur HTTP :

<pre><code class="curl">
  curl "http://localhost:5000/route/v1/biking/-0.551555,47.493140;-0.555089,47.487081?steps=true"
</code></pre>


## Automatisation de l'installation Docker

Un script à été développé pour permettre d'aller plus vite dans l'installation de ce conteneur Docker. Il se trouve, avec les fichier dont il a besoin, dans le fichier zip appelé InstallOSRM.zip, disponible en bas de page.

Fichier Zip : [Script d'installation](https://drive.google.com/file/d/1-rEgNvdGoO7rbnxJPzI2po-XLnOUPmRz/view?usp=sharing)
