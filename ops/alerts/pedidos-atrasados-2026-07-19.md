# ESCALACION: 4 pedidos COD confirmados siguen sin despachar - ya pasaron una semana

Al pulse de 2026-07-19 (~12:15Z), los 4 pedidos confirmados del test T-0 siguen 100% UNFULFILLED, todos con mas de una semana desde su creacion:

| Pedido | Cliente | Ciudad | Total | Creado | Antiguedad hoy |
|---|---|---|---|---|---|
| #1005 | Nini | Barranquilla | $79.900 | 2026-07-10T10:30:09Z | ~9d 2h |
| #1006 | Cindy Lorena | Lérida, Tolima | $129.900 | 2026-07-10T12:28:47Z | ~9d 0h |
| #1007 | Catherine González | Suárez, Cauca | $129.900 | 2026-07-11T18:40:56Z | ~7d 18h |
| #1008 | Patricia | Ayapel, Córdoba | $79.900 | 2026-07-11T20:15:27Z | ~7d 16h |

Total en riesgo: $419.600 COP en 4 pedidos contraentrega (COD). Cada dia adicional sin despacho aumenta el riesgo de rechazo en puerta / cancelacion por el cliente.

No hay cambios desde el pulse anterior (2026-07-18): mismos 4 pedidos, mismo estado. Se notifico por push el 2026-07-16 y 2026-07-17; se omitio el 2026-07-18 para no repetir la misma alerta sin novedad. Se retoma la notificacion hoy porque los 2 pedidos mas viejos (#1005, #1006) ya cruzaron la marca de 9 dias.

Ver runbooks individuales: pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md (textos WhatsApp cliente + Castano listos para copiar).

Esta rutina NO puede despachar por ti - solo puede seguir avisando. La accion (confirmar con cliente, comprar a Castano, generar guia, despachar mar/jue) es manual.
