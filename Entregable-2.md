El dominio utilizado para la aplicacion es https://cosmetic-s-lac.shop/en/store/catalogo/

*A continuación se presenta el diagrama de clases y arquitectura actualizado del proyecto **Leaf & Root**, completamente alineado con el código final del sistema.*

##  Diagrama de Clases

- Atributos reales de los modelos de Django  
- Métodos conceptuales (implementados en vistas o servicios)  
- Relaciones exactas entre entidades (Customer, Product, Order, Cart, etc.)

![Imagen de WhatsApp 2025-11-23 a las 17 27 30_dfdd898b](https://github.com/user-attachments/assets/181ea0ae-5ee5-48af-aeec-1e020260ad31)

## Diagrama de Arquitectura

- Se agregaron aplicaciones externas reales

![Imagen de WhatsApp 2025-11-23 a las 17 20 11_1ebff445](https://github.com/user-attachments/assets/cd5112f4-dc47-465e-9e79-48c113595582)

# Análisis de usabilidad
- Le pedimos a dos amigas que realizaran diferentes acciones dentro de la pagina y estos son algunos datos de su uso (ambos casos de uso fueron en celular)

| Acción | Comentario | Posible Mejora | Implementación de la mejora? |
|--------|----------------------|----------------------|-----------------------------|
| Buscar un producto y aplicar filtros en el catálogo | La navegación es fluida, los filtros funcionan bien y la barra de búsqueda responde correctamente; es sencillo entrar al detalle del producto y ver su información | La vista de detalle podría mostrar la información más distribuida visualmente (nutriscore, etiquetas, valores nutricionales) | Si |
| Agregar y eliminar un producto del carrito de compras | Es fácil agregar productos desde el catálogo o el detalle, y retirarlos desde el carrito; la retroalimentación visual es clara | Sería útil permitir actualizar la cantidad directamente desde el catálogo sin entrar al carrito | Si |
| Agregar o quitar productos de la lista de deseos (wishlist) | Es fácil de usar desde el detalle del producto; el icono de favoritos es intuitivo y está bien posicionado | Permitir añadir/quitar desde el listado general de productos para reducir clics | Algo |
| Realizar una compra (checkout) y generar una orden | El flujo es claro: revisar carrito → seleccionar método de pago → confirmar. La interfaz guía bien al usuario | Mostrar una vista previa de factura antes de confirmar, o permitir editar dirección y pago en la misma pantalla | Algo |
| Consultar una receta vegetariana (API externa TheMealDB) | La función es clara, el botón es accesible y el contenido es fácil de leer; buena integración visual | Las instrucciones podrían destacarse más, usar layout más atractivo o permitir guardar recetas favoritas | No |

