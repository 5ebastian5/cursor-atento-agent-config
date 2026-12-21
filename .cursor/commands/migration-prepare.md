# Preparar entorno para `migration:generate`

Deja la BD local al día con las migraciones del repo para que el usuario **solo** tenga que correr `migration:generate`. No genera ni edita migraciones.

## Input

- Opcional: nombre sugerido del archivo a generar (ej. `CreateSaleDocumentRequest`).
- Default path: `src/shared/infrastructure/migrations/<Nombre>`.

## Pasos (obligatorio, en orden)

1. Confirmar que hay cambio de entity ORM pendiente de migrar (diff / working tree). Si no hay entity nueva/tocada → avisar y parar.
2. Listar las últimas migraciones en disco (`src/shared/infrastructure/migrations/*.ts`) y el timestamp más alto.
3. Ejecutar:
   ```bash
   npm run db:ensure-schema
   npm run migration:run
   npm run migration:show
   ```
4. Interpretar `migration:show`:
   - Si queda alguna **pendiente** tras el `run` → reportar conflicto (timestamp, SQL fallido, BD desfasada) y **parar**. No inventar fix de migración.
   - Si todas aplicadas → entorno OK.
5. Responder breve en español con:
   - Estado: N migraciones en disco / aplicadas / pendientes.
   - Comando exacto para que el usuario genere (él lo corre):
     ```bash
     npm run migration:generate -- src/shared/infrastructure/migrations/<Nombre>
     ```
   - Recordatorio: no escribir SQL a mano; revisar el archivo generado después.

## Hard stops

- **No** `migration:generate` (lo corre el usuario).
- **No** crear ni editar archivos en `migrations/`.
- **No** `migration:revert` salvo pedido explícito.
- **No** commit / push.
