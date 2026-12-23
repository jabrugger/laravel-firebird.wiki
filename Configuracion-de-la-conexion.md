# Configuración de la conexión / Connection configuration

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

En `config/database.php`:

```php
'firebird' => [
    'driver' => 'firebird',
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3050'),
    'database' => env('DB_DATABASE'),
    'username' => env('DB_USERNAME', 'sysdba'),
    'password' => env('DB_PASSWORD', 'masterkey'),
    'charset' => env('DB_CHARSET', 'UTF8'),

    'quote_identifiers' => true,
    'uppercase_identifiers' => false,
    'pagination_mode' => 'first_skip',
],
```

Las opciones de conexión se configuran en este arreglo; no hay un archivo de configuración publicable.

### Opciones específicas del driver

| Opción | Valor por defecto | Descripción |
| --- | --- | --- |
| `quote_identifiers` | `true` | Envuelve los identificadores entre comillas dobles. Desactivar para bases legadas con objetos sin comillas. |
| `uppercase_identifiers` | `false` | Convierte a mayúsculas los identificadores sin comillas (estilo legado). |
| `pagination_mode` | `first_skip` | `first_skip` usa `SELECT FIRST n SKIP m`; `offset_fetch` usa `OFFSET ... FETCH`. Ver [paginación](Versiones-del-servidor-y-paginacion#paginación). |
| `dialect` | — | Poner `1` para bases en dialecto 1 (ajusta tipos y fechas, y desactiva identity). |
| `role` | — | Rol SQL que se envía al conectar. |
| `column_case` | `natural` | Caja de los nombres de columna en los resultados: `natural` (como los devuelve Firebird: mayúsculas para los identificadores sin comillas), `lower` o `upper`. Ver [caja en el resultado](Identificadores-caja-y-comillas#caja-en-el-resultado-pdoattr_case). |
| `function_identifiers` | `true` | Los identificadores con forma de función (`upper(nombre)`) pasan sin comillas. **Poner `false` si los nombres de columna vienen de datos del usuario** (con eso se entrecomilla siempre) y usar expresiones *raw* (`selectRaw()`, `orderByRaw()`) para las funciones. Está previsto cambiarlo a `false` por defecto en la 4.1 ([issue #1](https://github.com/jabrugger/laravel-firebird/issues/1)). |
| `server_version` | autodetectada | Fija la versión del servidor (p. ej. `'3.0.10'`) y evita detectarla por la conexión. |
| `bind_int128` | `'varchar(50)'` | En Firebird 4+ y dialecto 3, al conectar ejecuta `SET BIND OF INT128 TO ...` para que `sum()` sobre `BIGINT` o `DECIMAL` de 10 dígitos o más no falle con `-204`. `'varchar(50)'` devuelve el valor exacto como texto; también sirven `'legacy'`, `'native'`, `'bigint'` y `'double precision'`. Poner `false` para no ejecutarlo. |
| `index_names` | — | Plantillas para los nombres por defecto de PK/FK/unique/index. Ver [Constraints, índices y columnas calculadas](Constraints-indices-y-columnas-calculadas). |

> **Seguridad.** Si algún nombre de columna u orden (`orderBy($request->sort)`, selectores dinámicos) viene de datos del usuario, poné `'function_identifiers' => false` o validá los nombres contra una lista. Detalle en [Decisiones de diseño](Decisiones-de-diseno).

Qué base elegir para cada combinación de `quote_identifiers` y `uppercase_identifiers`: ver [Identificadores, caja y comillas](Identificadores-caja-y-comillas).

---

## 🇬🇧 English

In `config/database.php`:

```php
'firebird' => [
    'driver' => 'firebird',
    'host' => env('DB_HOST', '127.0.0.1'),
    'port' => env('DB_PORT', '3050'),
    'database' => env('DB_DATABASE'),
    'username' => env('DB_USERNAME', 'sysdba'),
    'password' => env('DB_PASSWORD', 'masterkey'),
    'charset' => env('DB_CHARSET', 'UTF8'),

    'quote_identifiers' => true,
    'uppercase_identifiers' => false,
    'pagination_mode' => 'first_skip',
],
```

Connection options are set in this array; there is no publishable config file.

### Driver-specific options

| Option | Default | Description |
| --- | --- | --- |
| `quote_identifiers` | `true` | Wraps identifiers in double quotes. Disable for legacy schemas with unquoted objects. |
| `uppercase_identifiers` | `false` | Uppercases unquoted identifiers (legacy style). |
| `pagination_mode` | `first_skip` | `first_skip` uses `SELECT FIRST n SKIP m`; `offset_fetch` uses `OFFSET ... FETCH`. See [pagination](Versiones-del-servidor-y-paginacion#pagination). |
| `dialect` | — | Set `1` for dialect-1 databases (adjusts types and dates, disables identity). |
| `role` | — | SQL role sent on connect. |
| `column_case` | `natural` | Case of result column names: `natural` (as Firebird returns them: uppercase for unquoted identifiers), `lower` or `upper`. See [case in the result](Identificadores-caja-y-comillas#caja-en-el-resultado-pdoattr_case). |
| `function_identifiers` | `true` | Identifiers shaped like function calls (`upper(name)`) are passed through unquoted. **Set `false` when column names come from user input** (everything is then quoted) and use raw expressions (`selectRaw()`, `orderByRaw()`) for functions. The default is planned to change to `false` in 4.1 ([issue #1](https://github.com/jabrugger/laravel-firebird/issues/1)). |
| `server_version` | auto-detected | Pins the server version (e.g. `'3.0.10'`) to skip detection over the connection. |
| `bind_int128` | `'varchar(50)'` | On Firebird 4+ in dialect 3, runs `SET BIND OF INT128 TO ...` on connect so `sum()` over a `BIGINT` or a `DECIMAL` of 10 digits or more does not fail with `-204`. `'varchar(50)'` returns the exact value as text; `'legacy'`, `'native'`, `'bigint'` and `'double precision'` also work. Set `false` to skip it. |
| `index_names` | — | Templates for the default PK/FK/unique/index names. See [Constraints, indexes and computed columns](Constraints-indices-y-columnas-calculadas). |

> **Security.** If any column or sort name (`orderBy($request->sort)`, dynamic selects) comes from user input, set `'function_identifiers' => false` or validate the names against an allow-list. Details in [Design decisions](Decisiones-de-diseno).

Which setup to choose for each combination of `quote_identifiers` and `uppercase_identifiers`: see [Identifiers, case and quoting](Identificadores-caja-y-comillas).
