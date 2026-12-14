# Pre-PR — self-review exhaustivo del desarrollo

Revisa lo **ya desarrollado** (working tree + commits de la rama vs base) antes de push/PR. No planifica tareas nuevas. La salida puede ser larga: **exhaustiva**, no un resumen superficial.

## Input

- Diff actual de la rama (obligatorio: el agente lo obtiene).
- **Recomendado:** texto de la tarea / mocks / criterios de aceptación (si no hay, contrastar solo con el diff + docs/rules y marcar alcance como “sin texto de tarea”).
- Opcional: base (`develop` o rama padre stacked). Default: `origin/develop` si existe; si no, `develop`.

## Pasos (en orden — no saltar)

### 1. Estado git

`git status`, `git log` vs base, `git diff` (staged + unstaged + commits de la rama). Listar **todos** los archivos tocados.

### 2. Documentación de arquitectura (obligatorio)

Leer y contrastar el diff contra **`docs/architecture/`** (al menos los que apliquen al cambio; si el feature toca varias capas, abrir los de esas capas):

- `README.md` (mapa de capas)
- `application-layer/use-cases.md`, `dtos.md`, `mappers.md`
- `domain-layer/entity.md`, `use-cases.md`, `repositories.md`, `exceptions.md`, `value-objects.md`
- `infrastructure-layer/controllers.md`, `entities.md`, `persistence.md`, `guards.md`
- `dependency-inversion.md`

Cada hallazgo de capa/SRP debe poder anclarse a esa doc (no solo a intuición).

**Leer no basta: verificar cada norma.** De cada md abierto, extraer sus normas explícitas (viñetas, «Prohibido», «Un archivo por…») y contrastarlas contra **cada archivo del diff** de esa capa. Check mecánico obligatorio:

- `*.dto.ts`, `domain/exceptions/*`, `domain/value-objects/*` del diff → una sola exportación por archivo: `git grep -c -E "^export (class|interface|enum|type)" <rama> -- <archivos>`; más de 1 → hallazgo.

### 3. Rules del repo (obligatorio recorrer las aplicables)

No basta decir “rules OK”. Para cada archivo del diff, aplicar las rules de `.cursor/rules/` que correspondan. Checklist mínimo cuando el diff toca esos temas:

| Rule / tema | Qué verificar en el diff |
|-------------|---------------------------|
| `no-architecture-shortcuts` | Sin mapeo en controller; sin snapshot/DTO en domain; mapper obligatorio |
| `use-case-output-naming` | `*Output` por UC; listado → `*ListItemOutput` (no `*ListItem` del repo); no Output desde `create-*` |
| `comments-and-jsdoc` | Contrato en puerto (UC y repo); impl sin narrativa; comentarios sin Notion/tarea |
| `new-abstraction-decision` | VO/helper nuevo solo tras investigar callers, tipos y alternativas |
| `list-response-dto-not-detail` | Listado ≠ DTO de detalle; UC no tipa proyección del repo; Swagger DTO de lista |
| `get-by-id-detail-form` | DetailItem / Output / ResponseDto / DetailMapper |
| `catalog-list-in-responses` | Shape de catálogo en Output/ResponseDto, no en repo port |
| `pagination-params-not-id-filters` | Repo: `pagination` + filtros sueltos |
| `naming` | Nombres de negocio; sin `records`/`data`/`items` genéricos; sin renombres de API no pedidos |
| `domain-entity-props-create` / `aggregate-lifecycle-enum` | Un `*Props`; enums de estado correctos |
| `request-feature-review-lessons` | Si toca request/location: Props/update, geo names, catálogos FE |
| `migrations-generated-only` | No SQL a mano; avisar generate si cambió entity |
| `controller-no-handler-chaining` | Handler no llama a otro handler |
| `mapper-only-maps` / `uc-validated-uuid-no-trim` | Mapper solo mapea (opcionales con `if (value)`, sin `delete` genérico); sin `trim` de UUID ya validado |
| `tests-before-commit` | Specs del alcance corridos y verdes |
| `multi-write-unit-of-work` | UC con escrituras en ≥2 repos → `runInTransaction`; ver paso 6 |

Shared vs feature: si algo es dominio de un bounded context (p. ej. location), **no** va a `shared`; `shared` solo cross-cutting agnóstico. Flag si el diff mete negocio de feature en `shared` o duplica un port que ya existe en otro feature.

### 4. Tests del alcance (+ arquitectura CI)

1. Identificar specs en `test/unit/*` del feature tocado; correrlos (`npx jest … --no-coverage`) y reportar N/N. Si fallan → listar fallos; no inventar verde.
2. **Obligatorio si el diff toca `src/`:** correr `npm run test:arch` (dependency-cruiser / Fitness Function del CI). Reportar OK o listar violaciones nuevas (`no-circular`, capas, orphans, …). Rojo → `[bloqueante]` (no mergear). Deuda ya en `.dependency-cruiser-known-violations.json` no es hallazgo nuevo; **sí** lo es un ciclo/capa nueva fuera del baseline.

