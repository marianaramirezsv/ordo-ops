# ALERTA CONSOLIDADA: 4 pedidos COD reales sin despachar (dia ~21)

Sin cambio de fondo desde 2026-07-11 (ningun pedido nuevo, ninguno despachado). $419.600 COP en pedidos COD reales bloqueados. Mañana (2026-08-01) es el proximo sabado natural para el ritual "ORDO: sabado".

| Pedido | Cliente | Ciudad | Total | Edad al 2026-07-31T12:07Z |
|---|---|---|---|---|
| #1005 | Nini | Barranquilla, Atlántico | $79.900 | ~21d1h |
| #1006 | Cindy Lorena | Lérida, Tolima | $129.900 | ~20d23h |
| #1007 | Catherine González | Suárez, Cauca | $129.900 | ~19d17h |
| #1008 | Patricia | Ayapel, Córdoba | $79.900 | ~19d15h |

Runbooks individuales y textos listos para copiar (cliente + Castano) en `ops/alerts/pedido-1005.md` a `pedido-1008.md`.

Contexto: campana 120246748017020186 sigue PAUSED (dia ~18 IDLE desde ~07-14). Veredicto matriz dia 7 = SENAL FUERTE (>=4 pedidos), pero decision de tranche 2 sigue bloqueada por el ritual sabado de Mariana ("ORDO: sabado") - rituales #2 (07-18) y #3 (07-25) no confirmados. Proximo sabado natural: 2026-08-01 (mañana). GATE P0 (10 ventas Shopify): 4/10, sin cambio hace 3 semanas.

Cuello de botella no es rechazo en puerta (RECHAZO COD 30d sigue 0/0) sino 0 despachos: los pedidos nunca llegaron a la fase de compra a Castano / empaque / guia Coordinadora.
