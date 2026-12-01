# Contexto del repo

Laboratorio personal de preparación para el examen **Kong Gateway Certified Associate (KGCA)**.
Es independiente del trabajo del cliente: no traer código, datos, nombres ni configuraciones de otros proyectos.

## Objetivo

El plan tiene 8 actividades. Las 7 primeras deben dejar evidencia de estudio y práctica; la 8 es agendar y aprobar el examen.
La evidencia sirve para reportar el avance del objetivo, así que cada actividad termina con:

1. Su checklist de evidencia completo en el README de la carpeta.
2. Capturas o salidas de comandos en `evidencias/` con nombre `<NN>-<descripcion>.png|txt` (ej. `04-rate-limit-429.txt`).
3. Un commit propio: `feat(NN): <actividad>`.
4. La fila de la actividad actualizada en el `README.md` raíz (estado y fecha de cierre).

## Estructura

| Carpeta | Actividad |
|---|---|
| `01-fundamentos/` | Fundamentos de API Gateway y Kong (`notas.md`) |
| `02-docker/` | Kong 3.9 + Postgres + migraciones + httpbin con `docker compose` |
| `03-services-routes/` | Services y Routes con decK (`kong.yaml`) |
| `04-plugins-trafico-seguridad/` | rate-limiting, cors, request-transformer, ip-restriction |
| `05-auth-consumers/` | key-auth, acl, jwt, consumers |
| `06-observabilidad/` | prometheus, logs, casos de troubleshooting |
| `07-simulacros/` | Tabla de simulacros: fecha, fuente, puntaje, temas débiles |
| `08-examen/` | Agenda, presentación y certificado |

## Estado al crear el repo (2026-11-30)

- Actividad 1 completada el 2026-12-01 (journey KGAC-101 de Kong Academy terminado; falta agregar el badge de Credly cuando llegue). El resto pendiente.
- Actividad 2 completada el 2026-12-01: Docker (docker.io 29.1.3 + compose v2) instalado en WSL, decK 1.40.0 en `~/.local/bin`; el compose levanta Kong 3.9.5.
- En WSL no hay `jq`: usar `python3` para resumir JSON.
- Remoto: `git@github.com:josealex7/kong-lab.git` (SSH con `~/.ssh/id_ed25519_github`; push inicial el 2026-12-01).
- Los commits de este repo usan el correo personal vía `git config --local user.email`; el global es el del trabajo y no se toca.

## Cómo ayudar

- Guiar la práctica de cada actividad y generar la evidencia (comandos, salidas, capturas) a medida que se hace.
- Explicar los temas del examen con ejemplos que se puedan correr en este laboratorio.
- Preguntas de práctica tipo examen para los simulacros, registrando el puntaje en `07-simulacros/README.md`.
- No inventar evidencia: solo registrar lo que realmente se ejecutó.
- Commits en español, uno por actividad o avance relevante.