### 5. Alcance vs tarea

Si hay texto de tarea: ¿el diff la cumple? ¿Hay out-of-scope?  
Decisiones solo en el chat: **usarlas solo si aún no están en docs/rules**; si ya están documentadas, mandan docs/rules. No inventar requisitos del chat que no estén en el diff ni en la tarea.

**Cada criterio de aceptación** → una línea: evidencia en código **y** cómo podría fallar en runtime (no solo camino feliz). Ej.: «trazabilidad» ⇒ ¿qué pasa si falla la escritura del audit después de guardar la entidad?

### 6. Comportamiento runtime y consistencia (obligatorio)

El checklist de capas/naming no detecta esto. Leer el **método completo** de cada UC/repo tocado (no solo los hunks del diff):

| Check | Qué buscar | Cómo verificar |
|-------|------------|----------------|
| Escrituras múltiples | Un UC que llama `save`/`delete` en **≥2 repos** (entidad + audit/historial, padre + hijos) | Si no van en `*UnitOfWork.runInTransaction` → hallazgo. Buscar el patrón del repo: `rg "UnitOfWork\|runInTransaction" src` |
| Fallo parcial | ¿Qué queda en BD si falla la 2ª escritura o una llamada externa (Firebase, email) a mitad? | Describir el estado resultante; si rompe un invariante o criterio de la tarea → hallazgo |
| Rutas de error | Excepciones de dominio esperadas vs errores de infra; ¿se tragan errores? | `try/catch` que oculta fallos; side-effects antes de validar |
| Paridad de patrones | ¿Otro feature ya resuelve el mismo problema (transacción, audit, paginación, mapper)? | `rg` del concepto; si existe y el diff no lo usa → justificar o hallazgo |
| Concurrencia / idempotencia | Diff/merge de sets, contadores, «crear si no existe» | ¿Dos requests simultáneas producen duplicados o pierden cambios? Solo reportar si el flujo lo hace probable |

**Preexistente en flujo tocado:** si el problema ya existía pero el diff **depende** de ese flujo (lo modifica, amplía o lo usa para cumplir un criterio) → reportarlo igual como `[mejora]` marcado *preexistente*, con costo estimado (archivos/líneas) para que el usuario decida si entra en este PR. «No arreglar de paso» significa no aplicar sin OK, **no** omitir el hallazgo.

### 7. Revisión exhaustiva del diff

Recorrer **archivo por archivo** (o grupo cohesivo) lo tocado:

- Capas / SRP correctas
- Mappers y DTOs según docs + rules de la tabla
- Comentarios: solo no-obvio; nada out-of-context / handoff; comentarios de contrato que sigan siendo verdad tras los últimos cambios
- Naming limpio
- Migración si hubo cambio de entity

### 8. Segunda pasada antes del veredicto

Antes de escribir «OK»: releer la tabla del paso 6 contra cada UC tocado y preguntarse «si un reviewer senior abre este método, ¿qué preguntaría primero?». Si la respuesta es un hallazgo no listado → agregarlo. Un veredicto OK con un hallazgo descubierto después en el mismo chat cuenta como fallo del pre-PR.

## Calidad de cada hallazgo (obligatorio — no vago)

Cada ítem de **Hallazgos** (bloqueante / mejora / ok) lleva **cuatro bloques**, abreviados (1–2 líneas cada uno; el usuario pide ampliación si la necesita):

0. **Qué pasa** (solo bloqueante/mejora) — escenario concreto en lenguaje llano: qué acción de quién produce qué resultado incorrecto hoy (o mañana, si es riesgo). Ej.: «Si alguien agrega la categoría `CORTESIA` gratis y olvida quitarle los campos de contrato, el backend la acepta con `contractType`». Prohibido describir solo el síntoma técnico sin el caso.
1. **Evidencia / dónde exactamente** — path + símbolo o líneas (ej. `UpdateRequestUseCaseImpl.applyRequestFields`, `request.entity.ts` col `geographical_unit_id`). Sin evidencia = no listar.
2. **Por qué un senior lo etiqueta así** — criterio concreto (rompe merge, miente el contrato HTTP, deuda reutilizable, invariante de capa cumplida…). Prohibido: “está bien”, “sigue best practices”, “alineado”, “código limpio” sin decir *qué* invariante.
3. **Cómo lo corregiría un senior** (solo bloqueante/mejora) — pasos accionables:
   - archivo(s) a tocar
   - qué agregar / quitar / renombrar (método, campo, clase)
   - si aplica: comando (`migration:generate …`) o test a añadir
   - alternativa si hay dos opciones válidas (ej. “cablear UC” vs “sacar del DTO”) y cuál preferir y por qué

