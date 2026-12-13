# stirling-pdf

Local Docker setup for [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) — a self-hosted web app with 50+ PDF tools (merge, split, compress, convert, sign, redact, and more).

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

## Getting Started

```bash
docker compose up -d
```

First run pulls the image (~1GB). Open **http://localhost:9090** once healthy (allow ~60s on first start).

## Stopping / Starting

```bash
docker compose down   # stop
docker compose up -d  # start
```

## Updating

```bash
docker compose pull
docker compose up -d
```

## Configuration

Key environment variables in `docker-compose.yml`:

| Variable | Default | Description |
|---|---|---|
| `SYSTEM_MAXFILESIZE` | `500` | Max upload size in MB |
| `SYSTEM_DEFAULTLOCALE` | `en-US` | UI language |
| `DOCKER_ENABLE_SECURITY` | `false` | Enable login/auth |
| `TESSERACT_LANGS` | — | OCR language packs (e.g. `eng,deu,fra`) |
| `JAVA_CUSTOM_OPTS` | — | JVM flags (e.g. `-Xmx4g` to raise memory) |

## Data

All persistent data is stored in `./data/` (gitignored):

| Folder | Purpose |
|---|---|
| `data/config` | App settings |
| `data/tessdata` | OCR language packs |
| `data/logs` | Application logs |
| `data/customFiles` | Custom templates and fonts |
| `data/pipeline` | Automation pipeline definitions |

Data survives container restarts and image updates.

## Image Variants

| Tag | Size | Use when... |
|---|---|---|
| `3.6.0` | ~1GB | Standard tools (current) |
| `3.6.0-fat` | ~2GB | Need OCR or advanced conversions |
| `3.6.0-ultra-lite` | ~500MB | Minimal footprint, basic ops only |

The image is pinned to a release, never `latest`. To upgrade or switch variant, change the `image:` tag in `docker-compose.yml` (releases: https://github.com/Stirling-Tools/Stirling-PDF/releases) and run `docker compose pull && docker compose up -d`.
