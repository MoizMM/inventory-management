# Inventory Management System

A full-stack **Inventory Management System** built with **Java**, **Spring Boot**, **Spring Data JPA (Hibernate)**, **MySQL**, and an embedded **HTML/CSS/JavaScript** web dashboard.

This application provides a RESTful backend API for managing products, suppliers, warehouses, and stock operations, paired with a clean web UI served directly from Spring Boot at `http://localhost:8080`.

---

## Screenshots

<!-- Replace these lines by dragging and dropping your screenshots directly into the GitHub editor -->

### Dashboard Overview
<img width="1919" height="621" alt="image" src="https://github.com/user-attachments/assets/f6ba91ea-fae3-4033-a4b8-39b46e4060c3" />


### Products / Suppliers / Warehouses
<img width="1919" height="664" alt="image" src="https://github.com/user-attachments/assets/4cdc63b7-7ec5-4a3b-9c61-8c00724f0d4e" />

<img width="1919" height="617" alt="image" src="https://github.com/user-attachments/assets/c9c00004-17ff-4cd5-a457-05fdadbd0e86" />



---

## Features

### Web Dashboard (Frontend)
- **Multi-Tab Navigation:** Switch easily between **Dashboard**, **Products**, **Suppliers**, **Warehouses**, and additional stock/order modules.
- **Create, View & Delete:** Add new records using clean modal forms, view entries in structured tables, and delete records with confirmation prompts.
- **Live Backend Integration:** Communicates directly with the Spring Boot REST APIs and persists all changes to MySQL.

### Backend Entities & Modules
- **Products** – Track product catalog items including SKU, barcode, pricing, reorder levels, and units.
- **Suppliers** – Manage supplier details including unique `code`, `name`, contact information (`contactPerson`, `email`, `phone`, `mobile`), address (`address`, `city`, `state`, `zipCode`, `country`), `taxId`, `paymentTerms`, `creditLimit`, `rating` (1–5), `notes`, and `isActive` status.
- **Warehouses** – Track warehouse locations including unique `code`, `name`, address (`address`, `city`, `state`, `zipCode`, `country`), contact details (`contactPerson`, `contactPhone`, `contactEmail`), `capacity`, and `isActive` status.
- **Additional Backend Modules** – `Stock`, `Purchase`, `Sale`, and `Transfer` modules are included in the backend project structure.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Maven |
| **ORM / Data Access** | Spring Data JPA, Hibernate |
| **Database** | MySQL (`inventory_management`) |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Hosting (Local)** | Embedded Tomcat via Spring Boot (`localhost:8080`) |

---

## Project Structure

```text
InventoryManagement/
├── pom.xml                                  # Maven dependencies and build configuration
└── src/
    └── main/
        ├── java/com/inventory/              # Spring Boot application, entities, repositories, services & controllers
        │   ├── supplier/Supplier.java
        │   └── warehouse/Warehouse.java
        └── resources/
            ├── application.properties       # MySQL database connection settings
            └── static/
                └── index.html               # Embedded web dashboard UI
