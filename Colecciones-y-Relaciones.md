## Stores

```mermaid

erDiagram

Store {
id string
createdAt number
modifiedAt number
address string
description string
phone string
city string
isDisabled boolean
}

```

## Products

`unallocatedStock` es el stock disponible para repartir o asignar a cada tienda, este valor se incrementa cada vez que se hace una compra a un proveedor, o cuando se incrementa el stock directamente en el registro del producto. La idea de esta prop es que vaya disminuyendo a medida que se reparta entre las tiendas que poseen el producto.

Lo que se envia en el form del front al backend es un `ImageBase`

```mermaid

erDiagram

Product o|--|{ Image : contains
Product ||--|| File : contains
Image ||--|| ImageBase : contains

Product {
name string
description string
categoryId string
id string
objectID string
slug string
createdAt number
modifiedAt number
images Image[]
sku string
brandId string
videoUrl string
fileUrl string
unallocatedStock number
cost number
}

ImageBase  {
id string
originalName string
name string
mimeType string
order number
}

Image {
fullResolution string
thumb_480 string
thumb_640 string
thumb_1200 string
}

File {
id string
order number
originalName string
name string
mimeType string
url string
extendName string
}

```

## Inventories

Esta coleccion es una union entre `product` y `store` de tal forma que se pueda unir un producto con una tienda en particular y manejar el inventario de un mismo producto en diferentes tiendas. Si la aplicacion solo tiene una tienda (siempre se crea una tienda por defecto) entonces todos los productos seran asignados a esa tienda, sino, el producto se crea sin ningun vinculo con tienda hasta que el usuario lo haga directamente.

`lastAssignedDate` prop para asignar ultima fecha de asignacion de producto a una tienda

```mermaid
erDiagram

Inventory {
storeId string
productId string
stock number
isFeatured boolean
lastPurchaseDate number
retailPrice number
retailOfferPrice number
wholesalePrice number
wholesaleOfferPrice number
isDisabled boolean
sales number
lastAssignedDate number
}
```

## Brand

```mermaid

erDiagram

Brand {
name string
id string
objectID string
createdAt number
modifiedAt number
}

```

## Category

Por defecto debe haber una categoría `Compra de productos` que no se pueda eliminar de la plataforma, debe ser de tipo `Expense`.

```mermaid

erDiagram

Category ||--|| CategoryType : containsEnum

Category {
name string
id string
objectID string
isHide boolean
categoryId string
type CategoryType
createdAt number
modifiedAt number
}

CategoryType {
Product Producto
Expense Gasto
}

```

## Roles

La propiedad `nameLowercase` servirá para validar roles con nombres únicos, dado que firebase es **key sensitive** necesitamos una propiedad standar para validar el nombre del rol.

La propiedad `users` se usara para almacenar cuantos usuarios tienen ese rol y asi poder mostrar esa informacion en la lista de roles

```mermaid

erDiagram

Rol {
name string
nameLowercase string
id string
createdAt number
modifiedAt number
permissions array
users number
}

```

## Users

```mermaid

erDiagram

User ||--o{ OperationSale : places
User o|--|| Role: contain
OperationSale ||--|{ ProductCart : contains
OperationSale ||--|{ Payment : contains

User {
name string
lastName string
email string
id string
objectID string
createdAt number
modifiedAt number
roleId string
phone string
isDisabled boolean
sales number
notes string
}

```

## Acquisition Method

```mermaid

erDiagram

AcquisitionMethod {
id string
name string
createdAt number
modifiedAt number
}

```

## Banks

```mermaid

erDiagram

Bank {
id string
createdAt number
modifiedAt number
name string
identificationDocument string
phone string
accountNumber number
accountHolder string
email string
}

```

## Payments

Si el método de pago es `transferencia` o `pago móvil` entonces se habilita un campo para `referenceNumber`. El `customer` puede ser `null` y representa al cliente que realizo el pago, y el `seller` puede ser null y representa al usuario vendedor que registro el pago. Nunca puede haber un pago sin customer y el seller es opcional si el que registra el pago es un seller

```mermaid

erDiagram

Payment ||--|| Bank : contains
Payment o|--|| PaymentMethod : containsEnum

Payment {
id string
operationId string
amount number
date number
issuingBank Bank
receivingBank Bank
referenceNumber string
captureUrl string
paymentMethod PaymentMethod
notes string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
customer IEntity
seller IUSer
}

PaymentMethod {
Cash Efectivo
Zelle Zelle
BankTransfer TransferenciaBancaria
CreditCard TarjetaCredito
DebitCard TarjetaDebito
Other Otro
MobilePayment PagoMovil
}

```

## Entities

Tanto `customers` como `suppliers` pueden comprar en la aplicacion, al crear un `entity` se debe crear un usuario en firebase authentication

