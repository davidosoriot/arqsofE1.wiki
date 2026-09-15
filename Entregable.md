# Entregable 1 — Arquitectura MVC

## 1. Logo del equipo

**Los del Corte**


<img width="2000" height="2000" alt="losdelcorte" src="https://github.com/user-attachments/assets/d76c77d9-dd3b-4a06-b3d0-d2cec7fae718" />


## 2. Modelo verbal definitivo

Carnicería Virtual es una tienda web para la venta de productos cárnicos (res, cerdo, pollo, embutidos). El cliente navega el catálogo por categorías y tipo de carne, arma su pedido en un carrito, y completa el pago en línea (efectivo, transferencia, tarjeta o PSE), con seguimiento del estado de su pedido. El administrador gestiona el catálogo, las categorías, el inventario, las promociones por día/tipo de carne y el estado de los pedidos desde un panel independiente.

**Alcance:** registro e inicio de sesión, catálogo con categorías, carrito de compras, generación y seguimiento de pedidos, procesamiento de pago, y gestión de promociones — el ciclo completo de compra de extremo a extremo.

**Actores:** Usuario con rol *cliente* (compra) y Usuario con rol *administrador* (gestiona el negocio).

**Beneficio:** digitaliza una carnicería tradicional para que sus clientes compren desde el celular sin perder la atención especializada del negocio de barrio, y le da al dueño control operativo real sobre inventario y pedidos.

## 3. Diagrama de clases

<img width="1930" height="1726" alt="diagrama-clases-carniceria-virtual" src="https://github.com/user-attachments/assets/504ca162-b149-4beb-a2d6-52a0e3c5c348" />


7 clases del dominio: Usuario, Categoría, Producto, Carrito, Pedido, Pago y Promoción. Carrito y Pedido se relacionan con Producto mediante tablas pivote (muchos a muchos), sin clases intermedias adicionales — así cada asociación se traduce directamente en relaciones Eloquent (`belongsToMany`) entre las dos clases que conecta.

## 4. Diagrama de arquitectura MVC

<img width="2866" height="491" alt="diagrama-arquitectura-mvc" src="https://github.com/user-attachments/assets/ba6e1b57-c6d3-4ee7-90a6-63af26c068c8" />


El navegador del cliente hace una petición HTTP que las rutas de Laravel despachan a un controlador. El controlador consulta o actualiza el modelo (Eloquent), que a su vez lee o escribe en la base de datos MySQL. El controlador pasa los datos a una vista Blade, que se renderiza como HTML y se devuelve al cliente.
