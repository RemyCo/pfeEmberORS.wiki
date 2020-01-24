# Installation POC sur ordinateur

Nous allons présenter ici comment installer tout notre POC sur un ordinateur. Nous allons vous montrer que les *scripts* permettant d'automatiser l'installation. Nous n'allons ici installer que les modules finaux de notre projet. Ainsi, ne sera installé que le Back-End OpenRouteService, ainsi que le Front-End Ember.

⚠️ Attention : Nous n'avons développer le back-end Docker que sur Ubuntu et MacOS. Pour le Front-end, nos tutoriels ne fonctionnent aussi que sur MacOS et Linux. 

## Versions des logiciels testées

Nous pouvons assurer que le projet fonctionne avec les versions suivantes :

|Programme      |Version                                                             |
| --- | --- |
|  npm           | 6.11.3       |
|  ember-cli          | 3.14.0                                                    |
|  node          | 12.11.0                                                    |
|  docker            | 19.03.5, build 633a0ea                                       |
|  git            | 2.18.0                                       |


## Scripts d'installation

### Installation Back-End Docker :

Pour suivre les commandes permettant d'installer le *Back-End Docker*, vous pouvez suivre le tutoriel suivant :  [[Docker OpenRouteService]]. 

Lors de ce script, des confirmations peuvent être demandées pour installer _Homebrew_ et _npm_. 
_Homebrew_ (voir https://brew.sh) est un gestionnaire de packet très intéressant pour MacOS. Si vous êtes sous macOS, nous vous conseillons de répondre oui (Y) lors de la demande du script.
_npm_ (voir https://www.npmjs.com) est un gestionnaire de packet JavaScript. Nous vous conseillons de faire la mise à jour vers la version demandée.

Le script d'installation est disponible en fin de page. Pour l'exécuter, téléchargez le fichier ORSDockerScript.zip, et décompressez-le.

Si vous avez l'interpréter de commande (shell) zsh d'installé sur votre ordinateur, lancez la commande suivante : 

<pre><code class="bash">
./installORS_zsh.sh
</code></pre>

Sinon, lancez la commande suivante : 

<pre><code class="bash">
./installORS_bash.sh
</code></pre>

Le docker est normalement lancé et fonctionnel. Les requêtes sont faites à l'adresse http://localhost:8080

### Installation Front-End Ember.js :

Pour suivre les commandes permettant d'installer le *Front-End Ember.js*, vous pouvez suivre le tutoriel suivant :  [[Proof Of Concept OpenRouteService]]. 

Lors de ce script, des confirmations peuvent être demandées pour installer _Homebrew_. _Homebrew_ (voir https://brew.sh) est un gestionnaire de packet très intéressant pour MacOS. Si vous êtes sous macOS, nous vous conseillons de répondre oui (Y) lors de la demande du script.

Idem que pour le précédent script. Le script d'installation est disponible en fin de page. Pour l'exécuter, téléchargez le fichier EmberORSScript.zip, et décompressez-le.

Si vous avez l'interpréter de commande (shell) zsh d'installé sur votre ordinateur, lancez la commande suivante : 

<pre><code class="bash">
./installEmberPFE_zsh.sh
</code></pre>

Sinon, lancez la commande suivante : 

<pre><code class="bash">
./installEmberPFE_bash.sh
</code></pre>

Allez ensuite dans le dossier pfeEmberORS :

<pre><code class="bash">
  cd pfeEmberORS
</code></pre>

Enfin, lancez le serveur Ember avec la commande suivante : 

<pre><code class="bash">
  ember server
</code></pre>

Le serveur va se lancer et est disponible à l'adresse http://localhost:4200

## Liens des scripts :

Script d'installation : [OpenRouteService](https://drive.google.com/file/d/1xobUhSmWuRrT4axvPKQhMuiw40o8yKHk/view?usp=sharing)

Script d'installation : [Application Web](https://drive.google.com/file/d/1zFGpZcwALf8svw4vN9pVDMI5PGUK9zzQ/view?usp=sharing)