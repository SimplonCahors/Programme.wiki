Pour créer un Virtual Host, il faut d'abord créer un dossier (ou utiliser un dossier existant et passer à l'étape 2).

1. Pour cela, rendez-vous dans votre terminal et tapez : 

`mkdir ~/[votre_dossier]`.

2. Ensuite, dans votre terminal, tapez : `sudo nano /etc/hosts`.

3. Ajouter `127.0.0.1 [nom_du_site].dev` à la suite du texte déjà présent et enregistrer. 

4. Sur votre terminal, tapez : `sudo nano /etc/apache2/sites-available/[nom_du_site].conf`.

5. Ecrivez : 
```
<VirtualHost 127.0.0.1:80>
	ServerName [nom_du_site].dev
	DocumentRoot "/home/[votre_nom]/[votre_dossier]/"
	<Directory "/home/[votre_nom]/[votre_dossier]/">
		Options -Indexes +FollowSymLinks +MultiViews
		AllowOverride All
		Require all granted
	</Directory>
</VirtualHost>
```

puis enregistrez en faisant `Ctrl+O` puis `Entrer` et enfin `Ctrl+X`.

6. Tapez ensuite `sudo a2ensite [nom_du_site].conf` et enfin `sudo service apache2 restart`.

Voilà vous avez votre Virtual Host :1st_place_medal: :smile_cat: 
#
_By :beer: :confetti_ball: Emile & Benjamin :confetti_ball: :beer:_