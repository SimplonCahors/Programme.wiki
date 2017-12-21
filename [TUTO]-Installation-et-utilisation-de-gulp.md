Avant de débuter l’utilisation de **gulp**, il est nécessaire d’avoir **nodejs** et **npm** d’installé, pour le vérifier, taper node -v  sur votre terminal, si un numéro de version apparait, vous avez donc **nodejs**, même chose pour **npm** sinon il vous faut donc les installer.

Pour ce tuto, nous créerons un dossier _**Test**_  sur lequel nous allons “ travailler “ avec  l'arborescence suivante :
```
--Test
     |- - assets/
     |        |- - js/
     |	  |    |- - app.js
     |	  |_ scss/
     |	        |- -style.scss
     |- - index.html

```

Créer le dossier via votre terminal et placez vous à l’intérieur.
Une fois ceci fait, taper dans votre terminal ```npm init ```, cette commande vous lancera alors un questionnaire, entrez vos données et appuyez sur entrée, ceci tout au long du formulaire. Un fichier **package.json** à été créé dans votre dossier

Ensuite, taper ```npm install``` toujours dans votre terminal, ce qui vous installera un dossier **node_modules**, dans votre dossier de travail.

Avant de pouvoir continuer et installer **gulp** en lui-même, nous allons créer un fichier **gulpfile.js** à la racine de notre dossier, qui nous servira à configurer et utiliser **gulp** plus tard.

### Notre projet a donc l’arborescence suivante : 
```

--Test
     |- - assets/
     |        |- - js/
     |	  |    |- - app.js
     |	  |_ scss/
     |	        |- -style.scss
     |- - node_modules/
     |- - index.html
     |- - package.json
     |- - gulpfile.js

```

Nous avons maintenant la base, et pouvons installer gulp !

Si vous utiliser **gulp** pour la 1ère fois, dans votre terminal taper ```npm install gulp-cli -g ``` pour installer **gulp** en global sur votre machine (sinon passez à l’étape suivante)

Tapez ```npm install gulp --save-dev``` pour installer **gulp** dans votre projet, le _**--save-dev**_ permet d’écrire sur le fichier **package.json** que **gulp** est utilisé. Il en sera de même pour toutes les dépendances que vous utiliserez pour votre développement, afin de faciliter la transmission de votre projet (si vous travaillez avec d’autres personnes par exemple)

Enfin, dans votre fichier **gulpfile.js**, tapez ceci :``` var gulp = require(‘gulp’); ``` Pour appeler le module **Gulp** depuis le dossier **node_modules**.

Vous avez maintenant la base pour commencer à utiliser pleinement **Gulp** !!

Mais nous ne vous laissons pas comme ça, sans vous montrer la structure de base d’une _**tâche gulp**_.

Comme dit précédemment, **gulp** fonctionne par tâches. Dans cet exemple, nous voulons que notre scss soit transcrit en css.

Pour ce faire, nous allons utiliser le module **Gulp-sass**, qui s’occupera de cette tâche.

Comme nous l’avons fait pour **gulp** lui-même, installons le dans notre projet, avec la commande suivante

```npm install gulp-sass --save-dev```

Ensuite, dans le fichier **gulpfile.js**, créer une nouvelle variable, afin de stocker votre module:

```var sass = require(‘gulp-sass’);```

Déclarons maintenant notre tâche. Ecrivez : 
```
gulp.task(‘[nom_de_la_tache]’,function(){
gulp.src(‘./assets/scss/style.scss’)     //source du fichier que nous voulons transcrire
.pipe(sass())     // création d’un lien avec le module sass  afin d’utiliser celui-ci
.pipe(gulp.dest(‘./dist/css/’)   //chemin de destination du fichier après transcription
}); 

```

A noter que le dossier **dist** ainsi que le dossier **css** seront créés automatiquement par **gulp** si ceux-ci n’existent pas.

Mais ce n’est pas fini. Maintenant que vous avez votre tâche, vous pouvez, certes l’utiliser en tapant dans votre terminal ```gulp [nom_de_la_tache]```

Exécuter le code précédent, ainsi, si tout se passe bien,
### votre arborescence de projet devrait ressembler a celle-ci : 

```
--Test
     |- - assets/
     |        |- - js/
     |	  |    |- - app.js
     |	  |_ scss/
     |	        |- -style.scss
     |- - dist/
     |	  |_ css/
     |	        |- -style.css
     |- - node_modules/
     |- - index.html
     |- - package.json
     |- - gulpfile.js
```

Mais nous voulons que cette tâche s'exécute par défaut.

Pour ce faire, il faut appeler cette tâche _‘default’_.

La structure de la tâche _default_ est plus simple, nous pouvons l’écrire de cette façon :
``` gulp.task(‘default’,[ [nom_de_la_tache] ]);```
Le deuxième paramètre de la tâche, est un tableau contenant les fonctions que vous voulez lancer par défaut avec la commande 
```gulp``` 

Pour ajouter d’autres modules, rechercher sur internet, la plupart vous indique comment construire les tâches correspondantes, cependant elles resteront assez similaires à celle présentée dans ce tuto.

En espérant vous avoir aidé.

:beer: :confetti_ball:  Vos serviteurs _Benjamin & Emile_  :confetti_ball: :beer:
