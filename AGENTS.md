# FoodFlow — Instrucciones para agentes

Estas instrucciones se aplican al trabajo sobre el repositorio FoodFlow. Consultá la documentación del proyecto antes de cada tarea y respetá las reglas específicas de la tarea actual.

## 1. Fuente de verdad

- La documentación del proyecto es la referencia principal: `PROJECT_CONTEXT.md`, `README.md`, `CLAUDE.md` y todos los archivos de `docs/`. `docs/decisiones.md` es el registro de decisiones aprobadas; mantené estas instrucciones sincronizadas con ese registro.
- Respetá el alcance funcional, las historias de usuario, los criterios de aceptación y las decisiones registradas.
- No inventes requisitos ni amplíes funcionalidades por iniciativa propia. Todo cambio de alcance requiere autorización explícita.
- Diferenciá los requisitos y decisiones funcionales aprobados de las propuestas y los temas pendientes. Las decisiones D-01 a D-17 tienen el estado consignado en `docs/decisiones.md`; no describas como pendientes decisiones que allí figuran aprobadas. La aceptación académica de ChatGPT por parte de la tutora y cualquier requisito adicional que dependa de revisar la consigna oficial y aún no esté confirmado siguen pendientes.
- Si encontrás contradicciones, ambigüedades o una decisión necesaria que no está documentada, informalas y consultá antes de decidir o implementar. No presentes una propuesta como si ya estuviera aprobada.
- No afirmes que se ejecutó un comando, una prueba o una verificación sin haberla realizado y revisado su salida. No inventes evidencias.

## 2. Alcance funcional

- FoodFlow es una aplicación interna para que el personal de un food truck registre pedidos y controle su preparación, entrega o cancelación; el cliente no opera la aplicación.
- El catálogo es fijo y precargado. El personal puede cambiar la disponibilidad de los productos, pero la aplicación no permite crear, editar ni eliminar productos. Un producto no disponible no se puede incluir en un pedido nuevo.
- Para crear un pedido se requiere un nombre de cliente no vacío tras quitar espacios, al menos un producto existente y disponible, y cantidades enteras mayores que cero. Las observaciones son opcionales. El pedido comienza en `RECIBIDO` y recibe un número correlativo global y único, sin reinicio diario, generado por el backend.
- El backend obtiene los precios vigentes y calcula subtotales y total. Los importes se almacenan y transmiten como enteros de centavos usando los campos `priceInCents`, `unitPriceInCents`, `subtotalInCents` y `totalInCents`. Cada pedido conserva una instantánea del nombre y del precio unitario de sus productos para mantener el historial.
- Aplicá la clasificación HTTP aprobada: 400 para solicitudes inválidas o estado desconocido; 404 para recurso inexistente; 409 para conflicto de negocio o transición prohibida; 500 para error inesperado. Un estado solicitado desconocido usa `INVALID_STATUS` (400); una transición conocida que no está permitida desde el estado actual usa `INVALID_STATUS_TRANSITION` (409).
- Respetá las consultas, filtros, detalles, actualizaciones y reglas de pedidos descritas en las historias de usuario y el contrato API documentado. Los estados avanzan únicamente `RECIBIDO` → `EN_PREPARACION` → `LISTO` → `ENTREGADO`. Se puede cancelar desde `RECIBIDO`, `EN_PREPARACION` o `LISTO`. `ENTREGADO` y `CANCELADO` son terminales; no se permiten saltos, retrocesos, reactivaciones ni eliminación de pedidos.
- No agregues autopedido público, pagos, facturación, delivery, multi-local, edición de pedidos, reportes, promociones u otras funciones excluidas sin autorización explícita. La autenticación o los roles quedan sujetos a lo que exija la consigna; un despliegue públicamente accesible requiere resolver antes la autenticación y la protección de acceso.

## 3. Arquitectura y tecnologías

- Respetá la arquitectura y el stack aprobados en `docs/decisiones.md`: monorepo con `frontend/` y `backend/`; frontend React + Vite; backend Node.js + Express; persistencia MongoDB + Mongoose. Las herramientas de prueba aprobadas son Vitest, Supertest, React Testing Library y Playwright.
- No instales dependencias, cambies versiones ni incorpores tecnologías fuera del stack aprobado sin explicar el motivo y obtener aprobación.
- Mantené separadas las responsabilidades de interfaz, API, reglas de negocio y persistencia. Las validaciones, precios, disponibilidad, cálculos, numeración y transiciones de estado deben ser autoridad del backend; no implementes reglas de negocio importantes exclusivamente en el frontend.
- El frontend no debe imponer precios ni totales. No confíes en valores de precios, totales o disponibilidad enviados por el cliente; resolvelos y validalos en el backend.
- Mantené el formato API documentado: respuestas exitosas bajo `data` y errores bajo `error` con código y mensaje, salvo que un cambio de contrato haya sido revisado y aprobado.

