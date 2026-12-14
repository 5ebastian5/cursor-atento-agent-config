# Fill — datos de prueba para la tarea en curso (solo BD local)

Genera y (con OK) ejecuta un SQL de datos de prueba que cubra **todos los casos** de los endpoints del cambio actual (diff de la rama vs base), para probarlos en Swagger.

## Input

- Diff de la rama (el agente lo obtiene vs `origin/develop` o la rama padre del stack).
- Opcional: endpoints / casos concretos a cubrir.

## Pasos (en orden)

1. **Alcance:** del diff, listar endpoints nuevos/modificados y las tablas que leen o escriben (incluidas las de FK obligatorias).
2. **Esquema real:** leer cada `*.entity.ts` involucrado: columnas, `nullable`, longitudes (`varchar(n)`), defaults, enums de dominio (valores persistidos), `UNIQUE` y FK.
3. **Datos existentes:** consultar la BD local para FK que no se inventan (empleados, `identity_type`, países, etc.). Si falta data lookup → proponer `npm run seed`. Si falta un empleado con login (proveedor de identidad) → **parar y preguntar**; no se crea a mano.
4. **Matriz de casos:** tabla caso → dato → resultado esperado. Mínimo: camino feliz, hijos inactivos, padre sin hijos activos, padre inactivo, paginación (`> limit` padres), `search`, y cada error del contrato (404, 409, 400) que dependa de datos.
5. **SQL:** archivo `fill-<feature>.local.sql` en la raíz del repo:
   - UUID v4 **reales** generados con `crypto.randomUUID()` (nunca ids con patrón inventado).
   - Nombres con prefijo `QA ` (respetando longitudes) para reconocer y buscar los datos.
   - Idempotente: `INSERT … ON CONFLICT (id) DO NOTHING`, en orden de FK (padres antes que hijos).
   - Al final, bloque de limpieza comentado con `DELETE` por **ids explícitos**, en orden inverso de FK.
   - Agregar el archivo a `.git/info/exclude`.
6. **Confirmar:** mostrar la matriz y preguntar **¿Lo ejecuto en la BD local?**
7. **Ejecutar (solo con OK):** runner temporal en `%TEMP%` con el `pg` del repo, leyendo `.env` sin imprimir credenciales; abortar si `DB_HOST` no es `localhost`/`127.0.0.1`. Borrar el runner al terminar.
8. **Salida:** conteo insertado por tabla + tabla de ids útiles para Swagger (qué id prueba qué caso).

## Hard stops

- Nunca ejecutar contra una BD que no sea local.
- No crear seeders en `src/`, no tocar migraciones, no commit/push.
- No inventar valores de enum ni FK: salen del código o de la BD.
- No imprimir contraseñas ni `DATABASE_URL` completo.
