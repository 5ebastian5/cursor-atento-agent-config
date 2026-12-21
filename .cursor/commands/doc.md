# Doc del cambio

Genera documentación del cambio **ya desarrollado** (diff de la rama vs base), lista para pegar en Notion. Propuesta primero; no escribe archivos de `docs/` sin OK.

## Input

- Diff actual (el agente lo obtiene vs `origin/develop` / `develop`, o base que indiques).
- Opcional: texto de tarea / **Objetivo Backend** ya redactado / endpoints esperados.
- Opcional: varias PRs o commits a unificar en un solo doc.
- Opcional: destino — solo chat (default) | archivo bajo `docs/` | texto para pegar en Notion.

## Estructura de salida (fija)

Usar estos títulos (Notion):

1. **`Objetivo Backend`** — qué debía/debe cubrir el backend para la solicitud (bullets de negocio + capacidad). Si la tarea ya trae este bloque, reutilizarlo y **acotar** qué parte cubre este diff. Sin jerga de capas.
2. **`Descripción Funcional`** — comportamiento entregado en lenguaje de negocio/QA:
   - Historia breve («Como… quiero… para…») si aporta.
   - Criterios verificables (Dado/Cuando/Entonces o «Se puede… / No se permite…»), incluidos errores percibibles.
   - Sin nombres de clases/archivos; HTTP solo si ayuda a QA.
3. **`Desarrollo Técnico Realizado`** — qué se construyó de forma concreta (APIs, permisos, persistencia, jobs, integraciones) en nombres de producto/contrato. Bullets o tabla corta. **Sin** narrativa de Clean Architecture.
   - Si el usuario pide **índice por PR** (varias PRs): cada ítem o subbloque indica a qué PR pertenece (número + título corto).
4. **`Decisiones técnicas`** — **única** sección con jerga de ingeniería (capas, patrones, excepciones, naming, qué se rechazó y por qué). Bullets cortos inferidos del diff. Si no hubo decisión nueva, omitir o poner «Ninguna decisión nueva».

Opcionales (solo si aplican; al final):

5. **Migración / BD** — tablas/columnas, nullable, riesgo de deploy.
6. **Pendiente (integrar después)** — huecos explícitos de la tarea aún no hechos + dónde enganchar.
7. **Cómo verificar** — smoke manual breve + nombres de specs del alcance.

## Reglas de tono

- Secciones **Objetivo / Descripción funcional / Desarrollo técnico realizado**: negocio, QA y contrato. Si suena a review de código → **Decisiones técnicas** o borrar.
- **No re-documentar** lo que el sistema ya hacía antes del diff. Solo lo que este cambio agrega o cambia (salvo que el usuario pida unificar varias PRs en un relato).
- No inventar comportamiento que no esté en el diff; si el usuario pide incluir un delta **acordado pero aún no mergeado**, marcarlo explícitamente como «incluido en el doc por acuerdo / pendiente de merge».
- Español, breve. Sin Notion/tickets/handoff/pasos de implementación en el cuerpo (sí se pueden citar URLs de PR si el usuario lo pide).
- **Sin referencias locales**: no citar `.cursor/`, rules, BD local, stashes ni ramas.
- En **Decisiones técnicas**, inferir del código — no del chat.
- Si el cambio fija una convención nueva → propuesta de rule aparte (`review-lesson-to-rule`), fuera del doc.
- Si destino es archivo: mostrar borrador → **¿Escribo `docs/…`?** → solo entonces crear/editar.

## Hard stops

- No commit, no push, no PR.
- No editar migraciones ni “arreglar” código bajo el pretexto de documentar.
