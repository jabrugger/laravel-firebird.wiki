# Relación con el repositorio de Benson / Relationship with Benson's repository

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

### Origen

Cadena de origen: [`jacquestvanzuydam/laravel-firebird`](https://github.com/jacquestvanzuydam/laravel-firebird) → [`harrygulliford/laravel-firebird`](https://github.com/harrygulliford/laravel-firebird) → [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird) → este repositorio.

Este driver se basa en el fork de **Alexandre Benson Smith** (paquete `benson/laravel-firebird`, [Thor Software](https://thorsoftware.com.br)), que aporta la base y gran parte de sus funcionalidades. **`dasu/laravel-firebird` es un fork mantenido con correcciones propias del driver, pruebas de regresión y documentación en español e inglés.** El espacio de nombres PHP sigue siendo `Benson\LaravelFirebird`.

### Apoyar el proyecto

Si este driver te sirve, podés apoyar a cualquiera de las personas que lo hicieron posible:

- **Jacques van Zuydam** ([@jacquestvanzuydam](https://github.com/jacquestvanzuydam)) — creó el paquete original en 2015, para Laravel 5.
- **Harry Gulliford** ([@harrygulliford](https://github.com/harrygulliford), [harrygulliford.com](https://harrygulliford.com)) — lo mantiene desde 2019 y lo publicó en Packagist, con más de veinte versiones hasta Laravel 13.
- **Alexandre Benson Smith** ([@bensonsbc](https://github.com/bensonsbc)) — su fork es la base de este y, según su documentación, llevó la paridad funcional estimada con los drivers oficiales de ~51 % a ~96 %. 💜 **[GitHub Sponsors](https://github.com/sponsors/bensonsbc)**.
- **[@jabrugger](https://github.com/jabrugger)** — mantiene este fork: correcciones, pruebas de regresión, CI y documentación en español e inglés.

Sólo Benson tiene GitHub Sponsors habilitado; a los demás se los puede contactar por su perfil.

### Qué cambia respecto del repositorio de Benson

Este fork mantiene correcciones y mejoras del código, con pruebas de regresión y versiones propias en Packagist. Las mejoras de aplicación general se proponen también a [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird) como *pull requests*; mientras se revisan, ya están incorporadas en la rama `main` de este repositorio, que reúne los arreglos sobre la `4.x` de Benson más lo propio de este fork (documentación en español e inglés, nombre del paquete, matriz de CI).

El **estado de cada pull request** (abierto, integrado, cerrado) se sigue en el [issue #8](https://github.com/jabrugger/laravel-firebird/issues/8). Lo propuesto hasta ahora:

| PR | Qué hace |
| --- | --- |
| [#3](https://github.com/bensonsbc/laravel-firebird/pull/3) | Actualiza tres pruebas que esperaban nombres de columna en minúsculas y documenta `column_case`. |
| [#4](https://github.com/bensonsbc/laravel-firebird/pull/4) | La introspección de esquema fallaba en dialecto 1 (los alias de metadatos vuelven en mayúsculas). |
| [#5](https://github.com/bensonsbc/laravel-firebird/pull/5) | `truncate()` ya no pone en cero un generador compartido con otras tablas, ni `dropAllTables()` intenta borrarlo. |
| [#6](https://github.com/bensonsbc/laravel-firebird/pull/6) | Opción `function_identifiers` para entrecomillar siempre los identificadores. |
| [#7](https://github.com/bensonsbc/laravel-firebird/pull/7) | PHP 8.5 en la matriz de CI. |
| [#8](https://github.com/bensonsbc/laravel-firebird/pull/8) | Validación del DSN (rechaza `;` y caracteres de control) y pruebas de fallas de `commit()`. |
| [#9](https://github.com/bensonsbc/laravel-firebird/pull/9) | Restaura autocommit antes de ejecutar callbacks y eventos de un commit manual. |
| [#10](https://github.com/bensonsbc/laravel-firebird/pull/10) | Mantiene los parámetros de `exists()` alineados con su SQL, incluyendo unions. |
| [#11](https://github.com/bensonsbc/laravel-firebird/pull/11) | Permite expresiones SQL en los valores de origen de `upsert()`. |
| [#12](https://github.com/bensonsbc/laravel-firebird/pull/12) | `dropAllTables()` con claves foráneas legacy (nombres en mayúsculas o mixtos). |
| [#13](https://github.com/bensonsbc/laravel-firebird/pull/13) | `avg(distinct)` conserva el `distinct` en dialecto 1. |
| [#14](https://github.com/bensonsbc/laravel-firebird/pull/14) | `whereDate()` ignora la hora en dialecto 1. |
| [#15](https://github.com/bensonsbc/laravel-firebird/pull/15) | `getViews()` con vistas de más de 8.191 caracteres. |
| [#16](https://github.com/bensonsbc/laravel-firebird/pull/16) | Columnas calculadas informadas como `generation` virtual en la introspección. |
| [#17](https://github.com/bensonsbc/laravel-firebird/pull/17) | Objetos de fecha con hora contra columnas `DATE` en dialecto 3. |
| [#18](https://github.com/bensonsbc/laravel-firebird/pull/18) | `upsert()` partido en lotes (límite de 256 contextos por sentencia). |
| [#19](https://github.com/bensonsbc/laravel-firebird/pull/19) | `insert()` por lote: una fila no reutiliza la sentencia de otra cuando sus valores necesitan otro SQL. |
| [#20](https://github.com/bensonsbc/laravel-firebird/pull/20) | El prefijo de tablas se aplica una sola vez (`upsert()`, `insertOrIgnoreUsing()`, `truncate()`, `dropIfExists()`, `dropAllTables()`). |
| [#21](https://github.com/bensonsbc/laravel-firebird/pull/21) | Casos límite de esquema y de dialecto 1 (tablas temporales, `change()`, introspección de decimales y dominios, fechas y horas en dialecto 1). |
| [#22](https://github.com/bensonsbc/laravel-firebird/pull/22) | `exists()` respeta `limit()` y `offset()`. |
| [#23](https://github.com/bensonsbc/laravel-firebird/pull/23) | Fallas de commit, rollback e inicio de transacción; conflictos de concurrencia de Firebird. |
| [#24](https://github.com/bensonsbc/laravel-firebird/pull/24) | `update()` y `delete()` respetan `orderBy()`, `limit()` y `offset()` (antes afectaban todas las filas). |
| [#25](https://github.com/bensonsbc/laravel-firebird/pull/25) | Operadores bit a bit y `whereRowValues()` con `=` o `<>`. |
| [#26](https://github.com/bensonsbc/laravel-firebird/pull/26) | Un alias ya entrecomillado no se vuelve a entrecomillar. |
| [#27](https://github.com/bensonsbc/laravel-firebird/pull/27) | `sum()` sobre `BIGINT` o `DECIMAL(10+)` en Firebird 4+: `SET BIND OF INT128` al conectar (opción `bind_int128`). |

Las ramas de los PR se conservan solo mientras el PR siga abierto.

### Créditos / Credits

- **[Alexandre Benson Smith](https://github.com/bensonsbc)** ([Thor Software](https://thorsoftware.com.br)) — autor del fork [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird), base de este driver y de gran parte de sus funcionalidades.
- **[jabrugger](https://github.com/jabrugger)** — mantenimiento de este fork, correcciones del driver, pruebas de regresión y documentación.
- **[Harry Gulliford](https://github.com/harrygulliford)** — mantenedor del fork base.
- **[Jacques van Zuydam](https://github.com/jacquestvanzuydam)** — autor original.
- **Contribuidores**: mariuz, Ricardo Seriani, Victor Vilella, Donny Kurnia, Felipi Franco, Johan Weultjes, Simon Rasmussen, fesoft, selmo47, Maitrepylos, y otros.
- **Proyecto Firebird**, extensión **`pdo_firebird`** y la **comunidad Laravel**.

Licencia: MIT, la misma del proyecto de origen.

---

## 🇬🇧 English

### Origin

Lineage: [`jacquestvanzuydam/laravel-firebird`](https://github.com/jacquestvanzuydam/laravel-firebird) → [`harrygulliford/laravel-firebird`](https://github.com/harrygulliford/laravel-firebird) → [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird) → this repository.

This driver is based on the fork by **Alexandre Benson Smith** (package `benson/laravel-firebird`, [Thor Software](https://thorsoftware.com.br)), which provides its foundation and much of its functionality. **`dasu/laravel-firebird` is a maintained fork with its own driver fixes, regression tests, and Spanish and English documentation.** The PHP namespace is still `Benson\LaravelFirebird`.

### Support the project

If this driver helps you, you can support any of the people who made it possible:

- **Jacques van Zuydam** ([@jacquestvanzuydam](https://github.com/jacquestvanzuydam)) — created the original package in 2015, for Laravel 5.
- **Harry Gulliford** ([@harrygulliford](https://github.com/harrygulliford), [harrygulliford.com](https://harrygulliford.com)) — has maintained it since 2019 and published it on Packagist, with over twenty releases up to Laravel 13.
- **Alexandre Benson Smith** ([@bensonsbc](https://github.com/bensonsbc)) — his fork is the base of this one and, per its documentation, raised the estimated functional parity with the official drivers from ~51 % to ~96 %. 💜 **[GitHub Sponsors](https://github.com/sponsors/bensonsbc)**.
- **[@jabrugger](https://github.com/jabrugger)** — maintains this fork: fixes, regression tests, CI, and Spanish and English documentation.

Only Benson has GitHub Sponsors enabled; the others can be reached through their profiles.

### How this differs from Benson's repository

This fork maintains code fixes and improvements, regression tests, and its own Packagist releases. Generally applicable improvements are also proposed to [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird) as pull requests; while they are reviewed, they are already included in this repository's `main` branch, which gathers the fixes on top of Benson's `4.x` plus what is specific to this fork (Spanish and English documentation, package name, CI matrix).

The **status of each pull request** (open, merged, closed) is tracked in [issue #8](https://github.com/jabrugger/laravel-firebird/issues/8). Proposed so far:

| PR | What it does |
| --- | --- |
| [#3](https://github.com/bensonsbc/laravel-firebird/pull/3) | Updates three tests that expected lowercase column names and documents `column_case`. |
| [#4](https://github.com/bensonsbc/laravel-firebird/pull/4) | Schema introspection failed in dialect 1 (metadata aliases come back in uppercase). |
| [#5](https://github.com/bensonsbc/laravel-firebird/pull/5) | `truncate()` no longer zeroes a generator shared with other tables, and `dropAllTables()` no longer tries to drop it. |
| [#6](https://github.com/bensonsbc/laravel-firebird/pull/6) | `function_identifiers` option to always quote identifiers. |
| [#7](https://github.com/bensonsbc/laravel-firebird/pull/7) | PHP 8.5 in the CI matrix. |
| [#8](https://github.com/bensonsbc/laravel-firebird/pull/8) | DSN validation (rejects `;` and control characters) and `commit()` failure tests. |
| [#9](https://github.com/bensonsbc/laravel-firebird/pull/9) | Restores autocommit before manual-commit callbacks and events run. |
| [#10](https://github.com/bensonsbc/laravel-firebird/pull/10) | Keeps `exists()` parameters aligned with its SQL, including unions. |
| [#11](https://github.com/bensonsbc/laravel-firebird/pull/11) | Supports SQL expressions in `upsert()` source values. |
| [#12](https://github.com/bensonsbc/laravel-firebird/pull/12) | `dropAllTables()` with legacy foreign keys (uppercase or mixed-case names). |
| [#13](https://github.com/bensonsbc/laravel-firebird/pull/13) | `avg(distinct)` keeps the `distinct` in dialect 1. |
| [#14](https://github.com/bensonsbc/laravel-firebird/pull/14) | `whereDate()` ignores the time part in dialect 1. |
| [#15](https://github.com/bensonsbc/laravel-firebird/pull/15) | `getViews()` with views longer than 8191 characters. |
| [#16](https://github.com/bensonsbc/laravel-firebird/pull/16) | Computed columns reported as a virtual `generation` in the introspection. |
| [#17](https://github.com/bensonsbc/laravel-firebird/pull/17) | Date-time objects against `DATE` columns in dialect 3. |
| [#18](https://github.com/bensonsbc/laravel-firebird/pull/18) | `upsert()` split into chunks (256-context statement limit). |
| [#19](https://github.com/bensonsbc/laravel-firebird/pull/19) | Batch `insert()`: a row no longer reuses another row's statement when its values need different SQL. |
| [#20](https://github.com/bensonsbc/laravel-firebird/pull/20) | The table prefix is applied exactly once (`upsert()`, `insertOrIgnoreUsing()`, `truncate()`, `dropIfExists()`, `dropAllTables()`). |
| [#21](https://github.com/bensonsbc/laravel-firebird/pull/21) | Schema and dialect 1 edge cases (temporary tables, `change()`, decimal and domain introspection, dialect 1 dates and times). |
| [#22](https://github.com/bensonsbc/laravel-firebird/pull/22) | `exists()` honors `limit()` and `offset()`. |
| [#23](https://github.com/bensonsbc/laravel-firebird/pull/23) | Commit, rollback and begin failures; Firebird concurrency conflicts. |
| [#24](https://github.com/bensonsbc/laravel-firebird/pull/24) | `update()` and `delete()` honor `orderBy()`, `limit()` and `offset()` (they used to affect every matching row). |
| [#25](https://github.com/bensonsbc/laravel-firebird/pull/25) | Bitwise operators and `whereRowValues()` with `=` or `<>`. |
| [#26](https://github.com/bensonsbc/laravel-firebird/pull/26) | An already quoted alias is not quoted again. |
| [#27](https://github.com/bensonsbc/laravel-firebird/pull/27) | `sum()` over `BIGINT` or `DECIMAL(10+)` on Firebird 4+: `SET BIND OF INT128` on connect (`bind_int128` option). |

PR branches are kept only while the PR is open.

### Credits

- **[Alexandre Benson Smith](https://github.com/bensonsbc)** ([Thor Software](https://thorsoftware.com.br)) — author of the fork [`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird), foundation of this driver and of much of its functionality.
- **[jabrugger](https://github.com/jabrugger)** — maintenance of this fork, driver fixes, regression tests and documentation.
- **[Harry Gulliford](https://github.com/harrygulliford)** — maintainer of the base fork.
- **[Jacques van Zuydam](https://github.com/jacquestvanzuydam)** — original author.
- **Contributors**: mariuz, Ricardo Seriani, Victor Vilella, Donny Kurnia, Felipi Franco, Johan Weultjes, Simon Rasmussen, fesoft, selmo47, Maitrepylos, and others.
- The **Firebird project**, the **`pdo_firebird`** extension and the **Laravel community**.

License: MIT, the same as the upstream project.
