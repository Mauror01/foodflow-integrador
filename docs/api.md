# FoodFlow — Contrato inicial de API

Contrato propuesto, a revisar antes de implementar.

## Productos
- `GET /api/products`: catálogo con nombre, descripción, precio y disponibilidad.
- `PATCH /api/products/:id/availability`: body `{ "isAvailable": false }`. Solo cambia disponibilidad.

## Pedidos
- `POST /api/orders`: body `{ "customerName": "Lucía", "items": [{ "productId": "OBJECT_ID", "quantity": 2 }], "notes": "Sin cebolla" }`.
- `GET /api/orders`: lista ordenada por fecha descendente.
- `GET /api/orders?status=LISTO`: filtra por estado.
- `GET /api/orders/:id`: detalle.
- `PATCH /api/orders/:id/status`: body `{ "status": "EN_PREPARACION" }`; también admite `LISTO`, `ENTREGADO` o `CANCELADO` sujeto a reglas.

El frontend no envía precios ni total. El backend resuelve precios, disponibilidad y cálculo.

## Respuestas
Éxito: `{ "data": { ... } }`.
Error: `{ "error": { "code": "INVALID_STATUS_TRANSITION", "message": "No se puede realizar esta transición" } }`.

## HTTP propuestos
200 consulta/actualización; 201 creación; 400 datos, ID, filtro o transición inválida; 404 recurso inexistente; 409 conflicto de negocio; 500 error inesperado.

## Consideraciones técnicas
- Numeración única generada en servidor con contador atómico o equivalente.
- Verificar disponibilidad al registrar.
- Guardar snapshots de nombre y precio unitario en el pedido.
- Definir almacenamiento monetario evitando errores de precisión binaria.
