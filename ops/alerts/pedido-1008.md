# ALERTA: pedido #1008 sin fulfillment >12h

- Pedido: #1008
- Creado: 2026-07-11T20:15:27Z (hace ~10d16h a las 2026-07-22T12:00:00Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Patricia
- Telefono: +573108948887
- Direccion: Reclamar en oficina, Ayapel, Córdoba, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Runbook
1. Shopify push ya sono hace mas de 10 dias (canal primario) - esta rutina es el backstop, muy atrasado. Este archivo se recrea cada pulse porque cada sesion trabaja en una rama git aislada (ver STATE.md); el pedido lleva atrasado desde el 07-11.
2. Confirmar pedido con Patricia por WhatsApp oficial Ordo cuanto antes - alto riesgo de que ya no quiera el pedido por la demora. Direccion dice "reclamar en oficina" - confirmar punto de entrega/oficina de envios con ella.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Patricia! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar tu pedido #1008 - Set 7 Contenedores Herméticos por $79.900 COP, para Ayapel, Córdoba (nos confirmas el punto/oficina para reclamar). Es contraentrega. Nos confirmas si aun te interesa para despachar de inmediato? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1008 (Patricia, Ayapel - Córdoba, tel +573108948887). Fotos autorizadas. Quedo atenta para coordinar despacho urgente.
