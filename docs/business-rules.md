# Business Rules

## 1. Overview
This document defines the business rules, constraints and validation requirements of the Inventory & Warehouse Management System.

Business rules establish what the application must enforce, what operations are permitted and how business data must be maintained.

The main areas covered are:

1. Product and Supplier Management
2. Warehouse and Store Management
3. Purchase Orders and Goods Receiving
4. Inventory Management
5. Stock Movements and Operations
6. Stock Adjustments and Inventory Reconciliation
7. User Management and Access Permissions
8. Reporting and Operational Monitoring
9. Audit Logging
10. Notifications

## 2. Product and Supplier Management

### 2.1. Product Identification and Registration
**BR-PROD-001:** Every product must have an unique SKU (Stock Keeping Unit).

**BR-PROD-002:** Two different products may share the same name. Product identification must rely on the unique SKU rather than the product name.

**BR-PROD-003:** A product may belong to multiple categories, and a category may contain multiple products.

**BR-PROD-004:** Warehouse Employees must be able to register products in the product catalogue.

**BR-PROD-005:** Product registration must include the following information:

| Field | Requirement |
| -- | -- |
| Product Name | Required |
| SKU | Required and unique |
| Description | Optional |
| Categories | One or more existing categories |
| Base unit of measurement | Required |
| Associated suppliers | Optional; can be maintained by Procurement Manager |
| Brand/Manufacturer | Optional |
| Additional information | Optional |

**BR-PROD-006:** The application must validate SKU uniqueness before registering a product.

**BR-PROD-007:** Warehouse Employees must select existing categories when registering products. They must not create or modify product categories through the product registration process.

## 2.2. Product Category Management
**BR-CAT-001:** Warehouse Managers are responsible for creating, updating and maintaing product categories.

**BR-CAT-002:** Warehouse Employees may select existing categories when registering or updating products, according to their permissions.

**BR-CAT-003:** Products may belong to multiple categories.

**BR-CAT-004:** Categories associated with existing products or historical records must not be permanently deleted. Unused categories should be archived rather than removed.

## 2.3. Product Lifecycle
**BR-PROD-008:** Products must support the following lifecycle statuses:

| Status | Description |
| -- | -- |
| Active | Product is available for normal purchasing and inventory operations. |
| Discontinued | Product is no longer normally purchased, but existing inventory and historical records remain accessible. |
| Archived | Product is inactive and excluded from normal operational selections. Historical information is retained. |

**BR-PROD-009:** Discontinued and archived products mustn't be permanently removed when associated with historical transactions or inventory movements.

**BR-PROD-010:** Discontinued products may still be transferred or dispatched when existing stock is available and the operation is authorised.

**BR-PROD-0011:** Archived products must not be available for normal purchasing or new inventory operations.

### 2.4. Product Information Updates
**BR-PROD-0012:** Product information may be updated after stock movements have been recorded.

**BR-PROD-0013:** Updating product information mustn't modify previously recorded stock movements or historical transactions.

**BR-PROD-0014:** Important product information changes must be traceable through audit logging.

**BR-PROD-0015:** Changes to sensitive information, including SKU and base units of measurement, must undergo appropriate validation to preserve historical and inventory consistency.

**BR-PROD-0016:** Inventory quantity corrections must be performed through stock adjustment operations rather than changes to product information.

### 2.5. Supplier Management
**BR-SUP-001:** Supplier records must identify external companies/entities from which the business purchases products.

**BR-SUP-002:** Supplier records must support relevant information, including supplier name, contact information, address, associated products and purchasing history.

**BR-SUP-003:** Suppliers may be associated with multiple products, and products may be associated with multiple suppliers.

**BR-SUP-004:** Suppliers associated with historical transactions must not be permanently removed. Inactive suppliers should be archived or deactivated.

**BR-SUP-005:** Supplier information updates must not change historical purchase orders, receipts or stock movements.

### 2.6. Units of Measurement
**BR-UOM-001:** Every product must have a defined base unit of measurement.

**BR-UOM-002:** The application must support compatible alternative units and conversion factors when receiving, transferring or dispatching products.