Para **[ok]**: en “por qué” nombrar la invariante verificada (doc o rule) y la evidencia de que se cumple. No hace falta “cómo corregir”.

Severidad:

| Tag | Cuándo |
|-----|--------|
| `[bloqueante]` | Impide merge/PR seguro (schema sin migración, bug de contrato, test rojo, violación clara de capa que rompería review) |
| `[mejora]` | Debería arreglarse en este PR o justo después; no bloquea compilar pero deja deuda/API mentirosa/código muerto. Incluye problemas *preexistentes* en flujos que el diff toca (marcar «preexistente» + costo) |
| `[ok]` | Check del checklist que **sí se miró** y pasó, con evidencia |
| `[no review]` | No es revisión de código. Coordinación (FE, roles) o cuidado de deploy con filas que ya existen. No va en Hallazgos ni en el texto de la PR |

**`[no review]` — no es defecto de código**

No marcar `[mejora]` ni `[bloqueante]` cuando el backend es coherente y lo pendiente no se arregla en el diff:

- Contrato HTTP que el FE debe adaptar: ruta que desaparece, campo que cambia de nombre, un listado que ahora incluye otro `type` ya persistido.
- Un permiso que sale del seeder: el seed de develop ya borra el código y lo quita de los roles. Avisar qué permiso de reemplazo hay que dar no es un fix.
- Mano en la BD al desplegar: reescribir o llenar filas que ya existen para que cumplan la regla nueva. Con BD vacía el código está bien.
- Scaffold de dominio del **mismo** agregado (`create` / `reconstitute` / entidad hija) sin callers en un PR que solo entrega **lectura** (list/get) del recurso: no marcar “create huérfano” ni “faltan invariantes en create”. Es el slice write siguiente. **Sí** hallazgo si el diff ya escribe (`save` / UC create-update) y `create` no valida, o el scaffold contradice el contrato HTTP.

Sí sigue siendo hallazgo si la lógica nueva está rota por sí misma (falla con BD vacía, orden del seed, FK, endpoint nuevo inusable por un bug). En la salida van bajo `### No review`, una línea cada uno. Omitir la sección si no hubo.

Prohibido en hallazgos: frases huecas (“mejorar naming”, “revisar capas”, “considerar refactor”) sin archivo + acción.

## Correcciones obvias — me encargo sin pedir validación

Son obvias si:

- Tests faltantes y estrictamente necesarios del alcance del diff (regla nueva sin spec, campo nuevo sin assert, validación de DTO de la que depende una invariante, fixture desactualizado).
- Formato/lint (`prettier`, `eslint --fix`) que no cambia comportamiento.

Qué hacer:

- Escribirlas/aplicarlas directamente, correr tests/lint y listarlas en `### Corregido sin validación` (path + qué).
- **No** marcarlas como `[mejora]` para que el usuario decida.

Solo se escalan como `[mejora]`/`[bloqueante]` si el test **no es obvio**: cambia un contrato, exige decidir comportamiento de negocio o hay dos caminos válidos.

## Salida (completa; no acortar quitando hallazgos)

```
### Veredicto
OK | FIX | FUERA DE SCOPE

### Diff
- archivos / commits vs base

### Docs contrastadas
- por cada doc: path → normas verificadas + evidencia (archivo del diff). Doc sin normas listadas = no revisado.

### Rules aplicadas
- lista de rules revisadas contra el diff (nombre del .mdc)

### Tests
- N/N OK | fallos…

### Corregido sin validación
- path — qué (omitir si no hubo)

### Hallazgos

#### [bloqueante] <título corto>
- Evidencia: …
- Por qué senior: …
- Corrección senior: …

#### [mejora] <título corto>
- Evidencia: …
- Por qué senior: …
- Corrección senior: …

#### [ok] <título corto>
- Evidencia: …
- Por qué senior: …

### No review
- <qué cambió> — coordinar (FE, roles) o cuidar en el deploy (filas que ya existen). Omitir si no hubo.

### Commit / PR (sugerido, sin ejecutar)
- mensaje
- título PR + test plan bullets
```

## Hard stops

- **No** push, **no** abrir PR, **no** commit (salvo que el usuario lo pida después).
- Si veredicto FIX: proponer cambios concretos (archivo + qué); aplicar solo si el usuario confirma (excepto correcciones obvias, que se aplican directo).
- No “arreglar de paso” cosas fuera del diff de esta rama.
- No dar por revisada la arquitectura sin haber abierto los md de `docs/architecture/` aplicables.
- No publicar hallazgos sin Evidencia + Por qué senior (+ Corrección si no es ok).
