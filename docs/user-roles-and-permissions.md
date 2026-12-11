# User Roles and Permissions

## 1. Overview

This document serves to display the permissions across the different user roles there are in the application.
The purpose of this permission system is to ensure that users can access information and features required for their responsabilities while preventing unauthorised operations. 

In the initial version there will be 4 user roles, which are:

| Role | Code | Main Responsability
|--|--|--|
| Administrator | A | Manage application configuration, users, permissions and company-wide settings. |
| Procurement Manager | P | Manage products, suppliers and purchasing operations. |
| Warehouse Manager | W | Supervise warehouse operations, inventory and stock-related approvals. |
| Warehouse Employee | E | Perform day-to-day warehouse operations and record inventory activities |

These roles represent the initial permission structure. Additional roles or more specific permissions may be introduced as the application evolves, such as Store Employees and Store Managers.

## 2. Role Responsabilities

### 2.1 Administrator (A)

**Main Responsability**: Manage the application and its company-wide configuration.

The Admin is responsible for:

- Creating, editing and deactivating user accounts;
- Assigning roles and managing user permissions;
- Registering and configuring company warehouses and stores;
- Accessing consolidated company information and reports;
- Overseeing company-wide configuration, such as minimum stock settings;
- Reviewing audit logs and application activity.

### 2.2 Procurement Manager (P)

**Main Responsability**: Manage suppliers, product purchasing and procurement activities.

The Procurement Manager is responsible for:

- Managing product information and the product catalogue;
- Managing supplier information and product-supplier associations;
- Creating and managing purchase orders;
- Defining the products and quantities to be purchased;
- Monitoring large purchase orders and incoming deliveries;
- Reviewing delivery discrepancies and communicating with suppliers;
- Reviewing major supplier shortfalls of 50% or more;
- Monitoring inventory availability across company locations.

### 2.3. Warehouse Manager (W)

**Main Responsability**: Supervise warehouse operations and ensure accurate inventory management.

The Warehouse Manager is responsible for:

- Creating, updating and archiving product categories;
- Supervising warehouse employees and operational activities;
- Monitoring inventory quantities within assigned locations;
- Registering initial stock quantities;
- Supervising and confirming incoming goods deliveries;
- Initialing and supervising internal stock transfers;
- Authorising external stock dispatches where required;
- Organising physical stocktaking sessions;
- Reviewing inventory discrepancies;
- Approving or rejecting stock adjustements;
- Reviewing transfer discrepancies;
- Monitoring warehouse stock movements and operational history.
- Configuring minimum stock thresholds for assigned locations (when authorised).

### 2.4. Warehouse Employee (E)

**Main Responsability**: Perform day-to-day warehouse activities and record physical inventory operations.

The Warehouse Employee is responsible for:

- Registering new products using existing product categories;
- Recording incoming supplier deliveries;
- Checking received products and quantities against purchase orders;
- Recording delivery discrepancies;
- Confirming normal deliveries and ordinary partial deliveries;
- Performing physical inventory counts;
- Recording stock transfer dispatches and receipts;
- Preparing and recording external stock dispatches;
- Providing explanations for inventory discrepancies;
- Updating operational records before they are submitted or confirmed.

## 3. Permission Matrix

### 3.1 Product and Supplier Management

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Register products and product information | A, P, W, E | E | A, P | - |
| Register product categories | A, P, W, E | A, P , W| A, P, W | - |
| Maintain product information and SKU codes | A, P, W, E | A, P | A, P | - |
| Register and maintain suppliers | A, P, W, E | A, P | A, P | - | 
| Associate suppliers with products | A, P, W, E | P | P | - |
| Change products lifecycle status | A, P, W | A, P | A, P | - |
| Review supplier purchasing history | A, P | System | - | - |

### 4.2. Warehouse and Store Management

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Register and maintain warehouses | A, P, W, E | A | A | - |
| Maintain warehouse information | A, P, W, E | A | A | - |
| Register and maintain company-owned stores | A, P, W, E | A | A | - |
| Maintain store information | A, P, W, E | A | A | - |
| Monitor inventory independently for each location | A, P, W, E | System | System | - |
| View consolidated inventory across locations | A, P, W, E (location-based access) | System | System | - |
| Configure minimum stock thresholds | A, W | A, W | A, W | - |

