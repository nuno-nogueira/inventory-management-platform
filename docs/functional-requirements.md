# Functional Requirements

## Purpose
This document defines the functional requirements of the Inventory & Warehouse Management System.

It describes:
- The functionalities that the application must provide;
- The actor(s) who interact with each requirement;
- The implementation priority for each requirement;

## Document Organization
The requirements are organized into the following functional modules:

| Section | Module | Description |
| -- | -- | -- |
| 1 | User & Access Management | User accounts, authentication, role assignment and access permissions |
| 2 | Company & Location Management | Company configuration and management of warehouses and stores. | 
| 3 | Product & Category Management | Product registration, product information and category management. |
| 4 | Supplier Management | Supplier registration, information and product associations. |
| 5 | Purchase Order Management | Purchase order creation, issuing, monitoring and cancellation. |
| 6 | Goods Receiving | Recording supplier deliveries, partial receipts and receiving exceptions. |
| 7 | Inventory Management | Inventory balances, stock conditions, opening stock and stock movements. |
| 8 | Internal Transfers | Movement of products between company-owned locations. |
| 9 | External Dispatch | Preparation and authorization of products leaving company inventory. |
| 10 | Stocktaking & Adjustments | Physical counting, discrepancy identification, reconciliation and stock corrections. |
| 11 | Minimum Stock Management | Configuration and monitoring of minimum stock thresholds. |
| 12 | Reporting & Audit | Operational reports, inventory analysis and historical activity records. |
| 13 _(To be implemented in a later stage)_ | Notifications | concerning relevant inventory and operational events. |

## Requirement Structure
Each functional requirement is represented by a row in a table containing the following columns:

| Column | Description |
| -- | -- |
| ID | Unique identifier assigned to each requirement. |
| Requirement | Name and description of the functionality the system must provide. |
| Actor | User role or system responsible for the functionality. |
| Priority | Importance of the requirement in a scale between one and three. |
| References | Related business rules, workflows, lifecycles or permission definitions |

The priorities are defined in a numerical scale from 1 to 3:
| Priority | Meaning |
| -- | -- |
| 1 | Essential for the initial application release. |
| 2 | Important functionality planned for a subsequent development phase. |
| 3 | Optional enhancement for lower-priority future functionality. |

# 1. User & Access Management
This module manages user accounts, authentication, role assignment and access to company locations. It ensures that users can only access the information and features allowed by their responsibilities.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **1.1. Authentication & Account Access** | | | | |
| FR-UAM-01 | **Authenticate users.**. Require users to authenticate before accessing protected application functionality. | User/System | 1 | BR-USER-002 | 
| FR-UAM-02 | **Manage account access recovery.** Support administrator-managed recovery of user account access. | User/Administrator | 1 | `user-roles-and-permissions.md` - 4.7 |
| **1.2. User Account Administration** | | | | |
| FR-UAM-03 | **Register user accounts.** Allow Administrators to create user accounts. | Administrator | 1 | `user-roles-and-permissions.md` - 4.7 |
| FR-UAM-04 | **View user accounts.** Allow Administrators to view regarded user accounts. | Administrator | 1 | `user-roles-and-permissions.md` - 4.7 |
| FR-UAM-05 | **Update user information.** Allow Administrators to update existing user information. | Administrator | 1 | `user-roles-and-permissions.md` - 4.7; `business-rules.md` - BR-USER-013, BR-AUD-008 |
| FR-UAM-06 | **Activate and deactivate user accounts.** Allow Administrators to manage the activation status of user accounts. | Administrator | 1 | `user-roles-and-permissions.md` - 4.7; `business-rules.md` - BR-USER-013, BR-AUD-008 |
| **1.3. Role Assignment & Permissions** | | | | |
| FR-UAM-07 | **Assign user roles.** Allow Administrators to assign one role to each account from the four predefined roles: Administrator, Procurement Manager, Warehouse Manager and Warehouse Employee. | Administrator | 1 | `user-roles-and-permissions` - 2, 4.7; `business-rules.md` - BR-USER-001, BR-USER-003 |
| FR-UAM-08 | **Enforce role-based permissions.** Enforce the permissions associated with each user's assigned role. | System | 1 | `user-roles-and-permissions.md` - 3; `business-rules.md` - BR-USER-003 |
| **1.4. Location Assignment & Access** | | | | |
| FR-UAM-09 | **Manager user-to-location assignments.** Allow Administrators to manage the locations assigned to users. | Administrator | 1 | `user-roles-and-permissions.md` -4.7, 5 |
| FR-UAM-10 | **Enforce location-based access.** Restrict access to inventory and operational information according to each user's role and assigned locations. | System | 1 | `user-roles-and-permissions.md` - 5; `business-rules.md` - BR-USER-004, BR-USER-007, BR-INV-008 | 
| **1.5. Audit & Historical Accountability** | | | | |
| FR-UAM-11 | **Attribute operations to responsible users.** Associate relevant user activities and inventory operations with the responsible user or system operation. | System | 1 | `business-rules.md` - BR-USER-012, BR-AUD-001 to BR-AUD-003, BR-AUD-008 |
| FR-UAM-12 | **Preserve historically referenced user accounts.** Preserve user accounts associated with historical business records through deactivation rather than permanent deletion. | System/Administrator | 1 | `business-rules.md` - BR-USER-013, BR-AUD-007, BR-AUD-008 |

The initial application will follow these user access decisions:

- Each user can hold only one role at a time;
- The four predefined roles are Administrator, Procurement Manager, Warehouse Manager and Warehouse Employee;
- Administrators are responsible for assigning and changing user roles;
- Login credentials are provided when a user is onboarded into a role;
- Users must contact an Administrator to recover account access;
- Deactivated accounts cannot authenticate, but may be reactivated by an Administrator;
- Custom roles and permission definitions **are not included** in the initial scope.

More information on user roles and permissions is available in `user-roles-and-permissions.md`.

# 2. Company & Location Management
This module manages the company's registered warehouses and company-owned retail stores. Each location is managed as a separate entity within the company's inventory structure.

The initial application supports one company operating multiple inventory-holding locations. Managing multiple independent companies is outside the initial scope.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **2.1. Company Structure & Location Types** | | | | |
| FR-CLM-01 | **Support multiple company locations.** Support a company operating multiple warehouses and company-owned retail stores. | System | 1 | `business-rules.md` - BR-LOC-001, BR-LOC-002; |
| **2.2. Location Registration & Maintenance** | | | | |
| FR-CLM-02 | **Register warehouses.** Allow Administrators to register warehouses as inventory-holding locations. | Administrator | 1 | `user-roles-and-permissions.md` - 4.2; `business-rules.md` - BR-LOC-002, BR-LOC-004 |
| FR-CLM-03 | **Register company-owned stores.** Allow Administrators to register company-owned retail stores as inventory-holding locations. | Administrator | 1 | `user-roles-and-permissions.md` - 4.2; `business-rules.md` - BR-LOC-001, BR-LOC-002, BR-LOC-004 |
| FR-CLM-04 | **View registered locations.** Allow authorized users to view registered warehouses and company-owned stores. | All User Roles | 1 | `user-roles-and-permissions.md` - 4.2 |
| FR-CLM-05 | **Update location information.** Allow Administrators to modify existing warehouse and store records. | Administrator | 1 | `user-roles-and-permissions.md` - 4.2; `business-rules.md` - BR-LOC-003, BR-LOC-004 |
| **2.3. Location Lifecycle & Historical Preservation** | | | | | 
| FR-CLM-06 | **Deactivate locations.** Allow Administrators to deactivate locations that are no longer operational. | Administrator | 1 | `business-rules.md` - BR-LOC-005 |
| FR-CLM-07 | **Preserve historical location records.** Prevent the permanent deletion of locations associated with inventory or historical transactions. | System | 1 | `business-rules.md` - BR-LOC-005 |

