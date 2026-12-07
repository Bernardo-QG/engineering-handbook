# code

Código simple que se entienda al volver a él meses después.

### COD-001 · Nombres descriptivos; lo nuevo en inglés — DEBERÍA

Variables, funciones, archivos y tablas nuevas van en inglés, con nombres que digan qué son y sin abreviaturas salvo las universales (`id`, `url`, `db`). Lo que ya existe en español no se renombra solo por el idioma: se traduce cuando se reescribe esa parte. Los comentarios y la documentación van en español. En sistemas cuyo negocio está en español (SICAP), los términos de negocio se quedan en español y el resto va en inglés (PHP-022).

**Por qué:** el nombre es la primera documentación; renombrar código que funciona solo por idioma es riesgo sin beneficio, y así el inglés entra de forma gradual.

✔ Función nueva `calculateMonthlyBalance()` junto a la existente `DameNombre()`
✘ `calc2()` · `$datos` · renombrar 70 funciones en un solo commit

### COD-002 · Comentario donde el nombre no alcanza — DEBERÍA

Una función lleva un comentario breve cuando su nombre y sus parámetros no bastan para saber qué hace o por qué existe. Explica el porqué, no el cómo línea por línea.

**Por qué:** el código ya dice el cómo; el porqué se pierde si no se escribe, y un comentario que repite el nombre solo hace ruido.

```php
// ✔ Agrupa las alertas por persona y periodo: la UIF pide un solo reporte por socio al mes.
function groupAlerts(...)

// ✔ (sin comentario)
function closeForm()

// ✘ Recorre el arreglo y suma 1
function groupAlerts(...)
```

### COD-003 · Sin código ni archivos muertos — DEBE

No se deja código comentado "por si acaso", funciones sin uso ni archivos (imágenes, scripts, documentos) que nada referencia. Para recuperarlos está git.

**Por qué:** el código muerto confunde y nadie se atreve a borrarlo después.

✔ Borrar el bloque y explicarlo en el commit
✘ `/* versión anterior ... 80 líneas ... */`

### COD-004 · Simple antes que ingenioso — DEBERÍA

Se elige la solución más directa. No se abstrae hasta que el mismo patrón aparece por tercera vez.

**Por qué:** una abstracción prematura cuesta más de mantener que el código repetido.

✔ Dos funciones parecidas y claras
✘ Una clase genérica con cinco parámetros para dos casos

### COD-005 · Formato uniforme — DEBERÍA

Todo proyecto lleva `.editorconfig`: UTF-8, fin de línea LF, sangría de 4 espacios (2 en HTML, CSS, JS y JSON) y salto de línea final.

**Por qué:** evita diferencias falsas en los diffs y problemas de acentos.

El fin de línea en git lo asegura GIT-008.

✔ `.editorconfig` en la raíz desde el primer commit
✘ Archivos mezclando CRLF/LF y tabs/espacios
