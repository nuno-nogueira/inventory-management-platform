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
- Accessing consolidated company information and reports;
- Reviewing audit logs and application activity.

### 2.2 Procurement Manager (P)

**Main Responsability**: Manage suppliers, product purchasing and procurement activities.

The Procurement Manager is responsible for:

- Managing product information and the product catalogue;
- Managing supplier information and product-supplier associations;
- Creating and managing purchase orders;
- Associating purchase orders with suppliers;
- Defining the products and quantities to be purchased;
- Monitoring large purchase orders and incoming deliveries;
- Reviewing delivery discrepencies and communicating with suppliers;
- Monitoring inventory availability across company locations.

### 2.3. Warehouse Manager (M)

**Main Responsability**: Supervise warehouse operations and ensure accurate inventory management.

The Warehouse Manager is responsible for:

- Supervising warehouse employees and operational activities;
- Monitoring inventory quantities within assigned locations;
- Supervising and confirming incoming goods deliveries;
- Initialing and supervising internal stock transfers;
- Authorising external stock dispatches where required;
- Organising physical stocktaking sessions;
- Reviewing inventory discrepencies;
- Approving or rejecting stock adjustements;
- Monitoring warehouse stock movements and operational history.

### 2.4. Warehouse Employee (E)

**Main Responsability**: Perform day-to-day warehouse activities and record physical inventory operations.

The Warehouse Employee is responsible for:

- Recording incoming supplier deliveries;
- Checking received products and quantities against purchase orders;
- Recording delivery discrepencies;
- Performing physical inventory counts;
- Recording stock transfer dispatches and receipts;
- Preparing and recording external stock dispatches;
- Providing explanations for inventory discrepencies;
- Updating operational records before they are submitted or confirmed.

## 3. Permission Matrix

### 3.1 Product and Supplier Management

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Register products and categories | A, P, W, E | A, P | A, P | - |
| Maintain product information and SKU codes | A, P, W, E | A, P | A, P | - |
| Register and maintain suppliers | A, P, W, E | A, P | A, P | - | 
| Associate suppliers with products | A, P, W, E | A, P | A, P | - |
| Define available units of measurement | A, P, W, E | A | A | - |

### 4.2. Warehouse and Store Management

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Register and maintain warehouses | A, P, W, E | A | A | - |
| Maintain warehouse information | A, P, W, E | A | A | - |
| Register and maintain company-owned stores | A, P, W, E | A | A | - |
| Maintain store information | A, P, W, E | A | A | - |
| Monitor inventory independently for each location | A, P, W, E | System | System | - |
| View consolidated inventory across locations | A, P, W, E | System | System | - |

### 4.3. Purchase Orders and Goods Receiving

| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Create and manage purchase orders | A, P, W, E | P | P | P |
| Associate purchase orders with suppliers | A, P, W, E | P | P | - |
| Register products and quantities in purchase orders | A, P, W, E | P | P | P |
| Record incoming supplier deliveries | A, P, W, E | E | E (before confirmation) | - |
| Compare ordered and received quantities | A, P, W, E | System | System | - |
| Register partial deliveries | A, P, W, E | E | E (before confirmation) | - |
| Record delivery discrepencies | A, P, W, E | E | E (before submission) | - |
| Confirm received quantities and authorise stock posting | A, P, W, E | - | W | - |

### 4.4. Inventory Management
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Maintain stock balances for each product and location | A, P, W, E | System | System | - |
| Maintain available inventory quantities | A, P, W, E | System | System | - |
| Monitor available inventory quantities | A, P, W, E | System | System | - |
| Track inventory across warehouses and stores | A, P, W, E | System | System | - |
| Record initial stock quantities | A, W | A, W | - | - |

### 4.5. Stock Movements and Operations
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Record products entering company inventory | A, P, W, E | E | - | - |
| Associate incoming products with purchase orders and suppliers | A, P, W, E | E | E (before confirmation) | - |
| Update inventory at the receiving location | A, P, W, E | System | System | - |
| Initiate transfers between company locations | A, P, W, E | W | - | - |
| Identify source and destination locaions | A, P, W, E | W | - | - |
| Record transfer dispatches and arrivals | A, W, E | System | System | - |
| Update inventory at both locations | A, P, W, E | System | - | - |
| Maintain transfer history | A, P, W, E | System | - | - |
| Record products leaving inventory | A, W, E | E | - | - |
| Identify originating location and external destination | A, W, E | E | - | - |
| Record dispatched products, quantities and responsible employees | A, W, E | E | - | - |
| Authorise external dispatches | A, W, E | - | W | - |
| Update inventory at the originating location | A, W, E  | System | System | - |

### 4.6. Stock Adjustements
| Feature | View | Create | Update | Delete |
|--|--|--|--|--|
| Create physical stocktaking sessions | A, W, E | W | W (before submission) | - |
| Register physical inventory counts | A, W, E | E | E (before submission) | - |
| Compare counted quantities with recorded balances | A, W, E | System | System | - |
| Identify inventory discrepencies | A, W, E | System | System | - |
| Record reasons for stock discrepencies | A, W, E | E (before submission) | E | - |
| Review and approve or reject stock adjustments | A, W, E | - | W | - | 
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
| Consolidated inventory reports | A, P, W, E  | System | - | - |
| Purchase and supplier reports | A, P | System | - | - |
| Stock movement records | A, W, E | System | - | - |
| Stocktaking and discrepency reports | A, W, E | System | - | - |
| Record relevant user activities | A | System | - | - |
| Record inventory and operational changes | A, W (assigned locations) | System | - | - |
| Review historical activity | A, W (assigned locations) | - | - | - |