# Decisiones de diseño / Design decisions

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

El documento de decisiones de diseño **vive en el repositorio**, junto al código y las pruebas que lo respaldan, para que quien clone el código (personas o herramientas de IA) lo lea sin salir de él. Esta página es solo un índice.

**➡️ [docs/decisiones-de-diseno.md](https://github.com/jabrugger/laravel-firebird/blob/main/docs/decisiones-de-diseno.md)**

Reúne los puntos que suelen señalarse como defectos y que no lo son, o que son conocidos y se mantienen a propósito, con cómo se verificó cada uno. Antes de informar un defecto, comprobá si está ahí.

### Qué cubre

- **Falsos positivos:** `compileInsertGetId()` y la clave `id`; `escapeBinary()`; `NULL` en `upsert()`; detección de violaciones de unicidad y SQLSTATE; `causedByLostConnection()`; `performRollBack()`; enteros como texto y booleanos como entero; `whereLike()` sin indicador de mayúsculas; `whereDate()` con una fecha imposible en dialecto 1; `upsert()` con `null` y `bool` en la misma columna; el orden de las columnas de un índice compuesto.
- **Conocido y mantenido a propósito:** el `commit()` de una transacción PDO abierta antes de empezar la de Laravel; la copia de `transaction()`; `function_identifiers` y por qué no se endureció en un parche; la detección de versión; `insert()` por lote; el `upsert()` partido en lotes; las fechas con hora contra una `DATE`.
- **Previsto para la 4.1 (cambiaría código que hoy funciona):** identificadores en modo legado, `insertOrIgnoreUsing()` por posición, `change()` sin `default()`, `PDO::ATTR_CASE` y `column_case`, nombres de generadores con prefijo ([issues #9 a #13](https://github.com/jabrugger/laravel-firebird/milestone/1)).
- **Cobertura real:** qué prueba la CI y qué no, política de versiones, herramientas no adoptadas.

---

## 🇬🇧 English

The design-decisions document **lives in the repository**, next to the code and the tests that back it, so anyone cloning the code (people or AI tools) reads it without leaving it. This page is only an index.

**➡️ [docs/decisiones-de-diseno.md](https://github.com/jabrugger/laravel-firebird/blob/main/docs/decisiones-de-diseno.md)**

It lists the points often reported as defects that are not, or that are known and kept on purpose, with how each was checked. Before reporting a defect, check whether it is there.

### What it covers

- **Not defects:** `compileInsertGetId()` and the `id` key; `escapeBinary()`; `NULL` in `upsert()`; unique-violation detection and SQLSTATE; `causedByLostConnection()`; `performRollBack()`; integers as text and booleans as integers; `whereLike()` without a case flag; `whereDate()` with an impossible date in dialect 1; `upsert()` with `null` and `bool` in the same column; the column order of a composite index.
- **Known and kept on purpose:** the `commit()` of a PDO transaction opened before Laravel's begins; the copy of `transaction()`; `function_identifiers` and why it was not hardened in a patch; version detection; batch `insert()`; the chunked `upsert()`; date-time values against a `DATE`.
- **Planned for 4.1 (would change code that works today):** legacy-mode identifiers, positional `insertOrIgnoreUsing()`, `change()` without `default()`, `PDO::ATTR_CASE` and `column_case`, prefixed generator names ([issues #9 to #13](https://github.com/jabrugger/laravel-firebird/milestone/1)).
- **Actual coverage:** what CI tests and what it does not, versioning policy, tooling not adopted.
