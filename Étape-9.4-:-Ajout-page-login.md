mysql -u steven -p -D gestion_adresses

1.1

CREATE TABLE utilisateurs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL
);

INSERT INTO utilisateurs (username, password_hash)
VALUES ('Steven', SHA2('Bazouz', 256));

1.2 Créer login.php
1.3 Protéger index.php avec une session
1.4 Ajouter logout.php
