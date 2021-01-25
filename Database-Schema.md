![RocktheCradle db v1 (1)](https://user-images.githubusercontent.com/67562159/105680101-4981b800-5ebd-11eb-9f84-5115e305e986.png)


## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, PK     |
| `username`        | string    | not null, unique |
| `email`           | string    | not null, unique |
| `hashedPassword`  | string.binary    | not null                  |
| `firstName`  | string    | not null                  |
| `lastName`  | string    | not null                  |
| `streetAddress`  | string    | not null                  |
| `city`  | string    | not null                  |
| `stateProvince`  | string    | not null                  |
| `country`  | string    | not null                  |
| `postalCode`  | integer    | not null                  |
| `createdAt`       | datetime  |                   |
| `updatedAt`       | datetime  |                   |

-   Sequelize `hasMany` `Reviews` association
-   Sequelize `hasMany` `Orders` association


## `Reviews`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK          |
| `rating`               | integer    | not null                       |
| `content`           | textarea   |                                       |
| `userId`           | integer   |   not null, FK
| `productId`           | integer   | not null, FK
| `createdAt`          | datetime  |                        |
| `updatedAt`          | datetime  |                       |

- `userId` references `Users` table
- `productId` reference `Products` table
-   Sequelize `belongsTo` `Users` association
-   Sequelize `belongsToMany` `Products` association

## `Products`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `name`          | string   | not null |
| `description`         | textarea   | not null |
| `retailPrice`         | numeric   | not null |
| `productImg`         | string   | not null |
| `inventoryNum`         | integer   | not null |
| `categoryId`         | integer   | not null, FK |
| `priceRangeId`         | integer   | not null, FK |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `categoryId` references `Categories` table
- `priceRangeId` references `PriceRanges` table
- Sequelize `belongsToMany` tags 



## `Price Ranges`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `priceRange`          | string   | not null  |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `Categories`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `name`          | string   | not null |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `Tags`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `name`          | string   | not null |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `ProductTags`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `tagId`          | integer   | not null  |
| `productId`         | integer   | not null  |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `Orders`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `startDate`         | dateOnly   | not null  |
| `endDate`         | dateOnly   | not null  |
| `orderTotal`         | dateOnly   | not null  |
| `userId`         | integer   | not null, FK  |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

## `OrderItems`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, PK          |
| `productQty`          | integer   | not null  |
| `productPrice`         | numeric   | not null  |
| `subtotal`         | numeric   | not null  |
| `productId`         | integer   | not null, FK  |
| `orderId`         | integer   | not null, FK  |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |
