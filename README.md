# Inventory Management System

A full-stack **Inventory Management System** built with **Java**, **Spring Boot**, **Spring Data JPA (Hibernate)**, **MySQL**, and an embedded **HTML/CSS/JavaScript** web dashboard.

---

## 🎯 What Problem Does This Project Solve?

Small-to-medium businesses often struggle with disconnected spreadsheets or manual logs to track their stock, suppliers, and warehouse locations. This leads to duplicate records, missing contact details, stockouts, and slow updates.

This application centralizes inventory operations into a single database-backed system by providing:
- **Structured Data Storage:** Replaces scattered spreadsheets with a relational MySQL database and strict field validation (e.g., unique supplier and warehouse codes, required status flags).
- **Unified Web Dashboard:** Gives non-technical users a clean browser interface (`http://localhost:8080`) to view, add, and delete records without touching SQL or API tools like Postman.
- **Scalable Backend Architecture:** Uses a layered Spring Boot REST API so additional modules (stock levels, purchases, sales, and transfers) can connect to the same backend cleanly.


### Dashboard Overview
<img width="1919" height="621" alt="image" src="https://github.com/user-attachments/assets/f6ba91ea-fae3-4033-a4b8-39b46e4060c3" />


### Products / Suppliers / Warehouses
<img width="1919" height="664" alt="image" src="https://github.com/user-attachments/assets/4cdc63b7-7ec5-4a3b-9c61-8c00724f0d4e" />

<img width="1919" height="617" alt="image" src="https://github.com/user-attachments/assets/c9c00004-17ff-4cd5-a457-05fdadbd0e86" />



---

## ✨ Key Features

- **Multi-Tab Web Dashboard:** Navigate smoothly between **Dashboard**, **Products**, **Suppliers**, **Warehouses**, and stock/order modules.
- **CRUD Operations:** Create new entries through modal forms, browse structured tables, and delete records with confirmation prompts directly from the UI.
- **Supplier Management:** Track suppliers with unique `code`, `name`, contact details (`contactPerson`, `email`, `phone`, `mobile`), full address (`address`, `city`, `state`, `zipCode`, `country`), `taxId`, `paymentTerms`, `creditLimit`, `rating` (1–5), `notes`, and `isActive` status.
- **Warehouse Management:** Track warehouse locations with unique `code`, `name`, full address, contact info (`contactPerson`, `contactPhone`, `contactEmail`), storage `capacity`, and `isActive` status.
- **Product Management:** Manage product catalog entries with pricing, SKU/barcode, reorder levels, and active status.
- **Additional Backend Modules:** Core backend support for `Stock`, `Purchase`, `Sale`, and `Transfer` workflows.

---

## 🛠️ Tech Stack, Tools & Technologies

| Category | Technology / Tool | Role in This Project |
| :--- | :--- | :--- |
| **Language** | **Java** | Core backend programming language for business logic and data models. |
| **Backend Framework** | **Spring Boot** | Runs the REST APIs, handles dependency injection, and serves static frontend files via embedded Tomcat. |
| **ORM / Data Layer** | **Spring Data JPA / Hibernate** | Maps Java entity classes directly to MySQL tables and handles CRUD queries automatically. |
| **Database** | **MySQL** (`inventory_management`) | Relational database storing all inventory, supplier, and warehouse records persistently. |
| **Build & Dependencies** | **Apache Maven** (`pom.xml`) | Manages project dependencies, compilation, and running the app (`mvn spring-boot:run`). |
| **Frontend UI** | **HTML5, CSS3, Vanilla JavaScript** | Powers the embedded web dashboard served from `src/main/resources/static/index.html`. |
| **Version Control** | **Git & GitHub** | Tracks code changes and hosts the repository. |

---

## 🏗️ How It Works (Architecture)

1. **Frontend (`index.html`)** runs in the browser at `http://localhost:8080` and sends HTTP requests (`GET`, `POST`, `DELETE`) using JavaScript `fetch()`.
2. **Spring Boot Controllers** receive those requests and pass them to the service/repository layer.
3. **Spring Data JPA & Hibernate** translate Java entity objects (like `Supplier.java` and `Warehouse.java`) into SQL queries.
4. **MySQL Database** (`inventory_management`) stores and returns the persisted data as JSON back to the dashboard.

---

## 📂 Project Structure

```text
InventoryManagement/
├── pom.xml                                  # Maven build configuration & dependencies
└── src/
    └── main/
        ├── java/com/inventory/              # Java source code (entities, controllers, services, repositories)
        │   ├── supplier/Supplier.java
        │   └── warehouse/Warehouse.java
        └── resources/
            ├── application.properties       # MySQL database connection configuration
            └── static/
                └── index.html               # Embedded web dashboard UI


## 🚀 Getting Started (Run Locally)

### Prerequisites
- **Java JDK** (`java -version`)
- **Apache Maven** (`mvn -version`)
- **MySQL Server** (`mysql --version`)

### Steps
1. **Clone the repository**
   ```bash
   git clone [https://github.com/MoizMM/inventory-management.git](https://github.com/MoizMM/inventory-management.git)
   cd inventory-management/InventoryManagement
   ```

2. **Create the MySQL database**
   ```sql
   CREATE DATABASE inventory_management;
   ```

3. **Configure your MySQL credentials**
   Open `src/main/resources/application.properties` and update your database password:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/inventory_management
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```

4. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

5. **Open the web dashboard**
   Go to `http://localhost:8080` in your browser.

---

## 👤 Author

- **Muhammad Moiz Mirza** – [@MoizMM](https://github.com/MoizMM)



   
                
