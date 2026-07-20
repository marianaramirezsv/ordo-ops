# ALERTA: pedido #1007 sin fulfillment >12h

- Pedido: #1007
- Creado: 2026-07-11T18:40:56Z (hoy 2026-07-20T12:07:53Z: ~8 dias 17h sin despacho)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Catherine González
- Telefono: +573122526945
- Direccion: Suárez cauca, Suárez, Cauca, Colombia
- Producto: Carrito Vintage Organizador de 3 Niveles (SKU ORD-CARR-001) x1
- Total: $129.900 COP

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h.
2. Confirmar pedido con Catherine por WhatsApp oficial Ordo.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Catherine! Soy de Ordo Hogar. Queremos confirmar tu pedido #1007 - Carrito Vintage Organizador de 3 Niveles por $129.900 COP, para enviar a Suárez, Cauca. Es contraentrega. Nos confirmas para despachar? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Carrito Vintage Organizador de 3 Niveles para el pedido #1007 (Catherine González, Suárez - Cauca, tel +573122526945). Fotos autorizadas. Quedo atenta para coordinar despacho.

## Nota
Este pedido ya llevaba varios dias sin despacho segun pulses anteriores (07-16 a 07-19), pero el archivo de alerta se habia perdido por el patron de rama git vieja descrito en STATE.md. Se recrea aqui sin cambios de contenido de fondo.
