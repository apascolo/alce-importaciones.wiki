# ALCE Importaciones

Alce Importaciones actualmente utiliza una aplicación para manejar inventarios, compras, facturación y gestión de usuarios en su negocio, la aplicación que están usando es https://treinta.co. Hasta ahora esta aplicación les ha funcionado, sin embargo, ya necesitan funcionalidad específicas que esta aplicación no posee.

Por ese motivo, se me ha contactado para desarrollar una aplicación de gestión de inventario, compras y facturación partiendo de la base de las funcionalidades de `treinta.co` pero ahora, agregando las funcionalidades y características que Alce Importaciones necesita.

## Necesidades u objetivos que la aplicación debe cumplir

Entre otras cosas, las funcionalidades más destacadas de esta aplicación serán:

1. Debe ser una aplicación online, que se pueda acceder desde cualquier parte del mundo solo con tener internet.
2. Debe actualizar datos en tiempo real, incluyendo stock de productos, ventas registradas, etc.
3. Debe poder registrar compras a proveedor pero solo agregar al stock cuando se marque como recibida la mercancía.
4. Debe tener un sistema de gestión de usuarios y roles de usuario para restringir ciertas funcionalidades según el rol.
5. Debe poder agregar precios a productos de manera automática según los porcentajes establecidos en la configuración de la app. O si es un producto de fabricante, se debe poder colocar un precio específico a ese producto.
6. Debe poder permitir al vendedor seleccionar el metodo de pago de un cliente y el tipo de banco que se seleccionó para el pago.
7. Debe permitir colocar el método de entrega del producto, si fue por delivery, debe poder colocar detalles de la zona de entrega. Si fue un envío nacional, debe poder colocarse el número de guía del envío.
8. Debe tener una funcionalidad para cargar comprobante de pago y número de transferencia al hacer una venta.
9. Debe gestionar proveedores nacionales e internacionales (fabricantes).
10. Debe tener gráficos con estadísticas.
11. Debe tener filtros para mostrar movimientos por vendedores y/o fechas.
12. Debe tener la opción para generar facturas en PDF y generar listas de productos y precios en PDF o EXCEL.
13. Debe poder especificar en la venta el medio de captación del cliente.
14. Debe poder gestionar base de datos de clientes.
15. Debe haber una plataforma para que el cliente pueda ingresar y ver el estatus de su pedido y la lista de todas sus compras.
16. Debe tener la posibilidad de gestionar diferentes egresos en la aplicación.

Estas son algunas de las funcionalidades, entre las funcionalidades básicas de una aplicación de inventario, compra y facturación. La idea es expandir las funcionalidades de `treinta.co`.

## Tecnologías a utilizar

Este proyecto se realizará en Angular como framework para el frontend y NodeJS para el backend. Además, se utilizarán los servicios de hosting, storage, firestore, authentication y functions que ofrece Google mediante su stack de Firebase. Por otro lado, se utilizará TailwindCSS, Angular Materrial y otras librerías necesarias para las funcionalidades necesarias.

## Tiempo de desarrollo

El tiempo de desarrollo de esta aplicación es indeterminado, se esperaría terminar en un lapso de 3 ó 4 meses, pero debido a que no puedo dedicar el 100% del tiempo a este proyecto, y que solo la desarrollará una sola persona, el tiempo se podría extender.

