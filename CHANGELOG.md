# Changelog

Todos los cambios relevantes del handbook. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

Una regla nueva sube la versión menor; quitar o cambiar el sentido de una regla sube la mayor; corregir redacción o ejemplos sube el parche.

## [Sin publicar]

## [2.0.0] - 2026-12-06

### Agregado

- Módulo `workflow` (WRK-001 a WRK-006): cómo se trabaja una tarea, a mano o con un agente.
- README: módulos base y específicos por proyecto, y cómo anotar una excepción a un DEBE.
- GIT-009: commits y pull requests sin firmas de agentes (`Co-Authored-By` de una IA, ligas a sesiones, "Generated with …").
- PHP-008 a PHP-011: entrada limpia a SQL, funciones comunes en clases, consultas por `Sql` y arranque con `guard_modulo`, según la migración gradual en curso.
- PHP-012, PHP-013 y PHP-015: consultas manuales con base explícita y `SELECT` previo, verificar menú + archivo del servidor + permiso, y separar el entregable de auditoría del análisis interno.
- PHP-016 a PHP-020, PHP-022 y PHP-023: base canónica única, variaciones de entidad en configuración, capas de dependencia, dos bitácoras, retornos predecibles, idioma de los nombres (patrón en inglés, negocio en español) y forma de los nombres (PSR-1). Sustituyen los documentos de estándares que había en cada instalación.
- PHP-024 y PHP-025: respetar la codificación de la instalación y subir en orden.

### Cambiado

- COD-002: el comentario va donde el nombre no alcanza, ya no en cada función; pasa a DEBERÍA.
- DOC-002: el CHANGELOG solo es obligatorio en proyectos que publican versiones.
- GIT-007: `.env.example` no se ignora.
- PHP-002: cuándo se borra un respaldo.
- PHP-007: comparar la salida al reemplazar una función o clase común.
- GIT-008: excepción para scripts de Windows (`*.cmd`, `*.bat`) con `eol=crlf`.
- COD-001: en sistemas con negocio en español, los términos de negocio se quedan en español (PHP-022).
- PHP-009: las clases salen de la base canónica (PHP-016), ya no de la instalación más avanzada.
- PHP-004: lo que toca un requerimiento se migra completo, también si la instalación aún no tiene las clases comunes.
- PHP-011: excepción para lo que no es pantalla (PDF, descargas).
- PHP-017: el ejemplo ya no usa el nombre de una entidad.
- PHP-018: ubica `Session`, `Validator`, `Html`, `Paginator` y `ReportExporter` en las capas.
- DB-003: ninguna política de escritura para el rol `anon`; RLS activo no basta.
- COD-001: lo nuevo en inglés; lo existente en español no se renombra solo por idioma, se traduce al reescribirlo.
- WEB-005 y WEB-006: `og:image`, `og:url` y `canonical` van con URL absoluta.
- COD-003: también aplica a archivos sin referencia (imágenes, scripts, documentos).

### Eliminado

- PHP-014 (pasó a PHP-013) y PHP-021 (el orden de migración va en la estrategia de cada sistema). Sus IDs quedan retirados.

## [1.0.0] - 2026-11-24

### Agregado

- Módulos `git` (GIT-001 a GIT-008), `code` (COD-001 a COD-005), `documentation` (DOC-001 a DOC-004), `security` (SEC-001 a SEC-004), `web` (WEB-001 a WEB-006), `database` (DB-001 a DB-006) y `legacy-php` (PHP-001 a PHP-007).
- Formato de reglas con ID, nivel de obligación RFC 2119, porqué y ejemplo correcto e incorrecto.
- `.editorconfig`, `.gitattributes` con fin de línea LF y `.gitignore`.
