# 01 · Fundamentos de API Gateway y Kong

## Temas
- Qué resuelve un API Gateway (enrutamiento, seguridad, tráfico, observabilidad).
- Arquitectura de Kong: data plane / control plane, modo con base de datos vs. DB-less, modo híbrido.
- Entidades: Service, Route, Upstream/Target, Consumer, Plugin, Certificate, Workspace.
- Puertos: 8000/8443 proxy, 8001/8444 Admin API, 8002 Kong Manager.
- Orden de ejecución de plugins y fases (certificate, rewrite, access, response, log).

## Evidencia
- [x] `notas.md` con resumen de cada tema (revisado)
- [x] Diagrama de la arquitectura en Mermaid (en `notas.md`)
- [x] Capturas de Kong Academy: KGLL-117 con 89% (`../evidencias/01-kgll-117-*.png`) y journey KGAC-101 Kong Gateway Foundations completado (`../evidencias/01-kgac-101-completado.png`)
- [ ] Badge de Credly de KGAC-101 (`../evidencias/01-kgac-101-badge.png`), pendiente de que llegue
