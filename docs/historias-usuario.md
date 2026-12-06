# FoodFlow — Historias de usuario

## HU-01 — Consultar menú y disponibilidad
Como empleado, quiero consultar los productos y su disponibilidad para saber qué puedo ofrecer.
- Se muestran nombre, descripción, precio y disponibilidad.
- Los productos no disponibles siguen visibles e identificados.
- El empleado puede cambiar disponibilidad.
- No se pueden crear, editar ni eliminar productos.
- Un producto no disponible no puede agregarse a un pedido.
- Se contempla catálogo vacío.

## HU-02 — Registrar pedido
Como empleado, quiero registrar un pedido con nombre, productos y cantidades para enviarlo a preparación.
- Nombre obligatorio, no vacío tras trim.
- Al menos un producto.
- Producto existente y disponible al registrar.
- Cantidad entera mayor que cero.
- Backend obtiene precios y calcula subtotales/total.
- El cliente no puede imponer precio ni total.
- Observaciones opcionales.
- Estado inicial RECIBIDO.
- Número correlativo único.
- Datos inválidos no generan pedido.

## HU-03 — Listar y filtrar pedidos
Como empleado, quiero visualizar y filtrar pedidos para organizar cocina.
- Mostrar número, cliente, fecha, total y estado.
- Filtrar por RECIBIDO, EN_PREPARACION, LISTO, ENTREGADO o CANCELADO.
- Ordenar del más reciente al más antiguo.
- Mostrar estado vacío si no hay resultados.
- Filtro inválido devuelve error de validación.

## HU-04 — Avanzar o cancelar pedido
Como empleado, quiero avanzar o cancelar un pedido para reflejar su progreso.
- RECIBIDO -> EN_PREPARACION.
- EN_PREPARACION -> LISTO.
- LISTO -> ENTREGADO.
- RECIBIDO, EN_PREPARACION y LISTO pueden pasar a CANCELADO.
- No se permiten saltos, retrocesos, cancelar ENTREGADO ni modificar CANCELADO.
- Transición inválida no modifica el pedido.
- Pedido inexistente devuelve 404.

## HU-05 — Consultar detalle
Como empleado, quiero consultar el detalle para verificar qué preparar y entregar.
- Mostrar número, cliente, fecha, observaciones y estado.
- Mostrar producto, cantidad, precio unitario histórico y subtotal.
- Mostrar total general.
- El precio histórico no cambia si luego cambia el precio del catálogo.
- ID inválido devuelve 400; pedido inexistente devuelve 404.

## Definition of Done
Criterios cumplidos, validación backend, pruebas ejecutadas, errores visibles, revisión de código y evidencia auténtica.
