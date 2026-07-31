# ALERTA CONSOLIDADA: 4 pedidos COD reales sin despachar (dia ~20)

Sin cambio de fondo desde 2026-07-11 (ningun pedido nuevo, ninguno despachado). $419.600 COP en pedidos COD reales bloqueados.

| Pedido | Cliente | Ciudad | Total | Edad al 2026-07-30T12:09Z |
|---|---|---|---|---|
| #1005 | Nini | Barranquilla, Atlántico | $79.900 | ~20d1h |
| #1006 | Cindy Lorena | Lérida, Tolima | $129.900 | ~19d23h |
| #1007 | Catherine González | Suárez, Cauca | $129.900 | ~18d17h |
| #1008 | Patricia | Ayapel, Córdoba | $79.900 | ~18d16h |

Runbooks individuales y textos listos para copiar (cliente + Castano) en `ops/alerts/pedido-1005.md` a `pedido-1008.md`.

Contexto: campana 120246748017020186 sigue PAUSED (dia ~16-17 IDLE desde ~07-14). Veredicto matriz dia 7 = SENAL FUERTE (>=4 pedidos), pero decision de tranche 2 sigue bloqueada por el ritual sabado de Mariana ("ORDO: sabado") - rituales #2 (07-18) y #3 (07-25) no confirmados. Proximo sabado natural: 2026-08-01 (en 2 dias). GATE P0 (10 ventas Shopify): 4/10, sin cambio hace 3 semanas.

Cuello de botella no es rechazo en puerta (RECHAZO COD 30d sigue 0/0) sino 0 despachos: los pedidos nunca llegaron a la fase de compra a Castano / empaque / guia Coordinadora.
