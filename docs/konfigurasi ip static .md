ubnt@ubuntu:~$ sudo nano /etc/netplan/50-cloud-init.yaml
#jika ver ubuntu26 file yaml menggunakan "00-installer-config.yaml"

GNU Nano 7.2
#setting ip static dengan netplan (50-cloud-init.yaml)
network:
  version: 2
  ethernets:
    ens33:
     dhcp4: false
     addresses:
       - 192.168.225.20/24
     routes:
       - to: default
         via: 192.168.225.2
     nameservers:
       addresses:
         - 192.168.225.2
         - 8.8.8.8

