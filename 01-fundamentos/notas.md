# Notas: fundamentos

Notas de estudio para KGCA, referidas a Kong Gateway 3.9 y a este laboratorio.

## API Gateway

Un API Gateway es el punto único de entrada entre los clientes y las APIs de backend. En lugar de que cada servicio implemente lo mismo, el gateway centraliza:

| Responsabilidad | Ejemplos en Kong |
|---|---|
| Enrutamiento | Routes por path, host, método, header; balanceo con Upstreams |
| Seguridad | key-auth, jwt, basic-auth, acl, ip-restriction, TLS |
| Control de tráfico | rate-limiting, request-size-limiting, proxy-cache |
| Transformación | request-transformer, response-transformer, cors |
| Observabilidad | prometheus, http-log, file-log, correlation-id |

Beneficios: desacopla a los clientes de la topología interna, aplica políticas de forma uniforme y deja a los backends enfocados en lógica de negocio.

Kong Gateway está construido sobre **NGINX + OpenResty (LuaJIT)**; los plugins se escriben en Lua (también hay PDKs para Go, Python y JavaScript).

## Arquitectura de Kong

### Planos

- **Control plane (CP):** donde se administra la configuración (Admin API, Kong Manager, decK).
- **Data plane (DP):** el que recibe y hace proxy del tráfico de los clientes.

### Modos de despliegue

| Modo | Base de datos | Cómo se configura | Notas |
|---|---|---|---|
| Tradicional (con BD) | PostgreSQL | Admin API / Kong Manager / decK | Cada nodo es CP y DP a la vez. Es el modo de este laboratorio. Cassandra se eliminó en 3.0. |
| DB-less | Ninguna (`KONG_DATABASE=off`) | Archivo declarativo `kong.yml` cargado en memoria | La Admin API no permite crear entidades una por una; se carga la configuración completa (`/config`). |
| Híbrido | Solo el CP | En el CP | Los DP no tienen BD y reciben la configuración del CP por mTLS (puertos 8005 cluster / 8006 telemetría). Si el CP cae, los DP siguen con la última configuración. |
| Konnect | Gestionada por Kong (SaaS) | UI/API de Konnect | El CP está en la nube y los DP corren en tu infraestructura. |

### Puertos por defecto

| Puerto | Uso |
|---|---|
| 8000 / 8443 | Proxy HTTP / HTTPS (tráfico de clientes) |
| 8001 / 8444 | Admin API HTTP / HTTPS |
| 8002 / 8445 | Kong Manager HTTP / HTTPS |
| 8005 / 8006 | Híbrido: cluster y telemetría (CP) |
| 8100 | Status API (salud y métricas), si se habilita `status_listen` |

### Diagrama

```mermaid
flowchart LR
    C[Cliente] -->|:8000 / :8443| P

    subgraph K[Kong Gateway]
        P[Proxy] --> R{Router<br/>¿qué Route coincide?}
        R -->|sin coincidencia| E[404 no Route matched]
        R --> PL[Plugins<br/>auth, rate limit, transformación]
        PL --> LB[Balanceador<br/>Upstream / Targets]
    end

    LB --> S1[Backend 1]
    LB --> S2[Backend 2]

    A[Admin API :8001<br/>Kong Manager :8002<br/>decK] -->|configura| DB[(PostgreSQL)]
    DB -.->|configuración| K
```

## Entidades

