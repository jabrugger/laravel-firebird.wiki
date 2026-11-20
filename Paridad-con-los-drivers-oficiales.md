# Paridad con los drivers oficiales / Parity with the first-party drivers

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)** · **[Tabla / Table](#tabla--table)**

---

## 🇪🇸 Español

Paridad funcional **estimada** con los drivers oficiales (MySQL, PostgreSQL, SQL Server). Las cifras y la columna "Antes" provienen de la documentación del fork de Benson: son una estimación suya y no una medición hecha en este repositorio.

| | |
| --- | --- |
| **Antes** | **~51 %** |
| **Después** | **~96 %** |

Leyenda: ✅ completo · ⚠️ parcial · ❌ ausente · 🚫 limitación de Firebird

## 🇬🇧 English

**Estimated** functional parity with the first-party drivers (MySQL, PostgreSQL, SQL Server). The figures and the "Before" column come from Benson's fork documentation: they are its estimate and not a measurement made in this repository.

| | |
| --- | --- |
| **Before** | **~51 %** |
| **After** | **~96 %** |

Legend: ✅ full · ⚠️ partial · ❌ missing · 🚫 Firebird limitation

---

## Tabla / Table

| Feature / Funcionalidad | Before / Antes | After / Después |
|---|:---:|:---:|
| Query builder (select/where/join/group/order/union) | ✅ | ✅ |
| Pagination / Paginación (limit/offset, paginate, cursor) | ✅ | ✅ |
| `whereDate/Time/...` | ✅ | ✅ |
| `forUpdate` locks | ✅ | ✅ |
| Stored procedures | ✅ | ✅ |
| `insertGetId` / `insertUsing` | ✅ | ✅ |
| `upsert` (MERGE) | ✅ | ✅ |
| Update/Delete + join | ✅ | ✅ |
| `truncate` | ✅ | ✅ |
| Schema CRUD (columns/indexes/FK / columnas/índices/FK) | ✅ | ✅ |
| Introspection / Introspección (tables/columns/indexes/FKs/views) | ✅ | ✅ |
| Transactions / Transacciones, savepoints | ✅ | ✅ |
| `exists` + union | ⚠️ | ✅ |
| `insertOrIgnore` (any unique / cualquier unique) | ⚠️ | ✅ |
| Identity columns (FB3+) | ❌ | ✅ |
| 63-char identifiers / Identificadores de 63 caracteres | ⚠️ | ✅ |
| `change()` version-aware nullability / nulidad según versión | ⚠️ | ✅ |
| Time-zone types / Tipos con zona horaria (FB4+) | ❌ | ✅ |
| Comments / Comentarios (table/column / tabla/columna) | ❌ | ✅ |
| `whereLike(caseSensitive)` | ❌ | ⚠️ |
| `whereIn` > 1499 | ❌ | ✅ |
| `groupLimit` (eager load) | ❌ | ✅ |
| `json()` (storage / almacenamiento) | ⚠️ | ⚠️ |
| Lost connection / Reconexión | ❌ | ✅ |
| `UniqueConstraintViolationException` | ❌ | ✅ |
| `date` cast without time / Cast `date` sin hora | ❌ | ✅ |
| Integer bind into `DECIMAL` / Enteros en `DECIMAL` | ❌ | ✅ |
| `dropAllTables` (mixed case / caja mixta) | ⚠️ | ✅ |
| `auto_increment` in introspection / en la introspección | ❌ | ✅ |
| `server_version` / feature detection | ❌ | ✅ |
| Custom naming / Nombres personalizados (`index_names`) | ❌ | ✅ |
| `uniqueIndex` without constraint / sin constraint | ❌ | ✅ |
| Computed columns / Columnas calculadas (`COMPUTED BY`) | ❌ | ✅ |
| Temporary tables / Tablas temporales (GTT) | ❌ | ✅ |
| JSON ops / full-text / spatial / rename table | 🚫 | 🚫 |
