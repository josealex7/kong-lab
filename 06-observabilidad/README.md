# 06 · Observabilidad y troubleshooting

## Practicar
- Plugin prometheus y endpoint `/metrics` (Status API)
- file-log / http-log
- correlation-id
- Leer logs de error de Kong y del Admin API

## Caso de troubleshooting (llenar uno por error provocado)

| Error provocado | Síntoma | Cómo se diagnosticó | Arreglo |
|---|---|---|---|
| **1.** Service `httpbin-v2` apuntando a `httpbin:8080` (httpbin escucha en 80) | `502 Bad Gateway`, *An invalid response was received from the upstream server*, con `X-Kong-Upstream-Latency` | Con el `request_id` de la respuesta se buscó en el log de errores: `connect() failed (111: Connection refused)` contra `172.18.0.2:8080`, 6 veces (1 intento + `retries: 5`). `GET /services/httpbin-v2` confirmó `port: 8080`. | `url: http://httpbin:80` en `kong.yaml` y `deck gateway sync` |
| **2.** Service `pagos` apuntando a `pagos-api`, un host que no existe | `503 name resolution failed`, sin latencia de upstream | Log: `DNS resolution failed: dns server error: 3 name error` con los registros intentados. `getent hosts` dentro del contenedor: `pagos-api` no resuelve y `httpbin` sí. | Apuntar el Service a un host que resuelve (`httpbin`) y `sync` |
| **3.** Crear rate-limiting por la Admin API sin límites o con `config.minute=abc` | `400 schema violation` | El cuerpo del 400 dice el campo exacto: *at least one of these fields must be non-empty* y *config.minute: expected a number* | Enviar `config.minute=10`: `201 Created`. El siguiente `deck gateway sync` lo borró, porque no estaba en `kong.yaml`. |
| **4.** (Encontrado al verificar) Justo después del sync, `/v2` y `/pagos` seguían en 502/503 | El arreglo "no funcionaba" | La Admin API ya mostraba `httpbin:80`; unos segundos después las rutas dieron 200 | Ninguno: es la consistencia eventual de Kong (`worker_consistency = eventual`, `worker_state_update_frequency = 5s`). Hay que esperar unos segundos antes de verificar. |

## Evidencia
- [x] Métricas de prometheus en `localhost:8001/metrics` por service, route y código (`../evidencias/06-prometheus-metrics.txt`)
- [x] Log de una petición con file-log, enlazado por el `Kong-Request-ID` de correlation-id (`../evidencias/06-logs-correlation-id.txt`)
- [x] Cuatro casos de troubleshooting documentados (`../evidencias/06-sintomas.txt`, `06-diagnostico.txt`, `06-caso3-admin-api-400.txt`, `06-arreglos.txt`, `06-deck-sync-con-errores.txt`)

## Configuración (`kong.yaml`)

Tres plugins globales: **prometheus** (con métricas de códigos, latencia, ancho de banda y salud de upstreams), **correlation-id** (`Kong-Request-ID`, `uuid#counter`, `echo_downstream: true`) y **file-log** (`/tmp/kong-file-log.json` dentro del contenedor).

```bash
deck gateway sync kong.yaml
curl -s localhost:8001/metrics | grep kong_http_requests_total
docker compose -f ../02-docker/docker-compose.yml exec kong tail -n 1 /tmp/kong-file-log.json
docker compose -f ../02-docker/docker-compose.yml logs kong | grep '\[error\]'
```

## Lo que se observó

- **¿Quién generó el error?** En `kong_http_requests_total`, `source="service"` significa que respondió el backend (el 500 de httpbin) y `source="kong"` que lo generó Kong (502, 503).
- **502 vs. 503:** 502 es que Kong no pudo conectar o recibió una respuesta inválida del upstream; 503 aquí fue un fallo de DNS antes de conectar.
- **Dos IDs distintos:** `X-Kong-Request-Id` lo pone Kong siempre y es el `request_id` del log de errores. `Kong-Request-ID` lo pone el plugin correlation-id y también aparece en el file-log.
- **Las métricas** se leen en la Admin API (`:8001/metrics`). La Status API (`:8100`) no está habilitada en este laboratorio.
