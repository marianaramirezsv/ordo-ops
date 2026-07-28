# ALERTA: pedido #1008 sin fulfillment >12h (CRITICO: ~17 dias sin despachar)

- Pedido: #1008
- Creado: 2026-07-11T20:15:27Z (hace ~400h / ~17 dias a las 2026-07-28T12:28:13Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Patricia
- Telefono: +573108948887
- Direccion: Reclamar en oficina, Ayapel, Córdoba, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Runbook
1. Shopify push ya sono hace semanas (canal primario) - esta rutina es el backstop. Este archivo se recrea cada dia porque cada pulse corre en una rama git aislada (ver NOTA DE INFRAESTRUCTURA en ops/STATE.md); la rutina SI ha corrido a diario (confirmado via el metaobject Shopify), el pedido simplemente sigue sin resolverse desde el 07-11.
2. Confirmar pedido con Patricia por WhatsApp oficial Ordo - avisar que hubo demora y disculparse.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora (direccion es "reclamar en oficina" en Ayapel - confirmar oficina exacta con la clienta).
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Patricia! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar tu pedido #1008, Set 7 Contenedores Herméticos por $79.900 COP. Vi que la direccion dice "reclamar en oficina" en Ayapel - me confirmas cual oficina de encomiendas usas? Es contraentrega. Gracias por tu paciencia!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1008 (Patricia, Ayapel - Córdoba, tel +573108948887). Fotos autorizadas. Es urgente, lleva semanas de retraso. Quedo atenta para coordinar despacho.
