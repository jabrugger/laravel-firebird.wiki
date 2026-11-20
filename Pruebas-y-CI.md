# Pruebas y CI / Tests and CI

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

### Correr la suite en local

```bash
docker compose up -d        # Firebird 5 (puerto 3055), 4 (3054) y 3 (3053)
DB_PORT=3055 vendor/bin/phpunit
```

Para el dialecto 1, exportar `DB_DIALECT=1` apuntando a una base creada en dialecto 1.

Algunas regresiones se verifican **sin servidor Firebird** (callbacks de commit manual, parámetros de `exists()` incluyendo `union`, expresiones SQL en `upsert()`):

```bash
vendor/bin/phpunit tests/TransactionRegressionTest.php tests/ExistsRegressionTest.php tests/UpsertRegressionTest.php
```

### Integración continua

GitHub Actions (`.github/workflows/ci.yml`) corre la suite en la rama `main` con esta matriz, todo en **dialecto 3**:

- PHP 8.3, 8.4 y 8.5
- Firebird 3, 4 y 5
- Laravel 12 y 13
- más un trabajo con las dependencias mínimas (`--prefer-lowest`)

> El piso declarado `^12.17` de Laravel no se prueba tal cual: con las dependencias mínimas, `orchestra/testbench` exige una versión algo más nueva y el trabajo resuelve 12.71.

### Lo que no cubre la CI

| Falta | Detalle |
| --- | --- |
| Dialecto 1 | Solo se prueba en local. [Issue #3](https://github.com/jabrugger/laravel-firebird/issues/3). |
| Firebird 2.5 y PHP 8.2 | Declarados, nunca probados. [Issue #4](https://github.com/jabrugger/laravel-firebird/issues/4). |
| Ramas de *pull request* a Benson | No tienen CI en este fork: salen de la `4.x` de Benson, que trae 3 pruebas rotas que arregla su [PR #3](https://github.com/bensonsbc/laravel-firebird/pull/3); el workflow heredado (`tests.yml`) está deshabilitado a propósito. [Issue #6](https://github.com/jabrugger/laravel-firebird/issues/6). |

### Cómo se verifican las decisiones

Las afirmaciones de [Decisiones de diseño](Decisiones-de-diseno) que dicen "verificado" apuntan a una prueba concreta de la suite.

---

## 🇬🇧 English

### Running the suite locally

```bash
docker compose up -d        # Firebird 5 (port 3055), 4 (3054) and 3 (3053)
DB_PORT=3055 vendor/bin/phpunit
```

For dialect 1, export `DB_DIALECT=1` pointing at a database created in dialect 1.

Some regressions are checked **without a Firebird server** (manual-commit callbacks, `exists()` parameters including `union`, SQL expressions in `upsert()`):

```bash
vendor/bin/phpunit tests/TransactionRegressionTest.php tests/ExistsRegressionTest.php tests/UpsertRegressionTest.php
```

### Continuous integration

GitHub Actions (`.github/workflows/ci.yml`) runs the suite on the `main` branch with this matrix, all in **dialect 3**:

- PHP 8.3, 8.4 and 8.5
- Firebird 3, 4 and 5
- Laravel 12 and 13
- plus one job with the lowest dependencies (`--prefer-lowest`)

> Laravel's declared floor `^12.17` is not tested as is: with the lowest dependencies, `orchestra/testbench` requires a somewhat newer version and the job resolves 12.71.

### What CI does not cover

| Gap | Detail |
| --- | --- |
| Dialect 1 | Only tested locally. [Issue #3](https://github.com/jabrugger/laravel-firebird/issues/3). |
| Firebird 2.5 and PHP 8.2 | Declared, never tested. [Issue #4](https://github.com/jabrugger/laravel-firebird/issues/4). |
| Pull-request branches to Benson | They have no CI in this fork: they are cut from Benson's `4.x`, which carries 3 broken tests fixed by its [PR #3](https://github.com/bensonsbc/laravel-firebird/pull/3); the inherited workflow (`tests.yml`) is disabled on purpose. [Issue #6](https://github.com/jabrugger/laravel-firebird/issues/6). |

### How decisions are verified

The claims in [Design decisions](Decisiones-de-diseno) that say "verified" point to a specific test in the suite.
