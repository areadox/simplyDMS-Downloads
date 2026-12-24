# simplyDMS – Downloads

🇩🇪 Deutsch · [🇬🇧 English](README.en.md)

> ⚠️ **Testversion – nicht für den Produktivbetrieb.** simplyDMS ist noch in Entwicklung (Version 0.x).
> Datenbankstruktur und Funktionen können sich bis zur ersten stabilen Version noch ändern; eine Kasse
> (KassenSichV/TSE) ist noch nicht enthalten.

simplyDMS ist ein Dealer-Management-System für kleine Werkstätten und Autohäuser: Kunden und Fahrzeuge, Termine,
Werkstattaufträge, Belege und E-Rechnung (XRechnung), Artikel und Arbeitswerte, Fahrzeughandel, Sicherung auf
NAS/SFTP/Cloud. Bedienung im Browser; alle Daten bleiben im Betrieb. Fahrzeugakte und Reifenmanager werden unter
*Admin → Programme* gekoppelt – die Benutzer verwaltet dann simplyDMS für alle Programme.

Die Dateien stehen unter [Releases](https://github.com/areadox/simplyDMS-Downloads/releases/latest).

## Was hier liegt

| Datei | Zweck |
|---|---|
| `simplydms-server-linux-x86_64` | das Programm für Linux (x86_64, ab glibc 2.31 – z. B. Debian 11, Ubuntu 20.04 und neuer) |
| `simplydms-server-linux-x86_64.sig` | digitale Signatur (Ed25519) – simplyDMS installiert ein Update nur, wenn sie stimmt |

## Installation

Empfohlen ist die Installation mit `install.sh` (Docker oder Podman, mit Datenbank, Firewall und Zertifikat); sie
aktualisiert sich mit `sudo ./install.sh update`. Diese Downloads sind für Installationen, die das Programm direkt
als Dienst mit einer eigenen PostgreSQL-Datenbank (ab 16, mit `pg_dump` für die Sicherung) betreiben:

```
sudo install -m 755 simplydms-server-linux-x86_64 /opt/simplydms/simplydms-server
SDMS_DB="host=localhost user=simplydms password=… dbname=simplydms" \
SDMS_DATEN=/var/lib/simplydms SDMS_PORT=8443 /opt/simplydms/simplydms-server
```

| Einstellung | Bedeutung | Standard |
|---|---|---|
| `SDMS_DB` | Verbindung zur PostgreSQL-Datenbank | `host=localhost user=simplydms dbname=simplydms` |
| `SDMS_DATEN` | Datenordner (Zertifikat, Sicherungen, Schlüssel) | `./daten` |
| `SDMS_PORT` | HTTPS-Port | `8443` |

Beim ersten Start legt simplyDMS die Tabellen an und erzeugt ein eigenes HTTPS-Zertifikat; im Browser richten Sie dann
den ersten Admin ein (mit Zwei-Faktor-Anmeldung).

## Update

So installierte Programme holen neue Versionen unter *Admin → Update* von hier – nur mit gültiger Signatur. Danach
startet simplyDMS neu (als systemd-Dienst mit `Restart=always`).
