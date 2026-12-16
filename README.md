# BuildMySetup – Smart Engineering, Robotics & Gaming Store

E-Commerce Order Processing System · Database Course Project

## 1. Team Members

| Name | Student ID | Responsibilities |
|---|---|---|
| Dina Ibrahim | 2304144 | Backend development, checkout transaction, database integration, triggers, and application integration. |
| Mohab Mohamed | 2304077 | Database design, ERD, normalization, constraints, and SQL scripts (DDL and DML). |
| Mariam Ayman | 2304068 | Frontend development, interface styling, validation, and smart tools pages. |
| Jana Deyaa | 2304069 | Admin pages, reports, testing, screenshots, and project documentation. |

---

## 2. Project Overview

BuildMySetup is a web-based online store developed using Python, Flask, MySQL, HTML, CSS, and JavaScript.

The store sells products in three main departments: **Robotics & Electronics**, **Gaming Technology**, and **Engineering Products**.

The project implements a complete e-commerce order processing system with two types of users:

- **Customers** can register, browse and search products, manage a shopping cart, apply promo codes, pay, and track their orders.
- **Admins** can manage products, monitor stock, handle supplier orders, manage promo codes, and view sales reports.

Beyond the basic requirements, the website adds four smart tools that help customers build robotics projects and complete setups that are compatible and fit their budget.

All business rules are enforced in **three layers**: the browser (frontend), the Flask server (backend), and the MySQL database (constraints and triggers).

---

## 3. Features

### Customer Features

- **C1 – Registration and Login:** Customers can sign up, log in, log out, and update their personal information.
- **C2 – Browse and Search:** Search products by name and filter by department, category, brand, price range, and availability.
- **C3 – Shopping Cart:** Add products to the cart, change quantities, and remove items. Quantities above the available stock are rejected.
- **C4 – Checkout and Payment:** Enter a shipping address, apply a promo code, and pay by card. The whole checkout runs in one transaction.
- **C5 – Order History:** View previous orders with their items, prices at purchase time, discounts, and totals.

### Admin Features

- **A1 – Product Management:** Add and edit products with their category, brand, supplier, price, and stock.
- **A2 – Stock Monitoring:** View products below their reorder threshold and reorder them. Selling the last units creates an **automatic supplier order** through a trigger.
- **A3 – Supplier Orders:** Mark a supplier order as arrived (**✔ Arrived**) or cancel it. When an order is confirmed as arrived, the stock increases automatically through a trigger.
- **A4 – Promo Codes:** Create, edit, enable, and disable promo codes. The discount of a code that has already been used cannot be changed.
- **A5 – Reports:** Previous month sales, sales of a selected day, top 5 customers, top 10 best-selling products, pending supplier orders, and promo code usage.

### Smart Tools (Extra Features)

- **Smart Robotics Project Builder:** Choose a project (for example, *Obstacle-Avoiding Robot*) to see every component, why it is needed, the total cost, and stock status, then add the whole kit to the cart in one transaction.
- **Custom Setup Builder:** Build a Gaming PC, Robotics Workbench, or Engineering Workshop slot by slot, save it, and buy it.
- **Compatibility Checker:** Checks CPU sockets, memory types, logic levels (3.3 V vs 5 V), connectors, and power budget, and suggests the missing part.
- **Budget Planner:** Enter a budget to get the best balanced, compatible, and in-stock build that fits, plus the robotics projects you can afford.

---

## 4. Technologies Used

- Python 3
- Flask
- MySQL 8 (InnoDB)
- PyMySQL
- HTML
- CSS
- JavaScript
- python-dotenv
- cryptography

---

## 5. Database Design

The project uses a MySQL database named `buildmysetup`.

### Entity Relationship Diagram

<img width="3556" height="2016" alt="00_erd" src="https://github.com/user-attachments/assets/ec85cef0-b24d-4bae-bbdb-1f06e110ebe6" />


### Tables

The database contains **20 tables**:

| Group | Tables |
|---|---|
| Users | `admins`, `customers` |
| Catalog | `categories`, `brands`, `suppliers`, `products`, `compat_tags`, `product_tags` |
| Robotics Projects | `projects`, `project_components` |
| Setup Builder | `setup_types`, `setup_slots`, `saved_setups`, `saved_setup_items` |
| Orders and Payments | `cart_items`, `orders`, `order_items`, `payments`, `promo_codes` |
| Suppliers | `supplier_orders` |

### Normalization (D1)

The database is normalized to **Third Normal Form (3NF)**. Calculated values such as subtotal, discount amount, and order total are **not stored**. They are calculated by views, so no data is repeated.

### Views