# 3. Product & Category Management
This module manages the company's product catalogue and the category structure used to organize products. It covers product registration, information maintenance, category assignment and product lifecycle management.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **3.1. Product Registration & Identification** | | | | |
| FR-PCM-01 | **Register products.**. Allow Warehouse Employees to register new products in the product catalogue. | Warehouse Employee | 1 | `business-workflows.md` - 2.1; `business-rules.md`- BR-PROD-001 to BR-PROD-007 |
| FR-PCM-02 | **Validate product identification.** Validate product information before registering a new product. | System | 1 | `business-rules.md` - BR-PROD-001, BR-PROD-002, BR-PROD-006 |
| FR-PCM-03 | **View the product catalogue.** Allow authorized users to view registered products and their associated information. | All User Roles | 1 | `user-roles-and-permissions.md` - 3.1 |
| **3.2. Product Information Maintenance** | | | | |
| FR-PCM-04 | **Update product information.** Allow authorized users to modify existing product information. | Administrator/Procurement Manager | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-PROD-012 to BR-PROD-015 |
| FR-PCM-05 | **Maintain product base units of measurement.** Maintain a required base unit of measurement for each product registered. | Administrator/Procurement Manager/System | 1 |  `business-rules.md` - BR-UOM-001, BR-UOM-003, BR-UOM-005, BR-PROD-015 |
| FR-PCM-06 | **Preserve product history.** Preserve historical product information and transactions when product information is updated. | System | 1 | `business-rules.md` - BR-PROD-013, BR-PROD-014 |
| **3.3. Product Category Management** | | | | |
| FR-PCM-07 | **Create product categories.** Allow Warehouse Managers to create product categories. | Warehouse Manager | 1 | `business-workflows.md` - 2.2.; `business-rules.md` - BR-CAT-001 |
| FR-PCM-08 | **View product categories.** Allow authorized users to view existing product categories. | All User Roles | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-CAT-002 |
| FR-PCM-09 | **Update product categories.** Allow Warehouse Managers to modify existing product categories. | Warehouse Manager | 1 | `business-rules.md` - BR-CAT-001 |
| FR-PCM-10 | **Assign categories to products**. Allow authorized users to associate products with one or more existing categories. | Warehouse Employee | 1 | `business-rules.md` - BR-PROD-003, BR-PROD-007, BR-CAT-002, BR-CAT-003 |
| FR-PCM-11 | **Archive product categories.** Allow unused product categories to be archived. | Warehouse Manager | 1 | `business-workflows.md` - 2.2; `business-rules.md` - BR-CAT-004 |
| **3.4. Product Lifecycle Management** | | | | |
| FR-PCM-12 | **Manage product lifecycle statuses.** Support product statuses | Administrator/Procurement Manager/System | 1 | `operation-lifecycles.md` - 2.1; `business-rules.md` - BR-PROD-008 |
| FR-PCM-13 | **Manage product status transitions.** Allow authorized users to change product lifecycle statuses according to the defined lifecycle rules. | Administrator/Procurement Manager/System | 1 | `user-roles-and-permissions.md` - 3.1; `operation-lifecycles.md` - 2.2 | 
| FR-PCM-14 | **Enforce product status restrictions.** Restrict product availability in operational processes according to its lifecycle status. | System | 1 | `business-rules.md` - BR-PROD-008, BR-PROD-010, BR-PROD-011 |
| FR-PCM-15 | **Validate product archiving conditions.** Verify that a product meets the defined conditions before allowing it to be archived. | System/Administrator/Procurement Manager | 1 | `operation-lifecycles.md` - 2.3 |
| FR-PCM-16 | **Preserve discontinued and archived products.** Prevent permanent deletion of products associated with historical transactions or inventory movements. | System | 1 | `business-rules.md` - BR-PROD-009 |
| **3.5. Product Catalogue & Inventory Separation** | | | | |
| FR-PCM-17 | **Separate product registration from inventory registration.** Manage product information independently from physical stock quantities. | System/Warehouse Manager/Warehouse Employee | 1 | `business-workflows.md` - 2.1 and 5; `business-rules.md` - BR-PROD-016 |

The initial product catalogue must support the following information:

| Field | Requirement |
| -- | -- |
| Product Name | Required |
| SKU | Required and unique; immutable |
| Description | Optional |
| Categories | One or more |
| Base Unit of Measurement | Required |
| Associated Suppliers | Optional; maintained by Procurement Managers |
| Brand/Manufacturer | Optional |

# 4. Supplier Management
This module manages supplier records and their relationships with the company's products. It allows authorized users to maintain supplier information, associate suppliers with products and access relevant purchasing inventory.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **4.1. Supplier Registration & Identification** | | | | |
| FR-SUP-01 | **Register suppliers.** Allow authorized users to register external companies or entities from which the business purchases products. | Administrator/Procurement Manager | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-SUP-001, BR-SUP-002 |
| FR-SUP-02 | **View supplier records.** Allow authorized users view registered supplier information. | All User Roles | 1 | `user-roles-and-permissions.md` - 3.1 |
| **4.2. Supplier Information Maintenance** | | | | |
| FR-SUP-03 | **Update supplier information.** Allow authorized users to modify existing supplier information. | Administrator/Procurement Manager | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-SUP-005 |
| **4.3. Supplier & Product Associations** | | | | |
| FR-SUP-04 | **Associate suppliers with products.** Allow Procurement Managers to associate suppliers with relevant products. | Procurement Manager | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-SUP-003 |
| FR-SUP-05 | **View supplier-product associations.** Allow authorized users to view the products associated with a supplier. | All User Roles | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-SUP-002, BR-SUP-003 |
| **4.4. Supplier Lifecycle & Historical Preservation** | | | | |
| FR-SUP-06 | **Archive or deactivate suppliers.** Support archiving or deactivating suppliers that are no longer active. | Administrator/Procurement Manager | 1 | `business-rules.md` - BR-SUP-004 |
| FR-SUP-07 | **Preserve supplier transaction history.** Preserve historical purchase orders, good receipts and stock movements associated with suppliers when their information is updated or they become active. | System | 1 | `business-rules.md` - BR-SUP-004, BR-SUP-005 |
| **4.5. Supplier Purchasing History** | | | | |
| FR-SUP-08 | **View supplier purchasing history.** Allow authorized users to review the purchasing history associated with each supplier. | Administrator/Procurement Manager | 1 | `user-roles-and-permissions.md` - 3.1; `business-rules.md` - BR-SUP-002 |

