# AGENTS.md

## General

- Docker Compose verwenden (keine standalone Container)
- .env nicht committen (Nur .env.example)
- Images regelmäßig aktualisieren

## PhotoPrism

- **Web UI:** 2342 (oder frei wählen)
- **MariaDB:** 3307 (weil 3306 belegt)
- **Redis:** 6379 (oder frei wählen)
- Volumes: originals/, storage/, import/, db/, redis/
- Admin-Credentials nur in .env

## Import

- SD-Karten: /run/media/asiarch/
- Import-Scripts nach imports/ (manual/ oder sd-card-auto/)
- Logs nach logs/

## Git

- Conventional Commits
- Keine Secrets oder .env committen
