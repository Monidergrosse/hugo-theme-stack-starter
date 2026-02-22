---
title: Einstieg in Debian 13 als Server-Betriebssystem für Einsteiger
date: 2026-02-09
description: Ein umfassender Schritt-für-Schritt-Leitfaden für Einsteiger, um Debian 13 als Server-Betriebssystem einzurichten und zu nutzen.
tags:

- linux
- debian
- server
- einsteiger

categories:
- tutorials
- linux

---

Debian 13, Codename "Trixie", ist die aktuelle stabile Version von Debian und eignet sich hervorragend als Server-Betriebssystem für private Bastler und kleine Unternehmen (KMUs). Dank Stabilität, Sicherheit und umfangreicher Paketverwaltung ist Debian ideal für Serveranwendungen.

<!--more-->

## Vorteile von Debian als Server

* **Stabilität & Zuverlässigkeit**
* **Sicherheit**
* **Große Paketbasis & Paketverwaltung**
* **Große Gemeinschaft & Dokumentation**
* **Langzeit-Support (LTS)**
* **Vielzahl unterstützter Architekturen**

## Installation von Debian 13

1. **Download der ISO** von [debian.org](https://www.debian.org/distrib/)
2. **Booten vom USB-Stick** (z.B. mit Rufus oder balenaEtcher)
3. **Sprachauswahl und Locale** setzen
4. **Partitionierung:** Guided oder manuell (Einsteiger: Alle Dateien in einer Partition)
5. **Paketauswahl:** Minimal + SSH-Server
6. **Installation abschließen:** Benutzer- und Root-Passwort festlegen

```bash
sudo apt update && sudo apt full-upgrade
sudo reboot
```

## Grundkonfiguration nach der Installation

* **Benutzer & sudo:**

```bash
su -
apt install sudo
usermod -aG sudo <username>
exit
```

* **Systemupdates:**

```bash
sudo apt update && sudo apt upgrade
```

* **Zeitzone setzen:**

```bash
sudo timedatectl set-timezone Europe/Berlin
```

* **Firewall einrichten (UFW):**

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

* **SSH absichern:** Root-Login deaktivieren, SSH-Schlüssel nutzen
* **Minimalprinzip:** Nur benötigte Dienste installieren

## Nützliche Serverrollen

* **SSH-Server:** `sudo apt install openssh-server`
* **Webserver:** Apache oder Nginx

```bash
sudo apt install apache2
sudo apt install nginx
```

* **Datenbankserver:** MariaDB oder PostgreSQL

```bash
sudo apt install mariadb-server
sudo mysql_secure_installation
sudo apt install postgresql postgresql-contrib
sudo systemctl enable --now postgresql
```

* **Fileserver (Samba):**

```bash
sudo apt install samba
```

## Sicherheitsmaßnahmen

* Sudo statt Root
* Starke Passwörter & SSH-Keys
* Firewall aktiv halten (UFW)
* Fail2Ban installieren: `sudo apt install fail2ban`
* Automatische Updates einrichten: `unattended-upgrades`
* Regelmäßige Backups
* Monitoring (htop, glances, Monit)
* Minimalprinzip (nur notwendige Software)

## Zehn Tipps für Einsteiger

1. Minimale Installation
2. Automatische Updates einrichten
3. SSH absichern (Keys, Root-Login deaktivieren, Fail2Ban)
4. Firewall konfigurieren
5. Starke Passwörter verwenden
6. Benutzerverwaltung (sudo nutzen)
7. Backup-Plan erstellen
8. Monitoring einrichten
9. Wichtige Konfiguration dokumentieren
10. Community-Ressourcen nutzen (Debian-Wiki, Foren, Handbücher)

## Wartung, Monitoring und Backup

* Regelmäßige Wartung und Updates
* Monitoring von Diensten und Logs
* Automatisierte Backups testen und wiederherstellen

## Weiterführende Ressourcen

* [Debian-Wiki](https://wiki.debian.org/)
* [Debian-Installationshandbuch](https://www.debian.org/releases/trixie/installmanual)
* [Debian Administrator-Handbuch](https://www.debian.org/doc/manuals/debian-reference/)
* Foren & Mailinglisten: Debian-Forum, IRC/Matrix-Kanäle
* Blogs & Tutorials: DigitalOcean, Linux-Blogs
* Bücher: "Debian GNU/Linux" (aktuelle Ausgaben)

**Quellen:** Offizielle Debian-Dokumentation und How-Tos
