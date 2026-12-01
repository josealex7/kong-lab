# 03 · Services y Routes básicos

Configuración declarativa con decK (`kong.yaml`).

```bash
deck gateway sync kong.yaml
curl -i http://localhost:8000/httpbin/get
```

## Practicar también
- Crear el mismo Service y Route con la Admin API (`curl -X POST localhost:8001/services ...`).
- Rutas por `hosts`, `methods` y `headers`; `strip_path` y `preserve_host`.
- Upstream con dos targets y balanceo.

## Evidencia
- [x] Salida de `deck gateway diff` y `sync`: 1 service y 3 routes creados (`../evidencias/03-deck-sync.txt`)
- [x] `curl` con respuesta 200 a través del proxy en `/httpbin/get` (`../evidencias/03-proxy-200.txt`)
- [x] Ruta por método (GET 200, POST 404) y por host (`api.lab.local` 200, sin host 404) (`../evidencias/03-rutas-metodo-host.txt`)

## Lo que se observó

- Con `strip_path: true`, `/httpbin/get` llega al backend como `/get`. Kong agrega `X-Forwarded-Prefix: /httpbin`.
- Con `preserve_host: false` (por defecto), el backend recibe `Host: httpbin`, el host del Service. El host original viaja en `X-Forwarded-Host`.
- Si ninguna Route coincide por path, método o host, Kong responde `404 no Route matched with those values` sin llegar al backend.
- Latencias en los headers: `X-Kong-Proxy-Latency` (tiempo en Kong) y `X-Kong-Upstream-Latency` (tiempo del backend).