# 5. Purchase Order Management
This module manages purchase orders from their creation and issuance to fulfilment or cancellation. It allows Procurement Managers to define purchasing requirements, associate suppliers and products, monitor deliveries and manage outstanding quantities.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **5.1. Purchase Order Creation & Composition** | | | | |
| FR-PO-01 | **Create purchase orders.** Allow Procurement Managers to create purchase orders for products the company intends to purchase. | Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.3; `business-rules.md` - BR-PO-001, BR-PO-008 |
| FR-PO-02 | **Associate purchase orders with suppliers.** Require every purchase order to be associated with a supplier. | Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.3; `business-rules.md` - BR-PO-003 |
| FR-PO-03 | **Specify the intended receiving location.** Require the intended company location for each purchase order | Procurement Manager | 1 | `business-rules.md` - BR-PO-006 |
| FR-PO-04 | **Add products to purchase orders.** Allow Procurement Manager to add multiple products to a purchase order, with each product represented by an individual purchase order line. | Procurement Manager | 1 | `business-rules.md` - BR-PO-004, BR-PO-005 |
| **5.2. Purchase Order Review & Issuing** | | | | |
| FR-PO-05 | **Update draft purchase orders.** Allow Procurement Managers to modify purchase orders while they remain in `Draft` status | Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.3; `business-rules.md` - BR-PO-030 |
| FR-PO-06 | **Delete draft purchase orders.** Allow Procurement Managers to delete purchase orders that remain in `Draft` status | Procurement Manager | 1 | `business-rules.md` - BR-PO-030, BR-PO-031 |
| FR-PO-07 | **Issue purchase orders.** Allow Procurement Managers to review and issue purchase orders to their associated suppliers. | Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.3; `business-rules.md` - BR-PO-001, BR-PO-002 |
| **5.3. Purchase Order & Line Status Tracking** | | | | |
| FR-PO-08 | **Manage purchase order statuses.** Maintain the overall lifecycle status of each purchase order. | System | 1 | `business-rules.md` - BR-PO-008, BR-PO-009; `operation-lifecycles.md` - 3.2 |
| FR-PO-09 | **Track individual purchase order line statuses.** Maintain the receiving status of each purchase order line independently from the overall purchase order status. | System | 1 | `business-rules.md` - BR-PO-005; `operation-lifecycles.md` - 3.3 |
| FR-PO-10 | **Track purchase order quantities.** Maintain the ordered, confirmed, received, outstanding and cancelled quantities of each purchase order line. | System | 1 | `business-rules.md` - BR-PO-005, BR-PO-015; `operation-lifecycles.md` - 3.3 |
| FR-PO-11 | **Calculate outstanding quantities.** Automatically calculate the outstanding quantity of each purchase order line. | System | 1 | `business-rules.md` - BR-PO-015; `operation-lifecycles.md` - 3.3 |
| **5.4. Partial Deliveries & Fulfilment Monitoring** | | | | |
| FR-PO-12 | **Monitor partial deliveries.** Maintain the fulfilment progress of purchase orders and their individual lines when fewer products than originally ordered have been received. | System | 1 | `business-rules.md` - BR-PO-010, BR-PO-013, BR-PO-016 |
| FR-PO-13 | **Validate received quantities against outstanding quantities.** Verify receiving quantities that exceed the remaining ordered quantities of a purchase order line. | System | 1 | `business-rules.md` - BR-PO-017 |
| **5.5. Under Receipt & Supplier Shortfall Evaluation** | | | | |
| FR-PO-14 | **Configure under-receipt tolerance.** Support a configurable under-receipt tolerance for evaluating outstanding quantities. | Administrator/System | 1 | `business-rules.md` - BR-PO-018; `operation-lifecycles.md` - 3.4 |
| FR-PO-15 | **Calculate under-receipt percentages.** Calculate the shortage percentage separately for each purchase order line. | System | 1 | `business-rules.md` - BR-PO-019; `operation-lifecycles.md` - 3.4 |
| FR-PO-16 | **Identify short-closure eligibility within the configured tolerance.** Identify purchase order lines whose outstanding quantities fall within the configured under-receipt tolerance. | System/Procurement Manager | 1 | `business-rules.md` - BR-PO-020 to BR-PO-022 |
| FR-PO-17 | **Review significant supplier shortfalls.** Identify purchase order lines with shortages exceeding the configured under-receipt tolerance but remaining below 50%. | Procurement Manager/System | 1 | `business-rules.md` - BR-PO-23, BR-PO-24; `operation-lifecycles.md` - 3.4 |
| FR-PO-18 | **Flag major supplier shortfalls.** Identify purchase order lines with shortages of 50% or more of their ordered quantities. | System | 1 | `business-rules.md` - BR-PO-025, BR-PO-026, BR-PO-028 |
| FR-PO-19 | **Record supplier shortfall decisions.** Preserve the decisions and supporting information associated with supplier shortfall reviews. | Procurement Manager/System | 1 | `business-rules.md` - BR-PO-027, BR-PO-024 |
| FR-PO-20 | **Maintain receipt processing during shortfall reviews.** Allow physically received and verified quantities to be recorded and confirmed independently of major supplier shortfall reviews.| System | 1 | `business-rules.md` - BR-PO-029 |
| **5.6. Purchase Order Cancellation & Historical Preservation** | | | | |
| FR-PO-21 | **Cancel issued purchase orders.** Allow Procurement Managers to cancel issued purchase orders when the supplier agrees to the cancellation. | Procurement Manager | 1 | `business-rules.md` - BR-PO-032, BR-PO-033, BR-PO-036 |
| FR-PO-22 | **Cancel outstanding quantities after partial delivery.** Allow Procurement Managers to cancel only the outstanding quantities of partially received purchase orders. | Procurement Manager | 1 | `business-rules.md` - BR-PO-034, BR-PO-035, BR-PO-032 |
| FR-PO-23 | **Preserve issued purchase orders and their history.** Preserve issued purchase orders and their associated receiving records and stock movements. | System | 1 | `business-rules.md` - BR-PO-007, BR-PO-031, BR-PO-037 |

# 6. Goods Receiving 
This module manages the process of receiving products from suppliers. It covers the registration of incoming deliveries, physical verification, discrepancy handling, receipt confirmation and the corresponding inventory updates. A purchase order may be fulfilled through multiple individual goods receipts.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **6.1. Goods Receipt Registration** | | | | |
| FR-GR-01 | **Register goods receipts.** Allow Warehouse Employees to register individual supplier deliveries. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-012; `operation-lifecycles.md` - 4 |
| FR-GR-02 | **Associate goods receipts with purchase orders.** Allow Warehouse Employees to identify the purchase order associated with an incoming delivery. | Warehouse Employee | 1 | `business-workflows.md` - 4.1. |
| FR-GR-03 | **Record received quantities.** Allow Warehouse Employees to record the actual quantities physically received for each product in a delivery. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-038, BR-PO-014 |
| **6.2. Delivery Verification & Quantity Comparison** | | | | |
| FR-GR-04 | **Compare received and ordered quantities.** Compare the recorded quantities against the corresponding purchase order quantities and outstanding balances. | System | 1 | `business-rules.md` - BR-PO-005, BR-PO-015; `business-workflows.md` - 4.1 |
| FR-GR-05 | **Record receiving conditions.** Allow Warehouse Employees to identify the condition of received products. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-042; `operation-lifecycles.md` - 4.3 |
| **6.3. Normal & Partial Goods Receiving** | | | | |
| FR-GR-06 | **Confirm normal deliveries.** Allow authorized Warehouse Employees to confirm normal deliveries matching the purchase order. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-039; `operation-workflows` - 4.1 |
| FR-GR-07 | **Confirm ordinary partial deliveries.** Allow authorized Warehouse Employees to confirm normal partial deliveries. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-040, BR-PO-041; `business-workflows.md` - 4.2 |
| FR-GR-08 | **Maintain outstanding quantities after partial deliveries.** Preserve the quantities that remain undelivered after a partial receipt. | System | 1 | `business-rules.md` - BR-PO-041, BR-PO-015 |
| **6.4. Receiving Exceptions & Managerial Review** | | | | |
| FR-GR-09 | **Record receiving discrepancies.** Allow Warehouse Employees to record exceptional conditions identified during physical receiving. | Warehouse Employee | 1 | `business-rules.md` - BR-PO-042; `user-roles-and-permissions.md` - 4.3 |
| FR-GR-10 | **Submit exceptional quantities for review.** Submit affected receiving quantities for Warehouse Manager review before final confirmation. | System/Warehouse Employee | 1 | `business-rules.md` - BR-PO-042; `business-workflows.md` - 4.3 |
| FR-GR-11 | **Review receiving exceptions.** Allow Warehouse Managers to review exceptional receiving quantities and their supporting information. | Warehouse Manager | 1 | `business-rules.md` - BR-PO-042; `business-workflows.md` - 4.3 |
| FR-GR-12 | **Process unaffected quantities independently.** Allow verified receiving quantities to be confirmed independently from quantities awaiting exceptional review. | Warehouse Employee/System | 1 | `business-rules.md` - BR-PO-043; `business-workflows.md` - 4.3 |
| FR-GR-13 | **Record major supplier shortfalls for procurement review.** Identify major supplier shortfalls requiring additional Procurement Manager review. | System/Procurement Manager | 1 | `business-rules.md` - BR-PO-044, BR-PO-025 to BR-PO-029 |
| **6.5. Goods Receipt Confirmation & Lifecycle** | | | | |
| FR-GR-14 | **Manage goods receipt statuses.** Maintain the lifecycle status of each goods receipt. | System | 1 | `operation-lifecycles.md` - 4.1 |
| FR-GR-15 | **Support partial receipt confirmation.** Allow individual verified receiving quantities to be confirmed while other quantities remain under review. | Warehouse Employee/System | 1 | `operation-lifecycles.md` - 4.2 |
| FR-GR-16 | **Cancel unconfirmed goods receipts.** Allow goods receipts to be cancelled before any quantities have been confirmed and posted to inventory. | Administrator/Procurement Manager | 1 | `operation-lifecycles.md` - 4.1 and 4.2 |
| **6.6. Inventory Updates & Purchase Order Integration** | | | | |
| FR-GR-17 | **Update inventory for confirmed receipts.** Update inventory balances at the intended receiving location using only confirmed received quantities. | System | 1 | `business-rules.md` - BR-PO-045; `operation-lifecycles.md` - 4.3 |
| FR-GR-18 | **Apply receiving conditions to inventory.** Update inventory according to the confirmed condition of each received product. | System | 1 | `operation-lifecycles.md` - 4.3 |
| FR-GR-19 | **Generate stock movements for confirmed receipts.** Create the corresponding stock movements once all goods receiving quantities are confirmed. | System | 1 | `user-roles-and-permissions.md` - 4.5; `business-rules.md` - BR-PO-046 |
| FR-GR-20 | **Update purchase order fulfilment information.** Update the associated purchase order and its individual lines following confirmed goods receipts. | System | 1 | `business-rules.md` - BR-PO-005, BR-PO-015, BR-PO-016; `operation-lifecycles.md` - 3 and 4 |

