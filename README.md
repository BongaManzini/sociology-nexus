# Sociology Nexus

**Discipline:** Software Engineering

Sociology Nexus is an interactive sociology learning platform built with Go, Chi, and Templ. It is designed for UNISA distance-learning students and anyone studying African social systems on mobile devices and low-bandwidth connections where heavy JavaScript portals use too much data.

## Features

- Server-rendered HTML with HTMX for tab switching and partial page updates without large client-side JavaScript bundles
- Study material covering African sociological thinkers, including Bernard Magubane, Archie Mafeje, and Frantz Fanon
- Module study notes and discussion questions for distance-learning revision
- Lightweight static assets and embedded SQLite storage aimed at low-data mobile browsing

## Stack

- **Backend:** Go, Chi router
- **Templates & Interactivity:** Templ, HTMX
- **Database:** SQLite
- **Live Reload:** Air (`.air.toml`)

## Running locally

Requires Go (and optionally Air for live reloading via `.air.toml`).

```bash
git clone https://github.com/BongaManzini/sociology-nexus.git
cd sociology-nexus
go mod download
```

Start the dev server with Air:

```bash
air
```

Or build and run the entrypoint under `cmd/` directly with `go run`.
