Étape 1 : Activer le transfert IP sur le serveur

sudo nano /etc/sysctl.conf
net.ipv4.ip_forward=1
sudo sysctl -p

Étape 2 : Ajouter une règle NAT avec iptables

sudo iptables -t nat -A POSTROUTING -o ens160 -s 192.168.50.0/24 -j MASQUERADE

ping 8.8.8.8

Étape 4 : rendre le NAT persistant

sudo apt install iptables-persistent
sudo netfilter-persistent save
