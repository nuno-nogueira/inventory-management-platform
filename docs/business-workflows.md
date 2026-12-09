# Business Workflows

## 1. Overview
This document describes the main business operations of the Inventory & Warehouse Management System are performed.

It focuses on the sequence of activities, the people or external entities involved, the decisions made during each operation and the expected outcomes.

The initial workflows are designed around a company operating multiple warehouses and company-owned retail stores.

The main business processes covered are:

1. Product Registration and Category Management
2. Supplier Management and Purchase Orders
3. Supplier Goods Receiving
4. Initial Inventory Registration
5. Inventory Corrections and Stocktaking
6. Stock Transfers & Dispatches
7. Operational Reporting

## 2. Product Registration and Category Management

### 2.1. Product Registration
This workflow describes how new products are introduced into the company's product catalogue.

1. A Warehouse Employee identifies a product that needs to be registered.
2. The employee enters the required product information:
- Product Name;
- Unique SKU;
- Description;
- One or more existing categories;
- Base unit of measurement;
- Associated suppliers, when known;
- Additional product information, when applicable;
3. The application validates the submitted information, including SKU uniqueness and the selected categories and unit of measurement.
4. If the information is valid, the product is registered in the product catalogue.
5. The registered product becomes available for inventory and purchasing operations.
6. The Procurement Manager can then associate suppliers with the product or maintain its purchasing information, when necessary.

Initial quantities are not registered directly in the product catalogue. They are handled through the opening-stock registration process.

### 2.2. Category Management
The Warehouse Manager is the one responsible for maintaining the product category structure.

1. The Warehouse Manager creates or updates a product category.
2. The category becomes available in the product registration process.
3. Warehouse Employees select one or more existing categories when registering products.
4. Categories that are no longer requierd can be archived rather than permanently deleted.

## 3. Supplier Management and Purchase Order 

### 3.1. Supplier Management
1. The Procurement Manager identifies a supplier that needs to be registered or updated.
2. Supplier information is entered or modified.
3. The Procurement Manager associates the supplier with relevant products (when applicable).
4. The supplier becomes available for purchasing operations.

### 3.2. Purchase Order Creation
1. The Procurement Manager identifies the products and quantities that need to be purchased.
2. The Procurement Manager selects the supplier.
3. A new purchase order is created.
4. The Procurement Manager specifies the intended receiving location.
5. The required products and quantities are added to the purchase order.
6. The Procurement Manager then reviews and issues the purchase order to the supplier.
7. The supplier receives the purchsae order and prepares the delivery.

Purchase orders do not require additional managerial approval before being issued.

### 3.3. Purchase Order Partial Delivery
A purchase order may be fulfilled through multiple supplier deliveries.

1. The supplier delivers part or all of the ordered products.
2. Warehouse Employees record the actual received quantities.
3. The application calculates the outstanding quantity for each purchase order line.
4. Confirmed received quantities are processed through the goods receiving workflow.
5. Outstanding quantities remain associated with the purchase order.
6. Subsequent deliveries can be recorded against the same purchase order.
7. The Procurement Manager monitors the remaining quantities and communicates with the supplier when necessary.

### 3.4. Under-Receipt and Supplier Shortfall Review
The application calculates the shortage percentage for each purchase order line.

1. The application compares the total confirmed received quantity against the ordered quantity.
2. If the shortage is within the configured under-receipt tolerance, the purchase order line becomes eligible for short-closure consideration.
3. The Procurement Manager records supplier confirmation that the remaining quantity will not be delivered and may close the outstanding quantity within the tolerance.
4. If the shortage exceeds the tolerance but remains below 50%, the Procurement Manager reviews the outstanding quantity and determines whether to await further delivery or close the remaining quantity.
5. If the shortage reaches or exceeds 50%, the application flags a major supplier shortfall requiring Procurement Manager review.
6. Any cancellation of outstanding quantities must follow the supplier agreement and cancellation requirements.
7. The application records the decision, reason and remaining quantities.

The initially configured under-receipt tolerance is 10%, and companies may configure this value according to their purchasing requirements.

### 3.5. Purchase Order Cancellation
When the supplier agrees to cancel an issued purchase order or its remaining outstanding quantities:

1. The Procurement Manager confirms the supplier's agreement.
2. The affected purchase order or outstanding quantities are identified.
3. The Procurement Manager records the cancellation and its reason.
4. The application updates the purchase order status and closes the outstanding quantities where applicable.