# 7. Inventory Management
This module manages inventory quantities across the company's warehouses and stores. It covers inventory balances, physical stock conditions, initial stock registration, authorized inventory updates, in-transit quantities and stock movement records.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **7.1. Inventory Tracking & Visibility** | | | | |
| FR-INV-01 | **Maintain inventory balances.** Maintain inventory balances independently for each product and company location. | System | 1 | `business-rules.md` - BR-INV-006, BR-LOC-006, BR-LOC-007 |
| FR-INV-02 | **View location-specific inventory.** Allow authorized users to views inventory quantities for individual warehouses and stores. | All User Roles | 1 | `user-roles-and-permissions.md` - 4.4; `business-rules.md` - BR-INV-008 |
| FR-INV-03 | **View consolidated inventory.** Provide an overview of inventory quantities across company locations for authorized users. | Administrator/Procurement Manager/System | 1 | `business-rules.md` - BR-INV-009, BR-LOC-008 |
| FR-INV-04 | **Maintain inventory using base units.** Maintain inventory balances consistently using each product's defined base of unit of measurement. | System | 1 | `business-rules.md` - BR-UOM-001 to BR-UOM-004 |
| **7.2. Inventory Conditions & Availability** | | | | |
| FR-INV-05 | **Distinguish physical inventory conditions.** Distinguish between available and damaged/unavailable inventory. | System | 1 | `business-rules.md` - BR-INV-010, BR-INV-011 |
| FR-INV-06 | **Calculate available inventory.** Maintain available quantities separately from other physical inventory quantities. | System | 1 | `business-rules.md` - BR-INV-007, BR-INV-011 |
| FR-INV-07 | **Record missing-stock discrepancies.** Ensure that quantities expected in inventory records but not physically located are treated as inventory discrepancies. | System | 1 | `business-rules.md` - BR-INV-012 to BR-INV-014 |
| **7.3. Initial Stock Registration** | | | | |
| FR-INV-08 | **Register initial stock.** Allow Warehouse Managers to register initial stock quantities for individual products and locations. | Warehouse Manager | 1 | `user-roles-and-permissions.md` - 4.4; `business-rules.md` - BR-INV-001, BR-INV-002 |
| FR-INV-09 | **Validate initial stock information.** Validate initial stock information before adding the quantities to inventory. | System | 1 | `business-rules.md` - BR-INV-005, BR-INV-022 |
| FR-INV-10 | **Record initial stock responsability**. Identify the user responsible for the initial stock registration and its registration date. | System | 1 | `business-rules.md` - BR-INV-003, BR-AUD-001 to BR-AUD-003 |
| FR-INV-11 | **Generate opening stock movements.** Generate a corresponding opening stock movement when initial stock registration is confirmed. | System | 1 | `business-rules.md` - BR-INV-004, BR-MOV-001 to BR-MOV-003 |
| **7.4. Inventory Updates & Validation** | | | | |
| FR-INV-12 | **Update inventory through authorized operations.** Update inventory quantities only through authorized and confirmed business operations. | System | 1 | `business-rules.md` - BR-INV-015, BR-INV-016 |
| FR-INV-13 | **Prevent direct inventory modifications.** Prevent users from directly overwriting confirmed inventory balances. | System | 1 | `business-rules.md` - BR-INV-017, BR-PROD-016 |
| FR-INV-14 | **Validate available stock reductions.** Prevent inventory operations from reducing available stock below zero. | System | 1 | `business-rules.md` - BR-INV-020 |
| FR-INV-15 | **Prevent normal operations using unavailable stock.** Prevent damaged or unavailable products from being dispatched or transferred as normal available stock. | System | 1 | `business-rules.md` - BR-INV-021 |
| FR-INV-16 | **Validate inventory operations.** Validate products, locations and units of measurement involved in inventory operations before confirmation. | System | 1 | `business-rules.md` - BR-INV-022, BR-UOM-001 to BR-UOM-005 |
| FR-INV-17 | **Maintain inventory consistency during operation failures.** Ensure that the inventory operations do not leave partially updated inventory balances when an operation fails. | System | 1 | `business-rules.md` - BR-INV-023 |
| **7.5. In-Transit Inventory** | | | | |
| FR-INV-18 | **Record in-transit inventory.** Maintain quantities officially dispatched through internal stock transfers as in-transit inventory until received at the destination or otherwise resolved. | System | 1 | `business-rules.md` - BR-INV-024, BR-MOV-011 |
| FR-INV-19 | **Exclude in-transit quantities from available inventory.** Prevent in-transit quantities from being included in available inventory at either the source or destination location. | System | 1 | `business-rules.md` - BR-INV-025 |
| FR-INV-20 | **Maintain accountability of in-transit quantities.** Include in-transit quantities in the company's accounted inventory. | System | 1 | `business-rules.md` - BR-INV-026 |
| FR-INV-21 | **Update inventory after transfer receipt.** Update in-transit and destination inventory quantities when transferred products are received. | System | 1 | `business-rules.md` - BR-INV-027, BR-MOV-012 |
| FR-INV-22 | **Preserve unresolved in-transit quantities.** Maintain accountability for unreceived transfer quantities while associated discrepancies are investigated. | System | 1 | `business-rules.md` - BR-INV-028 |
| **7.6. Stock Movements & Inventory History** | | | | |
| FR-INV-23 | **Generate stock movements for inventory changes.** Create a corresponding stock movement for every confirmed operation that changes inventory quantities. | System | 1 | `business-rules.md` - BR-MOV-001 |
| FR-INV-24 | **Record stock movement information.** Preserve the information associated with each stock movement. | System | 1 | `business-rules.md` - BR-MOV-002, BR-MOV-003; `operation-lifecycles.md` - 9 |
| 
| FR-INV-25 | **Identify stock movement origins.** Associate each stock movement with the business operation that generated it. | System | 1 | `business-rules.md` - BR-MOV-006; `operation-lifecycles.md` - 9 | 
| FR-INV-26 | **Preserve confirmed stock movements.** Prevent confirmed stock movement records from being permanently deleted or silently modified. Corrections must generate new corrective movements or adjustments while retaining the original records. | System | 1 | `business-rules.md` - BR-MOV-004, BR-MOV-005 |

