# DASU Laravel Firebird — Wiki

Driver de Firebird para Laravel · Firebird database driver for Laravel.

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

> **Créditos / Credits.** Este driver se basa en el fork de [Alexandre Benson Smith](https://github.com/bensonsbc) ([`bensonsbc/laravel-firebird`](https://github.com/bensonsbc/laravel-firebird)), que aporta la base y gran parte de sus funcionalidades. `dasu/laravel-firebird` es un fork mantenido con correcciones propias, pruebas de regresión y documentación en español e inglés. / This driver is based on the fork by Alexandre Benson Smith, which provides its foundation and much of its functionality. `dasu/laravel-firebird` is a maintained fork with its own fixes, regression tests, and Spanish and English documentation. [Créditos completos / Full credits](Relacion-con-el-repositorio-de-Benson#créditos--credits).

---

## 🇪🇸 Español

Integración previsible de Firebird con Laravel: Query Builder, Eloquent, paginación, `insertGetId()` con `INSERT ... RETURNING`, `insertOrIgnore`, `upsert` con `MERGE`, `update`/`delete` con joins, `truncate`, columnas identity, columnas calculadas, tablas temporales e introspección de esquema, con soporte declarado de Firebird 2.5 → 5.0 (dialectos 1 y 3).

> La CI prueba Firebird 3, 4 y 5. Firebird 2.5 y PHP 8.2 están declarados pero todavía no se prueban: ver [Pruebas y CI](Pruebas-y-CI).

### Para empezar

| Página | Contenido |
| --- | --- |
| [Instalación y actualizaciones](Instalacion-y-actualizaciones) | `composer require`, migrar desde otros paquetes, rango de versiones recomendado |
| [Configuración de la conexión](Configuracion-de-la-conexion) | Opciones de `config/database.php` |

### Referencia

| Página | Contenido |
| --- | --- |
| [Identificadores, caja y comillas](Identificadores-caja-y-comillas) | Cómo trata Firebird los nombres y cómo se configura el driver |
| [Versiones del servidor y paginación](Versiones-del-servidor-y-paginacion) | Qué habilita cada versión de Firebird; modos de paginación |
| [Fechas](Fechas) | `DATE` sin hora, `SerializesFirebirdDates` y fechas con hora |
| [Constraints, índices y columnas calculadas](Constraints-indices-y-columnas-calculadas) | `index_names`, `uniqueIndex()`, `COMPUTED BY`, tablas temporales |
| [Comportamientos específicos de Firebird](Comportamientos-especificos-de-Firebird) | `upsert()`, `truncate()`, transacciones y más |
| [Limitaciones conocidas](Limitaciones-conocidas) | Lo que Firebird o el driver no soportan |
| [Paridad con los drivers oficiales](Paridad-con-los-drivers-oficiales) | Tabla de funcionalidades |

### Proyecto

| Página | Contenido |
| --- | --- |
| [Pruebas y CI](Pruebas-y-CI) | Cómo correr la suite, matriz de CI y qué queda sin cubrir |
| [Relación con el repositorio de Benson](Relacion-con-el-repositorio-de-Benson) | Origen, créditos y *pull requests* propuestos |
| [Cómo contribuir](Como-contribuir) | Flujo de trabajo, política de versiones, issues |
| [Decisiones de diseño](Decisiones-de-diseno) | Objeciones frecuentes de quienes revisan el código, con su verificación |

### Enlaces

- [Paquete en Packagist](https://packagist.org/packages/dasu/laravel-firebird) · [Historial de cambios (CHANGELOG)](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md)
- [Issues](https://github.com/jabrugger/laravel-firebird/issues) · [Hito 4.1](https://github.com/jabrugger/laravel-firebird/milestone/1) · [Repositorio](https://github.com/jabrugger/laravel-firebird)

---

## 🇬🇧 English

A predictable Firebird integration for Laravel: Query Builder, Eloquent, pagination, `insertGetId()` via `INSERT ... RETURNING`, `insertOrIgnore`, `upsert` via `MERGE`, joined update/delete, truncate, identity columns, computed columns, temporary tables and schema introspection, with declared support for Firebird 2.5 → 5.0 (dialects 1 and 3).

> CI tests Firebird 3, 4 and 5. Firebird 2.5 and PHP 8.2 are declared but not tested yet: see [Tests and CI](Pruebas-y-CI).

### Getting started

| Page | Contents |
| --- | --- |
| [Installation and updates](Instalacion-y-actualizaciones) | `composer require`, migrating from other packages, recommended version range |
| [Connection configuration](Configuracion-de-la-conexion) | `config/database.php` options |

### Reference

| Page | Contents |
| --- | --- |
| [Identifiers, case and quoting](Identificadores-caja-y-comillas) | How Firebird treats names and how the driver is configured |
| [Server versions and pagination](Versiones-del-servidor-y-paginacion) | What each Firebird version enables; pagination modes |
| [Dates](Fechas) | `DATE` without a time, `SerializesFirebirdDates` and date-time values |
| [Constraints, indexes and computed columns](Constraints-indices-y-columnas-calculadas) | `index_names`, `uniqueIndex()`, `COMPUTED BY`, temporary tables |
| [Firebird-specific behavior](Comportamientos-especificos-de-Firebird) | `upsert()`, `truncate()`, transactions and more |
| [Known limitations](Limitaciones-conocidas) | What Firebird or the driver do not support |
| [Parity with the first-party drivers](Paridad-con-los-drivers-oficiales) | Feature table |

### Project

| Page | Contents |
| --- | --- |
| [Tests and CI](Pruebas-y-CI) | How to run the suite, the CI matrix and what is not covered |
| [Relationship with Benson's repository](Relacion-con-el-repositorio-de-Benson) | Origin, credits and proposed pull requests |
| [Contributing](Como-contribuir) | Workflow, versioning policy, issues |
| [Design decisions](Decisiones-de-diseno) | Common reviewer objections, with how each was checked |

### Links

- [Package on Packagist](https://packagist.org/packages/dasu/laravel-firebird) · [Changelog](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md)
- [Issues](https://github.com/jabrugger/laravel-firebird/issues) · [4.1 milestone](https://github.com/jabrugger/laravel-firebird/milestone/1) · [Repository](https://github.com/jabrugger/laravel-firebird)