## 4. Supplier Goods Receiving
This workflow describes how products purchased from suppliers enter company inventory.

### 4.1. Normal Goods Receiving
1. The supplier delivers the products to the designated company location.
2. A Warehouse Employee receives the delivery.
3. The employees identifies the associated purchase order.
4. The delivered products and quantities are physically checked.
5. The employee records the actual quantities received.
6. The application comapares the recorded quantities against the purchase order.
7. If the products and quantities are correct and no exceptional condition is identified, the employee confirms the receipt.
8. The application records the confirmed receiving operation and generates the corresponding stock movements.
9. Inventory quantities at the receiving location are updated.
10. The purchase order status is updated according to the received and outstanding quantities.

Matching deliveries do not require additional Warehouse Manager approval.

### 4.2. Normal Partial Delivery
When the supplier delivers fewer products than originally ordered but the delivered products are correct and in suitable condition:

1. The Warehouse Employee records the actual received quantities.
2. The application calculates the outstanding quantity.
3. The employee confirms the received quantities.
4. The application updates inventory for the confirmed products.
5. The purchase order remains partially received while outstanding quantities remain.
6. The Procurement Manager monitors the remaining quantity and expected subsequent deliveries.

A partial delivery alone does not require managerial approval.

### 4.3. Delivery Exceptions
When a delivery contains damaged, incorrect or otherwise exceptional products:

1. The Warehouse Employee records the affected products and quantities.
2. The application identifies the receiving discrepancy.
3. The Warehouse Manager reviews the affected quantities and available information.
4. The manager may request another physical check or additional information.
5. The Procurement Manager investigates supplier-related shortfalls or major delivery discrepancies (when necessary).
6. Once reviewed, the affected quantities are confirmed with their appropriate inventory conditions.
7. The application records the confirmed receiving operation and corresponding stock movements.

Unaffected quantities may be processed independently.

## 5. Initial Inventory Registration
This workflow describes how the company registers existing stock when introducing the application or establishing initial inventory balances at a location.

1. Existing products and their physical quantities are identified.
2. The Warehouse Manager selects the products to register.
3. Initial quantities and units of measurement are entered.
4. Where inventory valuation is supported, the corresponding opening unit cost may also be recorded.
5. The application validates the submitted information.
6. The initial inventory registration is confirmed.
7. Inventory becomes visible in the selected location's stock records.

Each initial registration must have a traceable origin and responsible user.

## 6. Inventory Corrections and Stocktaking

### 6.1. Stocktaking Creation
1. The Warehouse Manager identifies a warehouse or store that requires stocktaking.
2. A new stocktaking session is created.
3. The products to be counted are selected.
4. The stocktaking session is made available for physical counting.

### 6.2. Physical Inventory Counting
1. Warehouse Employee(s) perform(s) the physical inventory count.
2. The employee identifies the products being counted.
3. Physically counted quantities are recorded.
4. Damaged or unavailable products are identified separately.
5. Missing quantities or other discrepancies are recorded (when identified).
6. The employee records additional observations or explanations.
7. The count is submitted for reconciliation.

### 6.3. Inventory Reconciliation
1. The application compares physically counted quantities against recorded inventory balances.
2. Differences are identified and presented as inventory discrepancies.
3. The application evaluates the proposed adjustment against the company's configured low-risk adjustment thresholds.
4. If the adjustment meets all low-risk conditions, the application automatically confirms it and creates the corresponding stock adjustment movement.
5. If the adjustment exceeds either treshold, involves missing or damaged stock, or otherwise requires review, it is submitted to the Warehouse Manager.
6. The Warehouse Manager will then review the adjustment and its supporting information.
7. The manager may approve or reject it, request another count or request additional investigation.
8. Once approved, the application generates the corresponding stock adjustment movement and updates inventory.
9. The original counts, discrepancy information and approval history are preserved.

### 6.4. Missing Inventory Review
When physical stock cannot be located:

1. The application records the quantity difference.
2. The company conducts the physical and operational investigation outside the application.
3. The responsible Warehouse Manager records a description of the investigation and its outcome.
4. The Warehouse Manager reviews and approves the corresponding adjustment.
5. The application updates the inventory balance through a stock adjustment movement.
6. The discrepancy and review information remain available in the historical records.

