# InsightAI – SQL Queries

## 01 - Create Products Table

```sql
CREATE TABLE public.products (
    product_id INTEGER PRIMARY KEY,
    product_name TEXT,
    category TEXT,
    price NUMERIC
);
```

## 02 - Create Orders Table

```sql
CREATE TABLE public.orders (
    order_id TEXT PRIMARY KEY,
    customer_id TEXT,
    order_date DATE,
    status TEXT
);
```

## 03 - Create Order Items Table

```sql
CREATE TABLE public.order_items (
    order_item_id INTEGER PRIMARY KEY,
    order_id TEXT,
    product_id INTEGER,
    quantity INTEGER,
    discount NUMERIC
);
```

## 04 - Create Customers Table

```sql
CREATE TABLE public.customers (
    customer_id TEXT PRIMARY KEY,
    customer_name TEXT,
    city TEXT,
    sate TEXT,
    signup_date DATE
);
```

## 05 - Create Payments Table

```sql
CREATE TABLE public.payments (
    payment_id INTEGER PRIMARY KEY,
    order_id TEXT,
    payment_method TEXT,
    amount NUMERIC
);
```

## 06 - Insert Products Data

```sql
INSERT INTO public.products
(product_id, product_name, category, price)
VALUES
(1, 'Wireless Mouse', 'Electronics', 799.00),
(2, 'Mechanical Keyboard', 'Electronics', 2499.00),
(3, 'USB-C Charger', 'Electronics', 1299.00),
(4, 'Laptop Backpack', 'Accessories', 1899.00),
(5, 'Smart Watch', 'Wearables', 3499.00),
(6, 'Bluetooth Speaker', 'Electronics', 2199.00),
(7, 'Running Shoes', 'Fashion', 2999.00),
(8, 'Cotton T-Shirt', 'Fashion', 899.00);
```

## 07 - Insert Orders Data

```sql
INSERT INTO public.orders
(order_id, customer_id, order_date, status)
VALUES
(1001, 1, '2025-06-10', 'Delivered'),
(1002, 2, '2025-06-11', 'Delivered'),
(1003, 3, '2025-06-12', 'Delivered'),
(1004, 4, '2025-06-13', 'Cancelled'),
(1005, 5, '2025-06-15', 'Delivered'),
(1006, 1, '2025-06-18', 'Delivered'),
(1007, 6, '2025-06-20', 'Shipped'),
(1008, 7, '2025-06-22', 'Delivered'),
(1009, 8, '2025-06-24', 'Processing'),
(1010, 9, '2025-06-25', 'Delivered'),
(1011, 10, '2025-06-27', 'Delivered'),
(1012, 2, '2025-06-28', 'Delivered'),
(1013, 3, '2025-07-02', 'Delivered'),
(1014, 5, '2025-07-05', 'Cancelled'),
(1015, 1, '2025-07-08', 'Delivered');
```

## 08 - Insert Order Items Data

```sql
INSERT INTO public.order_items
(order_item_id, order_id, product_id, quantity, discount)
VALUES
(1, 1001, 1, 2, 0.05),
(2, 1001, 4, 1, 0.10),
(3, 1002, 2, 1, 0.05),
(4, 1002, 3, 2, 0.00),
(5, 1003, 5, 1, 0.10),
(6, 1003, 6, 1, 0.05),
(7, 1004, 7, 1, 0.00),
(8, 1005, 9, 1, 0.08),
(9, 1005, 10, 2, 0.05),
(10, 1006, 3, 1, 0.00),
(11, 1006, 8, 3, 0.10),
(12, 1007, 1, 1, 0.05),
(13, 1007, 6, 2, 0.00),
(14, 1008, 7, 1, 0.15),
(15, 1008, 8, 2, 0.05),
(16, 1009, 4, 1, 0.00),
(17, 1010, 5, 2, 0.10),
(18, 1010, 3, 1, 0.05),
(19, 1011, 2, 1, 0.00),
(20, 1011, 10, 1, 0.05),
(21, 1012, 9, 1, 0.10),
(22, 1012, 1, 2, 0.00),
(23, 1013, 6, 1, 0.05),
(24, 1013, 8, 2, 0.10),
(25, 1014, 7, 1, 0.00),
(26, 1015, 2, 1, 0.05),
(27, 1015, 4, 1, 0.10);
```
