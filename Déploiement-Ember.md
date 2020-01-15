# Déploiement Ember

Pour déployer l'application Ember, vous devez tout d'abord installer *ember-cli-deploy* et le plugin *ember-cli-deploy-build* :

<pre><code class="ember_cli_deploy">
ember install ember-cli-deploy
</code></pre>

<pre><code class="ember_cli_deploy_build">
ember install ember-cli-deploy-build
</code></pre>

Ensuite nous déployons l'application grâce à la commande suivant : 

<pre><code class="ember_deploy_production">
ember deploy production
</code></pre>

Un dossier à été créé contenant notre projet déployé dans *tmp/deploy-dist*.