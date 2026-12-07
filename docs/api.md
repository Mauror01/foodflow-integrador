# FoodFlow — Contrato inicial de API

Contrato inicial de API revisado para Sprint 0. La clasificación HTTP D-16 y la representación monetaria D-15 fueron aprobadas por el estudiante el 06-12-2026.

## Productos
- `GET /api/products`: catálogo con nombre, descripción, disponibilidad y precio expresado como entero de centavos en `priceInCents`.
- `PATCH /api/products/:id/availability`: body `{ "isAvailable": false }`. Solo cambia disponibilidad.

## Pedidos
- `POST /api/orders`: body `{ "customerName": "Lucía", "items": [{ "productId": "OBJECT_ID", "quantity": 2 }], "notes": "Sin cebolla" }`.
- `GET /api/orders`: lista ordenada por fecha descendente.
- `GET /api/orders?status=LISTO`: filtra por estado.
- `GET /api/orders/:id`: detalle.
- `PATCH /api/orders/:id/status`: body `{ "status": "EN_PREPARACION" }`; también admite `LISTO`, `ENTREGADO` o `CANCELADO` sujeto a reglas.

El frontend no envía precios ni total. El backend resuelve precios y disponibilidad y calcula importes. Los importes se almacenan y transmiten como enteros de centavos con estos nombres: `priceInCents`, `unitPriceInCents`, `subtotalInCents` y `totalInCents`. Por ejemplo, ARS 8.500 se representa como `850000` y ARS 11.500 como `1150000`. El frontend puede convertirlos para mostrarlos en pesos argentinos.

En las respuestas, el catálogo usa `priceInCents`; las líneas de pedido usan `unitPriceInCents` y `subtotalInCents`; el total del pedido usa `totalInCents`. La lista y el detalle de pedidos devuelven los importes con estos mismos nombres.

## Respuestas
Éxito: `{ "data": { ... } }`.
Error: `{ "error": { "code": "INVALID_STATUS_TRANSITION", "message": "No se permite la transición solicitada desde el estado actual" } }`.

## Clasificación HTTP aprobada (D-16)

- `200`: consulta o actualización exitosa.
- `201`: creación exitosa.
- `400`: solicitud inválida, ID malformado o estado desconocido.
- `404`: recurso inexistente.
- `409`: conflicto con una regla de negocio o transición prohibida.
- `500`: error inesperado.

Un estado solicitado que no pertenece al conjunto conocido devuelve HTTP `400` con código `INVALID_STATUS`. Un estado conocido cuya transición no está permitida desde el estado actual devuelve HTTP `409` con código `INVALID_STATUS_TRANSITION`. Un ID malformado devuelve HTTP `400`; un ID válido sin recurso correspondiente devuelve HTTP `404`.

Los errores mantienen el formato `{ "error": { "code": "...", "message": "..." } }`.

## Consideraciones técnicas
- Numeración única generada en servidor con contador atómico o equivalente.
- Verificar disponibilidad al registrar.
- Guardar snapshots de nombre y precio unitario en el pedido.
- La numeración es global y no se reinicia diariamente (D-14).
- Los importes se almacenan y transmiten como enteros de centavos (D-15). El backend calcula los importes; el cliente no puede imponer precios ni totales.
