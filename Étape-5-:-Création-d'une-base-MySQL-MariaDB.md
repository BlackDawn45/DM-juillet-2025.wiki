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

Étape 2.3 – Créer un utilisateur
CREATE USER 'steven'@'localhost' IDENTIFIED BY 'Bazouzgang';
GRANT ALL PRIVILEGES ON gestion_adresses.* TO 'steven'@'localhost';
FLUSH PRIVILEGES;

Étape 2.4 – Utiliser la base
USE gestion_adresses;

Étape 2.5 – Créer la table
CREATE TABLE adresses_logiques (
  id INT AUTO_INCREMENT PRIMARY KEY,
  adresse_logique VARCHAR(20) NOT NULL,
  adresse_physique VARCHAR(20) NOT NULL,
  attribuee BOOLEAN NOT NULL,
  date_attribution DATETIME
);

exit;



DROP USER IF EXISTS 'steven'@'localhost';

CREATE USER 'steven'@'localhost' IDENTIFIED BY 'Bazouzgang';

GRANT ALL PRIVILEGES ON gestion_adresses.* TO 'steven'@'localhost';

FLUSH PRIVILEGES;

