# FoodFlow — Registro de decisiones

D-01 a D-08 son decisiones funcionales aprobadas por el estudiante el 06-12-2026. D-09 a D-16 fueron aprobadas por el estudiante el 06-12-2026. D-17, correspondiente al menú ficticio de demostración, había sido aprobada previamente por el estudiante.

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
| D-09 | Frontend | React + Vite | Aprobada por el estudiante el 06-12-2026 |
| D-10 | Backend | Node.js + Express | Aprobada por el estudiante el 06-12-2026 |
| D-11 | Datos | MongoDB + Mongoose | Aprobada por el estudiante el 06-12-2026 |
| D-12 | Testing | Vitest, Supertest, React Testing Library y Playwright | Aprobada por el estudiante el 06-12-2026 |
| D-13 | Arquitectura del repositorio | Monorepo con `frontend/` y `backend/` | Aprobada por el estudiante el 06-12-2026 |
| D-14 | Numeración de pedidos | Número correlativo global, único y sin reinicio diario, generado por el backend | Aprobada por el estudiante el 06-12-2026 |
| D-15 | Almacenamiento monetario | Importes almacenados como enteros de centavos | Aprobada por el estudiante el 06-12-2026 |
| D-16 | Clasificación HTTP | 400 para solicitud inválida; 404 para recurso inexistente; 409 para conflicto de negocio o transición prohibida; 500 para error inesperado | Aprobada por el estudiante el 06-12-2026 |
| D-17 | Menú de demostración | Menú ficticio aprobado para demostración y pruebas; productos, descripciones, precios y disponibilidad inicial documentados en `docs/alcance.md`. No constituye el menú productivo. | Aprobada previamente por el estudiante |

## Precisiones
- Cambiar disponibilidad no permite modificar nombre, descripción o precio ni crear/eliminar productos.
- Pedidos históricos conservan nombre y precio unitario al momento de la compra.
- La numeración es global, única y no se reinicia diariamente; se genera en backend mediante contador atómico o mecanismo equivalente.
- Los importes se almacenan como enteros de centavos para evitar errores de precisión binaria.
- Los nombres de los campos monetarios de la API son `priceInCents`, `unitPriceInCents`, `subtotalInCents` y `totalInCents`.
- Los estados solicitados desconocidos devuelven HTTP 400 con código `INVALID_STATUS`; las transiciones conocidas pero prohibidas por el estado actual devuelven HTTP 409 con código `INVALID_STATUS_TRANSITION`.
- El menú de demostración es ficticio y se usa exclusivamente para demostración y pruebas; no representa el menú productivo.
- CANCELADO puede aplicarse desde RECIBIDO, EN_PREPARACION o LISTO, nunca desde ENTREGADO.
- No se borran pedidos.

## Verificación académica
La plantilla de ejemplo está redactada para Claude. FoodFlow documentará honestamente el uso de ChatGPT y Codex; no se utilizó Claude. La consulta a la tutora para confirmar si ChatGPT satisface el requisito académico sigue pendiente y no se afirma que ya se haya realizado.
