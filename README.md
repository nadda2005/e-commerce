# 🛒 e-commerce

An e-commerce website that makes your time valuable: browse products by category, add them to an order, and check out.

This repository holds the **SQL Server database** behind the site and its **front-end**.

## 🗄️ Database

[`creating database query (1).sql`](creating%20database%20query%20(1).sql) creates the `ECommerce` database with four tables:

```mermaid
erDiagram
    Customers ||--o{ Orders : places
    Orders ||--|{ OrderItems : contains
    Products ||--o{ OrderItems : "appears in"

    Customers {
        int CustomerId PK
        nvarchar Name
        nvarchar Email UK
        nvarchar Address
        varchar role
        varchar passwordHash
        bit IsDeleted
    }
    Products {
        int ProductId PK
        nvarchar Name UK
        decimal Price
        int Quantity
        nvarchar Category
        nvarchar SubCategory
        nvarchar Description
        nvarchar ImagePath
        bit IsDeleted
    }
    Orders {
        int OrderId PK
        int CustomerId FK
        decimal TotalAmount
        nvarchar Status
        datetime OrderDate
    }
    OrderItems {
        int OrderItemId PK
        int OrderId FK
        int ProductId FK
        int Quantity
        decimal PriceAtOrder
    }
```

| Table | What it stores |
|:--|:--|
| **Customers** | Accounts: name, unique email, address, role (customer / admin) and a password **hash** |
| **Products** | Catalogue items with price, stock quantity, category and sub-category, description, a main image and up to three extra images |
| **Orders** | One row per order: the customer, the total, a status (default `Pending`) and the date |
| **OrderItems** | The products in each order, with the price at the time of ordering |

Customers and products are soft-deleted (`IsDeleted`), so old orders keep pointing at valid rows.

## 💻 Front-end

The front-end is in [`frontend1 (1).rar`](frontend1%20(1).rar). Extract it to view the code.

## ▶️ Run it

1. Open SQL Server Management Studio (or `sqlcmd`) and run `creating database query (1).sql` to create the database.
2. Extract `frontend1 (1).rar` and open the project.
