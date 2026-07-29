# ALERTA CONSOLIDADA: 4 pedidos COD reales sin despachar, cruzando 19 dias

Al 2026-07-29T12:07:11Z, sin cambio desde el 07-11: ningun pedido real se ha despachado en mas de 2 semanas y media. Total en pedidos reales UNFULFILLED: $419.600 COP.

| Pedido | Cliente | Producto | Total | Antiguedad |
|---|---|---|---|---|
| #1005 | Nini (Barranquilla) | Set 7 Contenedores Herméticos | $79.900 | ~19d1h |
| #1006 | Cindy Lorena (Lérida, Tolima) | Carrito Vintage Organizador 3 Niveles | $129.900 | ~18d23h |
| #1007 | Catherine González | Carrito Vintage Organizador 3 Niveles | $129.900 | ~17d17h |
| #1008 | Patricia | Set 7 Contenedores Herméticos | $79.900 | ~17d15h |

Runbook por pedido en ops/alerts/pedido-1005.md a pedido-1008.md (textos listos para WhatsApp cliente y Castano).

Contexto: campana 120246748017020186 sigue PAUSED (IDLE) desde ~2026-07-14. Veredicto matriz dia 7 = SENAL FUERTE (>=4 pedidos), pero la decision de tranche 2 sigue bloqueada porque el ritual sabado de Mariana ("ORDO: sabado") no se ha confirmado en 2 sabados consecutivos (07-18, 07-25). Proximo sabado natural: 2026-08-01.

Esta alerta se ha repetido en pulses anteriores (07-27, 07-28) sin cambio de fondo: los 4 pedidos siguen sin despachar y la decision de sabado sigue sin registrarse.
