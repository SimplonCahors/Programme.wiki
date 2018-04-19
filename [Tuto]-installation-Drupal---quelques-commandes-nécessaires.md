# Installation de Drupal pour un nouveau projet :


Nécessite curl en premier lieu :
`sudo apt-get install curl`

Installer composer via curl :
`curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer`
    
Maintenant, installer une structure Drupal via composer:
`composer create-project drupal-composer/drupal-project:8.x-dev  --stability dev --no-interaction`

Démarrer un Local Host dans ./web: `php -S 0.0.0.0:8000`

Aller sur `http://localhost:8000/core/install.php`


## Installation Drush :
`wget -O drush.phar https://github.com/drush-ops/drush-launcher/releases/download/0.6.0/drush.phar`
`chmod +x drush.phar`
`sudo mv drush.phar /usr/local/bin/drush`



## Options utiles pour drupal pour commencer :
Configuration > performance 
Décocher “Agréger les fichiers CSS” && “Agréger les fichiers JavaScript”
Configuration > journalisation et erreurs
Messages d'erreur à afficher > Tous les messages, avec les informations de trace
Le dossier /default/files contient les images/medias, et nécessite d'avoir tous les droits. Drupal les change normalement mais en cas de soucis, chmod 777.




## Quand on push un git avec drush (lire jusqu'au bout !):

### Première fois :
Dans /web/sites/default, créer un fichier settings.php
copier / coller le contenu du fichier default_settings.php dans le fichier créé
Ajouter le contenu à la fin du fichier settings.php original (demander au créateur du git)
Le fichier settings.php contient les informations de connexion à la base de données. La ligne hash-salt permet de transmettre le cryptage.
Aller dans /web dans le terminal
`Mkdir ../database`
`drush sql:dump > ../database/bdd.sql`

### Chaque fois (première fois incluse):
Aller dans /web dans le terminal
`drush config-export`
`drush cr`




## Quand on pull un git avec un drush :

Commencer par pull

### Première fois :
Dans le dossier de base :
`drush sql:cli    < ../database/bdd.sql`
`composer install` 

### Chaque fois :

Dans /web
`drush config-import`
`drush cr`



## Bonne manière habituelle de pull/push  :

* `drush config-export`
* `git pull`
* `drush config-import`
* `drush cr`
* `git push`
De cette manière, on réduit le risque de perdre des modifications sur des components sur lesquels plusieurs personnes travaillent




## Utilisation Composer + Drush pour ajouter des modules à drupal:

Dans le dossier de base de Drupal :
Composer est comme npm, permet de gérer les fichiers/dossiers

* `composer`                                Donne toutes les commandes accessibles
* `composer require drupal/redirect`        Installe le module “redirect”
* `composer install`                        installe tous les composants présents dans composer.json
* `composer remove drupal/redirect`         Enlève le module “redirect”

Dans le dossier /web :
* drush donne la possibilité d’utiliser une interface commande pour drupal
* `drush`                            Donne toutes les commandes
* `drush status`                     Statut du drupal
* `drush en redirect`                Active le module redirect
* `drush cr`                         vide le cache
* `drush user-login`                 permet de s’authentifier sur le site (si on n’a pas le mdp admin)
* `mkdir ../database`                crée dossier database
* `drush sql:dump > ../database/bdd.sql`          exporte la database utilisée dans le dossier database 
* `drush sql:cli    < ../database/bdd.sql`        importe la base de données
* `drush config-export`              exporte les configurations de la bdd dans le code drupal
* `drush config-import`              importe les configurations du code drupal vers la bdd
