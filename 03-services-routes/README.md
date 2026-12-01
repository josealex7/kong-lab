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
- [ ] Salida de `deck gateway sync`
- [ ] `curl` con respuesta 200 a través del proxy
- [ ] Prueba de una ruta por método o host
