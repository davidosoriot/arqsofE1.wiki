# Funcionalidades interesantes

Las 4 funcionalidades del proyecto que van más allá de crear, editar, borrar y leer:

## 1. Búsqueda de productos por nombre o tipo de carne

El catálogo acepta un parámetro `?q=` que filtra por nombre o tipo de carne (`LIKE`), sin necesidad de una ruta separada.

**Archivo:** `app/Http/Controllers/CatalogoController.php`
**Línea:** 16 (método `index()`), lógica de búsqueda desde la línea 20.

## 2. Promociones vigentes hoy

Cada promoción sabe si está vigente según el día de la semana actual (`Promocion::estaVigente()`). El catálogo filtra y muestra solo las que aplican hoy.

**Archivo:** `app/Http/Controllers/CatalogoController.php`
**Línea:** 36 (método `promocionesVigentes()`).
**Lógica del modelo:** `app/Models/Promocion.php`, método `estaVigente()`.

## 3. Top 3 productos más vendidos

Agrega la tabla pivote `pedido_producto` (suma de cantidades por producto) y devuelve los 3 con más unidades vendidas.

**Archivo:** `app/Http/Controllers/CatalogoController.php`
**Línea:** 46 (método `masVendidos()`).

## 4. Factura del pedido en PDF

Genera un PDF descargable con el detalle del pedido (productos, cantidades, precios y total), usando `barryvdh/laravel-dompdf`.

**Archivo:** `app/Http/Controllers/PedidoController.php`
**Línea:** 23 (método `facturaPdf()`).

> **Nota de instalación:** esta funcionalidad requiere `composer require barryvdh/laravel-dompdf`, que no viene por defecto con Laravel. Correrlo antes de probar la ruta `/pedidos/{pedido}/factura`.
