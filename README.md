# cursor-atento-agent-config

Configuración local de Cursor para el trabajo en **atento-backend-v2**: rules, slash commands y agents.

## Contenido

```
.cursor/
  agents/     # p. ej. ops-light
  commands/   # /pre-pr, /light, /kickoff, …
  rules/      # invariantes del repo (*.mdc)
```

## Uso

Copiá (o enlazá) la carpeta `.cursor/` a la raíz de un clone de `atento-backend-v2`.

No incluye el código del backend ni secrets (`.env`, keys).
