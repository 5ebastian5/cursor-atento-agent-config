# Doc del cambio

Genera documentación del cambio **ya desarrollado** (diff de la rama vs base). Propuesta primero; no escribe archivos de `docs/` sin OK.

## Input

- Diff actual (el agente lo obtiene vs `origin/develop` / `develop`, o base que indiques).
- Opcional: texto de tarea / endpoints esperados.
- Opcional: destino — solo chat (default) | archivo bajo `docs/` | texto para pegar en Notion.

## Estructura de salida (fija)

1. **Historia de usuario** — lenguaje de negocio, sin términos técnicos: «Como <rol> quiero <capacidad> para <beneficio>». Si la tarea ya la trae, reutilizarla; si no, redactarla desde el comportamiento del diff.
2. **Criterios de aceptación** — lista verificable en lenguaje de negocio (Dado / Cuando / Entonces o viñetas «Se puede… / No se permite…»). Incluir casos de error que el usuario percibe. Sin nombres de clases, archivos ni códigos internos (el código HTTP solo si ayuda a QA).
3. **Qué y por qué** — 1–2 frases en lenguaje de producto/negocio: qué habilita el cambio y para qué. **Sin** capas, endpoints, tablas ni nombres de código.
4. **Dónde** — tabla corta archivo → cambio de comportamiento (qué ve el usuario o el consumidor). Sin narrativa de capas ni “cómo se implementó”.
5. **Contrato** — solo si hay API nueva o cambiada: ruta, permiso, body/respuesta en nombres de negocio (obligatorio / opcional). Sin explicación de arquitectura.
6. **Decisiones técnicas** — **única** sección con jerga de ingeniería (capas, patrones, excepciones, naming, qué se rechazó y por qué). Bullets cortos inferidos del diff. Si no hubo decisión nueva, omitir.
7. **Migración / BD** — solo si hay migración en el diff: qué columna/tabla, nullable, riesgo de deploy. Sin tutorial de TypeORM.
8. **Pendiente / integración futura** — si el diff deja huecos explícitos de la tarea (p. ej. plantillas, firma externa, consecutivos): bloque fácil de encontrar, con título fijo `### Pendiente (integrar después)` y bullets «qué falta» + «dónde enganchar cuando exista» (endpoint / respuesta / campo de catálogo). Si no hay pendientes, omitir.
9. **Cómo verificar** — smoke manual breve en lenguaje de negocio + nombres de specs del alcance (sin pegar asserts).

## Reglas de tono

- Secciones **1–5, 7–9**: negocio / QA. Si una frase suena a review de código → moverla a **Decisiones técnicas** o borrarla.
- **No re-documentar** lo que el sistema ya hacía antes del diff (mismo permiso, misma visibilidad, mismo flujo hermano). Solo lo que este cambio agrega o cambia.
- No inventar comportamiento que no esté en el diff ni “completar” la historia con lo no desarrollado.
- Español, breve. Sin Notion/tickets/handoff/pasos de implementación en el cuerpo.
- **Sin referencias locales**: no citar `.cursor/`, rules, BD local, stashes ni ramas.
- En **Decisiones técnicas**, inferir del código — no del chat.
- Si el cambio fija una convención nueva → propuesta de rule aparte (`review-lesson-to-rule`), fuera del doc.
- Si destino es archivo: mostrar borrador → **¿Escribo `docs/…`?** → solo entonces crear/editar.

## Hard stops

- No commit, no push, no PR.
- No editar migraciones ni “arreglar” código bajo el pretexto de documentar.
