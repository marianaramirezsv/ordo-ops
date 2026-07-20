# ALERTA: pedido #1008 sin fulfillment >12h

- Pedido: #1008
- Creado: 2026-07-11T20:15:27Z (hoy 2026-07-20T12:07:53Z: ~8 dias 16h sin despacho)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Patricia
- Telefono: +573108948887
- Direccion: Reclamar en ofina, Ayapel, Córdoba, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h.
2. Confirmar pedido con Patricia por WhatsApp oficial Ordo.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Patricia! Soy de Ordo Hogar. Queremos confirmar tu pedido #1008 - Set 7 Contenedores Herméticos por $79.900 COP, para enviar a Ayapel, Córdoba (reclamar en oficina). Es contraentrega. Nos confirmas para despachar? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1008 (Patricia, Ayapel - Córdoba, reclamar en oficina, tel +573108948887). Fotos autorizadas. Quedo atenta para coordinar despacho.

## Nota
Este pedido ya llevaba varios dias sin despacho segun pulses anteriores (07-16 a 07-19), pero el archivo de alerta se habia perdido por el patron de rama git vieja descrito en STATE.md. Se recrea aqui sin cambios de contenido de fondo.
