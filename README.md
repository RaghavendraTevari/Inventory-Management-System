# Inventory-Management-System
Create Database
```sql
CREATE DATABASE InventoryDB;
```
```sql
USE InventoryDB;
```
2. Suppliers Table
```sql
CREATE TABLE Suppliers (
    supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    supplier_name VARCHAR(100),
    contact_person VARCHAR(100),
    phone VARCHAR(15),
    email VARCHAR(100),
    address VARCHAR(200)
);
```
3. Products Table
```sql
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10,2),
    supplier_id INT,
    FOREIGN KEY (supplier_id) REFERENCES Suppliers(supplier_id)
);
```
4. Customers Table
```sql
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100),
    phone VARCHAR(15),
    email VARCHAR(100),
    address VARCHAR(200)
);
```
5. Inventory Table
```sql
CREATE TABLE Inventory (
    inventory_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT,
    quantity INT,
    last_updated DATE,
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```
6. Orders Table
```sql
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);
```
7. Order Details Table
```sql
CREATE TABLE Order_Details (
    order_detail_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```
8. Insert Sample Data
```sql
INSERT INTO Suppliers (supplier_name, contact_person, phone)
VALUES
('ABC Traders', 'Ramesh', '9876543210'),
('Global Supplies', 'Suresh', '9123456789');
INSERT INTO Products (product_name, category, price, supplier_id)
VALUES
('Laptop', 'Electronics', 50000, 1),
('Mouse', 'Electronics', 500, 2),
('Keyboard', 'Electronics', 1200, 2);
```
9. Check Inventory
```sql
SELECT 
p.product_name,
i.quantity
FROM Inventory i
JOIN Products p
ON p.product_id = i.product_id;
```
10. Low Stock Products
```sql
SELECT 
product_id,
quantity
FROM Inventory
WHERE quantity < 10;
```
11. Total Sales Report
```sql
SELECT 
p.product_name,
SUM(od.quantity) AS total_sold
FROM Order_Details od
JOIN Products p
ON od.product_id = p.product_id
GROUP BY p.product_name;
```