| View | Purpose |
|---|---|
| `v_order_totals` | Calculates subtotal, discount, and total for every order. |
| `v_product_catalog` | Combines product, category, department, brand, and supplier information. |
| `v_project_costs` | Calculates the total cost and stock status of each robotics project. |
| `v_saved_setup_totals` | Calculates the total price of each saved setup. |
| `v_promo_usage` | Shows how many times each promo code was used and the total discount given. |
| `v_pending_supplier_orders` | Lists supplier orders that have not arrived yet. |

### Constraints and Triggers (D2)

- **27 FOREIGN KEY** constraints keep relationships between tables valid.
- **19 UNIQUE** constraints prevent duplicates (for example, the same email twice, or the same promo code used twice by one customer).
- **41 CHECK** constraints validate data (for example, positive prices, valid phone numbers, and logical promo dates).
- **22 triggers** enforce business rules, such as:
  - Stock can never go below zero.
  - The cart quantity cannot exceed the available stock.
  - Expired or disabled promo codes are rejected.
  - Placed orders and their lines cannot be modified or deleted.
  - The payment amount must equal the order total.
  - Stock decreases automatically when an order is placed.
  - An automatic supplier order is created when stock falls below the reorder threshold.
  - Stock increases automatically when a supplier order is confirmed as arrived.

### Transactions (D3)

The following operations run inside a single transaction (`START TRANSACTION` → `COMMIT`, or `ROLLBACK` on any error):

- **Checkout:** create the order, add the order lines, update the stock, save the payment, and empty the cart. If the card is declined, everything is rolled back.
- Adding a whole robotics kit to the cart.
- Saving a custom setup.
- Saving a product.
- Updating a supplier order.

---

## 6. Project Structure

```text
BuildMySetup/
│
├── website/
│   ├── routes/
│   │   ├── auth.py          (sign up, log in, account)
│   │   ├── shop.py          (home, search, product details)
│   │   ├── cart.py          (cart, checkout, orders)
│   │   ├── tools.py         (project builder, setup builder, compatibility, budget)
│   │   └── admin.py         (products, stock, supplier orders, promo codes, reports)
│   │
│   ├── templates/
│   │   ├── auth/  shop/  cart/  tools/  admin/  errors/
│   │   └── base.html
│   │
│   ├── static/
│   │   ├── css/style.css
│   │   └── js/main.js
│   │
│   ├── app.py
│   ├── config.py
│   ├── db.py
│   ├── validators.py
│   ├── compat.py
│   ├── setup_database.py
│   ├── requirements.txt
│   └── .env.example
│
├── database_DDL.sql
├── database_DML.sql
├── report.pdf
├── run_windows.bat
├── run_mac_linux.sh
└── README.md
```

---

## 7. Requirements

Before running the project, install or prepare:

- Python 3.10 or newer (on Windows, tick **"Add python.exe to PATH"** during installation)
- MySQL Server 8.0
- Visual Studio Code (recommended) with the Python extension

---

## 8. Installation and Setup

### Quick Setup (Windows – Recommended)

1. Download or clone the project and open its folder in Visual Studio Code.
2. Open a terminal: **Terminal ▸ New Terminal**.
3. Run:

```bash
.\run_windows.bat
```

4. The first time, Notepad opens the `website\.env` file. Write your MySQL password after `DB_PASSWORD=`, save, and close Notepad.
5. When asked `Create / reset the database with sample data now? (y/N)`, type **`y`** and press Enter.
6. You should see:

```text
Database 'buildmysetup' is ready: 71 products, 23 orders, 8 customers.
```

7. The website opens automatically at `http://127.0.0.1:5000/`.

On macOS / Linux, run `bash run_mac_linux.sh` instead.

### Manual Setup

#### Step 1: Create a Virtual Environment

```bash
python -m venv .venv
```

#### Step 2: Activate the Virtual Environment

On Windows:

```bash
.venv\Scripts\activate
```

#### Step 3: Install Required Packages

```bash
pip install -r website/requirements.txt
```

#### Step 4: Configure Environment Variables

