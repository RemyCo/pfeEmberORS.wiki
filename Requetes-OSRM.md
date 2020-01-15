# Requetes OSRM

Ce tutoriel à été fait sur la version 5.22.0 de OSRM. Certaines requêtes peuvent avoir évoluées.


Les Requêtes OSRM sont faites de tel manière : 


<pre><code class="OSRM_Request">
  {server}/{service}/{version}/{profile}/{coordinates}[.{format}]?option=value&option=value
</code></pre>

## Généralités sur les requêtes

### Les premiers tags

Le tag "server" correspond, pour nous à :

<pre><code class="OSRM_Request">
  http://localhost:5000/
</code></pre>

Voici un tableau récapitulant les valeurs pouvant êtres données à "service", "version", "profile", "coordinates" et "format" :

|Paramètre                |Description      |
| --- | --- |
| <pre><code class="service">service</code></pre>             | Une des valeurs suivantes : route, nearest, table, match, trip, tile       |
|  <pre><code class="version">route</code></pre>            | Version du protocole implémenté par le service. v1 pour toutes les installations OSRM 5.x                                                  |
|  <pre><code class="profile">profile</code></pre>              | Mode de transport, déterminé par le profil Lua qui a été utilisé pour la préparation des données lors de la commande osrm-extract.                                      |
|  <pre><code class="coordinates">coordinates</code></pre>     | Les {longitude},{latitude};{longitude},{latitude}[;{longitude},{latitude} ...] en format chaine de caractère (String). Il est aussi possible d'utiliser polyline({polyline}) ou polyline6({polyline6})                    |
|  <pre><code class="format">format</code></pre>             | Seul JSON est supporté pour le moment. Ce paramètre est optionnel, et sa valeur par défaut est json.                                                                                                                                                 |

### Option des Requêtes

Voici la liste des options disponibles, qui sont optionnelles, permettant de moduler les requêtes au serveur :

| Option                   |Valeurs       |Description        |
| --- | --- | --- |
| <pre><code class="bearings">bearings</code></pre>                                 |         {bearing};{bearing}[;{bearing} ...]                       |   Limite la recherche aux segments avec un certain degré donné, qui correspond a un degré par rapport au vrai nord, dans le sens des aiguilles d'une montre     |
|  <pre><code class="radius">radius</code></pre>                                        |         {radius};{radius}[;{radius} ...]                              | Limite la recherche au rayon donné, en mètres                                                |
|  <pre><code class="generate_hints">generate_hints</code></pre>            |         true (default),  false                                             | Ajoute une "marque" à la réponse, permettant d'être utilisé dans des requêtes annexes (voir le paramètre "hints").                                     |
|  <pre><code class="hints">hints</code></pre>                                            |         {hint};{hint}[;{hint} ...]                                          | Marque d'un requête précédente   |
|  <pre><code class="approaches">approaches</code></pre>                      |         {approach};{approach}[;{approach} ...]              | Garde les points de passage sur une courbe.                                                                                             |
|  <pre><code class="exclude">exclude</code></pre>                                   |       {class}[,{class}]                                                      | Ajouter des classes à ne pas prendre en compte. L'ordre n'importe pas.                                                                                    |

Les paramètres doivent suivre les formats suivants : 

| Paramètre          | Valeurs              |
| --- | --- |
| bearing                | {value},{range}  integer 0 .. 360,integer 0 .. 180      |
|  radius                 | double >= 0 ou ilimité (default)                             |
|  hint                     | Base64  string                                     |
|  approach            | "curb" ou "unrestricted" (par défaut)                    |
|  class                   | Une classe définie par le profil, ou None                                                                                                                                                 |

⚠️ Attention : Le nombre d'élément doit suivre exactement le nombre de coordonnées données (excepté pour generate_hints et exclude). Si vous ne souhaitez pas passez de valeurs, créez un élément vide, exemple :

<pre><code class="OSRM_Request">
   {option}={element};;{element}
</code></pre>

La deuxième coordonnée utilise la valeur par défaut de l'option : 

<pre><code class="OSRM_Request">
   {radius}={30};;{radius}
</code></pre>

### Exemple de requête complète

<pre><code class="curl">
   curl "http://localhost:5000/route/v1/biking/-0.551555,47.493140;-0.555089,47.487081?steps=true"
</code></pre>


## Pour notre projet

Pour notre projet, il faut savoir quel valeur du tag _"service"_ nous allons utiliser. Pour notre projet, le pus intéressant serait d'utiliser les valeurs _"route"_ et _"nearest"_. _route_ permet de trouver la route la plus courte reliant les coordonnées fournies, alors que _nearest_ retrouve les _n_ points les plus proches de la coordonnée fournie. 

## Sources

OSRM Documentation API : http://project-osrm.org/docs/v5.22.0/api/#general-options