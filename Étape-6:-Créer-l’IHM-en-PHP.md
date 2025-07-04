Objectif:

- Afficher les IP disponibles et attribuées

-  Voir l’adresse MAC et la durée d’attribution

-  Exporter en YAML

Structure du dossier /var/www/html/gestion-ip/

Fichier / Dossier | Rôle
-- | --
index.php | Page d’accueil (liste des adresses)
db.php | Connexion à la base de données
export_yaml.php | Script d’export des données en YAML
style.css | Design simple de l’interface

</body></html>

1.1
cd /var/www/html
sudo mkdir gestion-ip 
sudo chown -R www-data:www-data gestion-ip  #donne les droits à Apache (utilisateur www-data)
sudo chmod -R 755 gestion-ip # gestion-ip

1.2 Fichier de test php
sudo nano /var/www/html/gestion-ip/index.php

1.3 Créer le fichier db.php
sudo nano /var/www/html/gestion-ip/db.php

1.4 Créer le fichier index.php
sudo nano /var/www/html/gestion-ip/index.php