## 7. Stock Transfers & Dispatches
This workflow describes the movement of products between company-owned warehouses and stores, as well as customers or other external destinations.

### 7.1. Transfer Creation
1. The Warehouse Manager identifies the need to transfer products.
2. When the source and destination locations are selected, and products and requested quantities are specified, a new transfer is then created.
3. The application validates available inventory at the source location.
4. The transfer is prepared for dispatch.

No additional Procurement Manager approval is required.

### 7.2. Transfer Dispatch
1. A Warehouse Employee prepares the products for dispatch.
2. The products and quantities are checked against the transfer record.
3. The employee officially marks the transfer as dispatched.
4. The application deducts the dispatched quantities from available inventory at the source location.
5. The dispatched quantities are registered as in-transit inventory.
6. The transfer is marked as dispatched/in-transit.
7. The corresponding outgoing stock movement is recorded.

### 7.3. Transfer Receiving
1. The products arrive at the destination location.
2. A Warehouse Employee physically checks the received products and quantities.
3. The actual received quantities and their conditions are recorded.
4. The application compares the received quantities against the dispatched quantities.
5. If all dispatched quantities are accounted for and the receiving information matches, the application automatically completes the transfer.
6. The application removes the corresponding quantities from in-transit inventory and updates destination inventory.
7. Available products become available at the destination, while damaged or unavailable products are recorded in their corresponding condition.
8. The completed transfer remains available in the historical records.

A Warehouse Manager does not need to approve a transfer when all dispatched quantities have been properly accounted for.

### 7.4. Transfer Discrepency Resolution
When received quantities differ from dispatched quantities:

1. The destination Warehouse Employee records the actual quantities received.
2. The application identifies the difference.
3. The employee rechecks the shipment and recorded information.
4. If the discrepency remains, it is registered for investigation.
5. A Warehouse Manager reviews the discrepancy.
6. The missing or incorrect products are investigated.
7. The Warehouse Manager records the investigation outcome and authorises the appropriate resolution.
8. Any necessary stock adjustment or corrective movement is recorded.
9. The transfer is completed once the quantities have been received or otherwise accounted for.
10. The original dispatched received quantities remain preserved.

Unresolved quantities must remain accounted for as in-transit or otherwise pending inventory until their status is resolved.

### 7.5. Transfer Cancellation or Interruption
1. The current transfer status is checked.
2. Draft and pending-dispatch transfers may be cancelled before physical dispatch.
3. Dispatched transfers cannot be cancelled through normal cancellation.
4. Products already in transit must be accounted for through receiving, return transfers or corrective operations.
5. The application preserves the stock movement history.
6. Any remaining discrepancy is recorded and investigated.

### 7.6. External Stock Dispatch
This workflow describes products leaving company inventory for customers or other external destinations.
It covers basic physical dispatch recording and doesn't include full sales order, invoicing or shipping management.

1. A Warehouse Employee prepares the products for dispatch.
2. The originating warehouse or store, and the external destination are identified.
3. Products and quantities are specified.
4. The application validates available inventory.
5. The dispatch is submitted for Warehouse Manager authorisation.
6. The Warehouse Manager reviews and authoeises the dispatch.
7. The products are officially marked as dispatched.
8. The application decreases available inventory at the originating location.
9. The corresponding outgoing stock movement  is recorded.
10. The dispatch remains available in the historical records.

## 8. Operational Reporting
Reporting provides users with an overview of the company's inventory and operational activities.

Reports should cover:

- Current inventory quantities by location and across the company;
- Available, damaged and unavailable inventory;
- Products with low stock according to company-configured product-location thresholds;
- Estimated inventory value (when the inventory valuation is added); 
- Products with the higehst stock movement activity;
- Incoming and outgoing inventory during a selected period;
- Purchase order and delivery information;
- Stocktaking and inventory discrepancy records.

---

1. The user selects the required report.
2. Filters are specified, such as location, product category, product or date range.
3. The application retrieves and processes the corresponding information.
4. The report is presented according to the user's access permissions.

The detailed report definitions and calculation requirements are document in ``business-rules.md``.


## 9. Related Documentation
The following documents complement these workflows:

- `business-rules.md` defines the constraints, validation rules, statuses and operational requirements applicable to each process.
- `user-roles-and-permissions.md` defines user responsabilities, access permissions and location-based restrictions.
- `diagrams/` contains visual representations of the main business processes and entity lifecycles.