1.1 – Installer Apache2 (serveur web)
sudo apt install apache2 -y

1.2 – Installer PHP + modules de base

sudo apt install php libapache2-mod-php php-mysql php-yaml -y
     #php-yaml permettra de générer des fichiers YAML plus tard

1.3 – Installer MariaDB (base de données)

sudo apt install mariadb-server mariadb-client -y

   sudo mysql_secure_installation
   Set root password : Y

   Remove anonymous users : Y

   Disallow root login remotely : Y

   Remove test DB : Y

   Reload privilege tables : Y

sudo systemctl restart apache2
sudo systemctl restart mariadb

sudo systemctl enable apache2
sudo systemctl enable mariadb