**BR-UOM-003:** Inventory balances must be maintained consistently using the product's base unit.

**BR-UOM-004:** Unit conversions must only be allowed between compatible measurement units or where a valid product-specific conversion factor exists.

**BR-UOM-005:** Changes to a product's base unit after inventory movements have been recorded must require additional validation to preserve quantity consistency.

## 3. Warehouse and Store Management

### 3.1. Location Management

**BR-LOC-001:** The company may operate multiple warehouses and company-owned retail stores.

**BR-LOC-002:** Each warehouse and store must be registered as a separate inventory-holding location.

**BR-LOC-003:** Each location must maintain its own information and operational records.

**BR-LOC-004:** Only authorised administrative users may register and modify company location records.

**BR-LOC-005:** Locations associated with inventory or historical transactions must not be permanently deleted. They should be deactivated when no longer operational.

### 3.2. Location Inventory
**BR-LOC-006:** Inventory must be maintained independently for each product and location combination.

**BR-LOC-007:** Inventory quantities mustn't be shared between locations unless a corresponding stock movement is recorded.

**BR-LOC-008:** The application must support location-specific inventory visibility and consolidated inventory information across company locations. (subject to user permissions)

**BR-LOC-009:** Internal stock transfers must correctly account for the source and destination locations.

### 3.3. Minimum Stock Thresholds
**BR-LOC-010:** The company must be able to define its own minimum stock thresholds.

**BR-LOC-011:** Minimum stock thresholds must be configurable for individual product and location combinations.

**BR-LOC-012:** The available inventory quantity must be compared against the configured minimum stock threshold.

**BR-LOC-013:** Products must be identified as low-stock when their available quantity falls below the applicable threshold.

**BR-LOC-014:** In-transit inventory must not be included in the available stock quantity when evaluating low-stock conditions.

**BR-LOC-015:** Changes to minimum stock thresholds must be traceable through audit logging.

## 4. Purchase Orders and Goods Receiving

### 4.1. Purchase Order Creation

**BR-PO-001:** Purchase orders must be created and managed by the Procurement Manager.

**BR-PO-002:** Purchase orders don't require additional managerial approval before being issued.

**BR-PO-003:** Every purchase order must be associated with a supplier.

**BR-PO-004:** A purchase order may contain multiple products, with each product represented by an individual purchase order line.

**BR-PO-005:** Each purchase order line must track its ordered quantity, received quantity and outstanding quantity.

**BR-PO-006:** The intended receiving location must be identified for each purchase order.

**BR-PO-007:** Issued purchased orders must remain available for tracking and historical reference.

### 4.2. Purchase Order Statuses

**BR-PO-008:** Purchase orders must support the following initial statuses:

| Status | Description |
| -- | -- |
| Draft | Purchase order is being prepared and can be modified. |
| Issued | Purchase order has been sent to the supplier. |
| Partially Received | Some products have arrived, but outstanding quantities remain |
| Fully Received | All ordered quantities have been received. |
| Closed | Purchasing and delivery acitvities have been completed or otherwise resolved. |
| Cancelled | The purchase order has been cancelled under the applicable conditions. |

**BR-PO-009:** The application must prevent invalid purchase order status transitions.

**BR-PO-010:** A partially received purchase order must retain its previously received quantities and outstanding quantities.

**BR-PO-011:** A purchase order may be closed when all ordered quantities have been received or remaining outstanding quantities have been formally resolved.

### 4.3. Partial Deliveries and Under-Receipt Tolerance
**BR-PO-012:** Purchase orders must support multiple supplier deliveries.

**BR-PO-013:** The application must allow suppliers to deliver fewer products than originally ordered.

**BR-PO-014:** Each delivery must record its actual received quantities.

**BR-PO-015:** The outstanding quantity of each purchase order line must be calculated from the ordered quantity and total confirmed received quantity, taking any formally cancelled quantities into account.

**BR-PO-016:** Purchase orders with outstanding quantities must remain partially received until those quantities are fulfilled or otherwise resolved.

**BR-PO-017:** Received quantities must not exceed remaining ordered quantities without an explicitly authorised exception and recorded discrepancy.

**BR-PO-018:**: The application must support a configurable under-receipt tolerance, initially set to 10%.

**BR-PO-019:** The under-receipt percentage must be calculated separately for each purchase order line, based on the difference between its ordered quantity and total confirmed received quantity.

**BR-PO-020:** A purchase order line with an under-receipt percentage within the configured tolerance may be considered a short-closure.

**BR-PO-021:** Short-closure within the tolerance requires confirmation from the supplier that the remaining quantity will not be delivered and a recorded decision by the Procurement Manager.

**BR-PO-022:** The under-receipt tolerance must not automatically remove outstanding quantities without the required supplier confirmation and procurement decision.

### 4.4. Supplier Shortfall Review

**BR-PO-023:** Outstanding quantities exceeding the under-receipt tolerance but remaining below 50% of the ordered quantity must be reviewed by the Procurement Manager.

**BR-PO-024:** The Procurement Manager must determine whether the outstanding quantity should remain open for subsequent delivery or be closed, subject to supplier agreement.

**BR-PO-025:** A shortage of 50% or more of an individual purchase order line's ordered quantity must be flagged as a major supplier shortfall.

**BR-PO-026:** Major supplier shortfalls require Procurement Manager review.

**BR-PO-027:** Major supplier shortfall reviews must record the decision, reason and relevant supplier communication or agreement.

**BR-PO-028:** The 50% major-shortfall threshold must be evaluated separately for each purchase order line.

**BR-PO-029:** The major-shortfall review requirement must not prevent the company from recording and confirming the products that were physically received and verified.

### 4.4. Purchase Order Cancellation

**BR-PO-030:** Draft purchase orders may be edited or deleted by authorised users.

**BR-PO-031:** Issued purchase orders mustn't be permanently deleted.

**BR-PO-032:** Cancellation of an issued purchased order or its outstanding quantities is only allowed when the supplier agrees to said cancellation.

**BR-PO-033:** Cancellation of outstanding quantities may only be considered when the remaining quantity cannot or will not be fulfilled.

**BR-PO-034:** Previously confirmed receiving quantities must remain recorded when a partially received purchase order is cancelled.

**BR-PO-035:** Only outstanding quantities may be cancelled after partial delivery.

**BR-PO-036:** Cancellation reasons and relevant supplier agreement details must be recorded.

**BR-PO-037:** Cancellation must not remove previously confirmed receiving records or their associated stock movements.

### 4.5. Goods Receiving Confirmation

**BR-PO-038:** Warehouse Employees are responsible for performing physicial goods receiving operations and recording actual received quantities.

**BR-PO-039:** Normal deliveries matching the purchase order may be confirmed by an authorised Warehouse Employee without additional Warehouse Manager approval.

**BR-PO-040** Normal partial delieries may be confirmed by an authorised Warehouse Employee without additional Warehouse Manager approval.

**BR-PO-041:** A normal partial delivery must update inventory for the confirmed received quantities while preserving the outstanding quantities in the purchase order.

**BR-PO-042:** Deliveries containing damaged products, incorrect products, unexplained quantity differences or other exceptional conditions require Warehouse Manager review for the affected quantities before final confirmation.

**BR-PO-043:** Unaffected and verified quantities may be processed independently when their receipt has been confirmed.

**BR-PO-044:** Major supplier shortfalls of 50% or more require Procurement Manager review in addition to the applicable warehouse receiving process.

**BR-PO-045:** Only confirmed received quantities must be reflected in the corresponding inventory balances.

**BR-PO-046:** Confirmed goods receiving operations must generate corresponding stock movements.

## 5. Inventory Management
### 5.1. Initial Stock Registration
**BR-INV-001:** Warehouse Managers must be able to register initial stock quantities for individual products and locations.

**BR-INV-002:** Initial stock registration must identify the product, location, quantity and unit of measurement.

**BR-INV-003:** The responsible user and registration date must be recorded.

**BR-INV-004:** Initial stock registration must generate an opening stock movement.

**BR-INV-005:** Initial stock quantities must be validated before being added to inventory.

### 5.2. Inventory Tracking
**BR-INV-006:** Inventory must be tracked independently for every product and location combination.