# 8. Internal Transfers
This module manages the movement of products between company-owned warehouses and stores.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **8.1. Transfer Creation & Definition** | | | | |
| FR-TRF-01 | **Create internal transfers.** Allow Warehouse Managers to initiate transfers between company-owned locations. | Warehouse Manager | 1 | `business-workflows.md` - 7.1; `operation-lifecycles.md` - 5 |
| FR-TRF-02 | **Identify transfer locations.** Require the source and destination locations to be identified for each transfer. | Warehouse Manager | 1 | `business-rules.md` - BR-MOV-010; `business-workflows.md` - 7.1. |
| FR-TRF-03 | **Specify products and quantities.** Allow Warehouse Managers to define the products and requested quantities included in a transfer. | Warehouse Manager | 1 | `business-workflows.md` - 7.1. |
| FR-TRF-04 | **Validate source inventory availability.** Validate available inventory at the source location before allowing a transfer to proceed. | System | 1 | `business-rules.md` - BR-INV-020, BR-INV-021; `business-workflows.md` - 7.1. |
| **8.2. Transfer Status & Dispatch Preparation** | | | | |
| FR-TRF-05 | **Manage transfer statuses.** Maintain the lifecycle status of each internal transfer. | System | 1 | `operation-lifecycles.md` |
| FR-TRF-06 | **Prepare transfers for dispatch.** Allow Warehouse Employees to prepare the physical products for transfer dispatch. | Warehouse Employee | 1 | `business-workflows.md` - 7.2. |
| FR-TRF-07 | **Verify products and quantities before dispatch.** Allow Warehouse Employees to check the prepared products and quantities against the transfer record. | Warehouse Employee | 1 | `business-workflows.md` - 7.2. |
| **8.3. Transfer Dispatch & In-Transit Inventory** | | | | |
| FR-TRF-08 | **Record transfer dispatches.** Allow Warehouse Employees to officially confirm that products have left the source location. | Warehouse Employee | 1 | `business-workflows.md` - 7.2; `operation-lifecycles.md` - 5.1 |
| FR-TRF-09 | **Update source and in-transit inventory.** Decrease available inventory at the source location and register the dispatched quantities as in-transit inventory. | System | 1 | `business-rules.md` - BR-INV-024, BR-MOV-011; `operation-lifecycles.md` - 5.2 |
| FR-TRF-10 | **Generate transfer dispatch movements.** Generate an outgoing stock movement when a transfer is officially dispatched. | System | 1 | `business-rules.md` - BR-MOV-001 to BR-MOV-006, BR-MOV-010; `business-workflows.md` - 7.2 |
| FR-TRF-11 | **Maintain transfer history.** Preserve the historical information associated with each transfer dispatch. | System | 1 | `business-rules.md` - BR-MOV-004, BR-MOV-013; `user-roles-and-permissions.md` - 4.5. |
| **8.4. Transfer Receiving & Completion** | | | | |
| FR-TRF-12 | **Record transfer receipts.** Allow Warehouse Employees at the destination location to record the products and quantities physically received. | Warehouse Employee | 1 | `business-workflows.md` - 7.3 |
| FR-TRF-13 | **Compare received and dispatched quantities.** Compare the recorded receiving information against the quantities officially dispatched. | System | 1 | `business-workflows.md` - 7.3 & 7.4 |
| FR-TRF-14 | **Automatically complete matching transfers.** Automatically complete transfers when all dispatched quantities are accounted for and the receiving information matches. | System | 1 | `business-workflows.md` - 7.3; `operation-lifecycles.md` - 5.2 |
| FR-TRF-15 | **Support partial transfer receipts.** Support transfers in which products arrive through multiple receiving operations or only some dispatched quantities have been received. | Warehouse Employee/System | 1 | `operation-lifecycles.md` - 5.1 & 5.2 |
| FR-TRF-16 | **Update destination and in-transit inventory.** Decrease in-transit inventory and update destination inventory when transferred products are physically received and recorded. | System | 1 | `business-rules.md` - BR-INV-027, BR-MOV-012; `operation-lifecycles.md` - 5.2 |
| FR-TRF-17 | **Generate transfer receiving movements.** Generate corresponding stock movements when transferred products are received at the destination. | System | 1 | `business-rules.md` - BR-MOV-001 to BR-MOV-003, BR-MOV-013 |
| **8.5. Transfer Discrepancies & Resolution** | | | | |
| FR-TRF-18 | **Record transfer discrepancies.** Identify differences between dispatched and received quantities and allow Warehouse Employees to record the relevant information. | System/Warehouse Employee | 1 | `business-workflows.md` - 7.4 |
| FR-TRF-19 | **Submit transfer discrepancies for review.** Place unresolved transfer discrepancies under Warehouse Manager review. | System | 1 | `operation-lifecycles.md` - 5.1 - 5.2; `business-workflows.md` - 7.4 |
| FR-TRF-20 | **Review and investigate transfer discrepancies.** Allow Warehouse Managers to review transfer discrepancies and record the investigation outcome. | Warehouse Manager | 1 | `business-workflows.md` - 7.4 |
| FR-TRF-21 | **Record corrective transfer operations.** Support the appropriate stock adjustments or corrective movements required to resolve transfer discrepancies. | Warehouse Manager/System | 1 | `business-workflows.md` - 7.4; `business-rules.md` - BR-MOV-005 |
| FR-TRF-22 | **Maintain unresolved in-transit quantities.** Preserve accountability for quantities that remain unreceived or unresolved during transfer discrepancy investigations. | System | 1 | `business-rules.md` - BR-INV-028; `business-workflows.md` - 7.4 |
| FR-TRF-23 | **Complete resolved transfers.** Allow transfers to reach `Completed` status once all dispatched quantities have been received or otherwise accounted for. | System/Warehouse Manager | 1 | `business-workflows.md` - 7.4; `operation-lifecycles.md` - 5.1 |
| **8.6. Transfer Cancellation & Historical Preservation** | | | | |
| FR-TRF-24 | **Cancel transfers before dispatch.** Allow `Draft` and `Pending Dispatch` transfers to be cancelled before physical dispatch. | Warehouse Manager | 1 | `business-workflows.md` - 7.5; `operation-lifecycles.md` -5.1 & 5.2 |
| FR-TRF-25 | **Prevent normal cancellation after dispatch.** Prevent dispatched or partially received transfers from being cancelled through normal cancellation functionality. | System | 1 | `business-workflows.md` - 7.5 |
| FR-TRF-26 | **Preserve transfer history.** Preserve transfer records and associated stock movements, including cancelled transfers and discrepancy resolutions. | System | 1 | `business-rules.md` - BR-MOV-004, BR-MOV-005; `business-workflows.md` - 7.5 |

