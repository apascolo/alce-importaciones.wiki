## Products

```mermaid

erDiagram

Product o|--|| Brand : contains
Product o|--|| Category : contains
Product o|--|| Image : contains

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

Brand {
name string
id string
objectID string
createdAt number
modifiedAt number
}

Category {
name string
id string
objectID string
isHide boolean
categoryId string
createdAt number
modifiedAt number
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

Role {
id string
name string
objectID string
createdAt number
modifiedAt number
permissions string[]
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
}

```

## Sales

```mermaid

erDiagram

Sale o|--|| ProductCart : contains
Sale o|--|| SaleType : contains

Sale {
products ProductCart[]
id string
objectID string
createdAt number
modifiedAt number
isDeleted boolean
deleterId string
deletedAt number
isPayed boolean
type SaleType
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
Credit Crédito
}

```