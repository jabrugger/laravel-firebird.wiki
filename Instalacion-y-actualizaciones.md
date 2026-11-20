# Instalación y actualizaciones / Installation and updates

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

### Requisitos

- **PHP** `^8.2` (declarado). La CI prueba 8.3, 8.4 y 8.5; 8.2 no se prueba todavía.
- **Laravel** 12 (desde 12.17) y 13 (`illuminate/*` `^12.17|^13.0`).
- **Extensión** `pdo_firebird`.
- **Firebird** 2.5 → 5.0 declarado. La CI prueba 3, 4 y 5; 2.5 no se prueba todavía.

El cliente `fbclient` debe ser compatible con el servidor (ver [Limitaciones conocidas](Limitaciones-conocidas)).

### Instalación

```bash
composer require "dasu/laravel-firebird:~4.0.4"
```

El paquete se publica en [Packagist](https://packagist.org/packages/dasu/laravel-firebird) como **`dasu/laravel-firebird`**. El espacio de nombres PHP no cambia (`Benson\LaravelFirebird`) y el proveedor de servicios se registra solo. Después, [configurá la conexión](Configuracion-de-la-conexion).

### Migrar desde `benson/laravel-firebird` o `harrygulliford/laravel-firebird`

`composer remove` del paquete anterior y `composer require "dasu/laravel-firebird:~4.0.4"`. No hay que tocar el código ni la configuración de la conexión.

### Actualizaciones recomendadas

Recomendamos **`~4.0.4`**, equivalente a `>=4.0.4 <4.1.0`: admite nuevas correcciones de la línea `4.0.x` y deja el salto a `4.1` para una actualización deliberada. Si una aplicación tiene fijado `4.0.3` o `4.0.4` exactamente, el comando de instalación anterior cambia su dependencia a este rango.

Para incorporar las nuevas versiones permitidas:

```bash
composer update dasu/laravel-firebird
```

Publicar una versión en Packagist no modifica las aplicaciones instaladas. `composer update` selecciona la versión permitida más reciente compatible con las demás dependencias y actualiza `composer.lock`; `composer install` respeta ese lock. Después de comprobar la aplicación, guardá `composer.json` y `composer.lock` en Git para desplegar la misma versión en todos los entornos.

### Política de versiones

Un parche (`4.0.x`) no obliga a nadie a cambiar ni a revisar su código. Los cambios de comportamiento que sí lo harían esperan a la siguiente versión menor (`4.1`), que se adopta de forma explícita: revisá el [CHANGELOG](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md) antes. Lo previsto para la 4.1 está en el [hito 4.1](https://github.com/jabrugger/laravel-firebird/milestone/1). Según versionado semántico, un cambio incompatible corresponde a una versión mayor, como `5.0`.

---

## 🇬🇧 English

### Requirements

- **PHP** `^8.2` (declared). CI tests 8.3, 8.4 and 8.5; 8.2 is not tested yet.
- **Laravel** 12 (from 12.17) and 13 (`illuminate/*` `^12.17|^13.0`).
- **Extension** `pdo_firebird`.
- **Firebird** 2.5 → 5.0 declared. CI tests 3, 4 and 5; 2.5 is not tested yet.

The `fbclient` library must be compatible with the server (see [Known limitations](Limitaciones-conocidas)).

### Installation

```bash
composer require "dasu/laravel-firebird:~4.0.4"
```

The package is published on [Packagist](https://packagist.org/packages/dasu/laravel-firebird) as **`dasu/laravel-firebird`**. The PHP namespace is unchanged (`Benson\LaravelFirebird`) and the service provider registers itself. Then [configure the connection](Configuracion-de-la-conexion).

### Migrating from `benson/laravel-firebird` or `harrygulliford/laravel-firebird`

`composer remove` the old package and `composer require "dasu/laravel-firebird:~4.0.4"`. No code or connection configuration changes are needed.

### Recommended updates

Use **`~4.0.4`**, equivalent to `>=4.0.4 <4.1.0`: it accepts future fixes in the `4.0.x` line and leaves `4.1` for an explicit upgrade. For an application pinned to exactly `4.0.3` or `4.0.4`, the installation command above changes its requirement to this range.

To adopt newly available versions within that range:

```bash
composer update dasu/laravel-firebird
```

Publishing a release on Packagist does not modify installed applications. `composer update` selects the latest allowed version compatible with other dependencies and updates `composer.lock`; `composer install` uses that lock. After checking the application, commit both `composer.json` and `composer.lock` so every environment deploys the same version.

### Versioning policy

A patch (`4.0.x`) never requires anyone to change or review their code. Behavior changes that would wait for the next minor version (`4.1`), which is adopted explicitly: read the [CHANGELOG](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md) first. What is planned for 4.1 is in the [4.1 milestone](https://github.com/jabrugger/laravel-firebird/milestone/1). Under semantic versioning, an incompatible change requires a major release such as `5.0`.