# 9. External Dispatch
This module manages the physical dispatch of products from company-owned warehouses and stores to customers or other external destinations.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **9.1. Dispatch Preparation & Registration** | | | | |
| FR-ED-01 | **Prepare external dispatches.** Allow Warehouse Employees to prepare external stock dispatch records. | Warehouse Employees | 1 | `business-workflows.md` - 7.6; `user-roles-and-permissions.md` - 4.5 |
| FR-ED-02 | **Identify the originating location and external destination.** Require the originating warehouse or store and the external destination to be identified for each dispatch. | Warehouse Employee | 1 | `business-rules.md` - BR-MOV-014; `business-workflows.md` - 7.6 |
| FR-ED-03 | **Specify products and quantities.** Allow Warehouse Employees to record the products and quantities to be dispatched. | Warehouse Employee | 1 | `business-rules.md` - BR-MOV-015; `business-workflows.md` - 7.6 |
| **9.2. Inventory Validation & Authorization** | | | | |
| FR-ED-04 | **Validate available inventory.** Verify available stock at the originating location before allowing a dispatch to proceed. | System | 1 | `business-rules.md` - BR-MOV-016, BR-INV-020, BR-INV-021 |
| FR-ED-05 | **Submit dispatches for authorization.** Allow Warehouse Employees to submit prepared dispatches for Warehouse Manager approval. | Warehouse Employee | 1 | `business-workflows.md` - 7.6; `operation-lifecycles.md` - 6.2 |
| FR-ED-06 | **Review and authorize external dispatches.** Allow Warehouse Managers to review and authorize external dispatch requests. | Warehouse Manager | 1 | `user-roles-and-permissions.md` - 4.5; `business-workflows.md` - 7.6; `operation-lifecycles.md` - 6.1 |
| FR-ED-07 | **Return dispatches for correction.** Allow Warehouse Managers to return dispatch requests requiring additional information or changes. | Warehouse Manager | 1 | `operation-lifecycles.md` - 6.1 & 6.2 |
| FR-ED-08 | **Update and resubmit returned dispatches.** Allow Warehouse Employees to update dispatch information returned for correction and submit it again for approval. | Warehouse Employee | 1 | `operation-lifecycles.md` - 6.2 |
| **9.3. Physical Dispatch & Inventory Updates** | | | | |
| FR-ED-09 | **Confirm physical dispatch.** Allow Warehouse Employees to officially record that an authorized dispatch has physically left the originating location. | Warehouse Employee | 1 | `business-workflows.md` - 7.6; `operation-lifecycles.md` - 6.1 & 6.2; `user-roles-and-permissions.md` - 4.5 |
| FR-ED-10 | **Update originating inventory.** Decrease available inventory at the originating location when an external dispatch is officially confirmed. | System | 1 | `business-rules.md` - BR-MOV-017; `business-workflows.md` - 7.6 |
| FR-ED-11 | **Generate outgoing stock movements.** Generate corresponding outgoing stock movements when external dispatches are confirmed. | System | 1 | `business-rules.md` - BR-MOV-015, BR-MOV-018, BR-MOV-001 to BR-MOV-003 |
| **9.4. Dispatch Lifecycle & Cancellation** | | | | |
| FR-ED-12 | **Manage external dispatch statuses.** Maintain the lifecycle status of each external dispatch. | System | 1 | `operation-lifecycles.md` - 6.1 & 6.2 |
| FR-ED-13 | **Cancel dispatches before physical dispatch.** Allow eligible external dispatches to be cancelled before products leave the originating location. | Warehouse Manager | 1 | `operation-lifecycles.md` - 6.1 & 6.2; `business-rules.md` - BR-AUD-006 |
| **9.5. Historical Records & Traceability** | | | | |
| FR-ED-14 | **Preserve external dispatch records.** Retain historical information associated with external dispatches. | System | 1 | `business-rules.md` - BR-MOV-004, BR-AUD-006, BR-AUD-007 |
| FR-ED-15 | **View external dispatch history.** Allow authorized users to review recorded external dispatches. | Administrator/Warehouse Manager/Warehouse Employee | 1 | `user-roles-and-permissions.md` - 4.5; `business-rules.md` - BR-MOV-014, BR-MOV-015 |

# 10. Stocktaking & Adjustments
This module manages physical stocktaking sessions, inventory discrepancy identification, stock adjustment evaluation and inventory reconciliation.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **10.1. Stocktaking Session Management** | | | | |
| FR-STK-01 | **Create stocktaking sessions.** Allow Warehouse Managers to create stocktaking sessions for individual warehouses or stores. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-001; `user-roles-and-permissions.md` - 4.6 |
| FR-STK-02 | **Define stocktaking session contents.** Allow Warehouse Managers to identify the products included in a stocktaking session. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-002; `operation-lifecycles.md` - 7 |
| FR-STK-03 | **Manage stocktaking session statuses.** Maintain the lifecycle status of each stocktaking session | System/Warehouse Manager | 1 | `operation-lifecycles.md` - 7.1 & 7.2 |
| **10.2. Physical Inventory Counting** | | | | |
| FR-STK-04 | **Record physical inventory counts.** Allow Warehouse Employees to register physical quantities counted for products included in a stocktaking session. | Warehouse Employee | 1 | `user-roles-and-permissions.md` - 4.6; `business-rules.md` - BR-ADJ-003 |
| FR-STK-05 | **Record inventory conditions during counting.** Allow Warehouse Employees to identify available and damaged/unavailable quantities separately during physical counting. | Warehouse Employee | 1 | `business-rules.md` - BR-INV-010 to BR-INV-014 |
| FR-STK-06 | **Record counting observations and discrepancy explanations.** Allow Warehouse Employees to provide reasons or observations associated with physical counts and identified discrepancies. | Warehouse Employee | 1 | `business-rules.md` - BR-ADJ-005, BR-ADJ-006 |
| FR-STK-07 | **Account for inventory movements during active stocktaking.** Account for legitimate inventory operations occurring while a stocktaking session is active. | System | 1 | `business-rules.md` - BR-ADJ-027 |
| **10.3. Inventory Reconciliation & Discrepancy Identification** | | | | |
| FR-STK-08 | **Capture expected inventory quantities.** Retain the expected recorded inventory quantities used for comparing physical stock counts. | System | 1 | `business-rules.md` - BR-ADJ-004, BR-ADJ-011 |
| FR-STK-09 | **Compare physical counts with recorded inventory.** Compare the physically counted quantities against the corresponding recorded inventory balances. | System | 1 | `business-rules.md` - BR-ADJ-004, BR-ADJ-005 |
| FR-STK-10 | **Submit stocktaking results for reconciliation.** Allow Warehouse Employees to submit completed physical counts for reconciliation. | Warehouse Employee | 1 | `business-rules.md` - BR-ADJ-006; `business-workflows.md` - 6.2 |
| **10.4. Stock Adjustment Evaluation & Automatic Confirmation** | | | | |
| FR-ADJ-01 | **Evaluate adjustment risk.** Evaluate proposed stock adjustments using the company's configured low-risk thresholds. | System | 1 | `business-rules.md` - BR-ADJ-007 to BR-ADJ-011 |
| FR-ADJ-02 | **Configure low-risk adjustment thresholds.** Support company-configurable thresholds for evaluating low-risk stock adjustments. | Administrator/System | 1 | `business-rules.md` BR-ADJ-008 to BR-ADJ-010 |
| FR-ADJ-03 | **Automatically confirm low-risk adjustments.** Automatically confirm stock adjustments that satisfy all low-risk conditions. | System | 1 | `business-rules.md` - BR-ADJ-007, BR-ADJ-010 to BR-ADJ-014; `operation-lifecycles.md` - 8.3 |
| FR-ADJ-04 | **Submit adjustments requiring review.** Submit stock adjustments for Warehouse Manager review when they do not satisfy the low-risk conditions. | System | 1 | `business-rules.md` - BR-ADJ-012, BR-ADJ-013; `operation-lifecycles.md` - 8.3 |
| **10.5. Managerial Review & Adjustment Approval** | | | | |
| FR-ADJ-05 | **Review proposed stock adjustments.** Allow Warehouse Managers to review stock adjustments that require managerial approval. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-015; `user-roles-and-permissions.md` - 4.6 |
| FR-ADJ-06 | **Approve or reject stock adjustments.** Allow Warehouse Managers to approve or reject proposed stock adjustments. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-015, BR-ADJ-016 |
| FR-ADJ-07 | **Request recounts or further investigation.** Allow Warehouse Managers to request another physical count or additional investigation before deciding on an adjustment. | Warehouse Manager | 1 | `business-workflows.md` - 6.3; `operation-lifecycles.md` - 7.3 |
| FR-ADJ-08 | **Apply approved stock adjustments.** Update inventory balances when a proposed adjustment is approved by a Warehouse Manager | System | 1 | `business-rules.md` - BR-ADJ-017, BR-INV-019, BR-MOV-001 |
| **10.6. Missing Inventory Investigation & Reconciliation** | | | | |
| FR-ADJ-09 | **Record missing-stock discrepancies.** Record quantities expected in inventory records but not physically located during stocktaking or other inventory operations. | System/Warehouse Employee | 1 | `business-rules.md` - BR-ADJ-005, BR-ADJ-024 |
| FR-ADJ-10 | **Record missing inventory investigations.** Allow Warehouse Managers to record descriptions and outcomes of investigations into missing inventory. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-021, BR-ADJ-022; `business-workflows.md` - 6.4 |
| FR-ADJ-11 | **Approve missing-stock adjustments.** Require Warehouse Manager review and approval before confirmed missing quantities are removed from recorded inventory through a stock adjustment. | Warehouse Manager | 1 | `business-rules.md` - BR-ADJ-012, BR-ADJ-023 |
| FR-ADJ-12 | **Preserve missing inventory investigation records.** Preserve the original discrepancy, investigation information and resulting adjustment. | System | 1 | `business-rules.md` - BR-ADJ-024|
| **10.7. Adjustment Lifecycle & Historical Preservation** | | | | |
| FR-ADJ-13 | **Manage stock adjustment statuses.** Maintain the lifecycle status of each stock adjustment. | System | 1 | `operation-lifecycles.md` - 8.1 & 8.2 |
| FR-ADJ-14 | **Maintain individual stocktaking item statuses.** Track the counting and reconciliation status of each product included in a stocktaking session. | System | 1 | `operation-lifecycles.md` - 7.3 |
| FR-ADJ-15 | **Determine stocktaking session completion.** Derive the overall session status from the states of its individual product counts and adjustments. | System | 1 | `operation-lifecycles.md` - 7.1 - 7.3 |
| FR-ADJ-16 | **Preserve stocktaking and reconciliation history.** Retain submitted stocktaking records and approved stock adjustments. | System | 1 | `business-rules.md` - BR-ADJ-018, BR-ADJ-024 to BR-ADJ-026 |
| FR-ADJ-17 | **Generate audit records for automatic adjustments.** Record automatically confirmed adjustments and their resulting inventory movements. | System | 1 | `business-rules.md` - BR-ADJ-014, BR-MOV-001 to BR-MOV-003 |
| FR-ADJ-18 | **Support adjustments from authorized inventory corrections.** Support stock adjustments originating from stocktaking, missing inventory investigations, damaged products and other authorized invetory corrections. | System | 1 | `operation-lifecycles.md` - 8 |

