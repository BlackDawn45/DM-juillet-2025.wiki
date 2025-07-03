Architecture arm sous MAC M2 & vmware fusion

3 machines virtuelles : 

serveur : Ubuntu server 24.04

client linux : Ubuntu server 24.04 + gnome.

Client windows : Windows 11

Étape 1.1 Configuration de base des VM 

VM | RAM | CPU | Stockage | Réseau
-- | -- | -- | -- | --
Ubuntu Server | 2 Go | 1 | 20 Go | 1ère carte en nat deuxieme en sous rsx qui distribue au vm 
Ubuntu Desktop | 2 Go | 2 | 20 Go | Même réseau que le serveur
Windows Client | 4 Go | 2 | 52 Go | Même réseau que le serveur

Maj de toute les vm puis création de la carte rsx virtuel VMNET2 
-décocher dhcp intégré de vmware
-ajout de la carte en plus sur le server
-remplacement de la carte sur les clients (après maj)





La VM Ubuntu Server aura 2 cartes réseau :

1 pour accéder à Internet NAT

1 pour le réseau privé (vmnet2) → joue le rôle de serveur DHCP + routeur NAT


Objectif réseau final : 

[Internet]
    ↓
[Mac (avec VMware Fusion)]
    ↓
[Ubuntu Server (VM)]
    ↙           ↘
[Client Ubuntu] [Client Windows]