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


---------------------------------------------------------------------------------------


Scanner hybride avec nmap:

 Analyse dhcpd.leases pour récupérer les IP attribuées
 Lance un scan réseau avec nmap pour vérifier si elles sont vraiment actives
 Met à jour la base seulement si l'IP est à la fois active et présente dans dhcp.leases

<html><head></head><body>
Source | Rôle
-- | --
dhcpd.leases | Fournit les baux DHCP, leur état, MAC, date…
nmap | Vérifie en live si l’IP répond
PHP + SQL | Ne garde que les adresses actives ET connues du DHCP

</body></html>

