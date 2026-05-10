# CLAUDE.md

## Project
Local self-hosted Stirling-PDF via Docker. No source code — config only.

## Setup
- Image: `docker.stirlingpdf.com/stirlingtools/stirling-pdf:latest` (standard, not fat)
- Port: `9090` → container `8080`
- Data: `./data/` (gitignored, auto-created by Docker on first run)
- Shared via Git across Windows desktop + MacBook; each machine runs independently

## Key decisions
- `latest-fat` rejected — OCR and advanced conversions not needed
- Port 9090 chosen — 8080 in use on host
- No auth (`DOCKER_ENABLE_SECURITY: false`) — localhost only
- Max file size: 500MB

## Upgrade path
To add OCR/advanced tools later: change image tag to `latest-fat`, run `docker compose pull && docker compose up -d`.

## Commands
```bash
docker compose up -d    # start
docker compose down     # stop
docker compose pull     # update image
docker compose logs -f  # logs
```