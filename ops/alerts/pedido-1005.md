# ALERTA: pedido #1005 sin fulfillment >12h (critico: ~15,1 dias)

- Pedido: #1005
- Creado: 2026-07-10T10:30:09Z (hace ~15d1h a las 2026-07-25T12:06:24Z)
- Estado: PENDING (normal COD), UNFULFILLED
- Cliente: Nini
- Telefono: +573218920922
- Direccion: Cra 53 no 90 165, Barranquilla, Atlántico, Colombia
- Producto: Set 7 Contenedores Herméticos para Alimentos (SKU ORD-CONT-005) x1
- Total: $79.900 COP

## Nota de la rutina
El pedido mas antiguo de los 4 confirmados del test T-0, ahora cruza los 15 dias sin despachar. Reportado consistentemente desde 07-16.

## Runbook
1. Shopify push ya sono (canal primario) - esta rutina es el backstop porque paso el limite de 12h, por mucho.
2. Confirmar pedido con Nini por WhatsApp oficial Ordo cuanto antes (alto riesgo de cancelacion/reclamo por la demora).
3. Comprar producto a Castano.
4. Empacar + generar guia Coordinadora.
5. Despachar lo antes posible.

## Texto listo para copiar - Cliente (WhatsApp oficial Ordo +57 300 808 8806)
Hola Nini! Soy de Ordo Hogar. Mil disculpas por la demora - queremos confirmar y despachar ya tu pedido #1005, Set 7 Contenedores Herméticos por $79.900 COP, para enviar a Cra 53 no 90 165, Barranquilla. Es contraentrega. Nos confirmas para despachar de inmediato? Gracias por tu paciencia!

## Texto listo para copiar - Castano (+57 313 554 3628)
Hola Castano, necesito 1 Set 7 Contenedores Herméticos para Alimentos para el pedido #1005 (Nini, Barranquilla, Cra 53 no 90 165, tel +573218920922). Es urgente, lleva mas de 2 semanas pendiente. Fotos autorizadas. Quedo atenta para coordinar despacho.
