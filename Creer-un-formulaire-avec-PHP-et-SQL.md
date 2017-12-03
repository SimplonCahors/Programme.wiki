_Note : avant de vous lancer, il vaut mieux connaître les bases de la création de formulaires en HTML._  
https://openclassrooms.com/courses/apprenez-a-creer-votre-site-web-avec-html5-et-css3/les-formulaires-8   


***

### Etape 1 : codage des requêtes SQL   

* Pour commencez, placez un script `<?php  ?>` au sommet de votre fichier votre_page.php.  

* A l'intérieur de ces balises, on va d'abord utiliser la fonction `mysqli_connect()` pour stocker dans une variable les paramètres de connexion à la bdd  :   
`$db = mysqli_connect('localhost', 'root', '[mon mot de passe MySQL]', '[nom de ma base]')`
`or die('Erreur de connexion au serveur mySQL');`

* Stockez ensuite dans une deuxième variable la requête SQL qui va sélectionner les données voulues :   
`$query = 'SELECT [ma_colonne] FROM [ma_table]';`

* Pour finir, exécutez cette requête avec la fonction `mysqli_query()`, et stockez du même coup le résultat dans une troisième variable :  
`$mes_donnees = mysqli_query($db, $query);`  
Php dispose maintenant des donnees nécessaires à la création du formulaire : on peut passer à l'étape 2.


> A noter : les variables servent à créer des "briques" de données lisibles et réutilisables. On pourrait obtenir le  résultat ci-dessus en une seule ligne de code, mais ça n'a pas vraiment d'intérêt :
`$mes_donnees = mysqli_query(mysqli_connect('localhost', 'root', '[mon mot de passe MySQL]', '[nom de ma base]'), 'SELECT [ma_colonne] FROM [ma_table]');` 


***

### Etape 2 : génération du formulaire

* Commencez par créer à l'endroit voulu le squelette HTML de votre formulaire (ici une liste déroulante) :  
`<form>`   
`<label for="truc">Sélectionnez un truc</label><br>`   
`<select name="truc" id="truc">`   
`</select>`   
`</form>`   

* A l'intérieur de la balise `<select>`, on va faire appel à PHP pour générer les balises `<option>` grâce une boucle `foreach` exécutée dans votre table $mes_donnees (à adapter bien sûr en fonction des noms que vous avez choisi lors de la création de votre table MySQL)  :   
`<?php foreach ($mes_donnees as $ligne_donnees) {  
print '<option value=' . $ligne_donnees['_id_mesdonnees'] . '>' . $ligne_donnees['_nom_mesdonnees'] . '</option>'; }?>`  

* Ce qui signifie qu'à chaque itération de la boucle (une pour chaque ligne de votre table), PHP ajoutera une balise `<option></option>` avec pour value l'id de la ligne et pour contenu le champ correspondant.


* Normalement, c'est bon : un coup de F5 dans votre navigateur, et vous devriez voir une superbe liste déroulante apparaître.       



***   

***


_Tuto by Célia_ :-)
  












