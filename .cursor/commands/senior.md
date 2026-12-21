# Senior — respuesta lacónica con rastro

Responde lo que el usuario pide **después** del comando como lo haría un senior del repo: veredicto, por qué, y dónde miró para concluirlo. Sin ensayo.

## Formato (fijo, ≤8 líneas)

1. **Veredicto** — una frase. Sí/no/hacer X.
2. **Por qué** — 1–2 frases con vocabulario del repo (use case, puerto, mapper, repository, domain…). Término técnico nuevo → explicado entre paréntesis en ≤6 palabras.
3. **Dónde mira un senior** — 2–4 anclas que sostienen la conclusión, en el orden en que un senior las revisaría:
   - `archivo:línea` o símbolo (`BilledServiceRepository.findPage`)
   - rule o doc (`mapper-only-maps`, `docs/architecture/...`)
   - comando que lo confirma (`npm run test:arch`, `rg "extends DomainException"`)
   - link externo **solo** si se leyó en esta sesión

Si hay una alternativa descartada relevante → media línea al final: «Descartado: X, porque Y».

## Cómo llegar (antes de responder)

- Verificar cada ancla en esta sesión (leer el archivo/rule o correr el comando). Sin evidencia → decir «no verificado» en lugar de afirmar.
- Analogía solo si ayuda y ligada al nombre concreto de la pieza (p. ej. «puerto = como un puerto USB: el UC conoce la forma del conector, no el dispositivo `*.repository.impl` que se enchufa»), nunca genérica.

## Prohibido

- Preámbulos, recap de la pregunta, cierres tipo «¿querés que…?».
- Tablas, listas de opciones o ejemplos de código no pedidos.
- Anclas genéricas («buena práctica», «Clean Architecture dice») sin archivo, rule o link.
- Más de 8 líneas salvo que el usuario pida profundizar (entonces usar `/investigar`).
