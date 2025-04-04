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

## Customer Acquisition 

```mermaid

erDiagram

CustomerAcquisition {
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

Si el método de pago es `transferencia` o `pago móvil` entonces se habilita un campo para `referenceNumber`

```mermaid

erDiagram

Payment ||--|| Bank : contains
Payment o|--|| PaymentMethod : containsEnum
Payment o|--o| Image : contains

Payment {
id string
saleId string
amount number
date number
homeBank string
receivingBank Bank
referenceNumber string
capture Image
paymentMethod PaymentMethod
notes string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
}

PaymentMethod {
Cash Efectivo
Zelle Zelle
WireTranfer TransferenciaBancaria
Card Tarjeta
Other Otro
MobilePayment PagoMovil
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

## Entities

Si `Entity` es de tipo `Customer` entonces puede realizar una compra a ALCE Importaciones, que aquí se registra como `Sale`.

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
customerAcquisitionId string
}

EntityType {
Customer Cliente
Supplier Proveedor
}

```

## Payment Methods

Métodos de pago que debe poder registrar solo los administradores o quienes tengan permiso de hacerlo. La propiedad `name` se usará para nombrar el método de pago como `pago movil`, `transferencia bancaria`, `zelle`, etc.

```mermaid

erDiagram

PaymentMethod {
id string
objectID string
createdAt number
modifiedAt number
bankName string
bankNumber string
ownerBank string
ownerPhone string
ownerIdentificationDocument string
name string
isDisabled boolean
}

```

## Operations

Los precios de productos en una operación deben ser modificables en el momento de generar la operación.

### Operation type `Sale`

Para este tipo de operación se habilitan los campos de `customerAcquisitionId`, `deliveryAddress`, `guideNumber`, `shippingCapture`, `deliveryPrice`.

Si el método de entrega de la venta es `delivery` entonces se habilita un campo para `addressDelivery` y otro para `deliveryPrice`. Si es `envío nacional` se habilita un campo para el `guideNumber` y otro para `shippingCapture`

### Operation type `Expense`

Para este tipo de operación se habilita el campo de `categoryId`.

El precio del producto en un gasto de categoría `Compra de productos` es el precio unitario que debe colocarse en el campo `cost` del `Product`. El stock de los productos deben incrementarse solo si se marca este gasto como `recibido`, cuando se marca como `recibido` en la UI se setea el campo `deliveryDate`.


```mermaid

erDiagram

Operation o|--|{ ProductCart : contains
Operation o|--o| Image : contains
Operation o|--|| OperationType : containsEnum
Operation o|--|| WayToPay : containsEnum
Operation o|--|| MethodOfDelivery : containsEnum
Operation ||--|| OperationStatus : containsEnum

Operation {
products ProductCart[]
id string
objectID string
storeId string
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
entityId string
totalPrice number
paymentIds string[]
userId string
customerAcquisitionId string
methodOfDelivery MethodOfDelivery
deliveryAddress string
guideNumber string
shippingCapture Image
deliveryPrice number
notes string
description string
categoryId string
status OperationStatus
}

ProductCart {
productId string
storeId string
quantity number
price number
name string
storeName string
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

OperationType {
Sale Venta
Expense Gasto
}

OperationStatus {
Processing Procesando
Sent Enviado
Delivered Recibido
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
}

```
