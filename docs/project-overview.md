# Inventory & Warehouse Management System

## 1. Project Overview
A centralised inventory management platform that is designed for small and medium-sized product-based businesses that manage inventory across multiple warehouses and retail locations.

The platform aims to improve inventory visibility, accuracy and traceability by providing an unified system for managing products, suppliers, stock levels and inventory operations.

## 2. Purpose
The purpose of the application is to provide small and medium-sized wholesale, distribution and retail businesses with a platform for managing inventory across multiple warehouses and stores.

Businesses can manage their product catalogues, categories, suppliers, stock levels and inventory operations, including receiving products from suppliers, transferring stock between locations, dispatching products to external destinations and performing inventory adjustements.

The application will allow employees, supervisors and managers to monitor stock levels and track inventory operations across all company locations.

*The initial version will focus on essential inventory management and basic warehouse operations rather than providing a complete Warehouse Management System (WMS).*

### Target Businesses
The application primarily targets:

- **Wholesale and Distribution Companies:** businesses that purchase products from suppliers, store them in warehouses and distribute them to their own stores or external customers;
- **Retail Businesses:** companies operating multiple retail stores and warehouses that need to manage inventory across different locations;
- **E-Commerce Businesses:** businesses that maintain their own warehouses and need centralised inventory tracking, provided they don't require a complete order fulfilment and shipping management system.

## 3. Problems the application aims to solve
The application aims to address common inventory management and organisational problems within businesses operating across multiple physical locations, such as:

- **Lack of Inventory Visibility:** difficulty monitoring stock quantities distributed across multiple warehouses and stores;
- **Innacurate or Outdated Stock Information:** discrepencies between recorded inventory quantities and actual physical stock;
- **Poor Inventory Traceability:** difficulty identifying where products came from, where they were transferred or dispatched;
- **Difficulties Managing Multiple Locations:** lack of centralised information about warehouse and store operations;
- **Poor Stock Monitoring:** difficulty identifying low-stock products, inventory discrepencies and stock distribution across locations.

## 4. Initial constraints and limitations
To maintain a manageable initial scope, the application will follow these contraints:

- the platform will initially support one company rather than multiple independent organisations;
- the company can operate multiple warehouses and stores;
- both warehouses and stores will be treated as inventory-holding locations;
- inventory will be tracked separately for each product and location;
- detailed storage locations such as aisles, shelves or bins won't be implemented initially;
- each product will have one predefined base unit of measurement;
- stock movements must be recorded whenever inventory quantities change;

## 5. Features outside the scope
The initial version will focus on inventory management and essential warehouse operations. More detailed features will be excluded to avoid introducing unnecessary complexity in the initial state of the application. The main features outside of the scope for the time being are:

- **Advanced Warehouse Management and Automation:** barcode and RFID hardware integration and automated warehouse systems and robotics; 
- **Advanced Inventory Management:** automatic inventory forecasting, complex inventory optimisation algorithms and product expiration date management;
- **Sales, Accounting and Financial Management:** complete sales order management including details such as invoicing, billing, payment processing and payroll management;
- **Advanced Logistics and Distribution:** transportation management and delivery route optimisation.

## 6. Initial features and priorities
The initial features are organised according to their implementation priority.

**Priority Levels**
- **1 - Core:** Essential features for the initial application.
- **2 - Secondary:** Valuable features to introduce after the core system is operational.
- **3 - Advanced:** Additional features for future releases.

| Module | Description | Priority |
|---|---|---|
| User Management & Access Permissions | User authentication, roles and permissions | 1 |
| Product Management | Product catalogue and categories | 1 |
| Supplier Management | Supplier information and management | 1 |
| Warehouse Management | Physical warehouse management | 1 |
| Stores Management | Company-owned stores | 1 |
| Inventory Management | Stock balances for each product and location | 1 |
| Purchase Order Management | Basic supplier orders and goods receiving | 1 |
| Stock Movements | Receiving, dispatches, transfers and adjustements | 1 |
| Reporting | Inventory and operational reports | 1 |
| Audit Logging | Traceability of important operations | 1 |
| Advanced Financial Reporting | Proiftability and financial analysis | 2 |
| Notifications | Low-stock and operational alerts | 2 |
| Advanced Storage Locations | Aisles, shelves and storage bins | 3 |
| Inventory Reservations | Allocating and stock for future operations | 3 |
| Inventory Forecasting | Demand prediction and replenishment suggestions | 3 |