Copy `website/.env.example` to `website/.env` and update it with your MySQL connection settings:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=buildmysetup
SECRET_KEY=any-long-random-text
```

**Security Note:** Do not upload your real `.env` file or database password to a public GitHub repository.

#### Step 5: Set Up the Database

```bash
cd website
```

```bash
python setup_database.py
```

This runs `database_DDL.sql` (tables, constraints, views, triggers) and then `database_DML.sql` (sample data).

**Important:** Setting up the database deletes and re-creates `buildmysetup`. Run it only when creating or intentionally resetting the database.

#### Step 6: Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

---

## 9. How to Use the Website

### Demo Accounts

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `Admin@123` |
| Customer | `dina.ibrahim` | `Customer@123` |
| Customer | `laila.fathy` (has a cart ready) | `Customer@123` |

### Test Cards

| Card Number | Result |
|---|---|
| `4242 4242 4242 4242` | Payment approved |
| `4000 0000 0000 0002` | Payment declined → the whole checkout is rolled back |

Use any future expiry date and any 3-digit CVV.

### Promo Codes

| Code | Discount | Status |
|---|---|---|
| `WELCOME10` | 10% | Active until 31 Dec 2026 |
| `ROBOT15` | 15% | Active until 31 Mar 2027 |
| `GAMER20` | 20% | Active until 31 Dec 2026 (max 3 uses) |
| `SUMMER25` | 25% | Expired |
| `STAFF50` | 50% | Disabled |

### Steps

1. Log in as a customer using `dina.ibrahim`.
2. Open **Shop** and search for `arduino`, then filter by department, brand, or price.
3. Add products to the cart and change the quantities.
4. Open **Checkout**, apply `WELCOME10`, and pay with the declined card to see the rollback, then pay with the approved card.
5. Open **Orders** to view the order details.
6. Try the smart tools: **Project Builder**, **Setup Builder**, **Compatibility**, and **Budget Planner**.
7. Log out and log in as `admin`.
8. Manage products, stock, supplier orders, and promo codes, and open **Reports**.

---

## 10. Database Testing

Open MySQL in a new terminal:

```bash
mysql -u root -p buildmysetup
```

### D1 – Normalization

```sql
SELECT * FROM v_order_totals ORDER BY order_id DESC LIMIT 3;
```

Totals are calculated by the view and not stored in any table.

### D2 – Constraints and Triggers

Each of the following statements must be **rejected with an error**:

```sql
INSERT INTO products (sku, name, category_id, brand_id, supplier_id, price) VALUES ('RB-NEG-1', 'Bad price', 4, 1, 1, -5);
UPDATE products SET stock_qty = -1 WHERE product_id = 1;
INSERT INTO cart_items (customer_id, product_id, quantity) VALUES (2, 12, 50);
INSERT INTO orders (customer_id, shipping_address, promo_id) VALUES (2, '15 Tahrir Street, Cairo', 4);
UPDATE orders SET promo_id = 1 WHERE order_id = 1;
DELETE FROM categories WHERE category_id = 4;
```

| Statement | Expected Error |
|---|---|
| Negative price | `Check constraint 'chk_product_price' is violated.` |
| Negative stock | `Stock cannot go below zero.` |
| Cart above stock | `Not enough units in stock for that quantity.` |
| Expired promo code | `This promo code is expired or not valid yet.` |
| Edit a placed order | `Orders cannot be modified once placed.` |
| Delete a used category | `Cannot delete or update a parent row: a foreign key constraint fails` |

### D3 – Transactions

```sql
SELECT stock_qty FROM products WHERE product_id = 1;
START TRANSACTION;
INSERT INTO orders (customer_id, shipping_address) VALUES (2, '15 Tahrir Street, Cairo');
INSERT INTO order_items (order_id, product_id, quantity) VALUES (LAST_INSERT_ID(), 1, 2);
SELECT stock_qty FROM products WHERE product_id = 1;
ROLLBACK;
SELECT stock_qty FROM products WHERE product_id = 1;
```

Expected result: the stock goes from **36 → 34 → 36**. After `ROLLBACK`, everything returns to its original state.

---

## 11. Validation (Three Layers)

| Layer | Where | Example |
|---|---|---|
| Frontend | Browser (HTML5 + JavaScript) | Required fields, phone format, password strength, quantity limits. |
| Backend | Flask (`validators.py`) | Re-checks every input on the server, even if the browser checks are turned off. |
| Database | MySQL (constraints + triggers) | Rejects invalid data even when SQL is typed directly in MySQL. |

To see the backend layer working, click **"turn browser checks OFF"** at the bottom of any page and submit invalid data again.

---

## 12. Security Considerations

- Database credentials are stored in environment variables (`.env`) and are not uploaded to GitHub.
- Passwords are stored as secure hashes, never as plain text.
- All SQL queries are parameterized to prevent SQL injection.
- Every input is validated in the browser, on the server, and in the database.
- Only the last 4 digits of the card number are stored.
- Admin pages are protected and require an admin login.

---

## 13. Screenshots

### 13.1 Home Page

<img width="1600" height="1856" alt="01_home" src="https://github.com/user-attachments/assets/d60ce9b7-c4ed-4d7d-9458-bea68d6a5901" />


### 13.2 Search and Filter (C2)

<img width="1600" height="1000" alt="03_search_results" src="https://github.com/user-attachments/assets/c5724ccf-a9f0-4f1f-bea6-230b7db35808" />


### 13.3 Sign Up Validation (C1)

<img width="1600" height="1111" alt="05_signup_frontend_validation" src="https://github.com/user-attachments/assets/88c3d151-330f-4821-85a0-10902fdc55ce" />


### 13.4 Account (C1)

<img width="1600" height="1137" alt="08_account" src="https://github.com/user-attachments/assets/cc34e7de-095a-465a-8946-79a4f1c1ab0b" />


### 13.5 Shopping Cart (C3)

<img width="1600" height="1000" alt="10_cart" src="https://github.com/user-attachments/assets/499b80db-b589-4eb4-a569-dfc0d385f415" />



### 13.6 Cart Quantity Refused by Trigger (C3)

<img width="1600" height="1000" alt="09_cart_add_refused_by_trigger" src="https://github.com/user-attachments/assets/14fba9f5-bc15-4624-8f11-fc920019448e" />


### 13.7 Checkout with Promo Code (C4)

<img width="1600" height="1000" alt="11_checkout_promo" src="https://github.com/user-attachments/assets/e88158e1-51c4-4a2d-844b-878a1ecd6b13" />



### 13.8 Declined Payment and Rollback (C4 + D3)

<img width="1600" height="1000" alt="12_checkout_declined_rollback" src="https://github.com/user-attachments/assets/45aa07f9-1d04-4779-ad0d-4021ecedb5f1" />


### 13.9 Order Placed (C4)

<img width="1600" height="1000" alt="13_order_placed" src="https://github.com/user-attachments/assets/2b53058c-abc2-4dea-be07-f84999b8b1fb" />


### 13.10 Order History (C5)

<img width="1600" height="1000" alt="14_orders" src="https://github.com/user-attachments/assets/fd13161e-7307-4371-9ff9-2c1851c03970" />


### 13.11 Smart Robotics Project Builder

<img width="1600" height="1620" alt="16_project_detail" src="https://github.com/user-attachments/assets/e5f8db47-0712-4fea-9c91-c19a02236ebe" />


### 13.12 Custom Setup Builder

<img width="1600" height="1437" alt="19_builder_compatible" src="https://github.com/user-attachments/assets/40e5da18-a25f-4401-b2e9-66a35f4ee0dc" />


### 13.13 Compatibility Checker

<img width="1600" height="1131" alt="22_compatibility_checker" src="https://github.com/user-attachments/assets/1ae0d191-4136-4e7b-a02c-e1e7bae69dd5" />


### 13.14 Budget Planner

<img width="1600" height="2206" alt="24_budget_planner" src="https://github.com/user-attachments/assets/d3fff85d-a910-4a4b-a932-f690c3b4a9b5" />


### 13.15 Admin Dashboard

<img width="1600" height="1199" alt="26_admin_dashboard" src="https://github.com/user-attachments/assets/0c983e2e-3045-4ace-9821-a3ddbf564130" />


### 13.16 Product Management (A1)

<img width="1600" height="1000" alt="27_admin_products" src="https://github.com/user-attachments/assets/d45625f7-2a69-4160-8923-4c708b95c141" />


### 13.17 Stock Monitoring (A2)

<img width="1600" height="1319" alt="30_admin_stock" src="https://github.com/user-attachments/assets/4e4f0752-8f02-497c-b51f-3ca1beda5921" />


### 13.18 Supplier Orders (A3)

<img width="1600" height="1670" alt="31_admin_supplier_orders" src="https://github.com/user-attachments/assets/f95aa4d1-1c39-42cb-889a-794e0918d10d" />


### 13.19 Promo Codes (A4)

<img width="1600" height="1000" alt="33_admin_promos" src="https://github.com/user-attachments/assets/c20c2350-4504-42d3-b33c-c33541ee02fb" />


### 13.20 Reports (A5)

<img width="1600" height="2877" alt="36_admin_reports" src="https://github.com/user-attachments/assets/d7eec7ed-1c9d-47c2-8d61-cbb3398cfb06" />


---

## 14. Conclusion

BuildMySetup is a complete e-commerce order processing system built on a well-designed relational database.

The project demonstrates how normalization, constraints, triggers, views, and transactions can be used to keep data correct and consistent, even when an operation fails halfway, such as a declined payment.

Through the smart tools, the project also shows how a database can support practical features beyond basic shopping, such as checking compatibility between parts, building complete setups, and planning purchases within a budget.

The project provides practical experience in database design, SQL, MySQL integration, and full-stack web development using Flask.
