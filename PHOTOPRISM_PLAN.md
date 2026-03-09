# PhotoPrism Projektplan

## Ziel
Lokale Foto/Video-Bibliothek mit Docker, importiert von mehreren Quellen.

---

## Projektstruktur

```
/dev/photoprism/
├── docker-compose.yml      # PhotoPrism + MariaDB + Redis
├── .env                    # Konfiguration
├── .env.example            # Template (ohne Passwörter)
├── README.md               # Setup & Betrieb
├── imports/
│   ├── sd-card-auto/       # Automatischer SD-Import
│   │   ├── udev-rules.sh
│   │   └── import-script.sh
│   └── manual/             # Manuelle Imports
│       └── import.sh
├── storage/                # PhotoPrism Storage (generated)
├── originals/             # Originalfotos (generated)
└── imports/                # Import-Warteschlange (generated)
```

---

## Komponenten

| Service | Image | Port | Speicher |
|---------|-------|------|----------|
| PhotoPrism | photoprism/photoprism | 2342 | originals/, storage/ |
| MariaDB | mariadb:10 | 3306 | db/ |
| Redis | redis:7 | 6379 | redis/ |

---

## Phasen

### Phase 1: Grundsetup ✓
- [ ] Verzeichnis `/dev/photoprism` ist erstellt und mit dem github repo initialisiert
- [ ] docker-compose.yml erstellen
- [ ] .env konfigurieren
- [ ] Verzeichnisstruktur anlegen
- [ ] PhotoPrism starten
- [ ] Backup .env.example erstellen
- [ ] Git initialisieren und mit repo git@github.com:sasilanz/photoprism.git verbinden

### Phase 2: Import vorbereiten
- [ ] SD-Karten-Import Script erstellen
- [ ] /run/media/asiarch/blingsave nach fotos und medien durchsuchen und importieren
- [ ] import von icloud mediathek
- [ ] udev-Regeln für autom. Mount-Trigger vorbereiten
- [ ] Import-Script dokumentieren

### Phase 3: Optimierung (optional)
- [ ] Transcoding aktivieren (ffmpeg)
- [ ] Storage-Optimierung konfigurieren
- [ ] Thumbnail-Cache vergrößern

### Phase 4: Zukunft (NAS)
- [ ] Reverse Proxy (NPM) aufsetzen
- [ ] Backup-Strategie
- [ ] Mehrere Quellen importieren

---

## Details

### docker-compose.yml
- PhotoPrism mit MariaDB + Redis
- Volumes: originals/, storage/, import/, db/, redis/
- UIDs: User-ID Mapping für Dateizugriff

### .env
- PHOTOPRISM_ADMIN_USER / PASSWORD
- PHOTOPRISM_DATABASE_DRIVER / USER / PASSWORD
- Speicherpfade
- Port-Konfiguration

### SD-Import (automatisch)
1. udev-Regel erkennt SD-Karte beim Einstecken
2. Script kopiert DCIM/ + RECORDER/ nach `/dev/photos/import/`
3. PhotoPrism erkennt neue Files im Import-Ordner
4. User importiert via Web-UI

---

## Geschätzte Ressourcen

- **Speicher:** ~1TB + Wachstum
- **RAM:** 2-4GB PhotoPrism
- **CPU:** Für Indexierung (1-2 Kerne)

---

## Offene Fragen

- [ ] Soll der Import-Ordner überwacht werden (automatischer Import)?
- [ ] Welche Ordner sollen initial importiert werden?
- [ ] Fotoformat-Konvertierung gewünscht (HEIC → JPEG)?
