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
- [x] `429 Too Many Requests` al superar el límite de 5/min (`../evidencias/04-rate-limit-429.txt`)
- [x] `403` desde una IP bloqueada: `IP address not allowed: 172.18.0.1` (`../evidencias/04-ip-restriction-403.txt`)
- [x] Header `X-Lab: kong` agregado por request-transformer, visible en httpbin (`../evidencias/04-request-transformer-header.txt`)
- [x] Extra: preflight CORS y salida de `deck gateway sync` (`../evidencias/04-cors-preflight.txt`, `../evidencias/04-deck-sync.txt`)

## Lo que se observó

- **El sync es declarativo:** al aplicar este `kong.yaml`, decK borró las rutas de la actividad 3 que no estaban en el archivo (`Deleted: 2`).
- **rate-limiting:** devuelve `X-RateLimit-Limit-Minute`, `X-RateLimit-Remaining-Minute` y los headers estándar `RateLimit-*`. Al pasar el límite responde `429 API rate limit exceeded` con `Retry-After`. Sin consumer autenticado, cuenta por IP.
- **ip-restriction:** responde `403 IP address not allowed: <ip>`. La IP que ve Kong es la del gateway de la red Docker (`172.18.0.1`), no la de Windows.
- **Prioridad de plugins:** cors (2000) corre antes que ip-restriction (990). Por eso el 403 trae `Access-Control-Allow-Origin` y el preflight `OPTIONS` a `/restringida` responde **200**: cors contesta el preflight antes de que ip-restriction se ejecute.
- **Alcance:** rate-limiting, cors y request-transformer están en el Service, así que aplican a sus dos rutas. ip-restriction está solo en la ruta `/restringida`.
