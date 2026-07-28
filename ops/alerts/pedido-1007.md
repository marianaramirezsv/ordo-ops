# ALERTA: pedido #1007 sin fulfillment >12h (CRITICO: ~17 dias sin despachar)

- Pedido: #1007
- Creado: 2026-07-11T18:40:56Z (hace ~402h / ~17 dias a las 2026-07-28T12:28:13Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Catherine González
- Telefono: +573122526945
- Direccion: Suárez cauca, Suárez, Cauca, Colombia
- Producto: Carrito Vintage Organizador de 3 Niveles (SKU ORD-CARR-001) x1
- Total: $129.900 COP

## Runbook
1. Shopify push ya sono hace semanas (canal primario) - esta rutina es el backstop. Este archivo se recrea cada dia porque cada pulse corre en una rama git aislada (ver NOTA DE INFRAESTRUCTURA en ops/STATE.md); la rutina SI ha corrido a diario (confirmado via el metaobject Shopify), el pedido simplemente sigue sin resolverse desde el 07-11.
2. Confirmar pedido con Catherine por WhatsApp oficial Ordo - avisar que hubo demora y disculparse.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Catherine! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar tu pedido #1007, Carrito Vintage Organizador de 3 Niveles por $129.900 COP, para enviar a Suárez, Cauca. Es contraentrega. Nos confirmas para despachar ya mismo? Gracias por tu paciencia!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Carrito Vintage Organizador de 3 Niveles para el pedido #1007 (Catherine González, Suárez - Cauca, tel +573122526945). Fotos autorizadas. Es urgente, lleva semanas de retraso. Quedo atenta para coordinar despacho.
