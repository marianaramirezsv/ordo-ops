# ALERTA CONSOLIDADA: 4 pedidos COD reales sin fulfillment (pulse 2026-07-24)

Los 4 unicos pedidos Shopify confirmados reales del test T-0 siguen UNFULFILLED. Ninguno es de prueba (excluidos #1002/#1003/#1004, todos VOIDED). Total en riesgo: **$419.600 COP** en 4 clientes reales esperando despacho contraentrega.

| Pedido | Cliente | Creado | Sin fulfillment | Total | Destino |
|---|---|---|---|---|---|
| #1005 | Nini | 2026-07-10T10:30:09Z | **~14d1h** (cruzo 14 dias) | $79.900 | Barranquilla, Atlántico |
| #1006 | Cindy Lorena | 2026-07-10T12:28:47Z | ~13d23h | $129.900 | Lérida, Tolima |
| #1007 | Catherine González | 2026-07-11T18:40:56Z | ~12d17h | $129.900 | Suárez, Cauca |
| #1008 | Patricia | 2026-07-11T20:15:27Z | ~12d15h | $79.900 | Ayapel, Córdoba (reclamar en oficina) |

Ver ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md para runbook y textos de WhatsApp listos por pedido (cliente + Castano +57 313 554 3628).

## Por que sigue sin resolverse
El pulse diario detecta esto cada dia desde 2026-07-16 y lo ha reportado consistentemente (ver ops/STATE.md, entradas PULSE 07-16 a 07-23). La rutina no puede comprar el producto ni generar la guia de envio por Mariana - solo puede alertar. Han pasado 14 dias desde el primer pedido sin que se registre una accion de fulfillment en Shopify.

## Contexto adicional de hoy
La campana ORDO sigue PAUSED (9no dia consecutivo). El veredicto de la matriz del dia 7 con estos mismos 4 pedidos es "señal fuerte" (>=4), lo que segun ops/STATE.md requiere una decision de sabado de Mariana para continuar con tranche 2 (tier-B o copy sin cupon). El ritual sabado #2 (2026-07-18) nunca se confirmo; el ritual #3 cae MANANA (2026-07-25) - buen momento para resolver ambas cosas: decision de tranche 2 y despacho de los 4 pedidos atrasados.
