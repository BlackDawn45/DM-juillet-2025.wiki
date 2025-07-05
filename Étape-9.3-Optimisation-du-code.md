Dans scanner.php, on va :

lire le fichier /var/lib/dhcp/dhcpd.leases

ne garder que la dernière déclaration de chaque adresse IP

n’insérer dans la base que les IP actuellement utilisées

Résumé de la situation actuelle :
Tu cliques sur "Mettre à jour depuis DHCP"

scanner.php s’exécute en arrière-plan (via include)

Il met à jour la base :

marque toutes les IP comme attribuee = false

met à jour ou insère celles qui sont encore active

index.php recharge ensuite la table →  à jour 