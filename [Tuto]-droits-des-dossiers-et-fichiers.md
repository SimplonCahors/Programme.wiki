# Présentation rapide de la visualisation des droits dans le terminal :

Les droits sont présentés sous cette forme :
`rwxr-x--x`
 Les informations sont les suivantes : Read/Write/eXecute for user/group/all

Pour cet exemple, voici les droits en cours :
`rwxr-x--x`
[User(Read/Write/eXecute)][Group(Read/           /eXecute)][all(          /         /eXecute)]

les droits peuvent être définis d'une façon différente :

read : 4
write : 2
execute : 1

Chaque droit a un chiffre différent, et l'addition permet de définir les droits pour les différents utilisateurs, toujours dans l'ordre user/group/all
Donc 620 donne >
user  : read/write (4+2=6)
group : write
all   : nothing

# Attention !
### Modifier les droits de manière inconsidérée peut poser de nombreux problèmes, que ce soit au niveau de la sécurité ###ou des blocages potentiels en allant bidouiller dans le Root.
(ne faites pas de chmod dans le root)


## Commandes :
* `ls - ll`           montre les droits des dossiers/fichiers dans le dossier en cours
* `chmod 777`               Pour changer les droits
* `chmod 750 /etc/hosts`    pour un fichier
* `chmod -r 750 /etc`       pour un dossier
* `chgrp www 555`         change le User définir pour les droits, en l'occurence www
* `Chown www:user 666`    correspond à r-xr-xr-x