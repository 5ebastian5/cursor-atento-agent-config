# Review PR ajena — exhaustiva

Revisa el diff de **otra** PR (o la URL/número que indiques). No es `/pre-pr` (ese es tu working tree antes de push). La salida debe ser **exhaustiva**, no un vistazo superficial.

## Input

- Número o URL de PR (`123`, `https://github.com/.../pull/123`), o rama ya checked out.
- **Recomendado:** texto de la tarea / mocks / criterios (si no hay, marcar “sin texto de tarea”).
- Base esperada: `develop` salvo que digas otra (stacked).

## Pasos (en orden — no saltar)

### 1. Diff de la PR

`gh pr view` + `gh pr diff` (o diff local de esa rama). No mezclar con cambios unstaged tuyos ajenos a la PR. Listar archivos tocados.

### 2. Documentación de arquitectura (obligatorio)

Leer y contrastar el diff contra **`docs/architecture/`** (los que apliquen a las capas tocadas):

- `README.md`
- `application-layer/use-cases.md`, `dtos.md`, `mappers.md`
- `domain-layer/entity.md`, `use-cases.md`, `repositories.md`, `exceptions.md`, `value-objects.md`
- `infrastructure-layer/controllers.md`, `entities.md`, `persistence.md`, `guards.md`
- `dependency-inversion.md`

Hallazgos de capa/SRP anclados a esa doc.

**Leer no basta: verificar cada norma.** De cada md abierto, extraer sus normas explícitas (viñetas, «Prohibido», «Un archivo por…») y contrastarlas contra **cada archivo del diff** de esa capa. Check mecánico obligatorio:

- `*.dto.ts`, `domain/exceptions/*`, `domain/value-objects/*` del diff → una sola exportación por archivo: `git grep -c -E "^export (class|interface|enum|type)" <rama> -- <archivos>`; más de 1 → hallazgo.

### 3. Rules del repo (obligatorio recorrer TODAS las aplicables)

Listar `.cursor/rules/*.mdc` y contrastar **todas** las que apliquen a los archivos del diff (no limitarse a una muestra). Checklist base de referencia:

| Rule / tema | Qué verificar |
|-------------|----------------|
| `no-architecture-shortcuts` / `review-flag-industry-smells` | Capas limpias; mapper; sin DTO/snapshot en domain; sin UC→UC ni olores de industria |
| `use-case-output-naming` | `*Output` por UC; no Output colgado de `create-*` |
| `comments-and-jsdoc` | Comentarios de contrato en puertos; sin relleno en impl |
| `list-response-dto-not-detail` / `get-by-id-detail-form` / `catalog-list-in-responses` | Contratos HTTP de lista/detalle/catálogo |
| `pagination-params-not-id-filters` | Paginación en puerto de repo; filtros sueltos |
| `naming` / `http-status-by-failure-class` | Naming, nombres publicados y status HTTP 400/404/409 |
| `domain-entity-props-create` / `domain-entity-get-change-methods` / `domain-child-entity-own-file` / `domain-no-invalid-coupling` / `aggregate-lifecycle-enum` / `value-object-held-and-self-validating` | Entidades, props, VOs y desacoplamiento de dominio |
| `typeorm-prefer-querybuilder` / `repository-returns-data-not-outcomes` / `repo-load-only-what-caller-needs` / `repo-no-nested-transaction` / `aggregate-persist-matches-domain` | Repo impl con QB/`subQuery()`, sin outcomes de negocio ni transacciones anidadas |
| `dto-uuid-validation` / `swagger-dto-property-docs` / `uc-validated-uuid-no-trim` / `business-status-spanish-values` | UUID sin versión fija; required = `@IsUUID`+`@IsNotEmpty` (no `@IsDefined`); Swagger sin duplicar y valores de negocio |
| `repo-read-step-down` / `repo-same-table-multi-count` / `clean-functions` | Lecturas complejas en step-down; N counts misma tabla → una query; funciones sin flags ni comando+query |
| `domain-errors-one-per-cause` / `exception-only-if-client-reacts` / `no-throw-for-programmer-bugs` / `http-status-by-failure-class` | Una excepción por causa que el cliente distingue; sin `throw` para ramas imposibles |
| `reuse-before-create` / `match-repo-twin` / `new-abstraction-decision` / `enum-not-string-union` | Reutilizar lo existente; forma del gemelo; VO/helper justificado; enum en vez de union |
| `request-feature-review-lessons` / `employee-auth-conventions` | Si toca request/location o auth/empleados |
| `migrations-generated-only` / `openapi-json-not-regenerated` | Migración generada; no tocar `openapi.json` |
| `controller-no-handler-chaining` / `mapper-only-maps` | Controller fino; mapper solo mapea (opcionales con `if (value)`, sin reglas de negocio) |
| `multi-write-unit-of-work` | UC con escrituras en ≥2 repos → `runInTransaction`; ver paso 5 |

