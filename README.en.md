# simplyDMS – Downloads

[🇩🇪 Deutsch](README.md) · 🇬🇧 English

> ⚠️ **Test version – not for production use.** simplyDMS is still in development (version 0.x).
> The database structure and features may still change before the first stable version; a cash register
> (KassenSichV/TSE, the German cash register regulations) is not included yet.

simplyDMS is a dealer management system for small workshops and car dealerships: customers and vehicles, appointments,
workshop orders, documents and e-invoicing (XRechnung), parts and labour rates, vehicle trading, backups to
NAS/SFTP/cloud. It is used in the browser; all data stays in your business. Fahrzeugakte and Reifenmanager are linked under
*Admin → Programme* (programs) – simplyDMS then manages the users for all programs.

The files are available under [Releases](https://github.com/areadox/simplyDMS-Downloads/releases/latest).

## What you find here

| File | Purpose |
|---|---|
| `simplydms-server-linux-x86_64` | the program for Linux (x86_64, glibc 2.31 or later – e.g. Debian 11, Ubuntu 20.04 and newer) |
| `simplydms-server-linux-x86_64.sig` | digital signature (Ed25519) – simplyDMS only installs an update if it is valid |

## Installation

We recommend installing with `install.sh` (Docker or Podman, including database, firewall and certificate); it
updates itself with `sudo ./install.sh update`. These downloads are for installations that run the program directly
as a service with their own PostgreSQL database (16 or later, with `pg_dump` for backups):

```
sudo install -m 755 simplydms-server-linux-x86_64 /opt/simplydms/simplydms-server
SDMS_DB="host=localhost user=simplydms password=… dbname=simplydms" \
SDMS_DATEN=/var/lib/simplydms SDMS_PORT=8443 /opt/simplydms/simplydms-server
```

| Setting | Meaning | Default |
|---|---|---|
| `SDMS_DB` | connection to the PostgreSQL database | `host=localhost user=simplydms dbname=simplydms` |
| `SDMS_DATEN` | data folder (certificate, backups, keys) | `./daten` |
| `SDMS_PORT` | HTTPS port | `8443` |

On first start, simplyDMS creates the tables and generates its own HTTPS certificate; you then set up the first admin
in the browser (with two-factor authentication).

## Update

Programs installed this way fetch new versions from here under *Admin → Update* – only with a valid signature. simplyDMS
then restarts (as a systemd service with `Restart=always`).
