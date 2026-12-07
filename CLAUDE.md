# FoodFlow — Instrucciones del proyecto

> Transparencia académica: este archivo conserva el nombre de la plantilla de referencia. ChatGPT se utiliza para planificación, análisis de requisitos y revisión; Codex, para inspección del repositorio, asistencia técnica y modificaciones documentales. Claude no se utilizó. Las interacciones y evidencias se registrarán de forma auténtica.

## Objetivo y stack
Aplicación interna para gestionar pedidos de un food truck. El stack y la arquitectura D-09 a D-13 están aprobados y registrados en `docs/decisiones.md`, pero todavía no están implementados.

- Frontend: React + Vite.
- Backend: Node.js + Express.
- Persistencia: MongoDB + Mongoose.
- Arquitectura: monorepo con `frontend/` y `backend/`.
- Testing: Vitest, Supertest, React Testing Library y Playwright.

## Reglas
1. Antes de escribir o modificar código, presentar un plan y esperar aprobación.
2. No agregar funcionalidades fuera de las historias aprobadas.
3. Trabajar una historia por vez.
4. El backend es autoridad para validar datos, disponibilidad, precios, totales y transiciones.
5. No confiar en precios ni totales enviados por el frontend.
6. Generar números de pedido correlativos sin duplicados, incluso ante concurrencia.
7. Respetar estados y reglas de cancelación.
8. No modificar tests para ocultar defectos.
9. No instalar dependencias sin explicar cuáles y esperar aprobación.
10. No afirmar que un comando, build o test pasó si no se ejecutó y revisó su salida.
11. No inventar capturas, enlaces, commits, PR ni despliegues.
12. No incluir secretos; usar variables de entorno y `.env.example` sin credenciales.
13. Respuestas API consistentes: `{ "data": ... }` o `{ "error": { "code": "...", "message": "..." } }`.

## Estados
RECIBIDO -> EN_PREPARACION -> LISTO -> ENTREGADO.
Desde RECIBIDO, EN_PREPARACION o LISTO se permite CANCELADO.
ENTREGADO y CANCELADO son terminales.

## Fuente de verdad
Consultar `PROJECT_CONTEXT.md` y `docs/`. Ante contradicciones o decisiones no documentadas, detenerse y pedir aclaración.
