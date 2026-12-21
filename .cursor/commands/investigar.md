# Investigar

Investiga lo que el usuario pide **después** del comando. Primero clasifica el pedido (profundidad + fuente) leyendo el texto del prompt; después ejecuta solo lo que esa clase exige. No modifica código.

## Paso 0 — clasificar el prompt (obligatorio, 1 línea visible)

Leer el texto que acompaña a `/investigar` y decidir dos ejes:

**Profundidad**

| Señal en el prompt | Clase |
|---|---|
| «rápido», «solo dime», «existe…?», «dónde está…», pregunta sí/no, un símbolo concreto | **Simple** |
| «profundiza», «a fondo», «compara», «opciones», «por qué pasa», «diagnóstico», «impacto», varios archivos/capas | **Profunda** |
| Sin señal | **Simple** (escalar a profunda solo si la evidencia lo exige y avisarlo) |

**Fuente**

| Señal en el prompt | Clase |
|---|---|
| Símbolo, archivo, feature, endpoint, error del repo | **Interna** — código `src/`, `test/` |
| «convención», «cómo lo hacemos», «la doc», capas | **Doc** — `docs/architecture/`, `.cursor/rules/` |
| «industria», «buenas prácticas», librería/versión, NestJS/TypeORM/Postgres, error de terceros | **Externa** — web |
| Combina las anteriores | **Mixta** |

Primera línea de la respuesta:

`Investigación: <Simple|Profunda> · <Interna|Doc|Externa|Mixta> — <qué voy a mirar en una frase>`

Si el prompt admite dos lecturas que cambian el alcance → una pregunta corta y parar (`ask-before-deciding`).

## Ejecución por clase

- **Simple** — 1–3 búsquedas puntuales (`rg`, Glob, lectura de 1–2 archivos). Sin subagentes.
- **Profunda** — recorrer capas implicadas (puerto → impl → UC → controller → tests), gemelos del feature y rules aplicables. Subagente `explore` solo si hay >3 zonas del repo a barrer.
- **Doc** — citar la sección de `docs/architecture/` o la rule; si contradicen al código, decirlo.
- **Externa** — WebSearch/WebFetch y leer el link antes de citarlo (`evidence-before-claims`). Si la búsqueda falla o se rechaza → avisarlo en la respuesta, no rellenar de memoria. Contrastar siempre con lo que hace este repo.

## Salida

**Simple** (≤5 líneas):

1. Respuesta directa.
2. Evidencia: `archivo:línea` / símbolo / link leído.

**Profunda**:

1. **Conclusión** — 1–2 frases.
2. **Evidencia** — bullets con `archivo:línea` o link leído, cada uno con qué prueba.
3. **Choques** — solo si código, doc o fuente externa no coinciden.
4. **Opciones** — solo si el prompt las pidió o hay decisión pendiente; recomendación primero.
5. **No investigado** — lo que quedó fuera y por qué (si aplica).

## Hard stops

- No editar código, rules ni config; no commit.
- No afirmar «la industria hace X» sin link leído en esta sesión.
- No ampliar a profunda en silencio: si cambia la clase, decirlo en una línea.
