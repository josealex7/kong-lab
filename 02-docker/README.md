# 02 · Kong Gateway en local con Docker

`docker compose up -d` levanta Postgres, corre las migraciones, arranca Kong y un backend de prueba (`httpbin`).

## Evidencia
- [ ] Salida de `docker compose ps` con todo `healthy`
- [ ] Salida de `curl -i http://localhost:8001` (versión de Kong)
- [ ] Captura de Kong Manager en http://localhost:8002
