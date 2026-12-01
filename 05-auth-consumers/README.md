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
- [ ] `401` sin credencial
- [ ] `200` con `apikey: key-app-a`
- [ ] `403` con `apikey: key-app-b` (ACL)
- [ ] Prueba con JWT firmado
