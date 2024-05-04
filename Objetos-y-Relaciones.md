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

```mermaid

erDiagram

Category {
name string
id string
objectID string
isHide boolean
categoryId string
createdAt number
modifiedAt number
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
User o|--|| Role : contains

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

## Sales

```mermaid

erDiagram

Sale o|--|{ ProductCart : contains
Sale o|--|| SaleType : containsEnum
Sale o|--|| PaymentMethod : containsEnum
Sale o|--|| ContactMedium : containsEnum
Sale o|--|{ Payment : contains
Payment o|--|| Bank : contains
Payment o|--|| Image : contains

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
type SaleType
date number
customerId string
paymentMethod PaymentMethod
totalPrice number
payments Payment[]
userId string
contactMedium ContactMedium
}

ProductCart {
productId string
quantity number
price number
name string
image string
}

SaleType {
Cash Contado
Credit Credito
}

PaymentMethod {
Cash Efectivo
Zelle Zelle
WireTranfer TransferenciaBancaria
Card Tarjeta
Other Otro
MobilePayment PagoMovil
}

Payment {
id string
saleId string
amount number
date number
homeBank string
receivingBank Bank
referenceNumber number
capture Image
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
}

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
}

ContactMedium {
Instagram Instagram
Facebook Facebook
MercadoLibre MercadoLibre
Website SitioWeb
ContactSeller ContactoVendedor
Other Otro
}

```