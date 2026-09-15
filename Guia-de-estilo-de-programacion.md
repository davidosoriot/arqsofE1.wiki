# Guía de estilo de programación

El proyecto usa **Laravel Pint** como formateador de código PHP, en vez de inventar un manual propio. Justificación: Pint viene incluido con Laravel (no hay que agregar ni configurar un linter externo desde cero), aplica por defecto el estándar **PSR-12** más las convenciones propias de Laravel, y se integra directamente con el análisis estático del proyecto — así el mismo comando que castiga el estilo también corrige lo que puede corregirse solo.

## Instalación

Pint ya viene como dependencia de desarrollo en cualquier proyecto Laravel nuevo (`composer.json`, bajo `require-dev`). No requiere instalación adicional.

## Configuración

Se usa el preset `laravel` (el que trae por defecto), con dos ajustes explícitos en `pint.json` en la raíz del proyecto:

```json
{
    "preset": "laravel",
    "rules": {
        "no_unused_imports": true,
        "ordered_imports": { "sort_algorithm": "alpha" }
    }
}
```

- `no_unused_imports`: evita que queden `use` de clases que ya no se usan (típico al copiar código de un taller y no limpiar).
- `ordered_imports`: los `use` quedan en orden alfabético, más fácil de revisar en un pull request.

## Cómo se usa

Antes de cada `commit`, cada integrante corre:

```bash
./vendor/bin/pint
```

Esto reformatea automáticamente todo el código PHP del proyecto (indentación, espacios, orden de imports, llaves, etc.) según el preset configurado.

Para solo verificar sin modificar nada (útil en un pipeline de CI más adelante):

```bash
./vendor/bin/pint --test
```

**Regla del equipo:** ningún `push` se acepta si `./vendor/bin/pint --test` falla. El arquitecto revisa esto en cada pull request antes de aprobar.
