# Sync permisos del escritorio

Actualiza los archivos de permisos del escritorio contra el catálogo real del proyecto. **Solo añade o quita** líneas; nunca cambia la estructura de los archivos.

## Input

- Fuente de verdad: `src/shared/infrastructure/database/seeders/permissions/**/*.seeder.ts` (+ `catalogs/permissions/**` para el `code`).
- Destino:
  - `%USERPROFILE%\Desktop\permisos.txt`
  - `%USERPROFILE%\Desktop\resultado-permisos-comercial-seed.txt`

## Pasos

1. Leer los seeders con búsqueda de solo lectura (`code`, `area`, `module`, `permission`). No ejecutar scripts.
2. Número de módulo = dígitos 2-3 del `code` (ej. `3050101` → `05`, `4020101` → `02`).
3. **`permisos.txt`** (lista `area | module | permission`):
   - Alcance: las áreas que ya están en el archivo + áreas de negocio nuevas del seed (hoy `comercial`, `parametros`). `admin` no se agrega salvo que el archivo ya lo tenga o el usuario lo pida.
   - Un bloque por módulo: `--- MODULE NN NOMBRE ---` y líneas `  area | module | permission`, en el orden del seed.
   - Añadir permisos/módulos que falten; quitar los que ya no existan en el seed.
4. **`resultado-permisos-comercial-seed.txt`** (reporte solo del área `comercial`):
   - Actualizar `Fecha` y `Rama` (rama actual).
   - `PARAMETROS FIJOS › MODULOS`: número real según el `code`.
   - `TOTAL PERMISOS COMERCIAL EN SEED`: total y conteo por módulo.
   - Secciones históricas (`CAMBIO …`, `REGLA DE COLAPSO`, `ACCIONES DESCARTADAS`) no se tocan.
5. Mostrar al usuario el resumen de diferencias (añadidos / quitados / corregidos por archivo).

## Salida

```
### permisos.txt
- añadidos: …
- quitados: …

### resultado-permisos-comercial-seed.txt
- corregidos: …
- sin cambios: …
```

## Hard stops

- No cambiar formato, encabezados, indentación ni orden de secciones existentes.
- No editar código del repo ni seeders bajo el pretexto de sincronizar.
- No commit, no push.
