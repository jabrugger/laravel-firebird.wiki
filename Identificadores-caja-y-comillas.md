# Identificadores, caja y comillas / Identifiers, case and quoting

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

Esta es el área más específica (y más delicada) de Firebird. Entender cómo trata el servidor los identificadores evita la mayoría de los problemas de "la tabla o columna no existe".

### Cómo trata Firebird los identificadores

- **Sin comillas** (`select * from CLIENTE`): no distingue mayúsculas de minúsculas; el servidor **lo pasa a MAYÚSCULAS** y así queda el nombre en el catálogo (`rdb$relation_name = 'CLIENTE'`).
- **Con comillas** (`select * from "Cliente"`): distingue mayúsculas; el nombre se guarda **exactamente** como se escribió. `"Cliente"`, `"cliente"` y `CLIENTE` son tres objetos distintos.

Consecuencia práctica: una tabla creada por una herramienta legada **sin comillas** queda como `AUDITORIA` en el catálogo; una tabla creada por Laravel (que por defecto usa comillas) queda como `auditoria`. Las dos conviven en la misma base.

### Los dos parámetros del driver

| Configuración | Evaluación interna | Efecto |
| --- | --- | --- |
| `quote_identifiers` | verdadero salvo que sea exactamente `false` (por defecto: con comillas) | Activado, envuelve los identificadores entre comillas dobles y preserva la caja. Desactivado, emite los identificadores **sin** comillas. |
| `uppercase_identifiers` | verdadero solo cuando es exactamente `true` (por defecto: `false`) | Activado, convierte a MAYÚSCULAS los identificadores sin comillas antes de emitirlos. |

### Matriz de combinaciones

Para `DB::table('cliente')->select('nombre')`:

| `quote_identifiers` | `uppercase_identifiers` | SQL generado | Usar cuando |
| --- | --- | --- | --- |
| `true` (defecto) | `false` (defecto) | `select "nombre" from "cliente"` | Base nueva, creada por el propio Laravel (nombres en minúsculas). |
| `false` | `true` | `select NOMBRE from CLIENTE` | Base legada, creada sin comillas (nombres en mayúsculas). |
| `false` | `false` | `select nombre from cliente` | Raro: el servidor lo pasa a `NOMBRE`/`CLIENTE` al resolver. |
| `true` | `true` | `select "NOMBRE" from "CLIENTE"` | Legado que se quiere referenciar entre comillas y en mayúsculas. |

> **Regla práctica:** **base nueva** → dejar los valores por defecto (`quote_identifiers = true`, `uppercase_identifiers = false`). **Base legada en mayúsculas** → `quote_identifiers = false` + `uppercase_identifiers = true`.

### Identificadores reservados siempre entrecomillados

Aun con `quote_identifiers = false`, algunos nombres se entrecomillan **siempre** porque chocan con palabras reservadas de Firebird:

```
KEY, TIMESTAMP, VALUE
```

Así, `select key, value from cache` en modo legado genera `select "KEY", "VALUE" from CACHE`: las columnas reservadas quedan entre comillas (y en mayúsculas); el resto sigue el modo configurado.

### Alias

Fuera del dialecto 1, los alias de columna se entrecomillan **siempre**, para que el nombre de la columna en el resultado preserve la caja (`select X as "userName"`). En el dialecto 1 el alias sigue la normalización de identificadores (mayúsculas cuando está configurado).

### Caja en el resultado (`PDO::ATTR_CASE`)

Desde la v4.0.1 la caja de los nombres de columna del resultado la controla la opción **`column_case`**:

- `natural` (**por defecto**): se devuelve como la entrega Firebird. Los identificadores sin comillas (por ejemplo `select nombre from cliente` en modo legado) vuelven en **MAYÚSCULAS** y los alias entrecomillados vuelven **tal como se escribieron** (`select X as "userName"` → clave `userName`).
- `lower`: todos los nombres de columna vuelven en minúsculas (el comportamiento fijo de las versiones anteriores).
- `upper`: todos vuelven en mayúsculas.

Los **valores** no se ven afectados, solo los nombres de las columnas. Una aplicación que lea las propiedades de los resultados debe usar la caja que corresponda a esta opción.

