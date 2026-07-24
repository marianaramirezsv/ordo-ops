# ALERTA: pedido #1007 sin fulfillment >12h (critico: ~12,7 dias)

- Pedido: #1007
- Creado: 2026-07-11T18:40:56Z (hace ~12d17h a las 2026-07-24T12:10:51Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Catherine González
- Telefono: +573122526945
- Direccion: Suárez, Cauca, Colombia
- Producto: Carrito Vintage Organizador de 3 Niveles (SKU ORD-CARR-001) x1
- Total: $129.900 COP

## Nota de la rutina
Este pulse corre en una rama git nueva y aislada cada dia (ver ops/STATE.md); este archivo de alerta se recrea aqui porque no persiste entre ramas, aunque ya se genero en pulses anteriores (07-22, 07-23). El pedido lleva casi 13 dias sin fulfillment y sigue empeorando dia a dia.

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h, por mucho.
2. Confirmar pedido con Catherine por WhatsApp oficial Ordo cuanto antes (alto riesgo de cancelacion/reclamo por la demora).
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar lo antes posible.

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Catherine! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar y despachar ya tu pedido #1007, Carrito Vintage Organizador de 3 Niveles por $129.900 COP, para enviar a Suárez, Cauca. Es contraentrega. Nos confirmas para despachar de inmediato? Gracias por tu paciencia!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Carrito Vintage Organizador de 3 Niveles para el pedido #1007 (Catherine González, Suárez, Cauca, tel +573122526945). Es urgente, lleva casi 2 semanas pendiente. Fotos autorizadas. Quedo atenta para coordinar despacho.
