# FoodFlow — Instrucciones del proyecto

> Transparencia académica: este archivo conserva el nombre de la plantilla de referencia. El asistente utilizado es ChatGPT. No se utilizó Claude.

## Objetivo y stack
Aplicación interna para gestionar pedidos de un food truck. Stack propuesto: React + Vite, Node.js + Express, MongoDB + Mongoose.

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
