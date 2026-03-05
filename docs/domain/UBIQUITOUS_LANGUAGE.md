# Ubiquitous Language -- ECommerce

Este documento define el **lenguaje común del dominio del ecommerce**.
Todos los nombres de entidades, tablas, APIs, servicios y eventos deben
seguir estas definiciones.

El objetivo es evitar ambigüedad y garantizar consistencia en todo el
sistema.

------------------------------------------------------------------------

# 1. Catálogo

## Product

Representa un artículo disponible para la venta.

Puede tener:

-   nombre
-   descripción
-   precio
-   stock
-   variantes
-   imágenes
-   categoría

Nombre usado en código: `Product`

Evitar: `Item`, `Article`

------------------------------------------------------------------------

## ProductVariant

Variación de un producto.

Ejemplos:

-   talla
-   color
-   capacidad
-   versión

Ejemplo:

Product: Camiseta

Variants: - Camiseta / Negro / M - Camiseta / Negro / L - Camiseta /
Blanco / M

------------------------------------------------------------------------

## Category

Agrupación de productos.

Ejemplo:

-   Tecnología
-   Ropa
-   Hogar

------------------------------------------------------------------------

## Brand

Marca del producto.

Ejemplo:

-   Nike
-   Apple
-   Samsung

------------------------------------------------------------------------

# 2. Inventario

## InventoryItem

Representa el stock disponible de un producto o variante.

Campos típicos:

-   ProductId
-   ProductVariantId
-   QuantityAvailable
-   ReservedQuantity

------------------------------------------------------------------------

## StockMovement

Registro de cambios de inventario.

Tipos:

-   StockAdded
-   StockRemoved
-   StockReserved
-   StockReleased

------------------------------------------------------------------------

# 3. Carrito de compras

## Cart

Contenedor temporal donde un cliente agrega productos antes de comprar.

Un cliente puede tener: - 1 carrito activo

------------------------------------------------------------------------

## CartItem

Producto agregado al carrito.

Contiene:

-   ProductId
-   VariantId
-   Quantity
-   UnitPrice

------------------------------------------------------------------------

# 4. Pedidos

## Order

Representa una compra realizada por un cliente.

Contiene:

-   cliente
-   productos
-   dirección
-   pago
-   estado

------------------------------------------------------------------------

## OrderItem

Producto comprado dentro de una orden.

Contiene:

-   ProductId
-   VariantId
-   Quantity
-   Price

------------------------------------------------------------------------

## OrderStatus

-   Pending
-   AwaitingPayment
-   Paid
-   Processing
-   Shipped
-   Delivered
-   Cancelled
-   Refunded

------------------------------------------------------------------------

# 5. Usuarios

## User

Entidad base del sistema.

Representa una persona que interactúa con la plataforma.

------------------------------------------------------------------------

## Customer

Usuario que realiza compras.

Extiende: `User`

------------------------------------------------------------------------

## Admin

Usuario interno que administra el sistema.

Puede:

-   gestionar productos
-   gestionar pedidos
-   ver reportes

------------------------------------------------------------------------

# 6. Direcciones

## Address

Dirección asociada a un cliente.

Usada para:

-   envíos
-   facturación

Campos típicos:

-   Street
-   City
-   State
-   Country
-   ZipCode

------------------------------------------------------------------------

# 7. Pagos

## Payment

Registro de un pago realizado para una orden.

Contiene:

-   OrderId
-   Amount
-   PaymentMethod
-   PaymentStatus

------------------------------------------------------------------------

## PaymentMethod

Ejemplos:

-   CreditCard
-   DebitCard
-   PSE
-   Nequi
-   BankTransfer
-   PayPal

------------------------------------------------------------------------

## PaymentStatus

-   Pending
-   Authorized
-   Captured
-   Failed
-   Refunded

------------------------------------------------------------------------

# 8. Facturación

## Invoice

Documento generado después de confirmar el pago de una orden.

Relacionado con:

`Order`

------------------------------------------------------------------------

## InvoiceStatus

-   Draft
-   Issued
-   Cancelled

------------------------------------------------------------------------

# 9. Envíos

## Shipment

Proceso de envío de una orden.

Contiene:

-   OrderId
-   Carrier
-   TrackingNumber
-   ShipmentStatus

------------------------------------------------------------------------

## ShipmentStatus

-   Pending
-   Preparing
-   Shipped
-   InTransit
-   Delivered
-   Returned

------------------------------------------------------------------------

# 10. Promociones

## Promotion

Regla que aplica descuentos.

Ejemplos:

-   descuento por porcentaje
-   descuento fijo
-   compra X lleva Y

------------------------------------------------------------------------

## Coupon

Código promocional aplicado por el cliente.

Ejemplos:

-   BLACKFRIDAY
-   WELCOME10

------------------------------------------------------------------------

# 11. Eventos del dominio

Ejemplos:

-   ProductCreated
-   ProductUpdated
-   OrderCreated
-   OrderPaid
-   OrderShipped
-   OrderDelivered
-   PaymentProcessed
-   PaymentFailed
-   InventoryReserved
-   InventoryReleased

------------------------------------------------------------------------

# 12. Reglas de nomenclatura

## Entidades

Usar **singular**

-   Product
-   Order
-   Payment

------------------------------------------------------------------------

## Tablas

Usar **plural**

-   Products
-   Orders
-   Payments

------------------------------------------------------------------------

## Endpoints

-   /api/products
-   /api/orders
-   /api/payments

------------------------------------------------------------------------

## Eventos

Usar **pasado**

-   ProductCreated
-   OrderPaid
-   PaymentFailed

------------------------------------------------------------------------

# 13. Términos a evitar

Evitar nombres ambiguos como:

-   Item
-   Data
-   Info
-   Object
-   Thing
