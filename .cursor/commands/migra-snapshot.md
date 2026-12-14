# Snapshot pre-migración / pre-seed

Antes de mergear o correr una migración / seed, entrega **siempre** queries de **antes** y **después** para la BD. Si además puede **borrar o invalidar datos**, agrega SQL de snapshot + orden de restore. **No ejecuta** queries ni `migration:run` salvo OK explícito del usuario.

## Input

- Migración(es) en el diff, path a `src/shared/infrastructure/migrations/*.ts`, y/o seeds tocados (`seeders/**`, `seed.ts`).
- Schema del proyecto: `atento` (salvo que el SQL diga otro).

## Pasos

1. Leer el `up()` de la migración y/o el seed cambiado.
2. Marcar operaciones de riesgo:

| Señal en SQL / seed | Riesgo |
|---------------------|--------|
| `ADD … NOT NULL` sin `DEFAULT` / sin backfill previo | Fallo o pérdida si hay filas |
| `DROP COLUMN` / `DROP TABLE` | Pérdida de datos |
| `ALTER … TYPE` / rename columna | Datos a transformar |
| `DELETE` / `TRUNCATE` / recrear PK | Wipe |
| Cambio de codes/shape en `PERMISSIONS_SEED` o `ROLES_SEED` | `role.granted_permissions` (jsonb) queda desfasado |
| Seed que no es solo “insert if missing” | Puede pisar filas |

3. Por cada tabla/columna en riesgo, generar SQL de snapshot (PostgreSQL).

### Plantillas (ajustar columnas al entity)

```sql
-- Snapshot genérico
SELECT * FROM atento."<tabla>" ORDER BY 1;

-- Roles / granted_permissions (caso frecuente)
SELECT id, name, area_code, granted_permissions, is_protected
FROM atento.role
ORDER BY name;

-- Permisos catálogo
SELECT code, name, area_code /* + columnas reales del entity */
FROM atento.permission
ORDER BY code;
```

4. Si el shape **cambia** (columna nueva NOT NULL, rename, type): decir qué hay que transformar al reinsertar; no inventar `INSERT` ciego.
5. Revisar si el diff cambia **reglas de dominio o DTO** sobre datos ya guardados (campos permitidos por categoría, valores de enum, longitudes, obligatorios). Si filas existentes quedarían inválidas (fallarían al editarse), generar query que las liste.
6. Generar siempre queries de **antes** y **después** (aunque no haga falta snapshot):

| Momento | Qué valida |
|---------|------------|
| Antes | Migración aún no registrada en `atento.migrations`; esquema actual de las columnas tocadas (`information_schema.columns`); conteo de filas de las tablas tocadas; filas que violarían las reglas nuevas |
| Después | Migración registrada; columnas con tipo / nullable / default esperados; mismo conteo de filas; filas inválidas = 0; datos del seed presentes (roles, permisos, áreas) |

```sql
-- Migración registrada
SELECT id, timestamp, name FROM atento.migrations ORDER BY id DESC LIMIT 5;

-- Esquema de columnas tocadas
SELECT column_name, data_type, is_nullable, column_default, character_maximum_length
FROM information_schema.columns
WHERE table_schema = 'atento' AND table_name = '<tabla>'
ORDER BY ordinal_position;
```

## Salida

```
### Riesgo
- tabla.columna — por qué (cita 1 línea del SQL/seed)

### Antes (correr antes del merge / migration:run)
```sql
…
```
Resultado esperado: …

### Después (correr tras migration:run / seed)
```sql
…
```
Resultado esperado: …

### Snapshot (correr ANTES)
```sql
…
```

### Orden
1. Snapshot → guardar resultado (cliente SQL / csv)
2. migration:run y/o seed (el usuario)
3. Reinsert / UPDATE según plantilla

### Restore (después)
- SQL sugerido o pasos si no es 1:1
- Si no se puede restore automático → decirlo

### No hacer
- No migration:run / seed / DELETE reales sin OK
```

## Hard stops

- No ejecutar SQL destructivo ni migraciones.
- No editar el archivo de migración.
- No asumir vacío en local/Railway: siempre proponer snapshot si hay filas posibles.
- Si solo hay `ADD nullable` / índice / FK sin wipe → decir “sin snapshot necesario” y listar por qué, pero **igual** entregar queries de antes y después.
- Si el `down()` borra columnas que después del deploy podrían tener datos → advertirlo (revert = pérdida).
