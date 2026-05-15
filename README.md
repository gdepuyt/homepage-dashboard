# Homepage

This is a self-hosted homepage dashboard based on [gethomepage/homepage](https://github.com/gethomepage/homepage).

## Getting Started

### Prerequisites

- Docker and Docker Compose

### Running the Dashboard

```bash
docker compose up -d
```

Access the dashboard at `http://localhost:3000`.

## Configuration

All configuration files are located in the `config/` directory:

- `settings.yaml`: Global settings.
- `services.yaml`: List of services and applications.
- `bookmarks.yaml`: Organized web links.
- `widgets.yaml`: Dashboard widgets (weather, datetime, etc.).
- `docker.yaml`: Docker engine connections.

## Development & Commits

This repository enforces **Conventional Commits**. Please follow the [Conventional Commits specification](https://www.conventionalcommits.org/).

Example:
```bash
git commit -m "feat: add plex service to services.yaml"
```
