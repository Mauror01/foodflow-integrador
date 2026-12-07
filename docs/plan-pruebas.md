# FoodFlow — Plan inicial de pruebas

Las pruebas solo se marcarán como ejecutadas después de correrlas y revisar su salida.

## Backend
- Consultar catálogo con productos disponibles/no disponibles.
- Verificar la precarga de los seis productos de demostración, sus descripciones, precios y disponibilidad inicial.
- Cambiar disponibilidad; validar ID inválido y producto inexistente.
- Crear pedido válido con uno y varios productos.
- Rechazar nombre vacío, items vacío, cantidades cero/negativas/decimales.
- Rechazar producto inexistente o no disponible.
- Verificar que precios/totales manipulados no afectan el cálculo.
- Verificar representación y cálculo exacto de importes enteros en centavos, incluidos ARS 8.500 (`850000`) y ARS 11.500 (`1150000`).
- Verificar número correlativo global sin reinicio diario, unicidad e incluida concurrencia.
- Verificar estado inicial RECIBIDO.
- Aceptar observaciones ausentes.
- Listar y filtrar todos los estados; rechazar filtro inválido.
- Detalle: ID malformado 400 y recurso inexistente con ID válido 404.
- Verificar snapshots históricos de nombres y precios.
- Aceptar transiciones válidas; rechazar saltos y retrocesos.
- Rechazar un estado solicitado desconocido con HTTP 400 y código `INVALID_STATUS`.
- Rechazar una transición conocida pero prohibida desde el estado actual con HTTP 409 y código `INVALID_STATUS_TRANSITION`.
- Verificar que un error inesperado del servidor produzca HTTP 500, mantenga el formato `{ "error": { "code": "...", "message": "..." } }` y no exponga detalles internos sensibles.
- Permitir cancelar RECIBIDO, EN_PREPARACION y LISTO.
- Rechazar cancelar ENTREGADO y modificar CANCELADO.

## Frontend
- Menú indica disponibilidad y bloquea selección no disponible.
- Cambio de disponibilidad refleja respuesta del servidor.
- Formulario valida nombre, productos y cantidades.
- Observaciones opcionales.
- Errores API visibles.
- Lista, filtros, estados y detalle correctos.
- Acciones no permitidas no aparecen o quedan deshabilitadas.

## E2E
- Consultar menú y registrar pedido.
- Intentar agregar producto no disponible.
- Ver pedido en RECIBIDO.
- Avanzar hasta ENTREGADO.
- Cancelar pedido antes de entrega.
- Verificar que pedido entregado no puede cancelarse.
- Consultar detalle e historial.

No alterar tests para ocultar defectos; corregir implementación o revisar explícitamente el requisito.
