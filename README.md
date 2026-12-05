
<h1 align="center">Homelab Infrastructure</h1>

<h3 align="center">
Conception, administration et supervision d'une infrastructure informatique auto-hébergée
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Proxmox_VE-9-E57000?style=for-the-badge&logo=proxmox&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Docker-Conteneurisation-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Machines_virtuelles-13-E57000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Conteneurs_LXC-36-2496ED?style=flat-square"/>
  <img src="https://img.shields.io/badge/Instances-49-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Statut-En_évolution-238636?style=flat-square"/>
</p>

---

## Présentation du projet

Ce projet présente mon infrastructure informatique personnelle, conçue et administrée autour de l'hyperviseur Proxmox VE.

L'objectif est de disposer d'un environnement d'expérimentation permettant de développer mes compétences en administration systèmes et réseaux, virtualisation, automatisation, cybersécurité et exploitation informatique.

Cette infrastructure me permet de reproduire certaines problématiques rencontrées dans les environnements professionnels :

- Administration d'infrastructures virtualisées.
- Déploiement et maintenance de services.
- Gestion des ressources informatiques.
- Segmentation des réseaux.
- Supervision des systèmes et des applications.
- Automatisation des tâches d'administration.
- Gestion des sauvegardes.
- Diagnostic et résolution d'incidents.

---

## Infrastructure matérielle

| Composant | Caractéristiques |
|---|---|
| Hyperviseur | Proxmox VE 9 |
| Processeur | AMD Ryzen 7 7735HS |
| Architecture | x86_64 |
| Cœurs physiques | 8 |
| Threads | 16 |
| Mémoire détectée | 22 Gio |
| Stockage local | ZFS, LVM-thin |
| Stockage réseau | NAS, NFS |
| Machines virtuelles | 13 |
| Conteneurs LXC | 36 |
| Réseaux virtuels | 3 bridges Linux |

*Inventaire réalisé en décembre 2026.*

Les instances comprennent des services opérationnels, des environnements de test et des laboratoires techniques activés selon les besoins.

---

## Architecture générale

```mermaid
flowchart TD
    LAN[Réseau local]
    LAN --> PVE[Proxmox VE]
    LAN --> NAS[NAS - Stockage réseau]

    PVE --> VM[Machines virtuelles]
    PVE --> LXC[Conteneurs LXC]
    PVE --> STORAGE[Stockage local]

    VM --> LAB[Laboratoires techniques]
    VM --> VPN[Passerelle VPN]
    VPN --> SEC[Environnement réseau isolé]

    LXC --> DOCKER[Services Docker]
    LXC --> NET[Services réseau]
    LXC --> MON[Supervision]
    LXC --> AUTO[Automatisation]
    LXC --> APP[Applications]
    LXC --> PBS[Proxmox Backup Server]

    STORAGE --> ZFS[ZFS]
    STORAGE --> LVM[LVM-thin]

    NAS --> NFS[Stockage NFS]
```

*Schéma fonctionnel simplifié. Les informations sensibles et les détails de configuration réseau ne sont pas publiés.*

---

## Technologies utilisées et expérimentées

### Virtualisation et conteneurisation

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![LXC](https://img.shields.io/badge/LXC-333333?style=for-the-badge)

- Administration de machines virtuelles KVM.
- Gestion de conteneurs LXC.
- Déploiement d'applications Docker.
- Gestion des ressources CPU, mémoire et stockage.
- Création d'environnements de test.

### Réseaux et sécurité

![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Authelia](https://img.shields.io/badge/Authelia-113155?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-475569?style=for-the-badge)

- Administration DNS avec Technitium DNS.
- Gestion des reverse proxy avec Zoraxy.
- Segmentation des réseaux virtuels.
- Mise en place d'une passerelle VPN dédiée.
- Expérimentation d'un laboratoire de cybersécurité isolé.
- Centralisation de l'authentification avec Authelia.
- Expérimentation de solutions de sécurité réseau.

### Supervision et observabilité

![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=for-the-badge)
![Checkmk](https://img.shields.io/badge/Checkmk-15D1A0?style=for-the-badge)
![Pulse](https://img.shields.io/badge/Pulse-2563EB?style=for-the-badge)
![Loki](https://img.shields.io/badge/Loki-F5A623?style=for-the-badge)

- Surveillance des ressources de l'infrastructure.
- Suivi des machines virtuelles et des conteneurs.
- Expérimentation de solutions de collecte de journaux.
- Analyse de la disponibilité des services.
- Comparaison de différentes solutions de supervision.

### Automatisation et Infrastructure as Code

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

- Automatisation de tâches d'administration.
- Développement de scripts d'exploitation.
- Expérimentation du provisionnement d'infrastructures.
- Environnements de test dédiés à Ansible et OpenTofu.
- Expérimentation de Semaphore.

### Inventaire et gestion du parc

![NetBox](https://img.shields.io/badge/NetBox-0064FF?style=for-the-badge)
![Scanopy](https://img.shields.io/badge/Scanopy-475569?style=for-the-badge)
![PatchMon](https://img.shields.io/badge/PatchMon-238636?style=for-the-badge)

- Gestion de l'inventaire des équipements.
- Découverte des équipements réseau.
- Documentation des infrastructures.
- Gestion des adresses IP.
- Suivi des mises à jour et correctifs.

### Stockage et sauvegardes

![ZFS](https://img.shields.io/badge/ZFS-2563EB?style=for-the-badge)
![NFS](https://img.shields.io/badge/NFS-475569?style=for-the-badge)
![PBS](https://img.shields.io/badge/Proxmox_Backup_Server-E57000?style=for-the-badge)

- Administration de différents types de stockage.
- Intégration d'un NAS via NFS.
- Gestion du stockage ZFS et LVM-thin.
- Déploiement de Proxmox Backup Server.
- Configuration de tâches de sauvegarde.
- Diagnostic des incidents liés au stockage.

---

## Organisation des services

| Catégorie | Solutions |
|---|---|
| Hypervision | Proxmox VE |
| Conteneurisation | Docker, Runtipi |
| DNS | Technitium DNS |
| Reverse proxy | Zoraxy |
| Authentification | Authelia |
| Supervision | Pulse, Grafana, Zabbix, Checkmk |
| Journalisation | Loki |
| Inventaire | NetBox, Scanopy, WatchYourLAN |
| Gestion des correctifs | PatchMon |
| Automatisation | Ansible, Semaphore, OpenTofu |
| Sécurité | OPNsense, CrowdSec, Kali Linux |
| Sauvegardes | Proxmox Backup Server |
| Accès distant | Apache Guacamole, RustDesk |

Certaines solutions sont utilisées quotidiennement,
d'autres sont déployées à des fins d'expérimentation.

