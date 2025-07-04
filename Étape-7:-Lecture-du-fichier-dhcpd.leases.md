1. Lire et analyser le fichier DHCP depuis PHP

2. Extraire IP, MAC, date d'attribution

3. Calculer la durée

4. Enregistrer dans MySQL

5. Afficher dans le tableau

Étape 1.1 – Donner les droits d’accès au fichier DHCP
sudo cp /var/lib/dhcp/dhcpd.leases /var/www/html/gestion-ip/dhcpd.leases
sudo chown www-data:www-data /var/www/html/gestion-ip/dhcpd.leases
sudo chmod 644 /var/www/html/gestion-ip/dhcpd.leases

Étape 1.2 – Créer le script PHP pour lire ce fichier
sudo nano /var/www/html/gestion-ip/scanner.php

puis on va vérifier en allant sur http://192.168.50.1/gestion-ip/scanner.php
