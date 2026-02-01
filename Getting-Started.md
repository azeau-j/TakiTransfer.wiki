# Getting Started
This guide will help you set up TakiTransfer using Docker Compose, including data persistence, configuration, and plugin support.

## 1. Requirements
Before starting, make sure you have:
- Docker installed
- Docker Compose installed

## 2. Optional Host Directories
TakiTransfer can use host directories or Docker volumes to persist data, configuration, and plugins:

| Type           | Default behavior                                          | Optional path / volume                     |
|----------------|-----------------------------------------------------------|--------------------------------------------|
| Configuration  | Built-in defaults                                         | `./conf.toml:/etc/takitransfer/conf.toml`  |
| Plugins        | No plugins loaded                                         | `./plugins:/var/lib/takitransfer/plugins`  |
| Data           | In-container storage (only used for `fs` storage system)  | `./data:/var/lib/takitransfer/datas`       |
> If no directories or volumes are provided, TakiTransfer will use its built-in defaults.

## 3. Docker Compose File
Here’s an example docker-compose.yml:
```yaml
version: "3.9"

services:
  taki-transfer-back:
    image: ghcr.io/azeau-j/takitransfer:latest
    networks:
      - taki-transfer_network
    environment:
      - DATABASE_HOST=taki-transfer-db
      - DATABASE_NAME=takitransfer-local-db
      - DATABASE_PASSWORD=Password1234
      - DATABASE_PORT=5432
      - DATABASE_USER=postgres
    volumes:
      - taki-transfer-files:/var/takitransfer/datas/ # Optional, only needed if using FS storage system
    ports:
      - "8080:8080"
    restart: unless-stopped
  taki-transfer-front:
    image: ghcr.io/azeau-j/takitransfer-front:latest
    networks:
      - taki-transfer_network
    environment:
      - PUBLIC_API_BASE_URL=http://localhost:8080
    ports:
      - "3000:3000"
    restart: unless-stopped
  taki-transfer-db:
    image: postgres:15.2-alpine
    networks:
      - taki-transfer_network
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=Password1234
      - POSTGRES_DB=takitransfer-local-db
    volumes:
      - taki-transfer-db-data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  taki-transfer-db-data:
  taki-transfer-files:

networks:
  taki-transfer_network:
```
- Ports: Access the web UI on http://localhost:3000
- Volumes: Optional, only needed if you want persistent storage, custom configuration, or plugins
- Restart Policy: Restarts automatically on failure or system reboot

> All services are connected via a dedicated Docker network taki-transfer_network to allow backend, frontend, and database to communicate.

## 4. Start TakiTransfer
```shell
docker-compose up -d
```
- -d → `Runs in detached mode`
- No build is required — the image is already hosted on GitHub Container Registry

## 5. Access the Web UI

Open your browser:
```
http://localhost:3000
```

You should see the TakiTransfer interface ready to upload and share files.

## 6. Optional: Configure Storage or Add Plugins

Custom configuration:
- Create conf.toml, see the [Configuration Guide](https://github.com/azeau-j/TakiTransfer/wiki/Configuration) for more info
- Custom plugins: Place plugin JARs in ./plugins, see the [Extending Guide](https://github.com/azeau-j/TakiTransfer/wiki/Extending) for more info
- Persistent FS storage: Mount ./data if using the fs storage system

Restart the container after adding configuration or plugins:
```shell
docker-compose restart
```

## 7. Stopping TakiTransfer
```shell
docker-compose down
```

> All defaults are preserved inside the container. If you use volumes for data, configuration, or plugins, those will persist after stopping the container.

## ✅ Tips
- No setup is required, TakiTransfer works with defaults
- Only mount volumes if you need persistence or custom features
- For production, consider securing the web interface and using a dedicated Docker network