Shared vs feature: negocio de un feature (p. ej. location) no en `shared`; no duplicar ports que ya exporta otro módulo.

### 4. Alcance y tests

- ¿Una sola cosa? ¿Scope creep vs tarea (si la pegaron)?
- ¿Specs del feature? Correr unit del alcance si es viable; si no, mirar CI y decir qué no se corrió.
- Decisiones solo en chat: **solo si no están en docs/rules**; mandan docs/rules/tarea.
- **Cada criterio de aceptación** → evidencia en código **y** modo de fallo en runtime (no solo camino feliz).
- ¿Los tests cubren rutas de error (fallo de la 2ª escritura, excepción de dominio), no solo el éxito?

### 5. Comportamiento runtime y consistencia (obligatorio)

Leer el **método completo** de cada UC/repo tocado (checkout de la rama o `gh pr diff` + archivo completo), no solo los hunks:

| Check | Qué buscar | Cómo verificar |
|-------|------------|----------------|
| Escrituras múltiples | UC que llama `save`/`delete` en **≥2 repos** (entidad + audit/historial, padre + hijos) | Sin `*UnitOfWork.runInTransaction` → hallazgo. Patrón del repo: `rg "UnitOfWork\|runInTransaction" src` |
| Fallo parcial | Estado en BD si falla la 2ª escritura o una llamada externa a mitad | Si rompe invariante o criterio de la tarea → hallazgo |
| Rutas de error | `try/catch` que traga errores; side-effects antes de validar | Evidencia con línea |
| Paridad de patrones | Otro feature ya resuelve lo mismo (transacción, audit, paginación, mapper) | `rg` del concepto; si existe y la PR no lo usa → pedir justificación o hallazgo |
| Concurrencia / idempotencia | Merge de sets, contadores, «crear si no existe» | Solo si el flujo lo hace probable |

**Preexistente en flujo tocado:** si la PR modifica o depende de un flujo con ese problema → reportar como `[menor]` *preexistente* (o `[bloqueante]` si la PR lo agrava, p. ej. agrega una 2ª escritura sin transacción).

**Datos existentes (backfill):** si la PR agrega una columna o regla que las filas viejas no cumplen (p. ej. `country_id` null, un `type` que el código ya no acepta), llenarlas o reescribirlas en cada ambiente es cuidado de deploy del autor → `[no review]`. Decir qué hay que llenar y dónde (seed si corre en el deploy, o script aparte). Sí es `[bloqueante]` si falla con BD vacía (orden del seed, FK) o si la lógica nueva está rota por sí misma, sin depender de filas viejas.

### 6. Revisión exhaustiva

Archivo por archivo (o grupo cohesivo): capas, mappers/DTOs, naming, comentarios (que sigan siendo verdad), migraciones.

### 7. Segunda pasada antes del veredicto

Antes de APPROVE: releer la tabla del paso 5 contra cada UC tocado y preguntarse «¿qué preguntaría primero un reviewer senior al abrir este método?». Si es un hallazgo no listado → agregarlo.

### 8. Lección reutilizable

Si hay invariante nueva → flujo `review-lesson-to-rule` (proponer, pedir OK; no escribir rule sin OK).

## Calidad de cada hallazgo (obligatorio — no vago)

Cada ítem (bloqueante / menor / ok) lleva:

1. **Evidencia** — path + símbolo/líneas del diff de la PR.
2. **Por qué un senior lo etiqueta así** — impacto concreto (rompe consumidores, viola rule X, deuda que se copia…). Prohibido “LGTM”, “se ve bien”, “best practice” sin invariante nombrada.
3. **Cómo lo corregiría un senior** (bloqueante/menor) — archivo(s), cambio exacto, alternativa si hay dos caminos y cuál preferir.

