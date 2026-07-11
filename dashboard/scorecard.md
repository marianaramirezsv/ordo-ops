ORDO OK - generado sab 2026-07-11 06:09 COT

# Veredicto: ATENCION

Sin breaker disparado (campana ACTIVE, gasto hoy y clics lifetime dentro de limite). Se marca ATENCION por dos motivos concretos: (1) 2 pedidos reales llevan >20h sin fulfillment, superando el backstop de 12h; (2) el ritmo de gasto va a agotar el presupuesto de test ($350.000) ~2-3 dias antes del dia 7 planeado (14-15 jul).

## 3 lineas (vista semanal)
- **Fase actual:** Test T-0 en vivo, dia 4 de 7 (activado 7-jul 19:35). Presupuesto consumido: $267.935 / $350.000 (76,6%).
- **Que falta:** Llegar a 10 ventas Shopify para el gate P0 (hoy: 2/10) o llegar al dia 7 (14-15 jul) para el veredicto T-1 -- lo que ocurra primero. Al ritmo actual, el presupuesto se agota antes que el calendario (~12-jul).
- **Decisiones esperando su OK:** Ninguna decision de tranche todavia (el gate P0 no esta cumplido). Si necesita accion HOY: confirmar los 2 pedidos con backstop vencido (ver checklist #1).

## Embudo vs banda esperada (test T-0, acumulado desde 7-jul)
| Metrica | Real | Banda esperada |
|---|---|---|
| Clics (Meta, lifetime) | 454 | 250-500 |
| Pedidos confirmados (Shopify) | 2 | 1-5 (>=4 = fuerte) |
| CTR | 2,58% | -- |
| CPC | $590 COP | -- |

Clasificacion si el test terminara hoy: **2-3 debil-viva** (matriz dia 7) -- continuar solo con creativo real + resenas ya vivos. Pero aun no es dia 7; falta ver si sube a >=4 antes de que se agote el presupuesto.

## Gasto vs cap
- Gasto hoy (parcial, 11-jul): $6.239 COP -- breaker STOP-GASTO ($90.000) OK, muy por debajo.
- Gasto lifetime: $267.935 COP / $350.000 COP tope de test (76,6%).
- AVISO-80 ($280.000): **a punto de cruzarse** -- al ritmo actual (~$77.876/dia) se cruza en ~3-4 horas desde este pulso. Es solo aviso, no pausa.
- Ritmo de quema: al ritmo actual el presupuesto de $350.000 se agota en ~1 dia (aprox. 12-jul), 2-3 dias antes del dia 7 (14/15-jul) que asumia la matriz de veredicto. Sin breaker que tope esto en $350.000 especificamente (solo AVISO-80 a $280.000, notifica, no pausa) -- si nadie interviene el gasto seguira mas alla del monto de test aprobado.
- Divergencia Meta vs Shopify: 2 compras Meta (omni_purchase) / 2 pedidos confirmados Shopify = **1,0x** (sana, sin alerta de pixel).

## CPA vs contribucion ENTREGADO por SKU (post-haircut, solo columna detal)
| SKU | Contribucion entregado | CPA test (ad, 7d) | Estado |
|---|---|---|---|
| Set 7 Contenedores (pedido #1005) | $10.035 | ~$32.799 | CPA > contribucion (esperado en fase de aprendizaje) |
| Carrito 3 Niveles (pedido #1006) | $19.437 (con cupon) / $30.186 (sin cupon) | ~$155.650 | CPA > contribucion (esperado en fase de aprendizaje) |

Ningun SKU cumple todavia "CPA < contribucion entregado" -- ese tramo del gate P0 sigue PENDIENTE. Es normal a este volumen (n=1 compra por SKU); no es una senal de alarma per se, pero tampoco se puede declarar el gate cumplido.

## Gate P0 (10 ventas Shopify + >=1 SKU con CPA < contribucion + tier-B)
- Ventas Shopify confirmadas: **2 / 10** -- PENDIENTE
- SKU con CPA < contribucion: **0 / 8** -- PENDIENTE
- Tier-B: OK (decision cerrada, disponible desde 20 unidades)
- **Gate P0 general: PENDIENTE**

## Rechazo COD (rechazados-en-puerta / despachos COD, 30 dias trailing)
- Despachos completados hasta ahora: **0** (ambos pedidos reales siguen UNFULFILLED, sin guia generada)
- Rechazos: no evaluable todavia (0/0) -- primeros despachos previstos para el proximo martes/jueves segun runbook, una vez se confirmen los pedidos pendientes.

## Que se hizo de forma autonoma este run
- Repo GitHub estaba vacio (0 commits) al iniciar -- se reconstruyo `ops/STATE.md` desde el metaobject Shopify (bootstrap) y se comprometio.
- Verificacion de identidad OK (Shopify "Ordo" / Meta 2057622331817617 "ORDO HOGAR", activo).
- Chequeo de los 3 breakers (STOP-GASTO, STOP-CLICS, AVISO-80): ninguno disparado: campana sigue ACTIVE, no se requirio pausa via API.
- Pull semanal Shopify (ordenes, sesiones) + Meta (campana, ad sets, ads) a nivel cuenta/campana/anuncio, ultimos 7 dias y lifetime.
- Deteccion del backstop de fulfillment vencido en 2 pedidos reales (>12h) -- no se tomo accion de escritura (fuera de alcance: requiere confirmacion humana por WhatsApp), se genero alerta en el checklist.
- Ningun cambio de precios, eliminaciones, gasto o activacion (fuera de los limites duros).

## La objecion mas fuerte y por que se avanza igual
**Recomendacion:** no tocar la campana ni agregar presupuesto pese a que el gasto se acelera y se agotara antes del dia 7; dejar correr el test tal cual hasta que se agote el presupuesto o llegue el dia 7, lo que ocurra primero.

**Objecion mas fuerte:** el presupuesto se agotara ~2-3 dias antes de lo planeado, dejando menos tiempo/senal para el veredicto -- alguien podria argumentar que conviene inyectar presupuesto ahora para "completar" los 7 dias de aprendizaje.

**Por que se avanza igual:** T-0 es explicitamente SOLO este monto ($350.000); cualquier tranche adicional es una decision de sabado con numeros delante de ella, nunca un tap rapido (regla T-0 cerrada). Agregar dinero ahora, sin haber llegado siquiera al gate P0 (2/10 ventas), seria exactamente el tipo de intervencion que la REGLA DE ORO (dias 1-7, nadie modifica la campana salvo pausa de seguridad) prohibe. Si el presupuesto se agota primero, esa es informacion valida en si misma (el aprendizaje se completo mas rapido de lo esperado) y se evalua con los numeros que haya en ese momento.

## Watchdog de costo de herramientas
- Releasit (COD forms): 5 pedidos este mes (jul) / gatillo Premium en 50 / tope gratis 60. Muy por debajo -- sin accion, seguir en plan gratuito.
- Monitor JUNK (LPV/ATC): sigue sin datos expuestos por el conector Meta-Ads MCP desde el dia 1 del test (5 dias consecutivos no evaluable) -- limitacion de herramienta persistente, no de la campana.

## Checklist siguiente (max 6 items, max 30 min)

**1. [celular] Confirmar los 2 pedidos reales con backstop vencido (>12h sin fulfillment)**
- Por que: #1005 (Nini, Set 7 Contenedores, $79.900, Barranquilla) lleva ~25h sin fulfillment; #1006 (Cindy Lorena, Carrito Vintage, $129.900, Lerida-Tolima) lleva ~23h. Ambos superan el backstop de 12h del runbook.
- Pasos: 1) Revisar WhatsApp oficial Ordo (+57 300 808 8806) por si ya se confirmaron 2) Si no, escribirles para confirmar direccion/producto 3) Comprar a Castano (+57 313 554 3628) 4) Empacar + guia Coordinadora, despacho martes/jueves 5) Marcar fulfillment en Shopify.
- Tiempo: 15 min.
- Texto listo: "Hola! Soy de Ordo Hogar. Quiero confirmar tu pedido de [producto] para coordinar el envio a [direccion] esta semana. Me confirmas por aqui? Gracias!"
- Como se que esta hecho: ambos pedidos aparecen con fulfillment (o tracking) en Shopify, o el chat de WhatsApp muestra respuesta del cliente.

**2. [PC] Nota informativa: el presupuesto de test se agotara antes del dia 7**
- Por que: al ritmo actual (~$77.900/dia) el gasto llega a $350.000 en ~1 dia mas (aprox. 12-jul), no en el dia 7 (14/15-jul) que asumia la matriz de veredicto.
- Pasos: 1) Sin accion requerida ahora (regla de oro: no tocar campana dias 1-7) 2) Tener presente que el proximo sabado el veredicto puede evaluarse con presupuesto ya agotado en vez de con 7 dias completos de datos.
- Tiempo: 5 min (solo lectura).
- Texto listo: N/A.
- Como se que esta hecho: entendida la situacion; sin cambios hasta que se agote el presupuesto o llegue el dia 7.

**3. [PC] Sin decision de tranche todavia**
- Por que: el gate P0 (10 ventas Shopify) sigue en 2/10; toda decision de tranche adicional espera a que se cumpla el gate o llegue el veredicto del dia 7.
- Costo de retraso: ninguno esta semana -- se sigue acumulando evidencia real (pedidos + gasto) sin que exista una decision pendiente de tomar.

---
*(Sin items adicionales esta semana. Roll-forward: ninguno, primer run semanal completo del operador.)*
