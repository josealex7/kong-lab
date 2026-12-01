# 02 · Kong Gateway en local con Docker

`docker compose up -d` levanta Postgres, corre las migraciones, arranca Kong y un backend de prueba (`httpbin`).

## Evidencia
- [x] Salida de `docker compose ps` con todo `healthy` y migraciones `Exited (0)` (`../evidencias/02-compose-ps.txt`)
- [x] Salida de `curl -i http://localhost:8001`: Kong 3.9.5 community, Postgres (`../evidencias/02-admin-api-version.txt`)
- [x] Captura de Kong Manager en http://localhost:8002 (`../evidencias/02-kong-manager.png`)

## Instalación en este WSL (Ubuntu 24.04)

```bash
sudo apt-get install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER   # luego reiniciar la sesión (newgrp docker o wsl --shutdown)
```

Versiones probadas: Docker 29.1.3, Compose 2.40.3, Kong 3.9.5, decK 1.40.0.