**BR-INV-007:** The application must distinguish physical inventory quantities from available inventory quantities.

**BR-INV-008:** Inventory information must be accessible according to the user's role and assigned location permissions.

**BR-INV-009:** The application must support consolidated inventory information across company locations and authorised users.

### 5.3. Inventory Conditions
**BR-INV-010:** Inventory must distinguish between the following conditions:

| Condition | Description | Available for normal operations? |
| -- | -- | -- |
| Available | Products physically present and suitable for normal operations. | Yes |
| Damaged/Unavailable | Product physically present but unsuitable for normal operations or awaiting inspection. | No |
| Missing | Products expected in inventory records but not physically located. This represents an unresolved discrepancy. | No |

**BR-INV-011:** Damaged or unavailable products must not be included in available inventory.

**BR-INV-012:** Missing quantities must be investigated and reconciled.

**BR-INV-013:** Confirmed missing quantities must be addressed through approved stock adjustments or other appropriate corrective movements.

**BR-INV-014:** Missing products must not be counted as physically available stock.

### 5.4. Inventory Updates and Validation

**BR-INV-015:** Inventory quantities must be updated through authorised operations, including initial stock registration, supplier receiving, transfers, external dispatches and stock adjustments.

**BR-INV-016:** Every confirmed inventory change must generate a corresponding stock movement.

**BR-INV-017:** Users must not directly overwrite confirmed inventory balances without a corresponding inventory operation.

**BR-INV-018:** Warehouse Employees must be able to record physical counts and initiate inventory corrections.

**BR-INV-019:** Stock adjustments must preserve the original recorded quantity and resulting quantity.

**BR-INV-020:** Available stock reductions must not exceed the available quantity.

**BR-INV-021:** Damaged or unavailable products must not be dispatched or transferred as normal available stock.

**BR-INV-022:** Products, locations and units of measurement must be validated before inventory operations are confirmed.

**BR-INV-023:** Inventory operations must not leave partially updated inventory balances when an operation fails.

### 5.5. In-Transit Inventory
**BR-INV-024:** Products officially dispatched through an internal stock transfer must be recorded as in-transit inventory until received at the destination or otherwise resolved.

**BR-INV-025:** In-transit inventory must be excluded from available inventory at both the source and destination locations.

**BR-INV-026:** In-transit quantities must remain part of the company's accounted inventory.

**BR-INV-027:** Received quantities must be transferred from in-transit inventory to the appropriate condition at the destination.

**BR-INV-028:** Unreceived quantities must remain accounted for while an associated transfer discrepancy is being investigated.

## 6. Stock Movements and Operations
### 6.1. General Stock Movement Rules
**BR-MOV-001:** Every confirmed operation that changes inventory quantities must generate a corresponding stock movement.

**BR-MOV-002:** Stock movements must identify the affected product, quantity, unit of measurement, movement type, date and relevant inventory location.

**BR-MOV-003:** Stock movements must be associated with the responsible user or system operation.

**BR-MOV-004:** Confirmed stock movements must not be permanently deleted or silently modified.

**BR-MOV-005:** Corrections to previously recorded operations must generate new corrective movements or adjustments.

**BR-MOV-006:** Stock movements must identify their origin, such as a purchase order, stock transfer, external dispatch or stock adjustment.

### 6.2. Supplier Receiving Movements

**BR-MOV-007:** Products entering company inventory from suppliers must be recorded through confirmed receiving operations.

**BR-MOV-008:** Incoming supplier movements must identify the associated purchase order, supplier and receiving location.

**BR-MOV-009:** Damaged or unavailable received products must be recorded separately from available products.

### 6.3. Internal Stock Transfer Movements

**BR-MOV-010:** Internal transfers must identify the source and destination company locations.

**BR-MOV-011:** Transfer dispatch must decrease available inventory at the source location and increase in-transit inventory by the corresponding quantity.

**BR-MOV-012:** Transfer receiving must decrease in-transit inventory and increase inventory at the destination according to the received quantities and conditions.

**BR-MOV-013:** Internal transfer movements must preserve the relationship between the outgoing source movement and incoming destination movement.

