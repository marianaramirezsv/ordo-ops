# ALERTA CONSOLIDADA: 4 pedidos COD reales sin despachar (17 dias el mas antiguo)

Al 2026-07-27T12:16:44Z, los 4 unicos pedidos confirmados del test T-0 siguen UNFULFILLED. No hay pedidos nuevos desde el 07-11 (campana pausada desde ~07-14).

| Pedido | Cliente | Producto | Total | Creado | Dias sin despachar |
|---|---|---|---|---|---|
| #1005 | Nini | Set 7 Contenedores Herméticos | $79.900 | 2026-07-10T10:30:09Z | ~17d1h |
| #1006 | Cindy Lorena | Carrito Vintage Organizador 3 Niveles | $129.900 | 2026-07-10T12:28:47Z | ~16d23h |
| #1007 | Catherine González | Carrito Vintage Organizador 3 Niveles | $129.900 | 2026-07-11T18:40:56Z | ~15d17h |
| #1008 | Patricia | Set 7 Contenedores Herméticos | $79.900 | 2026-07-11T20:15:27Z | ~15d16h |

**Total en riesgo: $419.600 COP en 4 pedidos COD reales.**

Runbook por pedido en ops/alerts/pedido-100{5,6,7,8}.md (textos listos para WhatsApp cliente + Castano).

Esto es ahora el cuello de botella principal del test T-0: el veredicto dia 7 ya dio SENAL FUERTE, pero la decision de tranche 2 esta bloqueada porque el ritual sabado nunca se confirmo (07-18 y 07-25 ambos vencidos) y porque, segun el runbook, fulfillment es prerequisito antes de comprometer mas presupuesto.