> En el dialecto 1 los alias no se pueden entrecomillar, por lo que con `natural` los alias vuelven en mayúsculas. Si el código espera minúsculas, usar `'column_case' => 'lower'`.

### Caja en la introspección del esquema

Métodos como `Schema::getTables()`, `getColumns()`, `getIndexes()` y `getForeignKeys()` devuelven los nombres **en minúsculas** (normalización del *processor*), para coincidir con lo que espera Laravel. Internamente, las consultas de metadatos normalizan el nombre buscado según `uppercase_identifiers` (mayúsculas cuando está activado), de modo que `Schema::hasTable('cliente')` encuentra `CLIENTE` en una base legada.
Desde la v4.0.9 las búsquedas también van en mayúsculas cuando `quote_identifiers` es `false` aunque `uppercase_identifiers` no esté activado, porque Firebird guarda en mayúsculas todo identificador sin comillas.

> Atención en bases **mixtas** (tablas legadas en mayúsculas + tablas de Laravel en minúsculas): las operaciones que toman el nombre en minúsculas de la introspección y vuelven a emitir un identificador entre comillas pueden no coincidir con el nombre real. El driver ya lo resuelve en `dropAllTables`/`dropAllViews` (usando el nombre real del catálogo); si se encuentra otro punto sensible, reportarlo como [issue](https://github.com/jabrugger/laravel-firebird/issues).

### Caja en los nombres de constraints e índices

El nombre generado por las plantillas de [`index_names`](Constraints-indices-y-columnas-calculadas#nombres-de-constraints-e-índices--constraint-and-index-names) es literal: la caja que se escribe en la plantilla es el punto de partida. Luego pasa por el mismo tratamiento de arriba:

- Con los valores por defecto (`quote_identifiers = true`, `uppercase_identifiers = false`): `'PK_{table}'` en una tabla `clientes` queda como la constraint `"PK_clientes"` (caja preservada).
- Con `uppercase_identifiers = true`: la misma plantilla queda `"PK_CLIENTES"` (forzada a mayúsculas).
- Con `quote_identifiers = false`: sale sin comillas y el servidor lo pasa a mayúsculas en el catálogo.

Conviene elegir la caja de la plantilla de acuerdo con la convención del proyecto **y** con el modo de identificadores de la conexión.

### Dialecto 1

Con `'dialect' => '1'`, además de los ajustes de tipos y fechas, el autoincremento por identity se desactiva (vuelve al camino generador + trigger) y la normalización de alias sigue el modo de identificadores en lugar de entrecomillar siempre.

### Identificadores con forma de función

Con `function_identifiers` en `true` (valor por defecto), un identificador como `upper(nombre)` pasa sin comillas. Es un riesgo si el nombre viene de datos del usuario: ver [Configuración de la conexión](Configuracion-de-la-conexion) y [Decisiones de diseño](Decisiones-de-diseno).

---

## 🇬🇧 English

This is Firebird's most specific (and most delicate) area. Understanding how the server treats identifiers avoids most "table or column does not exist" problems.

### How Firebird treats identifiers

- **Unquoted** (`select * from CLIENTE`): case-insensitive; the server **uppercases it** and that is how the name is stored in the catalog (`rdb$relation_name = 'CLIENTE'`).
- **Quoted** (`select * from "Cliente"`): case-sensitive; the name is stored **exactly** as written. `"Cliente"`, `"cliente"` and `CLIENTE` are three different objects.

In practice: a table created by a legacy tool **without quotes** is stored as `AUDITORIA`; a table created by Laravel (which quotes by default) is stored as `auditoria`. Both coexist in the same database.

### The two driver parameters

| Setting | Internal evaluation | Effect |
| --- | --- | --- |
| `quote_identifiers` | true unless exactly `false` (default: quoted) | On, wraps identifiers in double quotes and preserves case. Off, emits identifiers **without** quotes. |
| `uppercase_identifiers` | true only when exactly `true` (default: `false`) | On, uppercases unquoted identifiers before emitting them. |

### Combination matrix

For `DB::table('cliente')->select('nombre')`:

| `quote_identifiers` | `uppercase_identifiers` | Generated SQL | Use when |
| --- | --- | --- | --- |
| `true` (default) | `false` (default) | `select "nombre" from "cliente"` | New database created by Laravel itself (lowercase names). |
| `false` | `true` | `select NOMBRE from CLIENTE` | Legacy database created without quotes (uppercase names). |
| `false` | `false` | `select nombre from cliente` | Rare: the server uppercases it to `NOMBRE`/`CLIENTE` on resolution. |
| `true` | `true` | `select "NOMBRE" from "CLIENTE"` | Legacy objects you want to reference quoted and in uppercase. |

> **Rule of thumb:** **new database** → keep the defaults (`quote_identifiers = true`, `uppercase_identifiers = false`). **Legacy uppercase database** → `quote_identifiers = false` + `uppercase_identifiers = true`.

### Always-quoted reserved identifiers

Even with `quote_identifiers = false`, some names are **always** quoted because they clash with Firebird reserved words:

```
KEY, TIMESTAMP, VALUE
```

So `select key, value from cache` in legacy mode generates `select "KEY", "VALUE" from CACHE`: reserved columns are quoted (and uppercased); the rest follows the configured mode.

### Aliases

Outside dialect 1, column aliases are **always** quoted so the result column name preserves case (`select X as "userName"`). In dialect 1 the alias follows identifier normalization (uppercase when configured).

### Case in the result (`PDO::ATTR_CASE`)

Since v4.0.1 the case of result column names is controlled by the **`column_case`** option:

- `natural` (**default**): returned as Firebird delivers them. Unquoted identifiers (for example `select nombre from cliente` in legacy mode) come back **UPPERCASE** and quoted aliases come back **as written** (`select X as "userName"` → key `userName`).
- `lower`: every column name comes back lowercase (the fixed behavior of earlier versions).
- `upper`: every column name comes back uppercase.

**Values** are unaffected, only column names. An application that reads result properties must use the case matching this option.

> In dialect 1 aliases cannot be quoted, so with `natural` aliases come back uppercase. If your code expects lowercase, use `'column_case' => 'lower'`.

### Case in schema introspection

Methods such as `Schema::getTables()`, `getColumns()`, `getIndexes()` and `getForeignKeys()` return names **in lowercase** (processor normalization), to match what Laravel expects. Internally, metadata queries normalize the looked-up name according to `uppercase_identifiers` (uppercase when enabled), so `Schema::hasTable('cliente')` finds `CLIENTE` in a legacy database.
Since v4.0.9 lookups are also uppercased when `quote_identifiers` is `false`, even without `uppercase_identifiers`, because Firebird stores every unquoted identifier in uppercase.

> Be careful with **mixed** databases (uppercase legacy tables + lowercase Laravel tables): operations that take the lowercase name from introspection and re-emit a quoted identifier may not match the real name. The driver already handles this in `dropAllTables`/`dropAllViews` (using the real catalog name); if you find another sensitive spot, report it as an [issue](https://github.com/jabrugger/laravel-firebird/issues).

### Case in constraint and index names

The name generated by the [`index_names`](Constraints-indices-y-columnas-calculadas#nombres-de-constraints-e-índices--constraint-and-index-names) templates is literal: the case written in the template is the starting point. It then goes through the same treatment as above:

- With the defaults (`quote_identifiers = true`, `uppercase_identifiers = false`): `'PK_{table}'` on a `clientes` table becomes the constraint `"PK_clientes"` (case preserved).
- With `uppercase_identifiers = true`: the same template becomes `"PK_CLIENTES"` (forced to uppercase).
- With `quote_identifiers = false`: it is emitted unquoted and the server uppercases it in the catalog.

Choose the template case according to the project convention **and** the connection's identifier mode.

### Dialect 1

With `'dialect' => '1'`, besides the type and date adjustments, identity auto-increment is disabled (it goes back to the generator + trigger path) and alias normalization follows the identifier mode instead of always quoting.

### Function-shaped identifiers

With `function_identifiers` on (the default), an identifier such as `upper(name)` is passed through unquoted. That is a risk if the name comes from user input: see [Connection configuration](Configuracion-de-la-conexion) and [Design decisions](Decisiones-de-diseno).
