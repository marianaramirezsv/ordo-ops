# ALERTA CONSOLIDADA: 4 pedidos COD confirmados, todos sin despacho 11-13 dias

Al 2026-07-23T12:07:43Z, los 4 pedidos confirmados reales del test T-0 siguen fulfillmentStatus=UNFULFILLED (verificado directo en Shopify, sin cambio de estado):

- #1005 - Nini, Barranquilla - $79.900 COP - creado 2026-07-10T10:30:09Z -> ~13d1h sin despachar
- #1006 - Cindy Lorena, Lérida (Tolima) - $129.900 COP - creado 2026-07-10T12:28:47Z -> ~12d23h sin despachar
- #1007 - Catherine González, Suárez (Cauca) - $129.900 COP - creado 2026-07-11T18:40:56Z -> ~11d17h sin despachar
- #1008 - Patricia, Ayapel (Córdoba) - $79.900 COP - creado 2026-07-11T20:15:27Z -> ~11d15h sin despachar

Total en riesgo: $419.600 COP en 4 pedidos COD. #1005 ya cruzó los 13 días sin despachar - el más atrasado hasta ahora. Riesgo de rechazo en puerta crece cada dia que pasa sin confirmar con el cliente. Ver runbook y textos WhatsApp listos en ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md (Castano +57 313 554 3628 / WhatsApp oficial Ordo +57 300 808 8806).

Esta rutina automatica NO puede despachar pedidos - requiere accion manual de Mariana (confirmar cliente, comprar a Castano, empacar, generar guia, despachar mar/jue).