| Entidad | Qué es | Detalle para el examen |
|---|---|---|
| **Service** | El API de backend (upstream) | `protocol`, `host`, `port`, `path` o un solo `url`. Un Service tiene varias Routes. |
| **Route** | Regla que decide qué peticiones van a un Service | Coincide por `paths`, `hosts`, `methods`, `headers`, `snis`. `strip_path` (por defecto `true`) quita el path de la ruta antes de enviar al backend. `preserve_host` (por defecto `false`) reenvía el header `Host` original. |
| **Upstream** | Nombre virtual para balancear carga entre varios backends | Algoritmos: round-robin (por defecto), consistent-hashing, least-connections, latency. Health checks activos y pasivos. Un Service apunta al Upstream usando su nombre como `host`. |
| **Target** | Instancia real detrás de un Upstream (`ip:puerto` o `host:puerto`) | Tiene `weight` (por defecto 100); peso 0 lo saca del balanceo. |
| **Consumer** | Quien consume la API (persona, app, cliente) | Se identifica con `username` o `custom_id`. Las credenciales (key-auth, jwt, …) y los grupos ACL cuelgan del Consumer. |
| **Consumer Group** | Conjunto de Consumers | Permite aplicar plugins (p. ej. límites) por grupo. |
| **Plugin** | Funcionalidad que se ejecuta durante la petición | Se aplica en un alcance: global, Service, Route, Consumer (o combinaciones). |
| **Certificate / SNI** | Certificado TLS y los nombres de servidor que atiende | Para servir HTTPS en el proxy. |
| **CA Certificate** | CA de confianza | Para verificar certificados de cliente o del upstream (mTLS). |
| **Workspace** | Separación lógica de entidades | Funcionalidad Enterprise. |
| **Vault** | Referencias a secretos externos | Ej. `{vault://env/mi-secreto}`. |

### Cómo enruta una petición

1. El cliente llega al proxy (8000).
2. El router busca la Route que coincide (host, path, método, headers). Si ninguna coincide: `404 {"message":"no Route matched with those values"}`.
3. Se ejecutan los plugins que aplican a esa Route / Service / Consumer.
4. Kong resuelve el destino (host del Service o Targets del Upstream) y hace proxy.
5. La respuesta del backend pasa de nuevo por los plugins (headers, body) y por los de log.

## Plugins y fases

### Fases de ejecución (en orden)

| Fase | Cuándo corre | Ejemplos |
|---|---|---|
| `init_worker` | Al arrancar cada worker de NGINX | Tareas en segundo plano |
| `certificate` | Durante el handshake TLS | Selección de certificado |
| `rewrite` | Antes de identificar la Route; **solo plugins globales** | correlation-id |
| `access` | Después de identificar Route/Service/Consumer, antes del proxy | key-auth, jwt, acl, rate-limiting, request-transformer |
| `response` | Cuando la respuesta completa está en buffer (opcional) | — |
| `header_filter` | Al recibir los headers del backend | response-transformer, cors |
| `body_filter` | Por cada fragmento del body de respuesta | response-transformer |
| `log` | Al terminar la respuesta al cliente | http-log, file-log, prometheus |

### Orden entre plugins

Dentro de una fase, los plugins corren por `PRIORITY`: **mayor prioridad primero**. Por eso la autenticación corre antes que la autorización y que el rate limiting:

| Plugin | Prioridad aprox. |
|---|---|
| cors | 2000 |
| jwt | 1450 |
| key-auth | 1250 |
| ip-restriction | 990 |
| acl | 950 |
| rate-limiting | 910 |
| request-transformer | 801 |
| prometheus | 13 |
| http-log | 12 |
| file-log | 9 |

(La reordenación dinámica de plugins (`ordering`) es funcionalidad Enterprise.)

### Precedencia cuando el mismo plugin está en varios alcances

Gana el más específico; se ejecuta **una sola instancia** del plugin:

1. Consumer + Route + Service
2. Consumer + Route
3. Consumer + Service
4. Route + Service
5. Consumer
6. Route
7. Service
8. Global

Ejemplo: rate-limiting global de 100/min y otro en la Route `/httpbin` de 5/min → en `/httpbin` aplica 5/min.

## Formas de administrar Kong

| Herramienta | Estilo | Uso típico |
|---|---|---|
| Admin API (`:8001`) | Imperativo (REST) | `curl -X POST localhost:8001/services ...` |
| Kong Manager (`:8002`) | UI | Exploración y cambios manuales |
| decK | Declarativo (YAML) | `deck gateway diff/sync/dump`, configuración en Git (GitOps) |
| Konnect | SaaS | Gestión centralizada de varios data planes |

`deck gateway sync` deja Kong **igual** al archivo: lo que no está en el YAML se borra.
