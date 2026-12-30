# SQL DML — Inserting Data into the Relational Model

## Schema

```text
Customer (Customer_id, Customer_Name, Customer_Tel)
Product  (Product_id, Product_Name, Category, Price)
Orders   (#Customer_id, #Product_id, OrderDate, Quantity, Total_amount)
```

## SQL INSERT Commands

> **Note on order:** `Customer` and `Product` rows must be inserted **before** `Orders`,
> since `Orders.Customer_id` and `Orders.Product_id` are foreign keys referencing those tables.

```sql
-- 1. Insert customers
INSERT INTO Customer (Customer_id, Customer_Name, Customer_Tel) VALUES
('C01', 'ALI',  '71321000'),
('C02', 'ASMA', '77345823');

-- 2. Insert products
INSERT INTO Product (Product_id, Product_Name, Category, Price) VALUES
('P01', 'Samsung Galaxy S20', 'Smartphone', 3299),
('P02', 'ASUS Notebook',      'PC',         4599);

-- 3. Insert orders
INSERT INTO Orders (Customer_id, Product_id, OrderDate, Quantity, Total_amount) VALUES
('C01', 'P02', NULL,         2, 9198),
('C02', 'P01', '2020-05-28', 1, 3299);
```

## Remarks

- **Foreign keys first** — inserting `Orders` last avoids referential-integrity errors.
- **NULL** — the first order has no order date, so `NULL` is inserted directly, unquoted.
- **Date format** — the sheet shows `28/05/2020` (DD/MM/YYYY), but standard SQL date
  literals use `YYYY-MM-DD`, so it becomes `'2020-05-28'`. In MySQL you can keep the
  original format with `STR_TO_DATE('28/05/2020', '%d/%m/%Y')`.
- **Phone numbers** — `Customer_Tel` is quoted, which is the usual practice (leading
  zeros are preserved). If the DDL defined it as a numeric type, drop the quotes:
  `71321000`.
- **Consistency check** — `Total_amount = 9198` matches 2 × 4599 (ASUS Notebook).
