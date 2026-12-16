# SOC Home Lab: Wazuh SIEM

Lab latihan Blue Team/SOC Analyst menggunakan Wazuh sebagai SIEM,
dengan target Nginx web server dan SSH, disimulasikan serangan dari Kali Linux.

## Arsitektur

- **Ubuntu Server**: Wazuh Manager + Indexer + Dashboard + Nginx (all-in-one, 1 VM)
- **Kali Linux**: mesin penyerang (VM terpisah)
- Jaringan: Host-only/NAT Network (terisolasi dari internet)

![Arsitektur](screenshots/arsitektur-lab.svg)

## Yang Dipelajari

1. Instalasi Wazuh (Manager, Indexer, Dashboard)
2. Troubleshooting nyata: Wazuh Manager terhapus tidak sengaja, dipulihkan dari nol
3. Konfigurasi log collection untuk Nginx
4. Reconnaissance: ping sweep dan Nmap host discovery
5. Deteksi web enumeration (Gobuster) via rule "Web server 400 error code"
6. Deteksi brute force SSH (Hydra) via rule 5712
7. Active Response: pemblokiran IP otomatis dengan firewall-drop

## Dokumentasi Lengkap

- [Arsitektur Lab](docs/01-arsitektur-lab.md)
- [Instalasi Wazuh](docs/02-instalasi-wazuh.md)
- [Troubleshooting Wazuh Manager Terhapus](docs/03-troubleshooting-manager.md)
- [Monitoring Log Nginx](docs/04-nginx-log-monitoring.md)
- [Deteksi Gobuster](docs/05-deteksi-gobuster.md)
- [Brute Force SSH + Active Response](docs/06-bruteforce-ssh-active-response.md)

## Skills

`Linux` `Wazuh` `SIEM` `Log Analysis` `Nginx` `SSH` `Bash Scripting` `Nmap` `Hydra` `MITRE ATT&CK` `Incident Response`

## Catatan

Lab ini dijalankan sepenuhnya di jaringan virtual terisolasi (VirtualBox/VMware),
tidak menyerang sistem pihak lain.
