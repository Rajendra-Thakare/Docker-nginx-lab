# docker-nginx-lab

Minimal Docker Compose setup serving a static page with `nginx:alpine`.

## Requirements
- Docker Engine with the Compose plugin (`docker compose`)

## Run
```bash
docker compose up -d
curl http://localhost:8080
```

## Stop
```bash
docker compose down
```
