# ALERTA CONSOLIDADA: 4 pedidos COD sin despachar (pulse 2026-07-20T12:07:53Z)

Los 4 pedidos confirmados reales del test T-0 siguen 100% UNFULFILLED. Total: $419.600 COP.

| Pedido | Cliente | Creado | Dias sin despacho | Total |
|---|---|---|---|---|
| #1005 | Nini | 2026-07-10T10:30:09Z | ~10d 1h (cruzo 10 dias hoy) | $79.900 |
| #1006 | Cindy Lorena | 2026-07-10T12:28:47Z | ~9d 24h | $129.900 |
| #1007 | Catherine González | 2026-07-11T18:40:56Z | ~8d 17h | $129.900 |
| #1008 | Patricia | 2026-07-11T20:15:27Z | ~8d 16h | $79.900 |

Detalle y textos listos para copiar (cliente + Castano) en ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md.

Novedad de hoy: #1005 cruzo el umbral redondo de 10 dias sin despacho (el mas antiguo de los 4). Riesgo de rechazo COD creciente por la demora. No se auto-pausa ni auto-cancela nada; esto es solo el backstop informativo (routine no tiene autoridad de despacho, esa es de Mariana/Castano).
