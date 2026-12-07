# FoodFlow — Alcance funcional

## Propósito y usuario
El personal del food truck registra pedidos y controla su preparación y entrega. El cliente no opera la aplicación.

## Incluido
1. Consultar catálogo fijo y disponibilidad.
2. Marcar productos disponibles/no disponibles.
3. Registrar pedidos con nombre, productos, cantidades y observaciones opcionales.
4. Calcular importes en backend.
5. Listar y filtrar pedidos por estado.
6. Consultar detalle.
7. Avanzar estados y cancelar antes de entregar.

## Catálogo ficticio de demostración

El estudiante aprobó este menú ficticio exclusivamente para demostración y pruebas. Todos los productos comienzan disponibles. No constituye el menú productivo.

| Producto | Descripción | Precio inicial | Disponibilidad |
|---|---|---:|---|
| Hamburguesa clásica | Carne, lechuga, tomate y aderezo | ARS 8.500 | Disponible |
| Hamburguesa doble cheddar | Doble carne, doble cheddar y aderezo | ARS 11.500 | Disponible |
| Lomito completo | Carne vacuna, jamón, queso, lechuga y tomate | ARS 10.500 | Disponible |
| Papas fritas | Porción individual | ARS 3.500 | Disponible |
| Papas cheddar | Papas fritas con salsa cheddar | ARS 4.800 | Disponible |
| Gaseosa en lata | 354 ml | ARS 2.000 | Disponible |

## Excluido
Autopedido público, pagos, facturación, delivery/repartidores, multi-local, alta/edición/eliminación de productos, edición o borrado de pedidos, reportes, promociones y autenticación/roles salvo que la consigna los exija.

## Reglas funcionales
- El menú se precarga en la base de datos.
- La app no crea, edita ni elimina productos; solo cambia su disponibilidad.
- Los productos no disponibles no pueden agregarse a nuevos pedidos.
- El nombre del cliente es obligatorio y no puede quedar vacío tras quitar espacios.
- Cada pedido contiene al menos un producto.
- Las cantidades son enteros mayores que cero.
- El backend obtiene precios y calcula subtotales y total.
- Cada ítem guarda una instantánea de nombre y precio unitario.
- Observaciones opcionales.
- Número correlativo único generado por backend.
- Todo pedido comienza en RECIBIDO.
- Se permiten únicamente transiciones secuenciales o cancelación antes de entregar.
- ENTREGADO y CANCELADO son estados terminales.

## Tabla de estados
| Estado actual | Transiciones permitidas |
|---|---|
| RECIBIDO | EN_PREPARACION, CANCELADO |
| EN_PREPARACION | LISTO, CANCELADO |
| LISTO | ENTREGADO, CANCELADO |
| ENTREGADO | Ninguna |
| CANCELADO | Ninguna |

## Criterio de terminado
Las cinco historias están implementadas y probadas, el flujo completo funciona y la documentación/evidencias reales están registradas.
