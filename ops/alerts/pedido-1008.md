# ALERTA: pedido #1008 sin fulfillment (CRITICO: ~14d16h, no solo 12h)

- Pedido: #1008
- Creado: 2026-07-11T20:15:27Z (hace ~14d16h a 2026-07-26T12:00Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Patricia
- Telefono: +573108948887
- Direccion: "Reclamar en oficina", Ayapel, Córdoba, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Nota
No es la primera alerta de este pedido - se genero tambien en pulses anteriores (07-11, 07-22, 07-24) que quedaron en ramas git aisladas y nunca se fusionaron a una rama compartida. El estado real vive en el metaobject Shopify (ordo_ops/ordo-state-pointer) y en ops/STATE.md. Verificar si el pedido ya se despacho fisicamente y solo falta marcar fulfillment en Shopify, o si sigue realmente detenido.

## Runbook
1. Confirmar pedido con Patricia por WhatsApp oficial Ordo.
2. Comprar producto a Castano.
3. Empacar + generar guia Coordinadora.
4. Despachar (dia mar/jue).

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Patricia! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar y despachar tu pedido #1008 - Set 7 Contenedores Herméticos por $79.900 COP, para recoger en oficina en Ayapel, Córdoba. Es contraentrega. Nos confirmas para despachar ya y nos dices con cual transportadora prefieres recoger? Gracias!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1008 (Patricia, Ayapel - Córdoba, recoge en oficina, tel +573108948887). Fotos autorizadas. Es urgente, lleva ~15 dias pendiente.
