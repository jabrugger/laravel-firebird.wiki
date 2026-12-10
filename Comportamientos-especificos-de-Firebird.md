# Comportamientos específicos de Firebird / Firebird-specific behavior

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

### Escritura de datos

- **`insert()` por lote**: Firebird no acepta `VALUES` de varias filas, así que cada fila es una sentencia, todas dentro de una transacción. El SQL se compila una vez y se reutiliza mientras las filas generen el mismo SQL; desde la v4.0.9 una fila con otros `DB::raw()` o parámetros tipados se compila aparte (antes se grababa el valor de la primera fila). Cada fila se prepara de nuevo, un costo conocido ([issue #7](https://github.com/jabrugger/laravel-firebird/issues/7)).
- **Prefijo de tablas (`prefix`)**: desde la v4.0.9 `upsert()`, `insertOrIgnoreUsing()`, `truncate()`, `dropIfExists()` y `dropAllTables()` aplican el prefijo una sola vez.
- **`insertOrIgnore`** inserta fila por fila dentro de una transacción e ignora las violaciones de cualquier constraint única. `insertOrIgnoreUsing` resuelve los índices únicos de la tabla y genera un `NOT EXISTS` por índice.
- **`firstOrCreate`/`createOrFirst`** funcionan ante condiciones de carrera (las violaciones de unicidad se convierten en `UniqueConstraintViolationException`). La detección se basa en el mensaje de Firebird, porque el SQLSTATE no distingue las violaciones de unicidad de las demás.
- **`upsert()`** se compila a `MERGE`. Los valores de la fuente derivada reciben un `CAST` tipado (Firebird no infiere los tipos de los parámetros en tablas derivadas); los textos de más de 8191 caracteres (límite de `VARCHAR` en UTF8) usan `CAST(? AS BLOB SUB_TYPE TEXT)`. Cada fila de la fuente es un `SELECT ... FROM RDB$DATABASE` y Firebird limita una sentencia a 256 contextos y 32.767 parámetros, así que **desde la v4.0.8 un `upsert()` grande se parte en varias sentencias `MERGE`** (hasta 200 filas y 30.000 parámetros cada una) dentro de una transacción; una llamada que cabe en una sola sentencia no cambia.
- **`truncate()`** emula `TRUNCATE` con `DELETE FROM` y reinicia los generadores y las columnas identity (sin tocar un generador compartido con otras tablas).
- **`update`/`delete` con joins** ubican las filas destino mediante `RDB$DB_KEY`.
- **Las listas `IN` de más de 1499 elementos** se dividen automáticamente en varios grupos `IN`.
- **Fechas con hora contra columnas `DATE`**: ver [Fechas](Fechas).

### Consultas

- **`whereLike`** sigue el comportamiento de la base: `LIKE` respeta la collation de la columna (no fuerza `UPPER()`, que rompería los índices e ignoraría la collation elegida). Para una búsqueda insensible a mayúsculas y acentos, definir la columna con una collation CI/AI (p. ej. `UNICODE_CI` / `UNICODE_CI_AI`).
- **`whereDate()`/`whereTime()` en dialecto 1** comparan año, mes y día (o la hora) como números extraídos; un valor de fecha y hora se reduce a la parte que corresponde, los segundos fraccionarios se truncan y una expresión (`DB::raw()`) pasa por la misma fórmula (v4.0.9).
- **`avg()` en dialecto 1** devuelve un entero (`floor`) y respeta `distinct()`.
- **`exists()`** mantiene los parámetros alineados con el SQL generado, incluso con `union`, y respeta `limit()` y `offset()` (v4.0.9; con `join()` sin `select()`, desde la v4.0.10).
- **`delete()` y `update()`** respetan `orderBy()`, `limit()` y `offset()` con `ORDER BY ... ROWS` (v4.0.11; antes afectaban todas las filas del `where`). `updateOrInsert()` actualiza una sola fila, como en los demás motores.
- **Operadores bit a bit** (`where('flags', '&', 4)`, también en `having()`) se traducen a `BIN_AND`, `BIN_OR`, `BIN_XOR`, `BIN_SHL` y `BIN_SHR`; la condición se cumple si el resultado no es cero (v4.0.11).
- **`whereRowValues()`** con `=` o `<>` se compara columna por columna (v4.0.11).
- **`orderByRandom()`** ignora la semilla.
- **`DB::escape($valor, binary: true)`** genera un literal hexadecimal `x'...'`.
- **`db:show` / `db:monitor`** informan las conexiones abiertas mediante `MON$ATTACHMENTS`.

### Esquema

- **`->change()`** inspecciona la definición actual de la columna y omite el `ALTER TYPE` o los cambios de nulabilidad redundantes: una migración que solo cambia el `default` no dispara `ALTER TYPE` (que Firebird rechaza en varias conversiones). Sin una conexión inspeccionable se emiten todas las sentencias (semántica estándar de Laravel de redefinición completa). Un cambio a `timestamp()->useCurrent()` se aplica con `SET DEFAULT`; los tipos `text` (`BLOB`) y `double` ya no generan un `ALTER TYPE` que Firebird rechace (v4.0.10); un cambio a `enum()` lanza una excepción (ver [Limitaciones](Limitaciones-conocidas)).
- **`hasTable()` y `dropIfExists()`** ven también las tablas temporales globales (v4.0.9).
- **`dropAllTables`/`dropAllViews`** usan el nombre real del catálogo (con la caja preservada), por lo que funcionan tanto con tablas en minúsculas (creadas con comillas) como en mayúsculas (legadas, creadas sin comillas). Lo mismo vale para los nombres de las claves foráneas que `dropAllTables` borra antes que las tablas.
- **`->from(n)` / `->startingValue(n)`** en columnas autoincrementales: en servidores con identity, `ALTER ... RESTART WITH` (con el ajuste del desfase de uno de Firebird 3, donde `RESTART WITH n` genera `n+1`); en el camino legado, `SET GENERATOR ... TO n-1`. El primer valor generado es siempre `n`, en cualquier versión.
- **`tinyText()`** pasa a `VARCHAR(255)` y **`year()`** pasa a `INTEGER`.
- **Introspección**: `Schema::getViews()` devuelve vistas con definiciones de cualquier largo (v4.0.6) y `getColumns()` informa las columnas calculadas con `generation` virtual.

### Enteros en columnas `DECIMAL`/`NUMERIC` con escala

`pdo_firebird` aplica una escala equivocada cuando un entero se enlaza con `PDO::PARAM_INT` (p. ej., `40` pasa a `0.40` en un `DECIMAL(5,2)`). El driver sobrescribe `bindValues()` para enlazar los enteros como texto (`PARAM_STR`), que Firebird convierte con la escala correcta. Vale para cualquier columna; los enteros normales, los `where` y los booleanos siguen correctos.

### Transacciones y autocommit

`pdo_firebird` en autocommit graba cada comando al instante (un rollback no desharía nada); por eso el driver desactiva el autocommit al abrir la transacción y lo reactiva cuando termina la transacción externa (commit o rollback).

En `DB::transaction(fn …)`, el autocommit vuelve **justo después del commit**, antes de los callbacks "después del commit" (`DB::afterCommit`, jobs y eventos con `afterCommit`): antes de la v4.0.2 volvía recién después de ellos y cualquier comando dentro de un callback fallaba con `-901 invalid transaction handle (expecting explicit transaction start)`.

Los savepoints (transacciones anidadas), el rollback y el reintento ante conflicto (`DB::transaction($fn, $intentos)`) siguen como antes, cubiertos en `tests/TransactionTest.php`, verificando por una segunda conexión lo que realmente se grabó.

Cuando algo falla (v4.0.9): si falla el rollback de un *savepoint*, la transacción externa sigue activa; restaurar el autocommit después de un error nunca tapa el error original; si falla el inicio de una transacción, el autocommit vuelve. Los conflictos de actualización y de bloqueo de Firebird (`update conflicts with concurrent update`, `lock conflict on no wait transaction`, `lock time-out on wait transaction`) cuentan como errores de concurrencia, así que `DB::transaction($fn, $intentos)` los reintenta aunque `pdo_firebird` informe `SQLSTATE[HY000]`.

`transaction()` copia el algoritmo de la de Laravel (la única diferencia es el orden del autocommit): se revisa en cada actualización de Laravel ([issue #5](https://github.com/jabrugger/laravel-firebird/issues/5)).

---

## 🇬🇧 English

### Writing data

- **Batch `insert()`**: Firebird has no multi-row `VALUES`, so each row is one statement, all inside a transaction. The SQL is compiled once and reused while rows produce the same SQL; since v4.0.9 a row with other `DB::raw()` values or typed parameters is compiled on its own (it used to store the first row's value). Each row is prepared again, a known cost ([issue #7](https://github.com/jabrugger/laravel-firebird/issues/7)).
- **Table prefix (`prefix`)**: since v4.0.9 `upsert()`, `insertOrIgnoreUsing()`, `truncate()`, `dropIfExists()` and `dropAllTables()` apply the prefix exactly once.
- **`insertOrIgnore`** inserts row by row inside a transaction and ignores violations of any unique constraint. `insertOrIgnoreUsing` resolves the table's unique indexes and generates one `NOT EXISTS` per index.
- **`firstOrCreate`/`createOrFirst`** work under race conditions (unique violations become `UniqueConstraintViolationException`). Detection relies on Firebird's message, because the SQLSTATE cannot tell unique violations from the others.
- **`upsert()`** compiles to `MERGE`. Derived-source values get a typed `CAST` (Firebird does not infer parameter types in derived tables); texts over 8191 characters (the `VARCHAR` limit in UTF8) use `CAST(? AS BLOB SUB_TYPE TEXT)`. Each source row is a `SELECT ... FROM RDB$DATABASE` and Firebird limits a statement to 256 contexts and 32,767 parameters, so **since v4.0.8 a large `upsert()` is split into several `MERGE` statements** (up to 200 rows and 30,000 parameters each) inside one transaction; a call that fits in one statement is unchanged.
- **`truncate()`** emulates `TRUNCATE` with `DELETE FROM` and resets generators and identity columns (without touching a generator shared with other tables).
- **Joined `update`/`delete`** locate the target rows through `RDB$DB_KEY`.
- **`IN` lists over 1499 items** are split automatically into several `IN` groups.
- **Date-time values against `DATE` columns**: see [Dates](Fechas).

### Queries

- **`whereLike`** follows the database: `LIKE` honors the column collation (it does not force `UPPER()`, which would defeat indexes and ignore the chosen collation). For a case- and accent-insensitive search, define the column with a CI/AI collation (e.g. `UNICODE_CI` / `UNICODE_CI_AI`).
- **`whereDate()`/`whereTime()` in dialect 1** compare year, month and day (or the time) as extracted numbers; a date-time value is reduced to the relevant part, fractional seconds are truncated and an expression (`DB::raw()`) goes through the same formula (v4.0.9).
- **`avg()` in dialect 1** returns an integer (`floor`) and honors `distinct()`.
- **`exists()`** keeps its parameters aligned with the generated SQL, even with `union`, and honors `limit()` and `offset()` (v4.0.9; with a `join()` and no `select()`, since v4.0.10).
- **`delete()` and `update()`** honor `orderBy()`, `limit()` and `offset()` through `ORDER BY ... ROWS` (v4.0.11; they used to affect every matching row). `updateOrInsert()` updates a single row, as on other databases.
- **Bitwise operators** (`where('flags', '&', 4)`, also in `having()`) become `BIN_AND`, `BIN_OR`, `BIN_XOR`, `BIN_SHL` and `BIN_SHR`; the condition holds when the result is not zero (v4.0.11).
- **`whereRowValues()`** with `=` or `<>` is compared column by column (v4.0.11).
- **`orderByRandom()`** ignores the seed.
- **`DB::escape($value, binary: true)`** produces a hexadecimal literal `x'...'`.
- **`db:show` / `db:monitor`** report open connections through `MON$ATTACHMENTS`.

### Schema

- **`->change()`** inspects the column's current definition and skips redundant `ALTER TYPE` or nullability changes: a migration that only changes the `default` does not trigger `ALTER TYPE` (which Firebird rejects for several conversions). Without an inspectable connection every statement is emitted (standard Laravel full-redefinition semantics). A change to `timestamp()->useCurrent()` is applied with `SET DEFAULT`; `text` (`BLOB`) and `double` columns no longer emit an `ALTER TYPE` that Firebird rejects (v4.0.10); a change to `enum()` throws (see [Limitations](Limitaciones-conocidas)).
- **`hasTable()` and `dropIfExists()`** also see global temporary tables (v4.0.9).
- **`dropAllTables`/`dropAllViews`** use the real catalog name (case preserved), so they work with lowercase tables (created quoted) and uppercase ones (legacy, created unquoted). The same applies to the foreign key names that `dropAllTables` drops before the tables.
- **`->from(n)` / `->startingValue(n)`** on auto-increment columns: on identity servers, `ALTER ... RESTART WITH` (adjusting for Firebird 3's off-by-one, where `RESTART WITH n` generates `n+1`); on the legacy path, `SET GENERATOR ... TO n-1`. The first generated value is always `n`, on any version.
- **`tinyText()`** becomes `VARCHAR(255)` and **`year()`** becomes `INTEGER`.
- **Introspection**: `Schema::getViews()` returns views with definitions of any length (v4.0.6) and `getColumns()` reports computed columns with a virtual `generation`.

### Integers into `DECIMAL`/`NUMERIC` columns with a scale

`pdo_firebird` applies the wrong scale when an integer is bound with `PDO::PARAM_INT` (e.g., `40` becomes `0.40` in a `DECIMAL(5,2)`). The driver overrides `bindValues()` to bind integers as text (`PARAM_STR`), which Firebird converts with the right scale. It applies to any column; plain integers, `where` clauses and booleans stay correct.

### Transactions and autocommit

`pdo_firebird` in autocommit commits every statement immediately (a rollback would undo nothing); so the driver disables autocommit when the transaction opens and re-enables it when the outermost transaction ends (commit or rollback).

In `DB::transaction(fn …)`, autocommit comes back **right after the commit**, before the "after commit" callbacks (`DB::afterCommit`, jobs and events with `afterCommit`): before v4.0.2 it came back only after them, and any statement inside a callback failed with `-901 invalid transaction handle (expecting explicit transaction start)`.

Savepoints (nested transactions), rollback and conflict retry (`DB::transaction($fn, $attempts)`) work as before, covered in `tests/TransactionTest.php`, checking through a second connection what was really stored.

When something fails (v4.0.9): a failed savepoint rollback keeps the outer transaction active; restoring autocommit after an error never hides the original error; a failed begin restores autocommit. Firebird's update-conflict and lock errors count as concurrency errors, so `DB::transaction($fn, $attempts)` retries them even when `pdo_firebird` reports `SQLSTATE[HY000]`.

`transaction()` copies Laravel's algorithm (the only difference is the autocommit order): it is reviewed on every Laravel upgrade ([issue #5](https://github.com/jabrugger/laravel-firebird/issues/5)).
