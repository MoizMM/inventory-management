# Inventory Management System

A full-stack inventory management application built with **Java 17**, **Spring Boot**, **Spring Data JPA / Hibernate**, **MySQL**, and an embedded **HTML/CSS/JS** web dashboard.

## Screenshots

<!-- Drag and drop your dashboard screenshots right here in GitHub -->

## Features
- **Dashboard Overview:** Live KPI cards and quick navigation across inventory modules.
- **Products Management:** Add, view, and delete products with SKU, barcode, cost/selling price, reorder level, and unit details.
- **Suppliers Management:** Manage supplier codes, contact details, ratings (1–5), and active status.
- **Warehouses Management:** Manage warehouse codes, addresses, cities, and active status.
- **Additional Backend Modules:** Entities and REST APIs for `Stock`, `Purchase`, `Sale`, and `Transfer`.

## Tech Stack
- **Backend:** Java 17, Spring Boot, Maven, Spring Data JPA / Hibernate
- **Database:** MySQL (`inventory_management`)
- **Frontend:** HTML, CSS, JavaScript (`InventoryManagement/src/main/resources/static/index.html`)

## Project Structure
```text
InventoryManagement/
├── pom.xml
└── src/main/
    ├── java/com/inventory/       # Entities, repositories, services, controllers
    └── resources/
        ├── application.properties
        └── static/
            └── index.html        # Web dashboard UI