### 4.3. Purchase Orders and Goods Receiving

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Create and manage purchase orders | A, P, W, E | P | P | - |
| Associate purchase orders with suppliers | A, P, W, E | P | P | - |
| Register products and quantities in purchase orders | A, P, W, E | P | P | - |
| Issue purchase orders | A, P | - | P | - |
| Cancel outstanding purchase quantities with supplier agreement | A, P | - | P | - |
| Record incoming supplier deliveries | A, P, W, E | E | E (before confirmation) | - |
| Compare ordered and received quantities | A, P, W, E | System | System | - |
| Register partial deliveries | A, P, W, E | E | E (before confirmation) | - |
| Record delivery discrepancies | A, P, W, E | E | E (before submission) | - |
| Confirm received quantities and authorise stock posting | A, P, W, E | - | W, E (when order is fully delivered) | - |

### 4.4. Inventory Management
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Maintain stock balances for each product and location | A, P, W, E | System | System | - |
| Maintain available inventory quantities | A, P, W, E | System | System | - |
| Track inventory across warehouses and stores | A, P, W, E | System | System | - |
| Register initial stock quantities | A, W | W | W | - |

### 4.5. Stock Movements and Operations
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Record products entering company inventory | A, P, W, E | System | - | - |
| Associate incoming products with purchase orders and suppliers | A, P, W, E | E | E (before confirmation) | - |
| Update inventory at the receiving location | A, P, W, E | System | System | - |
| Initiate transfers between company locations | A, P, W, E | W | W | - |
| Identify source and destination locations | A, P, W, E | W | - | - |
| Record transfer dispatches and arrivals | A, W, E | E | E (before confirmation) | - |
| Update inventory at both locations | A, P, W, E | System | - | - |
| Maintain transfer history | A, P, W, E | System | - | - |
| Identify originating location and external destination | A, W, E | E | - | - |
| Authorise external dispatches | A, W, E | - | W | - |

### 4.6. Stock Adjustments
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Create physical stocktaking sessions | A, W, E | W | W (before submission) | W |
| Register physical inventory counts | A, W, E | E | E (before submission) | - |
| Compare counted quantities with recorded balances | A, W, E | System | System | - |
| Identify inventory discrepancies | A, W, E | System | System | - |
| Record reasons for stock discrepancies | A, W, E | E (before submission) | E | - |
| Submit proposed stock adjustments | A, W, E | E | E (before review) | - |
| Review and approve/reject stock adjustments | A, W, E | - | W | - | 
| Update inventory through adjustment movements | A, W, E | System | System | - |
| Maintain historical stocktaking and reconciliation records | A, W, E | System | - | - |

### 4.7. User Management and Permissions
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Register user accounts | A | A | A | - |
| Update user information | A | - | A | - |
| Activate and deactivate user accounts | A | - | A | - |
| Assign roles and permissions | A | - | A | - |
| Manage user-to-location assignments | A | - | A | - |

### 4.8. Reporting and Audit Logging
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Current inventory reports | A, P, W, E | System | - | - |
| Consolidated inventory reports | A, P  | System | - | - |
| Low-stock reports | A, P, W | System | - | - |
| Purchase and supplier reports | A, P | System | - | - |
| Stock movement reports | A, W, E | System | - | - |
| Stocktaking and discrepancy reports | A, W, E | System | - | - |
| Record relevant user activities | A | System | - | - |
| Record inventory and operational changes | A, W (assigned locations) | System | - | - |
| Review historical activity | A, W (assigned locations), P (purchasing activity) | - | - | - |

## 5. Location-Based Access
Access to inventory and operational records should depend on both the user's role and assigned locations.

| Role | Default access scope |
| -- | -- |
| Administrator | Company-wide administrative and reporting access. |
| Procurement Manager | Company-wide purchasing information and inventory visiblity required for procurement. |
| Warehouse Manager | Operational access to assigned warehouses and stores. |
| Warehouse Employee | Operational access to assigned warehouse or store locations. |