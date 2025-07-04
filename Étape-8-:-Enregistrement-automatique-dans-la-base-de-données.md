À chaque exécution du script (ou clic sur un bouton), on :

lit le fichier dhcpd.leases

insère ou met à jour chaque IP + MAC + date dans la base gestion_adresses

Dans ta table adresses_logiques, on veut éviter les doublons.
Donc on va dire :

clé unique = adresse IP

Si une IP est déjà en base → on met à jour

Sinon → on l’insère

1.1 Modifier la structure de la table (clé unique)
mysql -u steven -p -D gestion_adresses

1.2 Pour qu'on ne stocke jamais 2 fois la même IP dans la base.
ALTER TABLE adresses_logiques ADD UNIQUE(adresse_logique);

