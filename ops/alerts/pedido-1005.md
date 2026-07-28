# ALERTA: pedido #1005 sin fulfillment >12h

**ESCALACION 2026-07-28T12:28:13Z: este pedido sigue UNFULFILLED ~434h (~18 dias) despues, el mas antiguo de los 4 pedidos confirmados del test. La rutina SI ha corrido a diario desde entonces (via el metaobject Shopify, ver NOTA DE INFRAESTRUCTURA en ops/STATE.md) y ya lo ha alertado repetidamente en sesiones anteriores. Revisar si ya se despacho por fuera del sistema; si no, tratar como maxima prioridad.**

- Pedido: #1005
- Creado: 2026-07-10T10:30:09Z (hace ~25.6h a las 2026-07-11T12:04:44Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Nini
- Telefono: +573218920922
- Direccion: Cra 53 no 90 165, Barranquilla, Atlántico, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h.
2. Confirmar pedido con Nini por WhatsApp oficial Ordo.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Nini! Soy de Ordo Hogar. Queremos confirmar tu pedido #1005 - Set 7 Contenedores Herméticos por $79.900 COP, para enviar a Cra 53 no 90 165, Barranquilla. Es contraentrega. Nos confirmas para despachar? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1005 (Nini, Barranquilla, Cra 53 no 90 165, tel +573218920922). Fotos autorizadas. Quedo atenta para coordinar despacho.
