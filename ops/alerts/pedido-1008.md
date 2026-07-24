# ALERTA: pedido #1008 sin fulfillment >12h (critico: ~12,6 dias)

- Pedido: #1008
- Creado: 2026-07-11T20:15:27Z (hace ~12d15h a las 2026-07-24T12:10:51Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Patricia
- Telefono: +573108948887
- Direccion: "Reclamar en oficina", Ayapel, Córdoba, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Nota de la rutina
Este pulse corre en una rama git nueva y aislada cada dia (ver ops/STATE.md); este archivo de alerta se recrea aqui porque no persiste entre ramas, aunque ya se genero en pulses anteriores (07-22, 07-23). Direccion de envio dice "Reclamar en oficina" - confirmar con la clienta punto de recogida exacto (oficina de transportadora en Ayapel) antes de generar guia. El pedido lleva casi 13 dias sin fulfillment y sigue empeorando dia a dia.

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h, por mucho.
2. Confirmar pedido con Patricia por WhatsApp oficial Ordo cuanto antes (alto riesgo de cancelacion/reclamo por la demora) y aclarar el punto exacto de entrega/oficina en Ayapel.
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar lo antes posible.

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Patricia! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar y despachar ya tu pedido #1008, Set 7 Contenedores Herméticos por $79.900 COP. Nos confirmas el nombre de la oficina de transporte en Ayapel donde recoges, y damos despacho de inmediato? Gracias por tu paciencia!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1008 (Patricia, Ayapel - Córdoba, recoge en oficina de transportadora, tel +573108948887). Es urgente, lleva casi 2 semanas pendiente. Fotos autorizadas. Quedo atenta para coordinar despacho.
