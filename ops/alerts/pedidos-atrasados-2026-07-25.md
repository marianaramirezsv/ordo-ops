# ALERTA CONSOLIDADA: 4 pedidos COD reales sin fulfillment (pulse 2026-07-25) - HOY ES SABADO RITUAL #3

Los 4 unicos pedidos Shopify confirmados reales del test T-0 siguen UNFULFILLED. Ninguno es de prueba (excluidos #1002/#1003/#1004, todos VOIDED). Total en riesgo: **$419.600 COP** en 4 clientes reales esperando despacho contraentrega. El pedido mas antiguo (#1005) ya cruzo los 15 dias.

| Pedido | Cliente | Creado | Sin fulfillment | Total | Destino |
|---|---|---|---|---|---|
| #1005 | Nini | 2026-07-10T10:30:09Z | **~15d1h** (cruzo 15 dias) | $79.900 | Barranquilla, Atlántico |
| #1006 | Cindy Lorena | 2026-07-10T12:28:47Z | ~14d24h | $129.900 | Lérida, Tolima |
| #1007 | Catherine González | 2026-07-11T18:40:56Z | ~13d17h | $129.900 | Suárez, Cauca |
| #1008 | Patricia | 2026-07-11T20:15:27Z | ~13d16h | $79.900 | Ayapel, Córdoba (reclamar en oficina) |

Ver ops/alerts/pedido-1005.md, pedido-1006.md, pedido-1007.md, pedido-1008.md para runbook y textos de WhatsApp listos por pedido (cliente + Castano +57 313 554 3628).

## Por que sigue sin resolverse
El pulse diario detecta esto cada dia desde 2026-07-16 y lo ha reportado consistentemente (ver ops/STATE.md, entradas PULSE 07-16 a 07-24). La rutina no puede comprar el producto ni generar la guia de envio por Mariana - solo puede alertar. Han pasado 15 dias desde el primer pedido sin que se registre una accion de fulfillment en Shopify.

## Contexto adicional de hoy - HOY ES EL RITUAL SABADO #3 (2026-07-25)
La campana ORDO sigue PAUSED (10mo dia consecutivo IDLE). El veredicto de la matriz del dia 7 con estos mismos 4 pedidos es "señal fuerte" (>=4), lo que segun ops/STATE.md requiere una decision de sabado de Mariana para continuar con tranche 2 (tier-B o copy sin cupon). El ritual sabado #2 (2026-07-18) nunca se confirmo (no existe dashboard/scorecard.md ni marca "ORDO: sabado" en el repo). Hoy 2026-07-25 es el ritual #3 - el segundo intento consecutivo de que ese punto se resuelva. Dos decisiones pendientes hoy: (1) que hacer con la campana/tranche 2, (2) despachar los 4 pedidos atrasados.