Para **[ok]**: invariante + evidencia de cumplimiento; sin “cómo corregir”.

| Tag | Cuándo |
|-----|--------|
| `[bloqueante]` | REQUEST CHANGES: no mergear así |
| `[menor]` | COMMENT: conviene arreglar; no tumba sola la PR |
| `[ok]` | Check pasado con evidencia |
| `[no review]` | No es revisión de código. El autor coordina (FE, roles) o tiene cuidado al desplegar con lo que ya hay en la BD. No va en Hallazgos ni en el comentario de GitHub |

**`[no review]` — no es defecto de código**

No marcar `[menor]` ni `[bloqueante]` cuando el backend es coherente con el cambio y lo pendiente no se arregla en el diff:

- Contrato HTTP que el FE debe adaptar: ruta que desaparece, campo que cambia de nombre, un listado que ahora incluye otro `type` ya persistido.
- Un permiso que sale del seeder: el seed de develop ya borra el código y lo quita de los roles. Avisar qué permiso de reemplazo hay que dar es coordinación del autor, no un fix de la PR.
- Mano en la BD al desplegar: reescribir o llenar filas que ya existen para que cumplan la regla nueva (backfill, `UPDATE` de un `type` viejo). El código con BD vacía está bien; el autor cuida el deploy.

Sí sigue siendo hallazgo si la lógica nueva está rota por sí misma (falla con BD vacía, orden del seed, FK, el endpoint nuevo queda inusable por un bug).

En la salida, listarlos aparte, después de Hallazgos, bajo `### No review`. Una línea: qué cambió y qué tiene que cuidar el autor. Sin evidencia larga ni corrección de código.

Prohibido: “mejorar naming / revisar capas / considerar refactor” sin path + acción.

## Correcciones obvias — no piden validación

No se presentan como hallazgo para que el usuario decida. Son obvias si:

- Formato/lint (`prettier`, `eslint --fix`): sin eso no pasa lint/CI y no cambia comportamiento.
- Tests faltantes o mal armados del alcance del diff (campo nuevo sin assert en create/update, fixture desactualizado): sin ellos se prueba mal.

Qué hacer:

- **Rama propia:** corregirlas directamente, correr tests/lint y listarlas en `### Corregido sin validación` (una línea c/u: path + qué).
- **PR ajena:** van al comentario sugerido de GitHub como a corregir **por el autor** (es su responsabilidad escribir los tests de su funcionalidad), sin preguntar al usuario y sin escribirlos nosotros.

Solo se escalan como `[menor]`/`[bloqueante]` si el test o el formato **no es obvio**: cambia un contrato, exige decidir comportamiento de negocio o hay dos caminos válidos.

## Salida (completa)

```
### Veredicto
APPROVE | REQUEST CHANGES | COMMENT

### Diff
- PR # / archivos / base

### Docs contrastadas
- por cada doc: path → normas verificadas + evidencia (archivo del diff). Doc sin normas listadas = no revisado.

### Rules aplicadas
- lista de .mdc revisados contra el diff

### Tests
- N/N OK | CI | no corridos (motivo)

### Corregido sin validación
- path — qué (solo rama propia; omitir si no hubo)

### Hallazgos

#### [bloqueante] <título corto>
- Evidencia: …
- Por qué senior: …
- Corrección senior: …

#### [menor] <título corto>
- Evidencia: …
- Por qué senior: …
- Corrección senior: …

#### [ok] <título corto>
- Evidencia: …
- Por qué senior: …

### No review
- <qué cambió> — lo coordina el autor (FE, roles) o lo cuida en el deploy (filas que ya existen). Omitir la sección si no hubo.

### Comentario sugerido (para GitHub)
- texto listo para pegar / `gh pr review` — **no publicar** hasta que el usuario confirme
- El comentario debe repetir hallazgos con evidencia + corrección (no solo veredicto)
```

## Hard stops

- No `gh pr review` / no merge / no push sin OK explícito.
- No “arreglar” la PR ajena salvo que el usuario lo pida.
- Si es tu propia rama sin número de PR → indicar que use `/pre-pr`.
- No dar por revisada la arquitectura sin haber abierto los md de `docs/architecture/` aplicables.
- No publicar hallazgos sin Evidencia + Por qué senior (+ Corrección si no es ok).