# 11. Minimum Stock Management
This module manages minimum stock thresholds for individual products and company locations. It allows authorized users to configure stock requirements and enables the system to identify the products whose available inventory falls below the applicable threshold.

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **11.1. Minimum Stock Threshold Configuration** | | | | |
| FR-MSM-01 | **Configure minimum stock thresholds.** Allow authorized users to define minimum stock thresholds for individual product and location combinations. | Administrator/Warehouse Manager | 1 | `business-rules.md` - BR-LOC-010, BR-LOC-011; `user-roles-and-permissions.md` - 4.2 |
| FR-MSM-02 | **View minimum stock thresholds.** Allow authorized users to view the configured minimum stock thresholds. | Administrator/Warehouse Manager | 1 | `business-rules.md` - BR-LOC-011; `user-roles-and-permissions.md` - 4.2 & 5 |
| FR-MSM-03 | **Update minimum stock thresholds.** Allow authorized users to modify existing minimum stock thresholds. | Administrator/Warehouse Manager | 1 | `business-rules.md` - BR-LOC-010, BR-LOC-011; `user-roles-and-permissions.md` - 4.2 |
| **11.2. Low-Stock Evaluation & Identification** | | | | |
| FR-MSM-04 | **Compare available inventory against minimum stock thresholds.** Compare available inventory quantities against the configured minimum stock threshold for each product and location combination. | System | 1 | `business-rules.md` - BR-LOC-011, BR-LOC-012 |
| FR-MSM-05 | **Exclude in-transit inventory from low-stock evaluation.** Exclude in-transit quantities when evaluating available inventory against minimum stock thresholds. | System | 1 | `business-rules.md` - BR-LOC-014, BR-INV-025 |
| FR-MSM-06 | **Identify low-stock products.** Identify products whose available inventory quantity falls below the applicable minimum stock threshold. | System | 1 | `business-rules.md` - BR-LOC-012, BR-LOC-013, BR-REP-005 |
| **11.3. Threshold Change Tracking** | | | | |
| FR-MSM-07 | **Record minimum stock threshold changes.** Maintain an audit record of changes made to minimum stock thresholds. | System | 1 | `business-rules.md` - BR-LOC-015, BR-AUD-001 to BR-AUD-004 |

