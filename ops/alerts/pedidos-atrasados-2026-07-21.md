# CONSOLIDADO: 4 pedidos COD sin despachar (pulse 2026-07-21T12:08:47Z)

Los 4 pedidos confirmados del test T-0 siguen TODOS sin fulfillment, muy por encima del limite de 12h:

| Pedido | Cliente | Ciudad | Total | Creado | Sin despacho |
|---|---|---|---|---|---|
| #1005 | Nini | Barranquilla, Atlántico | $79.900 | 2026-07-10T10:30:09Z | ~11d 2h |
| #1006 | Cindy Lorena | Lérida, Tolima | $129.900 | 2026-07-10T12:28:47Z | ~10d 24h |
| #1007 | Catherine González | Suárez, Cauca | $129.900 | 2026-07-11T18:40:56Z | ~9d 17h |
| #1008 | Patricia | Ayapel, Córdoba | $79.900 | 2026-07-11T20:15:27Z | ~9d 16h |

**Total en riesgo: $419.600 COP en 4 pedidos contraentrega.**

Textos WhatsApp y Castano listos en los alerts individuales: ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md.

Riesgo creciente: cuanto mas tiempo pasa sin confirmar/despachar un pedido COD, mayor la probabilidad de rechazo en puerta (cliente ya no recuerda el pedido o compro en otro lado). Esto no es un breaker automatico (regla T-1: solo Mariana apaga/decide desde la app), es aviso de negocio.
