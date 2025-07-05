

---------------------------------------------------------------------------------------


Scanner hybride avec nmap:

 Analyse dhcpd.leases pour récupérer les IP attribuées
 Lance un scan réseau avec nmap pour vérifier si elles sont vraiment actives
 Met à jour la base seulement si l'IP est à la fois active et présente dans dhcp.leases


dhcpd.leases | Fournit les baux DHCP, leur état, MAC, date…
nmap | Vérifie en live si l’IP répond
PHP + SQL | Ne garde que les adresses actives ET connues du DHCP

