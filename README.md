# engineering-handbook

Reglas y buenas prácticas con las que trabajo en mis proyectos personales. Responde una sola pregunta: **¿cómo trabajo?**

Las reglas sirven para trabajar a mano o con agentes de IA. Unas aplican siempre; las demás, solo en los proyectos que las ocupan.

## Módulos

**Base, en todos los proyectos:**

| Módulo | Prefijo | Cubre |
|---|---|---|
| [workflow](workflow.md) | WRK | Cómo se trabaja una tarea, a mano o con un agente |
| [git](git.md) | GIT | Commits, ramas y versiones |
| [code](code.md) | COD | Nombres, comentarios y estilo |
| [documentation](documentation.md) | DOC | README, CHANGELOG y ADR |
| [security](security.md) | SEC | Secretos y datos sensibles |

**Específicos, según el proyecto:**

| Módulo | Prefijo | Para proyectos con |
|---|---|---|
| [web](web.md) | WEB | Sitios estáticos |
| [database](database.md) | DB | Base de datos propia |
| [legacy-php](legacy-php.md) | PHP | PHP 5 heredado, sin control de versiones |

Si una regla específica contradice a una base, gana la específica.

## Formato de una regla

```
### GIT-001 · Título — DEBE

Qué se pide, en una o dos líneas.

**Por qué:** la razón, en una o dos líneas.

✔ ejemplo correcto
✘ ejemplo incorrecto
```

Niveles de obligación ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)):

- **DEBE / NO DEBE**: obligatorio; romperlo es un error.
- **DEBERÍA**: lo normal; se puede omitir con una razón clara.
- **PUEDE**: opcional.

Si un proyecto no cumple un DEBE, anota en su documentación el motivo y la fecha; así se sabe que fue una decisión y no un descuido.

Los IDs no se reutilizan. Si una regla se elimina, su ID queda retirado.

## Uso con IA

El archivo global de Claude (`~/.claude/CLAUDE.md`) carga los módulos base en cualquier proyecto. Los específicos se cargan desde el `CLAUDE.md` de cada proyecto, para que un agente solo lea lo que le toca. Un cambio en el handbook aplica desde la siguiente sesión, sin instalar nada.

En una computadora nueva:

1. Clonar el repositorio en `~/Desktop/PROJECTS/engineering-handbook`.
2. Poner en `~/.claude/CLAUDE.md` los módulos base:

   ```
   @~/Desktop/PROJECTS/engineering-handbook/workflow.md
   @~/Desktop/PROJECTS/engineering-handbook/git.md
   @~/Desktop/PROJECTS/engineering-handbook/code.md
   @~/Desktop/PROJECTS/engineering-handbook/documentation.md
   @~/Desktop/PROJECTS/engineering-handbook/security.md
   ```

3. En la raíz de cada proyecto, un `CLAUDE.md` con sus módulos específicos. Por ejemplo, en un sistema PHP heredado:

   ```
   @~/Desktop/PROJECTS/engineering-handbook/legacy-php.md
   ```

Para traer cambios hechos en otra computadora: `git pull`.
