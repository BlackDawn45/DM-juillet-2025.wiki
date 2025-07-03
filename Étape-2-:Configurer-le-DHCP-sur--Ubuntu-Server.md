Étape 1 : Donner une IP statique à ens256

sudo nano /etc/netplan/50-cloud-init.yaml

network:
  version: 2
  ethernets:
    ens160:
      dhcp4: true
    ens256:
      dhcp4: no
      addresses: [192.168.50.1/24]

sudo netplan apply

ip a

192.168.50.1/24

Étape 2 – Installer le serveur DHCP

sudo apt update
sudo apt install isc-dhcp-server

sudo nano /etc/dhcp/dhcpd.conf

subnet 192.168.50.0 netmask 255.255.255.0 {
    range 192.168.50.100 192.168.50.200;
    option routers 192.168.50.1;
    option subnet-mask 255.255.255.0;
    option domain-name-servers 8.8.8.8, 1.1.1.1;
    default-lease-time 600;
    max-lease-time 7200;
}

Étape 3 – Dire au DHCP quelle interface écouter

sudo nano /etc/default/isc-dhcp-server
INTERFACESv4="ens256"
