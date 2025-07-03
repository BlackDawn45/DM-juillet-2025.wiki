Objectif : créer une base MySQL/MariaDB avec une table adresses_logiques pour stocker:
Champ | Type | Description
-- | -- | --
id | INT | Clé primaire
adresse_logique | VARCHAR | IP attribuée (ex : 192.168.50.103)
adresse_physique | VARCHAR | Adresse MAC associée
attribuee | BOOLEAN | TRUE/FALSE → est-elle utilisée ?
date_attribution | DATETIME | Quand l’IP a été attribuée

</div></div>


Étape 2.1 – Lancer MariaDB
sudo mysql -u root -p

Étape 2.2 – Créer la base de données
CREATE DATABASE gestion_adresses;


CREATE USER 'webuser'@'localhost' IDENTIFIED BY 'MotDePasseFort';
GRANT ALL PRIVILEGES ON gestion_adresses.* TO 'webuser'@'localhost';
FLUSH PRIVILEGES;

