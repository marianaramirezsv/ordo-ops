# ALERTA: pedido #1006 sin fulfillment >12h

**ESCALACION 2026-07-28T12:28:13Z: este pedido sigue UNFULFILLED ~432h (~18 dias) despues. La rutina SI ha corrido a diario desde entonces (via el metaobject Shopify, ver NOTA DE INFRAESTRUCTURA en ops/STATE.md) y ya lo ha alertado repetidamente en sesiones anteriores. Revisar si ya se despacho por fuera del sistema; si no, tratar como maxima prioridad.**

- Pedido: #1006
- Creado: 2026-07-10T12:28:47Z (hace ~23.6h a las 2026-07-11T12:04:44Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Cindy Lorena
- Telefono: +573114497700
- Direccion: Calle 13 # 8-09 B/ 20 de julio, Lérida, Tolima, Colombia
- Producto: Carrito Vintage Organizador de 3 Niveles (SKU ORD-CARR-001) x1
- Total: $129.900 COP

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h.
2. Confirmar pedido con Cindy Lorena por WhatsApp oficial Ordo.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Cindy! Soy de Ordo Hogar. Queremos confirmar tu pedido #1006 - Carrito Vintage Organizador de 3 Niveles por $129.900 COP, para enviar a Calle 13 # 8-09 B/ 20 de julio, Lérida, Tolima. Es contraentrega. Nos confirmas para despachar? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Carrito Vintage Organizador de 3 Niveles para el pedido #1006 (Cindy Lorena, Lérida - Tolima, Calle 13 # 8-09 B/ 20 de julio, tel +573114497700). Fotos autorizadas. Quedo atenta para coordinar despacho.
