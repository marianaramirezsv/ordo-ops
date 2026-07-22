# ALERTA CONSOLIDADA: 4 pedidos COD confirmados, todos sin despacho 10-12 dias

Al 2026-07-22T12:00:00Z, los 4 pedidos confirmados reales del test T-0 siguen fulfillmentStatus=UNFULFILLED:

- #1005 - Nini, Barranquilla - $79.900 COP - creado 2026-07-10T10:30:09Z -> ~12d1h sin despachar
- #1006 - Cindy Lorena, Lérida (Tolima) - $129.900 COP - creado 2026-07-10T12:28:47Z -> ~11d24h sin despachar
- #1007 - Catherine González, Suárez (Cauca) - $129.900 COP - creado 2026-07-11T18:40:56Z -> ~10d17h sin despachar
- #1008 - Patricia, Ayapel (Córdoba) - $79.900 COP - creado 2026-07-11T20:15:27Z -> ~10d16h sin despachar

Total en riesgo: $419.600 COP en 4 pedidos COD. Riesgo de rechazo en puerta crece cada dia que pasa sin confirmar con el cliente. Ver runbook y textos WhatsApp listos en ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md (Castano +57 313 554 3628 / WhatsApp oficial Ordo +57 300 808 8806).

Esta rutina automatica NO puede despachar pedidos - requiere accion manual de Mariana (confirmar cliente, comprar a Castano, empacar, generar guia, despachar mar/jue).