## 4. Calidad

- Aplicá buenas prácticas de legibilidad, validación, manejo de errores y separación de responsabilidades.
- Validá en el backend los datos de entrada, identificadores, filtros, disponibilidad, reglas de negocio y transiciones de estado.
- Escribí pruebas para las funcionalidades y reglas de negocio relevantes, de acuerdo con el plan de pruebas y las historias aprobadas.
- Ejecutá las verificaciones pertinentes para la tarea antes de darla por terminada y comunicá sus resultados reales. No marques pruebas como ejecutadas sin correrlas y revisar la salida.
- No modifiques pruebas para ocultar defectos. Si una prueba parece contradecir un requisito, informá la discrepancia y revisá el requisito explícitamente antes de cambiarla.
- No dejes errores ni verificaciones pendientes sin informar con claridad.

## 5. Metodología

- Trabajá en tareas pequeñas y verificables; desarrollá una historia de usuario por vez.
- Antes de implementar, presentá brevemente el plan, los archivos que pensás modificar y el motivo de cada cambio. Esperá aprobación antes de modificar código, conforme a `CLAUDE.md`.
- Modificá solo los archivos necesarios para la tarea. No sobrescribas documentación existente sin una razón concreta y comunicada.
- Ante decisiones pendientes, detenete en la parte afectada y consultá. Podés avanzar en trabajo independiente que no dependa de esa decisión.
- Al finalizar, informá qué cambió, qué pruebas y verificaciones ejecutaste y sus resultados. Separá hechos comprobados, supuestos y recomendaciones.

## 6. Git y seguridad

- No ejecutes `git commit`, `git push`, merges ni despliegues sin autorización explícita.
- No elimines archivos ni datos sin autorización explícita.
- No publiques ni incluyas en el repositorio credenciales, tokens, contraseñas u otros secretos. Usá variables de entorno y, cuando corresponda, ejemplos sin credenciales reales.
- No consideres seguro un despliegue accesible públicamente hasta resolver el mecanismo de autenticación y protección de acceso.
- No inventes capturas, enlaces, commits, PR, despliegues ni resultados.

## 7. Inteligencia artificial y transparencia académica

- Documentá con transparencia que el proyecto utiliza ChatGPT y Codex como herramientas de asistencia.
- No afirmes que se utilizó Claude: la documentación del proyecto indica que no se utilizó.
- No inventes intervenciones, decisiones, prompts, resultados ni evidencias de herramientas. Conservá la trazabilidad auténtica de los aportes y decisiones relevantes para el proyecto integrador.
- La aceptación académica de ChatGPT figura como tema a consultar con la tutora; no la presentes como confirmada hasta contar con esa confirmación.

## 8. Comunicación

- Respondé en español.
- Explicá las decisiones técnicas con claridad y el nivel de detalle necesario para que puedan revisarse.
- Diferenciá hechos comprobados, supuestos y recomendaciones.
- No avances sobre decisiones pendientes sin consultar. Informá qué decisión falta y por qué afecta la tarea.

## 9. Integración con Trello

- Trello es la herramienta de planificación y seguimiento del proyecto.
- Podés leer tableros, listas, tarjetas, descripciones y checklists para tareas de análisis y seguimiento.
- Las operaciones de escritura en Trello están prohibidas por defecto, aunque las herramientas MCP estén disponibles.
- Para crear, editar, mover, asignar, completar o modificar tarjetas, listas o checklists, necesitás autorización explícita del usuario para esa operación concreta.
- Antes de cualquier modificación en Trello, presentá un resumen de los cambios propuestos y esperá la aprobación del usuario.
- Nunca elimines, archives ni modifiques masivamente elementos sin autorización explícita y específica.
- No cambies el estado de una historia de usuario solo porque se haya comenzado a trabajar en ella. El estado debe representar su situación real.
- No inventes tareas, criterios de aceptación, responsables ni fechas.
- Mantené la correspondencia entre las historias de usuario de Trello y la documentación del repositorio.
- Si encontrás diferencias entre Trello y los documentos del proyecto, informalas antes de modificar cualquiera de las dos fuentes.