### 6.4. External Stock Dispatch Movements

**BR-MOV-014:** External dispatches must identify the originating company location and external destination.

**BR-MOV-015:** External dispatches must record the dispatched products, quantities and responsible employee.

**BR-MOV-016:** Available inventory must be validated before dispatch.

**BR-MOV-017:** Confirmed external dispatches must decrease inventory at the originating location.

**BR-MOV-018:** External dispatches must generate corresponding outgoing stock movements.

## 7. Stock Adjustments and Inventory Reconciliation
### 7.1. Physical Stocktaking

**BR-ADJ-001:** Warehouse Managers must be able to create stocktaking sessions for individual warehouses or stores.

**BR-ADJ-002:** Stocktaking sessions must identify the inventory location and products being counted.

**BR-ADJ-003:** Warehouse Employees must be able to record physical inventory counts.

**BR-ADJ-004:** The application must compare physically counted quantities against recorded inventory balances.

**BR-ADJ-005:** Inventory discrepancies must be identified and recorded.

**BR-ADJ-006:** Employees must be able to provide reasons or explanations for identified discrepancies.

### 7.2. Low-Risk Stock Adjustments
**BR-ADJ-007:** The application must support automatic confirmation of low-risk stock adjustments.

**BR-ADJ-008:** Low-risk adjustment thresholds must be configurable by the company.

**BR-ADJ-009:** Low-risk classification must consider both:

- The absolute quantity difference;
- The percentage difference relative to the expected recorded quantity.

**BR-ADJ-010:** An adjustment may be automatically confirmed only when both the absolute quantity difference and percentage difference are within their configured thresholds.

**BR-ADJ-011:** The percentage difference must be calculated using the expected recorded quantity captured for the stocktaking operation.

**BR-ADJ-012:** Adjustments involving missing or damaged inventory must require Warehouse Manager review, regardless of their quantity difference.

**BR-ADJ-013:** An adjustment exceeding either configured threshold must require Warehouse Manager review.

**BR-ADJ-014:** Automatically confirmed adjustments must generate corresponding stock movements and audit records.

### 7.3. Managerial Stock Adjustments
**BR-ADJ-015:** Warehouse Managers must review and approve or reject adjustments that do not meet the low-risk criteria.

**BR-ADJ-016:** Rejected adjustments mustn't change inventory balances.

**BR-ADJ-017:** Approved stock adjustments must generate corresponding stock movements.

**BR-ADJ-018:** Original physical counts and proposed adjustments must remain available for historical reference.

### 7.4. Missing Inventory
**BR-ADJ-021:** The company is responsible for conducting investigations into missing inventory.

**BR-ADJ-022:** The application must provide a field for the Warehouse Manager to record a description of the investigation and its outcome.

**BR-ADJ-023:** Confirmed missing inventory must require Warehouse Manager review and approval before being removed from recorded inventory through a stock adjustment.

**BR-ADJ-024:** The application must preserve the discrepancy details, investigation description, review outcome, responsible user and resulting stock adjustment.

### 7.5. Reconciliation History
**BR-ADJ-025:** Stocktaking and reconciliation records must preserve the stocktaking reference, inventory location, products, expected quantities, physically counted quantities, differences, reasons and relevant approval information.

**BR-ADJ-026:** Submitted stocktaking records and approved stock adjustments must not be permanently deleted.

## 8. User Management and Access Permissions
**BR-USER-001:** The initial application must support the following roles:

1. Administrator
2. Procurement Manager
3. Warehouse Manager
4. Warehouse Employee

**BR-USER-002:** Users must authenticate before accessing protected application functionality.

**BR-USER-003:** Users may only perform operations for which they have been authorised.

**BR-USER-004:** Access to inventory and operational information must consider the user's assigned locations.

**BR-USER-005:** Administrators must have company-wide administrative access.

**BR-USER-006:** Procurement Managers must have access to purchasing information and the inventory visibility required for procurement decisions.

**BR-USER-007:** Warehouse Managers and Warehouse Employees must have access appropriate to their assigned locations and operational responsibilities.

**BR-USER-008:** Warehouse Managers are responsible for managinf product categories.

