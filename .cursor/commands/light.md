# Light — ops baratas (ahorrar modelo caro)

Enrutador para trabajo **rutinario**. Objetivo: no gastar inteligencia/contexto de un modelo frontier en tareas mecánicas.

## Por qué existe (hecho Cursor)

- Un **slash command** corre con el modelo del chat actual; **no** puede fijar Composer por sí solo ([forum Cursor](https://forum.cursor.com/t/sub-agent-slash-commands-do-not-use-the-model-specified-for-the-sub-agent/149767)).
- Un **custom agent** en `.cursor/agents/` sí puede fijar `model:` ([docs subagents](https://cursor.com/docs/subagents)).
- Composer 2.5 standard (~$0.50/M in) es el default barato; **Composer Fast cuesta más** (~$3/M in) — no usarlo “para ahorrar” ([pricing](https://cursor.com/docs/models-and-pricing)).
- Mejor: chat en Composer **o** delegar al agente `ops-light` (ya pinneado a `composer-2.5`).

## Cómo invocarlo (usuario)

1. Preferido: selector de modelo → **Composer 2.5** (no Fast) → `/light <tarea>`.
2. Alternativa: en un chat caro, `/light` y pedí explícitamente *«delegá a ops-light»* (el padre lanza el subagente pinneado).
3. No uses `/light` + Opus/GPT “por si acaso”: es el anti-patrón que este comando evita.

## Input

Texto libre + opcional:

- `conflictos` | `doc` | `review` | `commit` | `push` | `pr`
- URL de PR o “diff vs develop”
- Base de merge si no es `origin/develop`

## Paso 0 — enrutar (obligatorio, 1 frase)

Clasificá:

| Señal | Acción |
|-------|--------|
| Conflictos / doc / review chica / commit / push / PR template | **LIGHT** → agente `ops-light` o seguir en Composer |
| Feature, capas, schema, pre-pr exhaustivo, decisión de negocio | **ESCALAR** → chat normal / `/pre-pr` / `/kickoff` |
| Crear o editar `.cursor/rules`, `.cursor/commands`, `.cursor/agents` (salvo copy trivial) | **ESCALAR** → chat normal |
| `.env`, `.env.example`, `src/config/**`, `AppConfigService`, claves/secretos/providers de entorno | **ESCALAR** → chat normal |

Si el chat padre es un modelo frontier **y** la tarea es LIGHT: primera respuesta =

`Usá Composer 2.5 o delegá a ops-light. No continúo el trabajo pesado aquí.`

…salvo que el usuario ya haya dicho “delegá a ops-light” → entonces **solo** invocar ese subagente y devolver su resumen.

## Ejecución LIGHT (caps)

- Diff/status del alcance; sin paseo por todo el repo.
- Sin leer arquitectura completa; sin checklist de `/pre-pr`.
- Sin subagentes anidados (excepto el único `ops-light` si el padre delega).
- Salida corta; veredicto primero.

### Sub-flujos

- **conflictos** — mecánico; incompatible → ESCALAR archivo.
- **doc** — plantilla `.cursor/commands/doc.md`; no inventar alcance.
- **review** — ≤5 hallazgos; si el diff es grande → “usar `/pre-pr`”. Aplicar `[no review]` de `review-pr.md` (renombres de contrato HTTP, backfill/cuidados de deploy): no van como hallazgo.
- **commit/push/pr** — solo con pedido explícito; tests del alcance si hay código de producto.

## Hard stops

- No force-push, no rewrite de historial, no migraciones a mano.
- No “aprovechar” para refactor no pedido.
- No abrir `/pre-pr` completo bajo `/light`.
- No crear/editar rules de desarrollo ni tocar env/config bajo `/light` (aunque el usuario lo pida embebido en un commit/doc).
