Avant de débuter l’utilisation de **<a href="https://gulpjs.com/" target="_blank">gulp</a>**, il est nécessaire d’avoir **<a href="https://nodejs.org/en/" target="_blank">nodejs</a>** et **npm** d’installés et à jour, pour le vérifier, taper node -v  sur votre terminal, si un numéro de version apparaît, vous avez donc **nodejs**, même chose pour **npm** sinon il vous faut donc les installer.<br>
(**npm** étant le gestionnaire de paquets officiel de NodeJS, ce dernier l'installe automatique.)

Pour ce tuto, nous créerons un dossier _**Test**_  sur lequel nous allons “ travailler “ avec  l'arborescence suivante :
```
Test/
  |--assets/
  |    |-- js/
  |    |    |--app.js
  |    |
  |    |--scss/
  |	    |--style.scss
  |
  |--index.html

```

Créer le dossier via votre terminal et placez vous à l’intérieur.
Une fois ceci fait, taper dans votre terminal ```npm init ```, cette commande vous lancera alors un questionnaire, entrez vos données et appuyez sur entrée, ceci tout au long du formulaire.<br>
A la fin, un fichier **package.json** est créé dans votre dossier.

Si vous utiliser **gulp** pour la 1ère fois, dans votre terminal taper ```npm install gulp-cli -g ``` pour installer **gulp** en global sur votre machine (sinon passez à l’étape suivante)

Tapez ```npm install gulp --save-dev``` pour installer **gulp** dans votre projet, le _**--save-dev**_ permet de sauvegarder l'utilisation d'une dépendance et sa version dans le fichier **package.json**, plus précisément une dépendance utile lors du développement.<br>
Il en sera de même pour toutes les dépendances que vous utiliserez, afin de faciliter la transmission de votre projet (si vous travaillez avec d’autres personnes par exemple).<br>
L'installation de la première dépendance créera le dossier **node_modules**, dans votre dossier de travail.(dossier à ignorer systématiquement lors de l'utilisation de git)

Nous allons maintenant créer un fichier **gulpfile.js** à la racine de notre projet, qui nous servira à configurer et utiliser **gulp** plus tard.

### Notre projet a donc l’arborescence suivante : 
```
Test/
  |--assets/
  |     |--js/
  |	|   |--app.js
  |     |
  |	|--scss/
  |	    |--style.scss
  |
  |--node_modules/
  |--gulpfile.js
  |--index.html
  |--package.json
```

Enfin, dans votre fichier **gulpfile.js**, tapez ceci :
```
var gulp = require(‘gulp’);
```
Pour appeler le module **gulp** depuis le dossier **node_modules**.

Vous avez maintenant la base pour commencer à utiliser pleinement **Gulp** !!

Mais nous ne vous laissons pas comme ça, sans vous montrer la structure de base d’une _**tâche gulp**_.

Comme dit précédemment, **gulp** fonctionne par tâches. Dans cet exemple, nous voulons que notre scss soit compilé en css.

Pour ce faire, nous allons utiliser le module **gulp-sass**, qui s’occupera de cette tâche.

Comme nous l’avons fait pour **gulp** lui-même, installons le dans notre projet, avec la commande suivante

```
npm install gulp-sass --save-dev
```

Ensuite, dans le fichier **gulpfile.js**, créer une nouvelle variable, afin de stocker votre module:

```
var sass = require(‘gulp-sass’);
```

Déclarons maintenant notre tâche : 
```
gulp.task(‘[nom_de_la_tache]’,function(){
  gulp.src(‘./assets/scss/style.scss’) // Source du fichier que nous voulons traduire en css
    .pipe(sass())                      // Appelle de du module sass, qui s'occupe de traduire notre scss en css
    .pipe(gulp.dest(‘./dist/css/’)     // Chemin de destination du fichier une fois compilé en css
}); 

```

A noter que le dossier **dist** ainsi que le dossier **css** seront créés automatiquement par **gulp** si ceux-ci n’existent pas.

Mais ce n’est pas fini. Maintenant que vous avez votre tâche, vous pouvez, certes l’utiliser en tapant dans votre terminal :
```
gulp <nom_de_la_tache>
```
### votre arborescence de projet devrait ressembler a celle-ci : 
```
Test/
  |--assets/
  |    |--js/
  |    |   |--app.js
  |    |
  |    |--scss/
  |	   |--style.scss
  |
  |--dist/
  |   |--css/
  |   |	  |--style.css
  |
  |--node_modules/
  |--gulpfile.js
  |--index.html
  |--package.json
```
Mais nous voulons que cette tâche s'exécute par défaut.<br>
Pour ce faire, il faut appeler cette tâche _‘default’_.

La structure de la tâche _'default'_ est plus simple, nous pouvons l’écrire de cette façon :
```
gulp.task(‘default’,[ <nom_de_la_tache> ]);
```
Le deuxième paramètre de la tâche, est un tableau contenant les tâches que vous voulez lancer par défaut avec la commande ```gulp``` 

Pour ajouter d’autres modules, rechercher sur internet, la plupart vous indique comment construire les tâches correspondantes, cependant elles resteront assez similaires à celle présentée dans ce tuto.

En espérant vous avoir aidé.

:beer: :confetti_ball:  Vos serviteurs _Benjamin & Emile_  :confetti_ball: :beer:
