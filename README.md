# Kong Lab: preparación para KGCA

Laboratorio personal de preparación para el examen **Kong Gateway Certified Associate (KGCA)**.
Cada carpeta corresponde a una actividad del plan; cada actividad termina con su evidencia y un commit.

## Plan y estado

| # | Actividad | Carpeta | Estado | Fecha cierre |
|---|---|---|---|---|
| 1 | Fundamentos de API Gateway y Kong | [01-fundamentos](01-fundamentos/) | Completada (badge Credly pendiente) | 2026-12-01 |
| 2 | Montar Kong Gateway en local con Docker | [02-docker](02-docker/) | Completada | 2026-12-01 |
| 3 | Configurar Services y Routes básicos | [03-services-routes](03-services-routes/) | Completada | 2026-12-01 |
| 4 | Plugins de tráfico y seguridad | [04-plugins-trafico-seguridad](04-plugins-trafico-seguridad/) | Completada | 2026-12-01 |
| 5 | Autenticación avanzada y Consumers | [05-auth-consumers](05-auth-consumers/) | Completada | 2026-12-01 |
| 6 | Observabilidad y troubleshooting | [06-observabilidad](06-observabilidad/) | Completada | 2026-12-01 |
| 7 | Simulacros de examen | [07-simulacros](07-simulacros/) | Pendiente | |
| 8 | Agendar y presentar el examen KGCA | [08-examen](08-examen/) | Pendiente | |

## Cómo levantar el laboratorio

```bash
cd 02-docker
docker compose up -d
curl -i http://localhost:8001          # Admin API
explorer.exe http://localhost:8002     # Kong Manager (desde WSL; o abrir la URL en el navegador)
curl -i http://localhost:8000          # Proxy (404 hasta crear rutas)
```

## Convención de evidencia

- Capturas y salidas de comandos en `evidencias/<NN>-<descripcion>.png|txt` (ej. `04-rate-limit-429.txt`).
- Un commit por actividad terminada: `feat(NN): <actividad>`.
- Cada carpeta tiene un checklist de evidencia en su README.