**BR-USER-009:** Warehouse Employees may select existing product categories when registering products.

**BR-USER-010:** Warehouse Employees must be able to register products in the product catalogue.

**BR-USER-011:** Warehouse Managers are responsible for registering initial stock quantities.

**BR-USER-012:** Important user activities and inventory operations must be traceable to the responsible user.

**BR-USER-013:** User accounts associated with historical transactions must be deactivated rather than permanently deleted.

The responsibilities for each role along the View, Create, Update and Delete permissions are kept in the ``user-roles-and-permissions.md`` file.

## 9. Reporting and Operational Monitoring (To Be Implemented Later)
Reporting functionality is intended to provide visibility into inventory availability, purchasing needs and stock movement activity.

### 9.1. Current Inventory Overview
**BR-REP-001:** The application must display current inventory quantities across company locations.

**BR-REP-002:** Reports must distinguish between the number of distinct products and the total quantity of physical stock.

**BR-REP-003:** Reports must distinguish available, damaged/unavailable and missing inventory information.

**BR-REP-004:** The application must support location-specific and consolidated inventory reports.

### 9.2. Low-Stock Products
**BR-REP-005:** The application must identify products whose available inventory is below their defined minimum stock threshold.

**BR-REP-006:** Minimum stock thresholds must be configurable for individual product and location combinations.

**BR-REP-007:** Low-stock reports must display the product, SKU, location, available quantity and minimum threshold.

### 9.3. Inventory Valuation
**BR-REP-008:** The application should support an estimated monetary valuation of inventory.

**BR-REP-009:** Inventory valuation should be available by product and location, with consolidated values available to authorised users.

**BR-REP-010:** The inventory valuation method must be defined before implementation.

**BR-REP-011:** Inventory valuation must not be presented as a complete accounting or profitability calculation.

### 9.4. Stock Movement Analysis
**BR-REP-012:** The application must identify products with the highest number of stock movements.

**BR-REP-013:** Reports must distinguish movement frequency from total quantity moved.

**BR-REP-014:** Stock movement reports must support filtering by product, movement type, location and date range.

### 9.5. Incoming and Outgoing Inventory
**BR-REP-015:** The application must display the quantities entering and leaving individual warehouses or stores during a selected period.

**BR-REP-016:** Incoming movements must include supplier receiving, internal transfers received and inventory adjustments increasing stock.

**BR-REP-017:** Outgoing movements must include internal transfers dispatched, external dispatches and inventory adjustments decreasing stock.

**BR-REP-018:** Reports must support filtering by location, product, movement type and date range.

**BR-REP-019:** Internal transfers must be reported as outgoing movements at the source location and incoming movements at the destination location.

**BR-REP-020:** Internal transfers must not be treated as external purchases or external sales in consolidated company reporting.

## 10. Audit Logging
**BR-AUD-001:** Important user activities and inventory operations must be recorded.

**BR-AUD-002:** Audit records must identify the responsible user or system operation.

**BR-AUD-003:** Operation timestamps must be maintained.

**BR-AUD-004:** Important changes to products, suppliers, purchase orders and locations must be traceable.

**BR-AUD-005:** Inventory changes must preserve previous and resulting quantities.

**BR-AUD-006:** Approval, rejection and cancellation events must be recorded.

**BR-AUD-007:** Audit records must not be permanently deleted or modified through normal application usage.

**BR-AUD-008:** Historical business records must be preserved when associated users, products or suppliers are deactivated.

## 11. Notifications (To be Implemented Later)
Notifications should inform users about relevant inventory and operational events.

Potential notification rules include:

**BR-NOT-001:** The application should support low-stock notifications when available quantities fall below configured thresholds.

**BR-NOT-002:** The application should support purchase order and delivery status notifications.

**BR-NOT-003:** The application should support notifications for delivery discrepancies and partial deliveries.

**BR-NOT-004:** The application should support notifications for pending stock adjustment reviews.

**BR-NOT-005:** The application should support notifications for stock transfer dispatches, arrivals and discrepancies.

**BR-NOT-006:** Notifications should be directed to users whose responsabilities are relevant to the event.