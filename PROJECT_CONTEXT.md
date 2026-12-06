# FoodFlow — Contexto del proyecto

## Objetivo
Aplicación web interna para registrar pedidos de un food truck, visualizar su preparación y seguirlos hasta su entrega o cancelación.

## Decisiones aprobadas
- Nombre: FoodFlow.
- Operación interna: los empleados registran y gestionan pedidos desde una computadora o tablet.
- Menú fijo precargado: no se crean, editan ni eliminan productos desde la aplicación.
- Identificación por número correlativo visible (#001, #002...).
- Se registra el nombre del cliente.
- Observaciones opcionales.
- Se permite cancelar pedidos antes de entregarlos.
- Los productos pueden marcarse temporalmente como disponibles/no disponibles.
- Un producto no disponible no puede agregarse a pedidos nuevos.

## Estados
RECIBIDO -> EN_PREPARACION -> LISTO -> ENTREGADO.
Desde RECIBIDO, EN_PREPARACION o LISTO se puede pasar a CANCELADO.
ENTREGADO y CANCELADO son terminales. No se permiten saltos, retrocesos ni reactivaciones.

## Alcance
Incluye consultar menú, cambiar disponibilidad, registrar pedidos, calcular totales en backend, listar/filtrar pedidos, consultar detalle, avanzar estados y cancelar pedidos.
Excluye autopedido público, pagos, facturación, delivery, multi-local, alta/edición/eliminación de productos, edición de pedidos, reportes, promociones y autenticación/roles salvo exigencia de la consigna.

## Stack propuesto
React + Vite; Node.js + Express; MongoDB + Mongoose; Vitest + Supertest; React Testing Library; Playwright; GitHub; despliegue frontend/backend y MongoDB Atlas.

## Reglas de trabajo
Separar requisitos de consigna, decisiones aprobadas y propuestas. No ampliar alcance sin aprobación. Planificar antes de implementar. Trabajar una historia por vez. No afirmar ejecución de comandos/tests sin ver su salida. No inventar evidencias. No incluir secretos. Registrar el uso real de ChatGPT; no afirmar uso de Claude.
