# NOTA DE CONTINUIDAD: 4 pedidos COD sin fulfillment, sin cambio desde 07-14

Al momento de este pulse (2026-07-18) los 4 pedidos confirmados reales del test T-0 siguen TODOS sin fulfillment en Shopify:

- #1005 (Nini, Barranquilla) - creado 2026-07-10, ~8 dias sin fulfillment. Alertado desde 2026-07-11 (ver pedido-1005.md).
- #1006 (Cindy Lorena, Lérida - Tolima) - creado 2026-07-10, ~8 dias sin fulfillment. Alertado desde 2026-07-11 (ver pedido-1006.md).
- #1007 (Catherine González, Suárez - Cauca) - creado 2026-07-11, ~6.5-7 dias sin fulfillment. Ya alertado en pulses previos (mencionado en STATE 07-16/07-17), pero el archivo pedido-1007.md nunca llego a git por el fallo de push - se recrea aqui.
- #1008 (Patricia, Ayapel - Córdoba) - creado 2026-07-11, ~6.5-7 dias sin fulfillment. Mismo caso que #1007: ya alertado antes, archivo recreado aqui por el fallo de push.

Total en riesgo: $419.600 COP en 4 pedidos COD confirmados. Sin cambio (ni pedidos nuevos, ni fulfillments) desde el 2026-07-14 segun el metaobject Shopify (fuente autoritativa de estado).

Motivo del gap en git: los pulses de 07-16 y 07-17 SI corrieron, SI notificaron a Mariana por push sobre este mismo backstop, y SI actualizaron el metaobject Shopify - pero sus commits nunca llegaron a landear en el repo (mismo patron de fallos de push documentado desde 07-08). Este pulse (07-18) reconstruyo el historial completo desde el metaobject antes de continuar.

No es una condicion de breaker ni de campana - es puramente fulfillment de Shopify, independiente de que la campana Meta este ACTIVE o PAUSED. No se genera una nueva push notification hoy por este tema: ya se aviso a Mariana por push en 07-16 y 07-17 sin novedad desde entonces; repetir un tercer dia seguido seria ruido.

Accion recomendada (sin cambios respecto a dias anteriores): revisar los 4 textos listos para WhatsApp/Castano en pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md y despachar lo antes posible. Pedidos COD sin contacto por mas de una semana tienen mayor riesgo de rechazo en puerta (ver RECHAZO COD en STATE.md).