```mermaid

erDiagram

Entity ||--|| EntityType : containsEnum
Entity ||--o{ Sale : places
Sale ||--|{ ProductCart : contains
Sale ||--|{ Payment : contains

Entity{
name string
lastName string
businessName string
identificationDocument string
id string
objectID string
isDeleted boolean
deletedAt number
deleterId string
notes string
phone string
email string
address string
createdAt number
modifiedAt number
type EntityType
acquisitionMethodId string
}

EntityType {
Customer Cliente
Supplier Proveedor
}

```

## Operations

Los precios de productos en una operación deben ser modificables en el momento de generar la operación. Las operaciones tanto de venta deben estar asociadas a una sola tienda, ya que se factura la operacion por tienda. Las operaciones solo pueden tener un `entity` que en el caso de operacion de venta seria un cliente y en el caso de la operacion de gasto, seria un proveedor.

Una operacion de tipo venta se marca como pagada automaticamente por el servidor cuando se registran pagos que alcancen el monto total de la venta.

El producto en una operacion, el precio es por producto, si se quiere saber cuanto es el total de cada producto en la operacion, se multiplica el `price` del producto por el `quantity`

El `userId` y el `userName` son los datos del usuario que genera la operacion.

El `invoiceNumber` es obligatorio y generado por el backend de forma consecutiva en las operaciones de venta, pero en las operaciones de compra es asignado por el usuario y puede ser null

Las operaciones de venta no tendran el campo `description`, este campo es solo para las operaciones de tipo gasto para indicar en que se gasto el dinero a menos que la operacion de gasto incluya productos, quiere decir que el gasto de hizo a un proveedor de productos

### Operation type `Sale`

Para este tipo de operación se habilitan los campos de `acquisitionMethodId`, `deliveryAddress`, `guideNumber`, `shippingCaptureUrl`, `deliveryPrice`, `store`

Si el método de entrega de la venta es `delivery` entonces se habilita un campo para `addressDelivery` y otro para `deliveryPrice`. Si es `envío nacional` se habilita un campo para el `guideNumber` y otro para `shippingCaptureUrl`

### Operation type `Expense`

Para este tipo de operación se habilita el campo de `categoryId`.

El precio del producto en un gasto de categoría `Compra de productos` es el precio unitario que debe colocarse en el campo `cost` del `Product`. El stock de los productos deben incrementarse solo si se marca este gasto como `entregado`, cuando se marca como `entregado` en la UI se setea el campo `deliveryDate`.


```mermaid

erDiagram

Operation o|--|{ ProductCart : contains
Operation o|--|| OperationType : containsEnum
Operation o|--|| WayToPay : containsEnum
Operation o|--|| MethodOfDelivery : containsEnum
Operation ||--|| OperationStatus : containsEnum

Operation {
invoiceNumber string
products ProductCart[]
id string
objectID string
store IStore
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
isPayed boolean
amountPayed number
type OperationType
wayToPay WayToPay
dateOfOperation number
deliveryDate number
entity IEntity
totalPrice number
user IUser
acquisitionMethodId string
methodOfDelivery MethodOfDelivery
deliveryAddress string
guideNumber string
shippingCaptureUrl string
deliveryPrice number
notes string
description string
categoryId string
status OperationStatus
}

ProductCart {
thumb_480 string
id string
quantity number
price number
name string
isBuyWholesale boolean
isOfferPrice boolean
}

OperationType {
Sale Venta
Expense Gasto
}

OperationStatus {
Processing Procesando
Sent Enviado
Delivered Entregado
Cancelled Cancelado
}

WayToPay {
Cash Contado
Credit Credito
}

MethodOfDelivery {
Delivery Delivery
Store Tienda
NationalShipping EnvioNacional
InternationalShipping EnvioInternacional
}

```

## Business

Esta colección es para almacenar informacion de ALCE Importaciones

```mermaid

erDiagram

Business o|--|| Image : contains

Business {
name string
email string
website string
identificationDocument string
logo Image
}

Image {
originalName string
name string
fullResolution string
thumb_480 string
thumb_640 string
thumb_1200 string
type string
}

```

## Mix

Dentro de la colección `Mix` deben ir dos documentos, uno llamado `Configurations` y otro llamado `Statistics`. Las estadísticas serán para almacenar datos totales de la aplicación y configuraciones, almacenará datos de configuración necesaria.

```mermaid

erDiagram

Configurations {
baseProfit number
commissionSale number
}

Statistics {
totalProducts number
totalCategoriesProduct number
totalcategoriesExpense number
totalUsers number
totalCustomers number
totalSuppliers number
totalOperationsSaleUnPayed number
totalOperationsExpenseUnPayed number
totalBanks number
totalOperationSaleCancelled number
totalOperationSaleProcessing number
totalRoles number
totalStores number
lastSaleInvoiceNumber string
}

```
