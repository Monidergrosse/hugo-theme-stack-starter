---

title: Der DNF-Paketmanager – Ein umfassender Einsteigerleitfaden
date: 2026-02-10
description: Ein ausführlicher Blogartikel für Einsteiger, der den DNF-Paketmanager erklärt, seine Funktionen vorstellt und Schritt für Schritt zeigt, wie man ihn benutzt.
tags:

- dnf
- linux
- paketmanager
- tutorial
categories:
- tutorials
- linux

---

**DNF (Dandified Yum)** ist der moderne Paketmanager für viele Linux-Distributionen wie Fedora oder CentOS. Mit DNF kannst du Software installieren, aktualisieren und entfernen, ohne dich um Abhängigkeiten kümmern zu müssen. Dieses Tutorial richtet sich an Einsteiger und erklärt Schritt für Schritt, wie man DNF effektiv nutzt.

<!--more-->

## Was ist DNF?

DNF ist ein Paketmanagement-Tool, das Pakete aus Repositories herunterlädt, installiert und verwaltet. Es löst automatisch Abhängigkeiten, sorgt für aktualisierte Software und hält dein System stabil.

## Grundfunktionen von DNF

Die Hauptfunktionen von DNF sind:

1. **Pakete installieren** – Software einfach hinzufügen.
2. **Pakete entfernen** – Nicht benötigte Software löschen.
3. **Pakete aktualisieren** – Programme auf den neuesten Stand bringen.
4. **Informationen zu Paketen abrufen** – Details über Version, Größe und Beschreibung.
5. **Repos verwalten** – Softwarequellen prüfen und hinzufügen.

## Paketlisten aktualisieren

Bevor du DNF benutzt, solltest du die Paketinformationen aktualisieren:

```bash
sudo dnf check-update
```

* Zeigt dir verfügbare Updates an.
* Sorgt dafür, dass DNF die neuesten Paketinformationen kennt.

## Software installieren

Pakete werden mit `dnf install` installiert:

```bash
sudo dnf install paketname
```

**Beispiel:** Installation des Editors `nano`:

```bash
sudo dnf install nano
```

DNF kümmert sich automatisch um alle Abhängigkeiten.

### Nützliche Optionen

* `-y`: Bestätigt automatisch alle Schritte:

```bash
sudo dnf install -y nano
```

* `--assumeno`: Führt den Befehl aus, zeigt aber nur, was passieren würde:

```bash
sudo dnf install --assumeno nano
```

## Software entfernen

Um ein Paket zu entfernen, nutze:

```bash
sudo dnf remove paketname
```

* Löscht das Programm, Abhängigkeiten, die nicht mehr benötigt werden, werden optional entfernt.

## System aktualisieren

Um alle installierten Pakete zu aktualisieren:

```bash
sudo dnf upgrade
```

* Führt ein vollständiges Update des Systems durch.
* Für Sicherheitsupdates und neue Versionen.

## Pakete suchen und Informationen abrufen

* **Pakete suchen:**

```bash
dnf search suchbegriff
```

* **Details zu einem Paket anzeigen:**

```bash
dnf info paketname
```

* **Installierte Pakete auflisten:**

```bash
dnf list installed
```

## Repositories verwalten

* DNF nutzt Repositories, die in `/etc/yum.repos.d/` liegen.
* Neue Quellen nur von vertrauenswürdigen Anbietern hinzufügen.
* Nach Änderungen Paketlisten aktualisieren: `sudo dnf makecache`

## Zusätzliche Tipps für Einsteiger

* Immer zuerst `sudo dnf check-update` ausführen.
* Nur benötigte Pakete installieren.
* Nicht benötigte Pakete mit `dnf remove` löschen.
* DNF bietet eine Historie, um Änderungen zurückzunehmen:

```bash
dnf history
```

## Nützliche DNF-Befehle im Überblick

| Befehl                   | Was es macht                          |
| ------------------------ | ------------------------------------- |
| `dnf check-update`       | Prüft, ob Updates verfügbar sind      |
| `dnf install paketname`  | Paket installieren                    |
| `dnf remove paketname`   | Paket entfernen                       |
| `dnf upgrade`            | System und Pakete aktualisieren       |
| `dnf search suchbegriff` | Paket suchen                          |
| `dnf info paketname`     | Paketinformationen anzeigen           |
| `dnf list installed`     | Zeigt installierte Pakete             |
| `dnf history`            | Zeigt Paketänderungen in der Historie |
| `dnf makecache`          | Cache der Repositories aktualisieren  |

## Fazit

DNF ist ein leistungsstarkes Werkzeug für die Verwaltung von Softwarepaketen. Es ist besonders für Einsteiger geeignet, da es automatisch Abhängigkeiten löst und die Software aktuell hält. Mit diesen grundlegenden Befehlen kannst du Software installieren, entfernen und dein System sicher und stabil halten.

**Quellen:**

* [DNF Documentation](https://dnf.readthedocs.io/)
* [Fedora Project: DNF](https://docs.fedoraproject.org/en-US/quick-docs/dnf/)