# 12. Reporting & Audit
This module provides reports and historical records that support inventory monitoring, purchasing decisions and operational oversight. 

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **12.1. Report Access & Filtering** | | | | |
| FR-REP-01 | **Acess operational reports.** Allow authorized users to select and access reports relevant to their responsibilities. | All User Roles | 1 | `business-workflows.md` - 8; `user-roles-and-permissions.md` - 4.8 |
| FR-REP-02 | **Filter report information.** Allow users to apply relevant filters when retrieving operational reports. | All User Roles/System | 1 | `business-rules.md` - BR-REP-014, BR-REP-018; `business-workflows.md` - 8 |
| **12.2. Current Inventory Reports** | | | | |
| FR-REP-03 | **View current inventory reports.** Provide reports that show the current inventory quantities for each individual location and across the company (when authorized) | All User Roles | 1 | `business-rules.md` - BR-REP-001, BR-REP-004; `user-roles-and-permissions.md` - 4.8 |
| FR-REP-04 | **Distinguish product counts from stock quantities.** Distinguish the number of **distinct** products from the total physical quantity of inventory | System | 1 | `business-rules.md` - BR-REP-002 |
| FR-REP-05 | **Present inventory conditions and discrepancies.** Provide information available inventory, damaged/unavailable inventory and missing-stock discrepancies. | All User Roles | 1 | `business-rules.md` - BR-REP-003 |
| **12.3. Low-Stock Reports** | | | | |
| FR-REP-06 | **View low-stock reports.** Provide reports identifying products whose available inventory is below their configured minimum stock thresholds. | Administrator/Warehouse Manager/Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.8; `business-rules.md` - BR-REP-005, BR-LOC-012 to BR-LOC-014 |
| FR-REP-07 | **Display low-stock information.** Display the relevant product and inventory information for each identified low-stock item. | System | 1 | `business-rules.md` - BR-REP-007 |
| **12.4. Inventory Valuation** | | | | |
FR-REP-08 | **Estimate inventory value.** Support an estimated monetary valuation of inventory by product and location, with consolidated values available to authorized users. | Administrator/System | 2 | `business-rules.md` - BR-REP-008 to BR-REP-011 |
| **12.5. Stock Movement Analysis** | | | | |
| FR-REP-09 | **Identify products with the highest stock movement frequency.** Provide reports identifying products with the highest number of stock movements. | Administrator/Warehouse Manager/Warehouse Employee | 1 | `business-rules.md` - BR-REP-012; `user-roles-and-permissions.md` - 4.8 |
| FR-REP-10 | **Distinguish movement frequency from quantity moved.** Present stock movement frequency separately from the total quantity moved. | System | 1 | `business-rules.md` - BR-REP-013, BR-REP-014 |
| **12.6. Incoming & Outgoing Inventory Reports** | | | | |
| FR-REP-11 | **View incoming and outgoing inventory.** Provide reports showing the quantities entering and leaving individual warehouses and stores during a selected period. | Administrator/Warehouse Manager/Warehouse Employee | 1 | `business-rules.md` - BR-REP-015, BR-REP-018; `user-roles-and-permissions.md` - 4.8 |
| FR-REP-12 | **Classify incoming and outgoing movements.** Distinguish the different types of inventory movements included in incoming and outgoing reports. | System | 1 | `business-rules.md` - BR-REP-016, BR-REP-017 |
| FR-REP-13 | **Distinguish internal transfers from external purchasing and sales.** Represent internal transfers as outgoing movements at the source location and incoming movements at the destination location. | System | 1 | `business-rules.md` - BR-REP-019, BR-REP-020 |
| **12.7. Purchasing, Receiving & Stocktaking Reports** | | | | |
| FR-REP-14 | **View purchase and supplier reports.** Provide reports containing relevant purchase order, supplier and delivery information. | Administrator/Procurement Manager | 1 | `user-roles-and-permissions.md` - 4.8; `business-workflows.md` - 8 |
| FR-REP-15 | **View stocktaking and discrepancy reports.** Provide reports containing stocktaking results and inventory discrepancy information. | Administrator/Warehouse Manager/Warehouse Employee | 1 | `user-roles-and-permissions.md` - 4.8; `business-rules.md` - BR-ADJ-025; `business-workflows.md` - 8 |
| **12.8. Audit Logging & Historical Accountability** | | | | |
| FR-AUD-01 | **Record important user activities and inventory operations.** Automatically record relevant user activities and inventory-related operations. | System | 1 | `business-rules.md` - BR-AUD-001 |
| FR-AUD-02 | **Identify the responsible user or system operation.** Associate each relevant audit record with the user or system operation responsible for the activity. | System | 1 | `business-rules.md` - BR-AUD-002 |
| FR-AUD-03 | **Record operation timestamp.** Record the date and time associated with each audited operation. | System | 1 | `business-rules.md` - BR-AUD-003 |
| FR-AUD-04 | **Track important business information changes.** Preserve audit information for important changes to products, suppliers, purchase orders and company locations. | System | 1 | `business-rules.md` - BR-AUD-004 |
| FR-AUD-05 | **Record inventory quantity changes.** Preserve the previous and resulting invenetory quantities whenever inventory is changed. | System | 1 |`business-rules.md` - BR-AUD-005 |
| FR-AUD-06 | **Record approvals, rejections and cancellations.** Record approval, rejection and cancellation events associated with business operations. | System | 1 | `business-rules.md` - BR-AUD-006 |
| FR-AUD-07 | **Preserve audit records.** Prevent audit records from being permanently deleted or silently modified through normal application usage. | System | 1 | `business-rules.md` - BR-AUD-007, BR-MOV-004, BR-MOV-005 |
| FR-AUD-08 | **Preserve historical records associated with deactivated entities.** Maintain historical business records when associated users, products or suppliers are deactivated or archived. | System | 1 | `business-rules.md` - BR-AUD-008 |
| FR-AUD-09 | **Provide authorized access to historical activity.** Allow authorized users to review historical activities according to their roles and location permissions. | Administrator/Procurement Manager/Warehouse Manager | 1 | `user-roles-and-permissions.md` - 4.8 and 5 |

## 12.9. Report Categories
The initial application must support the following report categories:

| Report Category | Main Information | Authorized Roles |
| -- | -- | -- |
| Current Inventory | Product quantities, inventory conditions and location-specific balances. | A, P, W, E | 
| Consolidated Inventory | Inventory information across company locations. | A, P |
| Low Stock | Products below their configured minimum stock thresholds. | A, P, W |
| Inventory Valuation | Estimated monetary inventory value. | *details to be defined* |
| Stock Movement Analysis | Movement frequency and total quantities moved. | A, W, E |
| Incoming & Outgoing Inventory | Quantities entering and leaving company locations. | A, W, E |
| Purchase & Supplier | Purchase orders, supplier and delivery information. | A, P |
| Stocktaking & Discrepancies | Physical counts, inventory differences and reconciliation information. | A, W, E |

---
Audit records must support the traceability of important business operations and inventory changes. The initial audit scope includes:

- Responsible user or system operation;
- Operation date and time;
- Important changes to products, suppliers, purchase orders and locations;
- Previous and resulting inventory quantities;
- Approval and rejection decisions;
- Cancellation events;
- Historical associations with deactivated or archived entities.

# 13. Notifications
This module provides notifications to inform users about relevant inventory and operational events.

*All features defined in this module are to be implemented in a later development phase and won't be included in the initial version.*

| ID | Requirement | Actor | Priority | References |
| -- | -- | -- | -- | -- |
| **13.1. Inventory Notifications** | | | | |
| FR-NOT-01 | **Notify users about low-stock conditions.** Generate notifications when available inventory quantities fall below their configured minimum stock thresholds. | System | 2 | `business-rules.md` - BR-NOT-001, BR-LOC-012 to BR-LOC-014 |
| **13.2. Purchasing & Goods Receiving Notifications** | | | | |
| FR-NOT-02 | **Notify users about purchase order and delivery status changes.** Support notifications relating to purchase order and goods receipt status updates. | System | 2 | `business-rules.md` - BR-NOT-002, BR-NOT-006 |
| FR-NOT-03 | **Notify users about delivery discrepancies and partial deliveries.** Support notifications when supplier deliveries are partially received or when receiving discrepancies are identified. | System | 2 | `business-rules.md` - BR-NOT-003, BR-NOT-006 |
| **13.3. Stock Adjustment Notifications** | | | | |
| FR-NOT-04 | **Notify users about pending stock adjustment reviews.** Support notifications when stock adjustments require Warehouse Manager review. | System | 2 | `business-rules.md` - BR-NOT-004, BR-ADJ-015 |
| **13.4. Internal Transfer Notifications** | | | | |
| FR-NOT-05 | **Notify users about internal transfer events.** Support notifications relating to transfer dispatches, arrivals and discrepancies. | System | 2 | `business-rules.md` - BR-NOT-005, BR-NOT-006 |
| **13.5. Notification Recipients** | | | | |
| FR-NOT-06 | **Direct notifications according to user responsibilities.** Direct notifications to users whose responsibilities are relevant to the event.| System | 2 | `business-rules.md` - BR-NOT-006, BR-USER-003 to BR-USER-007 |

# 13.6. Notification Categories
Notifications will have the following categories, once implemented:

| Category | Notification Event |
| -- | -- |
| Inventory | Available stock falls below a configured minimum threshold. |
| Purchasing | Purchase order status changes. |
| Goods Receiving | Delivery status changes, partial deliveries or receiving discrepancies. |
| Stock Adjustments | Stock adjustments are awaiting Warehouse Manager review. |
| Internal Transfers | Transfers are dispatched, received or associated with discrepancies. |