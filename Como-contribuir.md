# Cómo contribuir / Contributing

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

### Antes de informar un defecto

1. Mirá [Decisiones de diseño](Decisiones-de-diseno): reúne los puntos que suelen señalarse y que son falsos positivos o decisiones conocidas, con cómo se verificó cada uno.
2. Buscá en los [issues](https://github.com/jabrugger/laravel-firebird/issues): lo pendiente conocido ya está registrado (el [hito 4.1](https://github.com/jabrugger/laravel-firebird/milestone/1) reúne lo que cambiará de comportamiento).

### Cómo informar un defecto

Abrí un [issue](https://github.com/jabrugger/laravel-firebird/issues) con lo que haga falta para **reproducirlo**:

- versión del paquete, de Laravel, de PHP y del servidor Firebird, y el dialecto (1 o 3);
- el código mínimo que falla y el mensaje de error completo;
- qué esperabas que pasara.

Un defecto que se puede reproducir con una prueba es el más fácil de corregir. No publiques datos reales ni credenciales. Si el problema es de seguridad y los detalles permiten explotarlo, evitá darlos en un issue público.

### Cómo proponer un cambio

- Partí de la rama `main`.
- Agregá una **prueba de regresión que falle sin el cambio** y pase con él.
- Corré la suite (ver [Pruebas y CI](Pruebas-y-CI)) en dialecto 3 y, si el cambio toca algo específico del dialecto 1, también en dialecto 1.
- Si cambia algo visible, actualizá el [CHANGELOG](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md) y la documentación, en español e inglés.
- Los mensajes de commit siguen el estilo `fix:`, `feat:`, `docs:`, `test:`, `ci:`.

### Política de versiones

Un parche (`4.0.x`) no obliga a nadie a cambiar ni a revisar su código. Un cambio que pueda romper un uso legítimo, aunque corrija un riesgo, espera a la siguiente versión menor (`4.1`). Ver [Instalación y actualizaciones](Instalacion-y-actualizaciones).

### Mejoras de aplicación general

Las correcciones que sirven a cualquier usuario del driver se proponen también al [repositorio de Benson](https://github.com/bensonsbc/laravel-firebird) como *pull requests*. Ver [Relación con el repositorio de Benson](Relacion-con-el-repositorio-de-Benson).

---

## 🇬🇧 English

### Before reporting a defect

1. Check [Design decisions](Decisiones-de-diseno): it lists the points that are often reported but are false positives or known decisions, with how each was checked.
2. Search the [issues](https://github.com/jabrugger/laravel-firebird/issues): known pending work is already registered (the [4.1 milestone](https://github.com/jabrugger/laravel-firebird/milestone/1) gathers what will change behavior).

### How to report a defect

Open an [issue](https://github.com/jabrugger/laravel-firebird/issues) with what is needed to **reproduce it**:

- package, Laravel, PHP and Firebird server versions, and the dialect (1 or 3);
- the minimal code that fails and the full error message;
- what you expected to happen.

A defect that can be reproduced with a test is the easiest to fix. Do not post real data or credentials. If the problem is a security one and the details make it exploitable, avoid giving them in a public issue.

### How to propose a change

- Start from the `main` branch.
- Add a **regression test that fails without the change** and passes with it.
- Run the suite (see [Tests and CI](Pruebas-y-CI)) in dialect 3 and, if the change touches something dialect-1 specific, in dialect 1 too.
- If something visible changes, update the [CHANGELOG](https://github.com/jabrugger/laravel-firebird/blob/main/CHANGELOG.md) and the documentation, in Spanish and English.
- Commit messages follow the `fix:`, `feat:`, `docs:`, `test:`, `ci:` style.

### Versioning policy

A patch (`4.0.x`) never requires anyone to change or review their code. A change that could break a legitimate use, even if it fixes a risk, waits for the next minor version (`4.1`). See [Installation and updates](Instalacion-y-actualizaciones).

### Generally applicable improvements

Fixes that benefit any user of the driver are also proposed to [Benson's repository](https://github.com/bensonsbc/laravel-firebird) as pull requests. See [Relationship with Benson's repository](Relacion-con-el-repositorio-de-Benson).
