## Products

```mermaid

erDiagram

Product o|--|{ Image : contains

Product {
name string
description string
categoryId string
id string
objectID string
slug string
isDisabled boolean
createdAt number
modifiedAt number
images Image[]
retailPrice number
retailOfferPrice number
wholesalePrice number
wholesaleOfferPrice number
cost number
sku string
stock number
color string
products Product[]
sales number
brandId string
isFeatured boolean
isDeleted boolean
deletedAt number
deleterId string
lastPurchaseDate number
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

```mermaid

erDiagram

Role {
id string
name string
objectID string
createdAt number
modifiedAt number
permissions string[]
}

```

## Users

```mermaid

erDiagram

User o|--|| Image : contains
User ||--o{ Sale : places
Sale ||--|{ ProductCart : contains
Sale ||--|{ Payment : contains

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
avatar Image
notes string
isDeleted boolean
deletedAt number
deleterId string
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

## Suppliers

```mermaid

erDiagram

Supplier {
name string
lastName string
businessName string
documentType string
documentNumber string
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
isDeleted boolean
deletedAt number
deleterId string
}

```

## Customers

```mermaid

erDiagram

Customer ||--o{ Sale : places
Sale ||--|{ ProductCart : contains
Sale ||--|{ Payment : contains

Customer {
name string
lastName string
businessName string
documentType string
documentNumber string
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
customerAcquisitionId string
}

```

## Banks

```mermaid

erDiagram

Bank {
id string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
name string
identificationDocument string
phone string
accountNumber number
accountHolder string
email string
}

```

## Payments

Si el método de pago es `transfererncia` o `pago móvil` entonces se habilita un campo para `referenceNumber`

```mermaid

erDiagram

Payment ||--|| Bank : contains
Payment o|--|| PaymentMethod : containsEnum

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

```

## Sales

Si el método de entrega de la venta es `delivery` entonces se habilita un campo para `addressDelivery` y otro para `deliveryPrice`. Si es `envío nacional` se habilita un campo para el `guideNumber` y otro para `shippingCapture`

```mermaid

erDiagram

Sale o|--|{ ProductCart : contains
Sale o|--o| Image : contains
Sale o|--|| OperationType : containsEnum
Sale o|--|| MethodOfDelivery : containsEnum

Sale {
products ProductCart[]
productIds string[]
id string
objectID string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
isPayed boolean
type OperationType
date number
customerId string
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
}

ProductCart {
productId string
quantity number
price number
name string
image string
}

OperationType {
Cash Contado
Credit Credito
}

MethodOfDelivery {
Delivery Delivery
Store Tienda
NationalShipping EnvioNacional
}

```

## Expenses

El precio del producto en un gasto de tipo `Compra de productos` es el precio unitario que debe colocarse en el campo `cost` del `Product`. El stock de los productos deben incrementarse solo si se marca este gasto como `recibido`, cuando se marca como `recibido` en la UI se setea el campo `deliveryDate`.

```mermaid

erDiagram

Expense ||--|| OperationType : containsEnum
Expense ||--o{ ProductCart : contains

Expense {
id string
objectID string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
isPayed boolean
categoryId string
type OperationType
dateOfExpense number
deliveryDate number
paymentIds string[]
products ProductCart[]
productIds string[]
totalPrice number
notes string
supplierId string
description string
}

ProductCart {
productId string
quantity number
price number
name string
image string
}

OperationType {
Cash Contado
Credit Credito
}

```