# Limitaciones conocidas / Known limitations

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

- La caja de los nombres de columna del resultado depende de `column_case` (por defecto `natural`: tal como la devuelve Firebird). Con `lower` todos vuelven en minúsculas, incluidos los alias entrecomillados. Ver [Identificadores, caja y comillas](Identificadores-caja-y-comillas).
- `disableForeignKeyConstraints()`/`enableForeignKeyConstraints()` no hacen nada (Firebird no tiene un interruptor de FK por conexión). `dropAllTables()` elimina las FK antes que las tablas.
- Las operaciones JSON (`whereJsonContains`, selectores `->`) no están soportadas; las columnas `json()` pasan a `BLOB SUB_TYPE TEXT`.
- `Schema::rename()` (renombrar tabla) y `renameIndex()` no están soportados por Firebird: ambos lanzan una excepción (en lugar del no-op silencioso del framework para los métodos ausentes).
- La opción `isolation_level` de la conexión no está soportada (en Firebird el aislamiento es por transacción; `pdo_firebird` solo expone control desde PHP 8.4).
- `schema:dump` no está soportado (requeriría `isql`/`gbak` en el host).
- `sharedLock()`/`lock(false)` lanza `RuntimeException`: Firebird solo tiene bloqueo exclusivo de fila (`WITH LOCK`); ignorarlo en silencio quitaría la garantía de concurrencia pedida. Usar `lockForUpdate()`.
- En servidores 2.5, volver `NOT NULL` una columna con `->change()` escribe el indicador directamente en la tabla de sistema y **no valida las filas existentes**: los NULL ya grabados permanecen y solo aparecen tras un ciclo de backup/restore. Hay que asegurarse de que la columna no tenga NULL antes de modificarla.
- Las columnas booleanas legadas (`CHAR(1)` creadas por versiones viejas del driver) siguen funcionando para `insert`/`where` con `'0'`/`'1'`; pero en un servidor 3+, `upsert()` con un `bool` de PHP castea la fuente como `BOOLEAN`: para columnas `CHAR(1)` legadas hay que pasar `'0'`/`'1'` (o enteros) en el `upsert`.
- `orderByRandom()` ignora la semilla.
- `whereRowValues()` con `<`, `>`, `<=` o `>=` lanza una excepción: Firebird no tiene constructores de fila y un orden lexicográfico necesitaría repetir parámetros. Con `=` y `<>` funciona.
- `->change()` no puede cambiar `charset()` ni `collation()`: Firebird no los acepta en `ALTER ... TYPE`. Hay que crear una columna nueva y copiar los datos.
- Las constraints CHECK no tienen nombre automático (Laravel no trae un `$table->check()` nativo); el único CHECK que se emite es el que lleva `enum()` en línea.
- El cliente `fbclient` debe ser compatible con el servidor: un cliente 3.0 contra un servidor 4+/5 falla (`-204 Data type unknown`) al leer tipos nuevos (`TIMESTAMP WITH TIME ZONE`, `DECFLOAT`, `INT128`) o un `CURRENT_TIMESTAMP` crudo.
- En dialecto 3 con Firebird 4 o 5, el servidor devuelve como `INT128` la suma (`sum()`) de una columna `BIGINT` o `DECIMAL`/`NUMERIC` de 10 dígitos o más, y `pdo_firebird` no sabe leerlo (`-204 Data type unknown`). **Desde la 4.0.12 se resuelve solo:** al conectar el driver ejecuta `SET BIND OF INT128 TO VARCHAR(50)` y la suma llega como texto exacto (`'4.50'`); se cambia o se apaga con la opción `bind_int128` ([Configuración de la conexión](Configuracion-de-la-conexion)). En la 4.0.11 o anteriores, o con `bind_int128` en `false`, hay que castear en la consulta, por ejemplo `cast(sum(col) as numeric(18,2))`. Verificado con Firebird 5.0.3; con `INTEGER`, `DECIMAL(9,n)` y `DOUBLE PRECISION` nunca fallaba. La opción `DataTypeCompatibility = 3.0` del servidor está documentada por Firebird para los clientes viejos, pero **no la verificamos** acá.
- En dialecto 1, `avg()` devuelve el promedio truncado a entero (`floor`), también sobre columnas decimales o `DOUBLE PRECISION`: el promedio de 1,5 y 3 da 2, no 2,25. Es una decisión heredada del conector de Benson; en dialecto 3 devuelve el valor completo.
- `->first()` y `->after()` en una migración se ignoran sin avisar (la columna queda al final), y `useIndex()`/`forceIndex()` no emiten nada.
- Un **texto** con hora en una columna `DATE` falla (comportamiento de Firebird); los objetos de fecha sí funcionan. Ver [Fechas](Fechas).
- Si el nombre de una columna viene de datos del usuario, `function_identifiers` en `true` permite que pase una subconsulta: ver [Configuración de la conexión](Configuracion-de-la-conexion). Con `quote_identifiers` en `false` (modo legado) los identificadores salen sin comillas aunque `function_identifiers` sea `false`; se revisa para la 4.1 ([issue #9](https://github.com/jabrugger/laravel-firebird/issues/9)).
- `->change()` a `enum()` no está soportado y lanza una excepción: Firebird no cambia el tipo junto con su `CHECK`. Cambiá la columna a texto y agregá el `CHECK` con una sentencia cruda.
- `->change()` sin `default()` conserva el valor por defecto anterior (Laravel lo quitaría); se revisa para la 4.1 ([issue #11](https://github.com/jabrugger/laravel-firebird/issues/11)).
- `insertOrIgnoreUsing()` empareja las columnas de la subconsulta por nombre, no por posición: si la subconsulta usa otros nombres, falla con `Column unknown`; se revisa para la 4.1 ([issue #10](https://github.com/jabrugger/laravel-firebird/issues/10)).
- `PDO::ATTR_CASE` en `options` se ignora (manda `column_case`) y un valor inválido de `column_case` cae en `natural`; se revisa para la 4.1 ([issue #12](https://github.com/jabrugger/laravel-firebird/issues/12)).
- `exists()` con `limit()`/`offset()`, `join()` sin `select()` y además `union` o `distinct()` falla porque la tabla derivada repite columnas: indicá un `select()` explícito.
- En Firebird 2.5 o dialecto 1, los generadores y triggers del autoincremento no llevan el prefijo de tablas: dos prefijos en la misma base chocan ([issue #13](https://github.com/jabrugger/laravel-firebird/issues/13), 4.1).
- Firebird 2.5 y PHP 8.2 están declarados pero **no se prueban** en la CI ([issue #4](https://github.com/jabrugger/laravel-firebird/issues/4)); el dialecto 1 solo se prueba en local ([issue #3](https://github.com/jabrugger/laravel-firebird/issues/3)).

---

## 🇬🇧 English

- The case of result column names depends on `column_case` (default `natural`: as Firebird returns them). With `lower` every name comes back lowercase, including quoted aliases. See [Identifiers, case and quoting](Identificadores-caja-y-comillas).
- `disableForeignKeyConstraints()`/`enableForeignKeyConstraints()` do nothing (Firebird has no per-connection FK switch). `dropAllTables()` drops foreign keys before tables.
- JSON operations (`whereJsonContains`, `->` selectors) are not supported; `json()` columns become `BLOB SUB_TYPE TEXT`.
- `Schema::rename()` (rename table) and `renameIndex()` are not supported by Firebird: both throw an exception (instead of the framework's silent no-op for missing methods).
- The connection's `isolation_level` option is not supported (in Firebird isolation is per transaction; `pdo_firebird` only exposes control from PHP 8.4).
- `schema:dump` is not supported (it would need `isql`/`gbak` on the host).
- `sharedLock()`/`lock(false)` throws a `RuntimeException`: Firebird only has an exclusive row lock (`WITH LOCK`); silently ignoring it would drop the requested concurrency guarantee. Use `lockForUpdate()`.
- On 2.5 servers, making a column `NOT NULL` with `->change()` writes the flag directly into the system table and **does not validate existing rows**: NULLs already stored remain and only show up after a backup/restore cycle. Make sure the column has no NULLs before changing it.
- Legacy boolean columns (`CHAR(1)` created by old driver versions) keep working for `insert`/`where` with `'0'`/`'1'`; but on a 3+ server, `upsert()` with a PHP `bool` casts the source as `BOOLEAN`: for legacy `CHAR(1)` columns pass `'0'`/`'1'` (or integers) in the `upsert`.
- `orderByRandom()` ignores the seed.
- `whereRowValues()` with `<`, `>`, `<=` or `>=` throws an exception: Firebird has no row constructors and a lexicographic comparison would need repeated parameters. `=` and `<>` work.
- `->change()` cannot change `charset()` or `collation()`: Firebird rejects them in `ALTER ... TYPE`. Add a new column and copy the data instead.
- CHECK constraints have no automatic name (Laravel has no native `$table->check()`); the only CHECK emitted is the one carried by an inline `enum()`.
- The `fbclient` library must be compatible with the server: a 3.0 client against a 4+/5 server fails (`-204 Data type unknown`) when reading new types (`TIMESTAMP WITH TIME ZONE`, `DECFLOAT`, `INT128`) or a raw `CURRENT_TIMESTAMP`.
- In dialect 3 on Firebird 4 or 5, the server returns the sum (`sum()`) of a `BIGINT` or a `DECIMAL`/`NUMERIC` column with 10 or more digits as `INT128`, and `pdo_firebird` cannot read it (`-204 Data type unknown`). **Since 4.0.12 it is handled automatically:** on connect the driver runs `SET BIND OF INT128 TO VARCHAR(50)` and the sum arrives as exact text (`'4.50'`); change or turn it off with the `bind_int128` option ([Connection configuration](Configuracion-de-la-conexion)). On 4.0.11 or earlier, or with `bind_int128` set to `false`, cast in the query, for example `cast(sum(col) as numeric(18,2))`. Verified on Firebird 5.0.3; `INTEGER`, `DECIMAL(9,n)` and `DOUBLE PRECISION` never failed. The server-side `DataTypeCompatibility = 3.0` setting is documented by Firebird for old clients, but we have **not verified** it here.
- In dialect 1, `avg()` returns the average truncated to an integer (`floor`), also over decimal or `DOUBLE PRECISION` columns: the average of 1.5 and 3 is 2, not 2.25. It is a behavior inherited from Benson's connector; dialect 3 returns the full value.
- `->first()` and `->after()` in a migration are silently ignored (the column ends up last), and `useIndex()`/`forceIndex()` emit nothing.
- A date-time **string** in a `DATE` column fails (Firebird behavior); date objects do work. See [Dates](Fechas).
- If a column name comes from user input, `function_identifiers` on (the default) lets a subquery through: see [Connection configuration](Configuracion-de-la-conexion). With `quote_identifiers` off (legacy mode) identifiers are emitted unquoted even if `function_identifiers` is off; under review for 4.1 ([issue #9](https://github.com/jabrugger/laravel-firebird/issues/9)).
- `->change()` to `enum()` is not supported and throws: Firebird cannot alter the type together with its `CHECK`. Change the column to a string and add the `CHECK` with a raw statement.
- `->change()` without `default()` keeps the previous default (Laravel would drop it); under review for 4.1 ([issue #11](https://github.com/jabrugger/laravel-firebird/issues/11)).
- `insertOrIgnoreUsing()` maps subquery columns by name, not by position: a subquery with other names fails with `Column unknown`; under review for 4.1 ([issue #10](https://github.com/jabrugger/laravel-firebird/issues/10)).
- `PDO::ATTR_CASE` in `options` is ignored (`column_case` wins) and an invalid `column_case` value falls back to `natural`; under review for 4.1 ([issue #12](https://github.com/jabrugger/laravel-firebird/issues/12)).
- `exists()` with `limit()`/`offset()`, a `join()` without `select()` and also `union` or `distinct()` fails because the derived table repeats columns: use an explicit `select()`.
- On Firebird 2.5 or dialect 1, auto-increment generators and triggers omit the table prefix: two prefixes in one database collide ([issue #13](https://github.com/jabrugger/laravel-firebird/issues/13), 4.1).
- Firebird 2.5 and PHP 8.2 are declared but **not tested** in CI ([issue #4](https://github.com/jabrugger/laravel-firebird/issues/4)); dialect 1 is only tested locally ([issue #3](https://github.com/jabrugger/laravel-firebird/issues/3)).
