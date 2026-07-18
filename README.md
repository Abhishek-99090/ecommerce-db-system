# Design and Implementation of an E-Commerce Database System

##  Project Overview
This repository contains the database architecture, schema definitions, and analytical queries for a robust E-Commerce Database System. It is designed to establish an ACID-compliant infrastructure that structures transactional records, manages product inventory states, tracks customer registration profiles, and ensures overall operational consistency.

---

## 🛠️ Technology Stack
*   **Database Engine:** MySQL Server 8.0 (utilizing the ACID-compliant InnoDB storage engine for strict multi-row transaction support and crash recovery).
*   **Query Language:** Structured Query Language (SQL) adhering to ANSI/ISO standards.
*   **Operational Environment:** Command Line Interface (CLI) / Terminal Environment.

---

##  Database Schema Architecture

The core architecture consists of three highly decoupled tables linked via explicit relational constraints:
1.  **`costomers`**: Tracks user enrollment details.
2.  **`products`**: Maintains the primary product catalog, pricing matrices, and inventory balances.
3.  **`purchases`**: Logs individual order transactions, mapped back dynamically to products via a Foreign Key (`p_id`).

### Entity Relationship & Core Scripts
```sql
-- Initialize Database
CREATE DATABASE IF NOT EXISTS ECOMMERCE;
USE ECOMMERCE;

-- Create Customers Table
CREATE TABLE costomers (
    c_id INT PRIMARY KEY,
    c_name VARCHAR(50),
    PHONE_NUMBER VARCHAR(50),
    join_Date DATE
);

-- Create Products Table
CREATE TABLE products (
    p_id INT PRIMARY KEY,
    p_name VARCHAR(100) NOT NULL,
    price INT,
    stock INT
);

-- Create Purchases Table
CREATE TABLE purchases (
    pu_id INT PRIMARY KEY,
    p_id INT NOT NULL,
    value INT NOT NULL,
    pu_date DATE NOT NULL,
    FOREIGN KEY (p_id) REFERENCES products(p_id)
);

1. Customers Master Table Data
mysql> SELECT * FROM costomers;
+------+-----------------+--------------+------------+
| c_id | c_name          | PHONE_NUMBER | join_Date  |
+------+-----------------+--------------+------------+
|    1 | jonny bhaiya    | 9997778891   | 2024-08-18 |
|    2 | Shailesh lodha  | 9997778882   | 2024-08-18 |
|    3 | abhishek bhaiya | 999777451    | 2024-08-18 |
|    4 | pandey bhaiya   | 9997771891   | 2024-08-18 |
|    5 | valecha bhaiya  | 9997719891   | 2024-08-18 |
|    6 | kale bhaiya     | 9997771791   | 2024-08-18 |
+------+-----------------+--------------+------------+

2. Transaction Log Data
mysql> SELECT * FROM purchases;
+-------+------+--------+------------+
| pu_id | p_id | value  | pu_date    |
+-------+------+--------+------------+
|  1001 |  101 |  75000 | 2026-07-15 |
|  1002 |  103 |  70000 | 2026-07-16 |
|  1003 |  102 |  25000 | 2026-07-17 |
|  1004 |  105 |   4400 | 2026-07-18 |
|  1005 |  101 | 150000 | 2026-07-18 |
+-------+------+--------+------------+

3. Catalog & Inventory Data
mysql> SELECT * FROM products;
+------+---------------------+-------+-------+
| p_id | p_name              | price | stock |
+------+---------------------+-------+-------+
|  101 | Laptop              | 75000 |    15 |
|  102 | Smartphone          | 25000 |    30 |
|  103 | Wireless Headphones | 35000 |    50 |
|  104 | Smart Watch         |  5000 |    40 |
|  105 | Bluetooth Speaker   |  2200 |    25 |
+------+---------------------+-------+-------+


Advanced Analytics: Product Popularity Analysis
To trace exact purchasing patterns and determine order velocity across commercial interest lines, the following multi-table analytical aggregation was executed:

SELECT p.p_id, p.p_name, COUNT(pu.pu_id) AS total_orders
FROM purchases pu
JOIN products p ON pu.p_id = p.p_id
GROUP BY p.p_id, p.p_name
ORDER BY total_orders DESC;

+------+---------------------+--------------+
| p_id | p_name              | total_orders |
+------+---------------------+--------------+
|  101 | Laptop              |            2 |
|  102 | Smartphone          |            1 |
|  103 | Wireless Headphones |            1 |
|  105 | Bluetooth Speaker   |            1 |
+------+---------------------+--------------+

 Production Insights
Market Driver: The product Laptop (ID: 101) stands out as the primary volume driver with 2 unique completed transaction fulfillments.

Steady Demand: Smartphones, Wireless Headphones, and Bluetooth Speakers maintain linear, baseline trajectories at 1 order entry each.

Stagnant Item: The Smart Watch catalog index (ID: 104) registers zero order velocity during this sample period, highlighting a key target for promotional optimization or structural layout shifts.
