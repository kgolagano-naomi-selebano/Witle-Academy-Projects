# WitleShop Online Retail System - Database Design

## Assignment Questions

### 1. Identify All Entities
Customer, DeliveryAddress, Category, Supplier, Product, Order, OrderDetail, Payment, Delivery

### 2. Identify Primary Keys
- Customer: CustomerID
- DeliveryAddress: AddressID
- Category: CategoryID
- Supplier: SupplierID
- Product: ProductID
- Order: OrderID
- OrderDetail: OrderID + ProductID (Composite PK)
- Payment: PaymentID
- Delivery: DeliveryID

### 3. Identify Foreign Keys
- DeliveryAddress: CustomerID → Customer
- Product: CategoryID → Category, SupplierID → Supplier
- Order: CustomerID → Customer, AddressID → DeliveryAddress
- OrderDetail: OrderID → Order, ProductID → Product
- Payment: OrderID → Order
- Delivery: OrderID → Order

### 4. Identify Relationships
- Customer — DeliveryAddress
- Customer — Order
- Category — Product
- Supplier — Product
- Order — Product (via OrderDetail)
- Order — Payment
- Order — Delivery
- DeliveryAddress — Order

### 5. Show Cardinality
- Customer (1) — (M) DeliveryAddress = 1:M
- Customer (1) — (M) Order = 1:M
- Category (1) — (M) Product = 1:M
- Supplier (1) — (M) Product = 1:M
- Order (M) — (N) Product = M:N
- Order (1) — (1) Payment = 1:1
- Order (1) — (1) Delivery = 1:1
- DeliveryAddress (1) — (M) Order = 1:M

### 6. Draw a Complete ERD
ERD includes all entities, attributes, primary keys, foreign keys, relationships and cardinality.
See `docs/ERD.png`
