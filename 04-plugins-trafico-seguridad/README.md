# 04 · Plugins de tráfico y seguridad

## Practicar
- rate-limiting (local y por consumer), request-size-limiting, proxy-cache
- cors, ip-restriction, bot-detection
- request-transformer / response-transformer
- Alcance de un plugin: global, service, route, consumer y su precedencia

## Evidencia
- [ ] `429 Too Many Requests` al superar el límite
- [ ] `403` desde una IP bloqueada
- [ ] Header agregado por request-transformer visible en la respuesta de httpbin
