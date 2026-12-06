# FoodFlow — Registro de decisiones

Decisiones funcionales aprobadas por el estudiante el 06-12-2026.

| ID | Tema | Decisión | Estado |
|---|---|---|---|
| D-01 | Nombre | FoodFlow | Aprobada |
| D-02 | Operación | Interna, empleados | Aprobada |
| D-03 | Menú | Fijo, precargado; sin CRUD | Aprobada |
| D-04 | Identificación | Número correlativo visible | Aprobada |
| D-05 | Cliente | Nombre obligatorio | Aprobada |
| D-06 | Observaciones | Opcionales | Aprobada |
| D-07 | Cancelación | Permitida antes de entregar; terminal | Aprobada |
| D-08 | Disponibilidad | Cambiable por el empleado | Aprobada |
| D-09 | Frontend | React + Vite | Propuesta técnica |
| D-10 | Backend | Node.js + Express | Propuesta técnica |
| D-11 | Datos | MongoDB + Mongoose | Propuesta técnica |
| D-12 | Testing | Vitest, Supertest, Testing Library, Playwright | Propuesta técnica |

## Precisiones
- Cambiar disponibilidad no permite modificar nombre, descripción o precio ni crear/eliminar productos.
- Pedidos históricos conservan nombre y precio unitario al momento de la compra.
- La numeración se generará en backend mediante contador atómico o mecanismo equivalente.
- Propuesta pendiente de confirmación: numeración global, sin reinicio diario.
- CANCELADO puede aplicarse desde RECIBIDO, EN_PREPARACION o LISTO, nunca desde ENTREGADO.
- No se borran pedidos.

## Verificación académica
La plantilla de ejemplo está redactada para Claude. FoodFlow documentará honestamente el uso de ChatGPT. Confirmar con la tutora si ChatGPT satisface el requisito académico referido al asistente de IA.
