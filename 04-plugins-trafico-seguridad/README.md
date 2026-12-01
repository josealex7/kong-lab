# 04 · Plugins de tráfico y seguridad

## Practicar
- rate-limiting (local y por consumer), request-size-limiting, proxy-cache
- cors, ip-restriction, bot-detection
- request-transformer / response-transformer
- Alcance de un plugin: global, service, route, consumer y su precedencia

## Comandos

```bash
deck gateway sync kong.yaml
for i in $(seq 1 6); do curl -s -o /dev/null -w "%{http_code}\n" localhost:8000/httpbin/get; done  # el 6.º da 429
curl -i localhost:8000/restringida/get          # 403 por ip-restriction
curl -s localhost:8000/httpbin/headers          # muestra X-Lab: kong
```

## Evidencia
- [ ] `429 Too Many Requests` al superar el límite
- [ ] `403` desde una IP bloqueada
- [ ] Header agregado por request-transformer visible en la respuesta de httpbin
