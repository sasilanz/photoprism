# PhotoPrism Setup

## Übersicht

Lokale Foto/Video-Bibliothek mit Docker.

## Komponenten

| Service | Container | Port | Image |
|---------|-----------|------|-------|
| Web UI | photoprism | 2342 | photoprism/photoprism |
| Database | photoprism-db | 3307→3306 | mariadb:10 |
| Cache | photoprism-redis | 6379 | redis:7-alpine |

## Quick Start

```bash
cd /home/asiarch/dev/photoprism
docker compose up -d
```

## Zugriff

- **URL:** http://localhost:2342
- **User:** admin
- **Passwort:** (aus .env)

## Verzeichnisstruktur

```
photoprism/
├── docker-compose.yml
├── .env              # Konfiguration (NICHT committen!)
├── .env.example      # Template für .env
├── README.md
├── db/               # MariaDB Daten (persistent)
├── redis/            # Redis Daten (persistent)
├── storage/          # PhotoPrism Storage
├── originals/        # Originalfotos
├── import/           # Import-Warteschlange
└── cache/            # Thumbnail-Cache
```

## Konfiguration

### .env bearbeiten

```bash
cp .env.example .env
nvim .env
```

Passwörter und Einstellungen anpassen.

### Ports

- **2342:** PhotoPrism Web UI
- **3307:** MariaDB (externer Port, weil 3306 belegt)
- **6379:** Redis

## Import

### Manuell

Fotos in `./originals/` oder `./import/` kopieren und via Web UI importieren.

### Automatisch (SD-Karten)

Siehe `imports/` Verzeichnis.

## Wartung

### Logs anzeigen

```bash
docker logs photoprism
docker logs photoprism-db
docker logs photoprism-redis
```

### Neustart

```bash
docker compose restart
```

### Update

```bash
docker compose pull
docker compose up -d
```

### Backup

- `db/` Verzeichnis sichern
- `storage/` Verzeichnis sichern
- `.env` NICHT sichern (enthält Passwörter)

## Troubleshooting

### DB-Verbindungsprobleme

Falls PhotoPrism die Datenbank nicht findet:
1. Container neustarten: `docker compose restart`
2. Logs prüfen: `docker logs photoprism`

### Rechteprobleme

Falls Dateien nicht erstellt werden können:
```bash
sudo chown -R 1000:1000 /home/asiarch/dev/photoprism
```

## Git

- `.env` ist in .gitignore
- Nur .env.example committen
