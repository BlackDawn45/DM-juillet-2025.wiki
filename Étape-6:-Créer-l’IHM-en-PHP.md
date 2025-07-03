Objectif:

- Afficher les IP disponibles et attribuées

-  Voir l’adresse MAC et la durée d’attribution

-  Exporter en YAML

1.1
cd /var/www/html
sudo mkdir gestion-ip 
sudo chown -R www-data:www-data gestion-ip  #donne les droits à Apache (utilisateur www-data)
sudo chmod -R 755 gestion-ip # gestion-ip

1.2 Fichier de test php
sudo nano /var/www/html/gestion-ip/index.php
