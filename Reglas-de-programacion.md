# Reglas de programación

Reglas esenciales del proyecto, divididas por capa. Si un `push` no las sigue, el arquitecto lo remite a esta página antes de aprobar el pull request.

## Rutas (`routes/web.php`)

1. Toda ruta debe estar asociada a un controlador — nunca una `Closure` con lógica de negocio inline.
2. Las rutas de administrador van agrupadas bajo el prefijo `/admin` y con el middleware `auth` + `es.administrador`.
3. Toda ruta con nombre (`->name(...)`) sigue el patrón `recurso.accion` (ej. `productos.index`, `admin.productos.store`).

## Controladores (`app/Http/Controllers`)

4. Nunca hacer `echo` ni `dd()` en un controlador que vaya a `commit` — solo `return view(...)` o `return redirect(...)`.
5. Un método de controlador no accede directamente a `$_GET`/`$_POST`; siempre usa el objeto `Request` inyectado.
6. Toda validación de entrada usa `$request->validate([...])`, nunca verificaciones manuales de `if (empty(...))`.
7. Los controladores de `/admin` viven en `app/Http/Controllers/Admin`; los de usuario final, directo en `app/Http/Controllers`. No se comparte un mismo controlador entre las dos secciones.

## Modelos (`app/Models`)

8. Todo modelo declara explícitamente su `$fillable` — nunca `$guarded = []`.
9. Toda relación del diagrama de clases se implementa como método de relación Eloquent (`belongsTo`, `hasMany`, `belongsToMany`), nunca como consulta SQL manual dentro del modelo.
10. La lógica de negocio de una clase (ej. `calcularTotal()` en Carrito) vive en el modelo, no en el controlador.

## Vistas (`resources/views`)

11. Toda vista debe ser Blade (`.blade.php`), nunca PHP plano.
12. Nunca abrir y cerrar `<?php ?>` dentro de una vista para lógica de negocio — solo directivas Blade (`@if`, `@foreach`, etc.).
13. Toda vista de usuario final extiende `layouts.app`; toda vista de administrador extiende `layouts.admin`. Nunca se comparte un layout entre las dos secciones.
14. Todo texto visible al usuario sale de `resources/lang/*` a través de `__('archivo.clave')` — nunca texto plano en el HTML.

## General

15. Cada archivo nuevo lleva un comentario de autor en la primera línea (`// Autor: Nombre Apellido`).
16. Antes de hacer `push`: correr `./vendor/bin/pint` (ver [Guía de estilo](Guia-de-estilo-de-programacion)).
