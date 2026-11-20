# Fechas / Dates

**[🇪🇸 Español](#-español)** · **[🇬🇧 English](#-english)**

---

## 🇪🇸 Español

En el dialecto 3 el tipo `DATE` de Firebird **no tiene componente de hora**. Laravel formatea todo valor temporal con un único formato (`Y-m-d H:i:s`), y Firebird rechaza grabar o comparar ese texto contra una columna `DATE` con un error de conversión de cadena (por ejemplo `-303 conversion error from string`).

El driver lo resuelve en dos capas: el *query builder* y los modelos Eloquent.

### Query builder: objetos de fecha (desde la v4.0.7)

`insert()`, `update()`, `where()`, `whereBetween()` y `upsert()` aceptan un objeto de fecha (`Carbon`, `now()`, `DateTimeInterface`) contra una columna `DATE`. El driver declara ese parámetro como `TIMESTAMP` (`cast(? as timestamp)`) y Firebird descarta la hora al guardarlo en la `DATE`:

```php
DB::table('pedidos')->insert(['fecha_emision' => now()]);       // se graba solo la fecha
DB::table('pedidos')->whereDate('fecha_emision', now())->get(); // comparar por día
```

Tres detalles:

- `where('fecha_emision', $carbon)` con hora compara contra la **medianoche guardada**, así que no coincide con un `Carbon` que tenga hora. Para comparar por día se usa `whereDate()`.
- Un **texto** con hora (`'2026-11-18 10:00:00'`) en una columna `DATE` **sigue fallando**: es un valor del usuario y no un objeto de fecha, y la conversión es comportamiento de Firebird. Pasá la fecha como `'Y-m-d'` o como objeto de fecha.
- El dialecto 1 no tiene un tipo `DATE` separado y acepta el texto, por lo que no cambia.

### Eloquent: cast `date` sin hora

La solución para los modelos está en la capa del modelo, usando el cast que ya se declara. Hay dos formas:

**1. Trait `SerializesFirebirdDates`:**

```php
use Benson\LaravelFirebird\Eloquent\Concerns\SerializesFirebirdDates;
use Illuminate\Database\Eloquent\Model;

class Pedido extends Model
{
    use SerializesFirebirdDates;

    protected $casts = [
        'fecha_emision' => 'date',      // se graba como 2026-06-18
        'creado_en'     => 'datetime',  // se graba como 2026-06-18 13:45:00
    ];
}
```

**2. Modelo base `Benson\LaravelFirebird\Eloquent\Model`** (ya incluye el trait):

```php
use Benson\LaravelFirebird\Eloquent\Model;

class Pedido extends Model
{
    protected $casts = ['fecha_emision' => 'date'];
}
```

Comportamiento:

| Cast | Se asigna | Va a la base |
| --- | --- | --- |
| `date` | `'2026-06-18'` | `2026-06-18` |
| `date` | `Carbon` con hora | `2026-06-18` (se descarta la hora) |
| `datetime` | `Carbon` con hora | `2026-06-18 13:45:00` |

La lectura sigue devolviendo instancias de `Carbon`. El trait actúa sobre los atributos con cast `date` o `immutable_date`; las escrituras con el query builder las cubre el parámetro `TIMESTAMP` descrito arriba.

---

## 🇬🇧 English

In dialect 3, Firebird's `DATE` type **has no time component**. Laravel formats every temporal value with a single format (`Y-m-d H:i:s`), and Firebird refuses to store or compare that string against a `DATE` column, with a string conversion error (for example `-303 conversion error from string`).

The driver solves it in two layers: the *query builder* and Eloquent models.

### Query builder: date objects (since v4.0.7)

`insert()`, `update()`, `where()`, `whereBetween()` and `upsert()` accept a date object (`Carbon`, `now()`, `DateTimeInterface`) against a `DATE` column. The driver declares that parameter as `TIMESTAMP` (`cast(? as timestamp)`) and Firebird drops the time when storing it in the `DATE`:

```php
DB::table('pedidos')->insert(['fecha_emision' => now()]);       // only the date is stored
DB::table('pedidos')->whereDate('fecha_emision', now())->get(); // compare by day
```

Three details:

- `where('fecha_emision', $carbon)` with a time compares against the **stored midnight**, so it does not match a `Carbon` that has a time. Use `whereDate()` to compare by day.
- A date-time **string** (`'2026-11-18 10:00:00'`) in a `DATE` column **still fails**: it is a user-provided value and not a date object, and the conversion is Firebird's behavior. Pass the date as `'Y-m-d'` or as a date object.
- Dialect 1 has no separate `DATE` type and accepts the string, so nothing changes there.

### Eloquent: `date` cast without a time

The fix for models lives in the model layer, using the cast you already declare. There are two ways:

**1. `SerializesFirebirdDates` trait:**

```php
use Benson\LaravelFirebird\Eloquent\Concerns\SerializesFirebirdDates;
use Illuminate\Database\Eloquent\Model;

class Pedido extends Model
{
    use SerializesFirebirdDates;

    protected $casts = [
        'fecha_emision' => 'date',      // stored as 2026-06-18
        'creado_en'     => 'datetime',  // stored as 2026-06-18 13:45:00
    ];
}
```

**2. Base model `Benson\LaravelFirebird\Eloquent\Model`** (already includes the trait):

```php
use Benson\LaravelFirebird\Eloquent\Model;

class Pedido extends Model
{
    protected $casts = ['fecha_emision' => 'date'];
}
```

Behavior:

| Cast | Assigned | Stored |
| --- | --- | --- |
| `date` | `'2026-06-18'` | `2026-06-18` |
| `date` | `Carbon` with a time | `2026-06-18` (time dropped) |
| `datetime` | `Carbon` with a time | `2026-06-18 13:45:00` |

Reading still returns `Carbon` instances. The trait acts on attributes cast to `date` or `immutable_date`; query-builder writes are covered by the `TIMESTAMP` parameter described above.
