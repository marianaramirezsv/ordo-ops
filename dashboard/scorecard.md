ORDO OK - generado sab 2026-07-25 (weekly run #2)

# Veredicto: ATENCION

No hay breaker activo (campana ya esta PAUSED, sin condicion T-1 pendiente de verificar). El ATENCION es por dos cosas que llevan semanas sin resolverse: 4 pedidos COD reales sin despachar (14-15 dias) y la decision de tranche 2 sin tomar (2 sabados vencidos).

## Funnel vs banda esperada
Test T-0 completo desde ~14-jul (dia 7). Lifetime: 568 clicks / 450 link clicks (banda esperada 250-500 clics, superada) -> 4 pedidos Shopify confirmados (banda: >=4 = "senal fuerte"). Sin trafico nuevo desde entonces (campana PAUSED); sesiones ultimos 7 dias: 2 sesiones totales (18-jul y 24-jul), 0 checkouts. Nada que reportar como semana nueva de funnel — el test ya cerro.

## Spend vs tope
$350.000 / $350.000 COP (100% del tope T-0). Campana `120246748017020186` status=PAUSED, effective_status=PAUSED confirmado por API hoy. Sin gasto nuevo.

## CPA vs contribucion ENTREGADO (post-haircut) por SKU
CPA blended: $87.500 COP ($350.000 / 4 compras Meta omni_purchase). Los 4 pedidos confirmados son 2x Carrito Vintage Organizador ($129.900 c/u, contribucion entregado $30.186/unidad) y 2x Set 7 Contenedores Hermeticos ($79.900 c/u, contribucion entregado $10.035/unidad). El CPA blended ($87.500) supera la contribucion entregado de AMBOS SKUs individualmente. Caveat: Meta no reporta gasto atribuido por SKU dentro de esta campana CBO (3 productos comparten presupuesto), asi que esto es una cifra blended, no un CPA real por SKU — no se puede confirmar ni descartar el gate "≥1 SKU con CPA < contribucion" con los datos disponibles.

## Rechazo COD (rechazados-en-puerta / despachos COD, 30d trailing)
0 / 0. No es que no haya rechazos — es que NINGUN pedido COD se ha despachado todavia. El universo de medicion esta vacio porque el cuello de botella es logistica interna, no el cliente.

## Que se hizo autonomamente este run
Verificacion de identidad (Shopify "Ordo"/ordohogar.com OK, Meta account 2057622331817617 OK). Breaker check via API: campana ya PAUSED, sin accion de pausa necesaria (SA-2 no aplica). Lectura de pedidos Shopify (#1002-#1008), campana Meta (lifetime + last_7d), sesiones/conversion last 7d. Actualizacion de STATE.md, mirror al metaobject Shopify, redeploy del dashboard, commit y push a la rama asignada. CERO mutaciones de precio, gasto, activacion o borrado (fuera de limites de esta rutina).

## La objecion mas fuerte y por que igual se recomienda avanzar con la decision (no con el gasto)
Objecion: "El fulfillment ya fallo — 4 clientes reales llevan 14-15 dias esperando su pedido COD sin ninguna comunicacion de despacho. Aprobar tranche 2 y meter mas presupuesto a captar pedidos nuevos, mientras los actuales se pudren sin despachar, es empeorar el mismo problema: mas pedidos COD abandonados, mas rechazo en la puerta cuando por fin lleguen tarde, y dano reputacional que la matriz de veredicto no esta midiendo."
Por que se presenta la decision de tranche 2 igual esta semana: la matriz del dia 7 (calculada desde el 14/15-jul, con datos ya cerrados y sin cambio desde entonces) da SENAL FUERTE (>=4 pedidos), y esa decision es tuya, con numeros en frente — no de esta rutina, que no gasta ni activa nada. Pero la recomendacion explicita de este run es: **el despacho de los 4 pedidos atrasados es prerequisito antes de aprobar tranche 2**, no una tarea paralela. Meter plata en captar pedido #11-20 sin poder despachar #5-8 no resuelve nada.

---

# Fase-gate (P0)

**Fase actual**: Test T-0 completo (dia 7, ~14/15-jul), veredicto matriz = SENAL FUERTE (>=4 pedidos confirmados). Campana PAUSED hace 11 dias.
**Que falta**: GATE P0 (10 ventas Shopify) esta en 4/10 — no se puede avanzar de fase sin mas ventas, y no puede haber mas ventas sin campana activa, y no deberia reactivarse la campana sin resolver el backlog de despacho.
**Decisiones esperando tu OK**:
1. Aprobar o no tranche 2 (matriz dice: SOLO con tier-B o sin cupon en copy ronda 2). Costo total de aprendizaje divulgado desde el inicio: -$500.000 a -$840.000 COP en 3-4 tranches probables; este seria el 2do tranche de esos.
2. Autorizar/confirmar el despacho de los 4 pedidos atrasados (#1005-#1008, $419.600 COP en total) — ver checklist abajo.

Ritual "ORDO: sabado" #2 (18-jul) nunca se confirmo en ningun run. Hoy 25-jul es el siguiente sabado natural — si tampoco se confirma, la escalera de degradacion pasa a "miss 2" (alerta) segun STATE.

---

# Siguiente checklist (max 6 items, max 30 min total)

1. **[celular] Despachar los 4 pedidos COD atrasados** — Por que: 4 clientes reales (Nini #1005, Cindy #1006, Catherine #1007, Patricia #1008) llevan 14-15 dias esperando, $419.600 COP en riesgo de cancelacion/queja. Pasos: confirmar por WhatsApp oficial Ordo (+57 300 808 8806) uno por uno -> comprar a Castano (+57 313 554 3628) -> empacar + guia Coordinadora -> despachar. Tiempo: ~15 min (los 4 en lote, textos ya listos en ops/alerts/pedidos-atrasados-2026-07-24.md). Texto listo: ver ops/alerts/pedido-1005.md, pedido-1006.md, pedidos-atrasados-2026-07-24.md (1007/1008 recreados ahi). Como sabre que esta hecho: displayFulfillmentStatus pasa a FULFILLED en Shopify para los 4.
2. **[celular] Decidir tranche 2 (ritual "ORDO: sabado")** — Por que: 2 sabados vencidos sin decision, GATE P0 estancado en 4/10 hace 2 semanas. Pasos: escribir "ORDO: sabado", revisar este scorecard (spend $350K de $350K, CPA vs contribucion, objecion de fulfillment arriba), decidir aprobar (tier-B/sin cupon) o parar. Tiempo: 5 min. Texto listo: N/A, es tu decision. Como sabre que esta hecho: proximo STATE.md trae una linea de decision con fecha.
3. **[PC] Verificar banner de Verificacion de Negocio Meta** — Por que: pendiente desde activacion (dueno Carlos), puede bloquear reactivacion si no se resuelve antes de tranche 2. Pasos: entrar a Meta Business Settings -> Verificacion de negocio -> revisar estado. Tiempo: 3 min. Texto listo: N/A. Como sabre que esta hecho: estado ya no dice "pendiente".
4. **[celular] Confirmar por que la campana paso a PAUSED** — Por que: cerrar el ciclo del test con certeza (breaker automatico Meta vs limite de gasto $350K alcanzado vs pausa manual) antes de reactivar con tranche 2. Pasos: revisar Ads Manager -> Campana -> Historial de cambios. Tiempo: 2 min. Texto listo: N/A. Como sabre que esta hecho: se identifica la causa exacta (dia y regla).
5. **[PC] Revisar costo Releasit vs volumen** — Por que: tool-cost watchdog — con solo 4 pedidos confirmados en el mes, sigue muy por debajo del trigger Premium (50/60 ordenes), sin urgencia pero vale la pena confirmar que sigue en plan free. Tiempo: 2 min. Texto listo: N/A. Como sabre que esta hecho: plan confirmado = Free.
6. *(rollover)* Sin item 6 esta semana — todo el tiempo disponible (30 min) esta priorizado en despacho + decision (items 1-2).

**Costo de retraso si se saltan items**: item 1 sin hacer = mas dias de espera COD reales, mayor probabilidad de cancelacion/rechazo cuando llegue tarde. Item 2 sin hacer = tercer sabado vencido, escalera de degradacion pasa a alerta segun STATE.

---

# Tool-cost watchdog
Releasit COD Form & Upsells: cap free 60 pedidos/mes, trigger revision Premium en 50. Pedidos confirmados totales del test: 4 (mas 3 pruebas voided). Muy por debajo del trigger — sin bandera de cancelacion esta semana.
