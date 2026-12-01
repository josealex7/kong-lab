# 05 · Autenticación avanzada y Consumers

## Practicar
- key-auth, basic-auth, jwt, hmac-auth
- acl con grupos
- Consumer groups y plugins por consumer
- (opcional) oauth2 / openid-connect

## Comandos

```bash
deck gateway sync kong.yaml
curl -i localhost:8000/httpbin/get                          # 401
curl -i localhost:8000/httpbin/get -H "apikey: key-app-a"   # 200
curl -i localhost:8000/httpbin/get -H "apikey: key-app-b"   # 403 (ACL)

# JWT HS256 firmado con openssl; el claim iss debe coincidir con la key del consumer app-c
b64url() { base64 | tr -d '=\n' | tr '/+' '_-'; }
SECRET=secreto-de-laboratorio-app-c-0123456789
H=$(printf '{"alg":"HS256","typ":"JWT"}' | b64url)
P=$(printf '{"iss":"app-c-iss"}' | b64url)
S=$(printf '%s.%s' "$H" "$P" | openssl dgst -sha256 -hmac "$SECRET" -binary | b64url)
curl -i localhost:8000/jwt/get                                   # 401
curl -i localhost:8000/jwt/get -H "Authorization: Bearer $H.$P.$S"  # 200
```

## Evidencia
- [x] `401` sin credencial (`No API key found in request`) y con clave falsa (`Unauthorized`) (`../evidencias/05-key-auth-acl.txt`)
- [x] `200` con `apikey: key-app-a`; httpbin recibe `X-Consumer-Username: app-a` y `X-Consumer-Groups: interno`
- [x] `403` con `apikey: key-app-b` (ACL): `You cannot consume this service`
- [x] Prueba con JWT firmado: sin token 401, firma inválida 401 `Invalid signature`, token válido 200 como `app-c` (`../evidencias/05-jwt.txt`)
- [x] Extra: salida de `deck gateway sync` (`../evidencias/05-deck-sync.txt`)

## Lo que se observó

- **Autenticación vs. autorización:** key-auth (prioridad 1250) identifica al consumer y responde 401 si falta la credencial o es inválida. Después, acl (950) decide si ese consumer puede pasar y responde 403 si no está en un grupo permitido.
- **Headers hacia el upstream:** Kong agrega `X-Consumer-Id`, `X-Consumer-Username`, `X-Consumer-Groups` y `X-Credential-Identifier`, así que el backend sabe quién llamó sin validar nada.
- **`hide_credentials`:** por defecto es `false`, y el backend recibió el header `apikey` y el `Authorization` del JWT. En producción conviene ponerlo en `true`.
- **JWT:** Kong busca la credencial por el claim `iss` (`key_claim_name`, por defecto `iss`) y valida la firma con el secreto del consumer. Sin `claims_to_verify: [exp]`, un token sin expiración es aceptado.
- **Plugins por ruta:** key-auth y acl están en `/httpbin` y jwt en `/jwt`. Si estuvieran en el Service, `/jwt` también exigiría apikey.
