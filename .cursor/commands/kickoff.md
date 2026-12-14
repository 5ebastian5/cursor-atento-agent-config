# Kickoff de tarea

Arranca una tarea nueva a partir del texto que el usuario pega (tal cual Notion) y, si hay, imágenes o HTML de mocks adjuntos.

## Input esperado

- Texto de la tarea (requerido; pegado en el mismo mensaje o justo después del comando).
- Opcional: imágenes, capturas, HTML/mocks.
- Opcional: id Notion / número de parte si ya lo sabe (`193`, `193|2`, etc.).

**Prohibido:** asumir URL Notion, MCP Notion o “buscar la tarea”. Solo lo que el usuario entregó.

## Antes de codear (obligatorio)

1. Leer `docs/architecture/` relevante al feature (entity, use-cases, mappers, repositories, controllers, dependency-inversion) y el feature de referencia `employee-feature` si aplica.
2. Revisar `.cursor/rules/` aplicables (capas, Output naming, migraciones, ramas).
3. Extraer del texto/mocks: alcance, criterios de aceptación, fuera de scope, dependencias.
4. Listar **dudas de alcance** concretas. Si hay ambigüedad → preguntar y **parar**. No inventar requisitos.

## Salida (antes de tocar git)

Responder breve en español con:

1. **Resumen** — 1–2 frases de qué se pide.
2. **Alcance / fuera de scope** — bullets.
3. **Dudas** — solo si hay; si hay dudas, no proponer rama aún.
4. **Plan de PRs** — partes stacked si aplica:
   - Nombre de rama: `<tipo>-<id>/<n>-<descripción-corta>` (regla `branch-naming-notion-pr-parts`).
   - Base: `develop` o PR padre.
   - Qué entra en cada parte (schema ≠ CRUD ≠ permisos, etc.).
   - Tamaño estimado por parte: `N núcleo + M exentos` y archivos principales (ver **Tamaño de PR**).
5. **Enfoque técnico** — capas/archivos a tocar; si hay schema: entity primero, migración la genera el usuario (`migration:generate`), no escribir SQL a mano.
6. **Pregunta de cierre** — “¿Confirmas plan? ¿Creo la rama?” — sin `git checkout -b`, commit ni código hasta OK explícito.

## Tamaño de PR (obligatorio en el plan)

- Tope: ~20 archivos **núcleo** por PR (código de producto en `src/`).
- **Exentos** (no cuentan; pueden llevar la PR a >20): tests (`test/**`), excepciones de dominio (`*.exception.ts`), enums / value-objects simples, seeds, migración generada, `package-lock.json`.
- Cortar por rebanada que compile sola y tenga tests (dominio/schema → UC + endpoint → integración externa).
- Si una parte supera 20 núcleo → partirla en el plan, antes de crear la rama; no a mitad de implementación.

## Hard stops

- No commit / push / PR.
- No migración a mano.
- No implementar “de paso” fuera del plan aprobado.
- Comentarios solo de comportamiento no obvio; no Notion/handoff/pasos de tarea.
