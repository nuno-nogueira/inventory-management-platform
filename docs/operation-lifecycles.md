# Operation Lifecycles

## 1. Overview
This document defines the lifecycles of the main entities and operations within the Inventory & Warehouse Management System. It describes:

- The possible statuses of each entity/operation;
- The conditions required to move between statuses;
- The events that trigger those status transitions;
- The users/system operations responsible for each transition;
- The inventory changes associated with each operation.

The purpose of defining these lifecycles is to ensure that business operations follow consistent processes and that inventory information remains accurate throughout the application's operation.

The main lifecycles covered are:

1. Product Lifecycle
2. Purchase Order Lifecycle
3. Goods Receiving Lifecycle
4. Internal Stock Transfer Lifecycle
5. External Stock Dispatch Lifecycle
6. Stocktaking Lifecycle
7. Stock Adjustment Lifecycle
8. Stock Movement Records

## 2. Product Lifecycle
The product lifecycle describes the different states a product can have throughout its existence in a company's product catalogue.

### 2.1. Product Statuses

| Status | Description
| -- | -- |
| Active | Product is available for normal purchasing and inventory operations. |
| Discontinued | Product is no longer normally purchased, but existing inventory and historical records remain accessible. |
| Archived | Product is inactive and excluded from normal operational selections. Historical information is retained. |

### 2.2. Status Transitions
The **expected** product lifecycle is:

``Active`` -> ``Discontinued`` -> ``Archived``

The following transitions are also supported:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Active | Product is discontinued by an authorised user. | Discontinued |
| Discontinued | Company resumes normal purchasing and distribution. | Active |
| Active, Discontinued | Product meets the archiving requirements. | Archived |

### 2.3. Product Archiving Conditions
A product mustn't be archived while it has any outstanding inventory or operational activity.
Before archiving, the application must verify that:

- Available inventory across all locations is zero;
- Damaged or unavailable inventory across all locations is zero;
- In-transit inventory is zero;
- No unresolved missing-stock discrepancies remain;
- No outstanding purchase order quantities remain;
- No active stock transfers involve the product;

## 3. Purchase Order Lifecycle
The purchase order lifecycle describes the progression of a purchasing request from its initial creation until its fulfilment or cancelation.

### 3.1. Purchase Order Statuses
| Status | Description |
| -- | -- |
| Draft | Purchase order is being prepared and can be modified. |
| Issued | Purchase oredr has been sent to the supplier. |
| Partially Received | Some ordered quantities have arrived, while other quantities remain outstanding. |
| Fully Received | All ordered quantities have been received and confirmed. |
| Cancelled | The purchase order or its remaining outstanding quantities have been cancelled under the applicable conditions. |

### 3.2. Status Transitions
The **normal** purchase order lifecycle is:

`Draft` -> `Issued` -> `Partially Received` -> `Fully Received`

An issued purchase order can also be directly considered as `Fully Received` if all ordered quantities are received in the first delivery.

Other transitions are also applicable:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Draft | Purchase order is cancelled before being issued. | Cancelled |
| Issued | Supplier agrees to cancel the outstanding purchase order. | Cancelled |
| Partially Received | Supplier agrees to cancel all remaining outstanding quantities | Cancelled |

### 3.3. Purchase Order Line Statuses
A purchase order may contain several products, each with a different receiving status.
For this reason, individual purchase order lines must be tracked separately from the overall purchase order.

| Line Status | Description |
| -- | -- |
| Open | No quantity has been received yet. |
| Partially Received | Some quantity has been received, but a remaining quantity is outstanding. |
| Fully Received | The entire ordered quantity has been received. |
| Closed Short | The outstanding quantity has been formally closed following supplier agreement. |
| Cancelled | The purchase order line was cancelled before any quantity was received. |

Each purchase order line should maintain:

- Ordered quantity;
- Total confirmed received quantity;
- Outstanding quantity;
- Cancelled quantity (when applicable);
- Current line status.

### 3.4. Under-Receipt and Supplier Shortfall Evaluation
The shortage percentage is calculated separately for each purchase order line:

`Shortage Percentage = ((Ordered Quantity - Confirmed Received Quantity) / Ordered Quantity) * 100`

The application uses the configured under-receipt tolerance and major supplier shortfall threshold.

| Shortage Percentage | Evaluation | Required Action |
| -- | -- | -- |
| Up and including 10% | Within under-receipt tolerance | Procurement Manager may close the outstanding quantity after supplier confirmation. |
| Between 10% and 50% | Significant shortfall | Procurement Manager review required |
| 50% or more | Major supplier shortfall | Procurement Manager review required, with major-shortfall flag. |

_The initial under-receipt tolerance is 10%, however, the company may configure this value._

Shortfall evaluation should take place when the supplier confirms that no further delivery is expected. An ordinary partial delivery does not automatically constitute a supplier shortfall.

## 4. Goods Receiving Lifecycle
A goods receipt represents an individual delivery of products from a supplier. A single purchase order may be associated with multiple goods receipts.

### 4.1. Goods Receipt Statuses
| Status | Description |
| -- | -- |
| Draft | Delivery information is being recorded and checked. |
| Pending Review | One or more receiving exceptions require Warehouse Manager review. |
| Partially Confirmed | Some receiving lines have been confirmed, while others are still awaiting review or resolution. |
| Confirmed | All accepted quantities have been finalised and the corresponding inventory movements have been created. |
| Cancelled | Receiving record was cancelled before any quantities were confirmed and posted to inventory. |

### 4.2. Status Transitions
The normal receiving lifecycle is:
`Draft` -> `Confirmed`

An exceptional receiving operation is:
`Draft` -> `Pending Review` -> `Confirmed`

A receipt containing multiple products may also follow:
`Draft` -> `Partially Confirmed` -> `Pending Review` -> `Confirmed`

Other exceptional status transitions are:

| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Pending Review | Some receipt lines are confirmed while others remain unresolved | Partially Confirmed |
| Draft | Receiving record is cancelled before inventory confirmation. | Cancelled |

### 4.3. Inventory Impact
Inventory is updated only when the corresponding receiving quantities are confirmed.

| Receiving Condition | Inventory Impact |
| -- | -- |
| Available Products | Increase available inventory. |
| Damaged Products | Increase damaged/unavailable inventory. | 
| Incorrect or rejected products | Do not automatically enter company inventory. |
| Outstanding supplier quantities | Remain outstanding in the purchase order. |

## 5. Internal Stock Transfer Lifecycle
The internal stock transfer lifecycle describes the movement of products between company-owned warehouses and stores.

A transfer is initiated by a Warehouse Manager and physically executed by Warehouse Employees.

### 5.1. Transfer Statuses
| Status | Description |
| -- | -- |
| Draft | Transfer is being prepared. |
| Pending Dispatch | Transfer has been created and awaits physical dispatch. |
| Dispatched/In Transit | Products have officially left the source location. |
| Partially Received | Some products have arrived, while other quantities remain in transit |
| Pending Review | A discrepancy requires Warehouse Manager review. |
| Completed | All dispatched quantities have been received. |
| Cancelled | Transfer was cancelled before physical dispatch. |

### 5.2. Status Transitions
The normal transfer lifecycle is:
`Draft` -> `Pending Dispatch` -> `Dispatched/In Transit` -> `Completed`

When there are multiple deliveries:

`Dispatched/In Transit` -> `Partially Received` -> `Completed`

When a discrepancy occurs:

`Dispatched/In Transit` -> `Pending Review` -> `Completed`

Other exceptional status transitions are:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Draft | Transfer has been cancelled. | Cancelled |
| Pending Dispatch | Transfer has been cancelled before dispatch. | Cancelled |
| Partially Received | Additional quantities are received, but discrepancies remain. | Partially Received or Pending Review |

Matching receipts are completed automatically by the application without additional Warehouse Manager approval.

Inventory must be tracked across three different conditions:

- Available inventory;
- In-transit inventory;
- Damaged/unavailable inventory.

For example, when a stock transfer is issued from Warehouse A to Warehouse B:

| Event | Warehouse A | In Transit | Warehouse B |
| Intiial Quantities | 100 | 0 | 20 |
| Warehouse A dispatches 50 units | 50 | 50 | 20 |
| Warehouse B receives 50 units | 50 | 0 | 70 |

The source inventory is only decreased when products are officially dispatched, and the destination inventory is only increased when said products are physically received and recorded by the Warehouse Employees.

## 6. External Stock Dispatch Lifecycle
External stock dispatches represent products leaving company inventory for customers or other external destinations. Unline internal transfers, external dispatches do not have a company-owned destination invetory.

### 6.1. Dispatch Statuses
| Status | Description |
| -- | -- |
| Draft | Dispatch is being prepared. |
| Pending Aprroval | Dispatch awaits Warehouse Manager authorisation. |
| Approved | Dispatch is authorised and ready to be performed. |
| Dispatched | Products have officially left company inventory. |
| Returned for Correction | Dispatch was returned for additional information or changes. |
| Cancelled | Dispatch was cancelled before products left the originating location. |

### 6.2. Status Transitions
The normal dispatch lifecycle is:

`Draft` -> `Pending Approval` -> `Approved` -> `Dispatched`

Other exceptional status transitions are:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Pending Approval | Warehouse Manager requires corrections. | Returned for Correction |
| Returned for Correction | Employee updates and resubmits the information. | Pending Approval |
| Draft | Dispatch is cancelled before submission. | Cancelled |
| Pending Approval | Dispatch is cancelled before approval and physical dispatch. | Cancelled |

## 7. Stocktaking Lifecycle
A stocktaking session represents a physical inventory counting operation for a specific warehouse or store. Each session may contain multiple products, and each product count is processed independently.

### 7.1. Stocktaking Session Statuses
| Status | Description |
| -- | -- |
| Draft | Session has been creaated but counting has not started. |
| In Progress | Employees are recording physical inventory counts. |
| Submitted | Count results have been submitted for reconciliation. |
| Under Review | One or more count adjustments require Warehouse Manager review. |
| Completed | All products have been counted and all required adjustments have been resolved. |
| Cancelled | Session was cancelled before completion. |

### 7.2. Status Transitions
The normal stocktaking lifecycle is:
`Draft` -> `In Progress` -> `Submitted` -> `Completed`

When managerial reviews are required:
`Submitted` -> `Under Review` -> `Completed`

Other exceptional transitions are:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Draft | Session is cancelled. | Cancelled |

A stocktaking session cannot be completed until all counts and adjustments are resolved.

### 7.3. Individual Stocktaking Item Statuses
Each product included in a stocktaking session must maintain its own counting and reconciliation status.

| Status | Description |
| -- | -- |
| Pending Count | Product has been added to the session but has not yet been counted. |
| Counted | Physical quantity has been recorded. |
| No Adjustment Required | Physical quantity matches recorded inventory. |
| Pendning Adjustment | A discrepancy has been identified and an adjustment is identified. |
| Adjustment Pending Approval | Adjustment requires Warehouse Manager review. |
| Adjustment Applied | Adjustment has been confirmed and inventory has been updated. |
| Rejected/Recount required | Proposed adjustment was recected or additional counting is required. |

The overall stocktaking session status should be calculated from the state of its invidivual items.

## 8. Stock Adjustment Lifecycle
Stock adjustments represent corrections to recorded inventory quantities or conditions. Adjustments may originate from stocktaking, missing inventory investigations, damaged products or other authorised inventory corrections.

### 8.1. Adjustment Statuses
| Status | Description |
| -- | -- |
| Draft | Adjustment is being prepared. |
| Submitted | Adjustment has been submitted for evaluation. |
| Pending Approval | Adjustment requires Warehouse Manager review. |
| Applied | Adjustment has been confirmed and the corresponding inventory movement has been created. |
| Rejected | Adjustment has been rejected and inventory remains unchanged. |
| Cancelled | Adjustment was cancelled before being applied. |

### 8.2. Status Transitions
The low-risk adjustment lifecycle is:
`Draft` -> `Submitted` -> `Applied`

The manager-reviewed adjustment lifecycle is:
`Draft` -> `Submitted` -> `Pending Aprroval` -> `Applied`

Other exceptional transitions are:
| Current Status | Event/Condition | Next Status |
| -- | -- | -- |
| Pending Approval | Warehouse Manager rejects the adjustment. | Rejected |
| Draft | Adjustment is cancelled before submission. | Cancelled |

### 8.3. Low-Risk Automatic Confirmation
An adjustment qualifies for automatic confirmation when:

1. Its absolute quantity difference is within the company's configured maximum.
2. Its percentage difference is within the company's configured maximum.
3. It doesn't have missing or damaged inventory.
4. The percentage difference can be meaningfully calculated.

## 9. Stock Movement Records
Stock movements are permanent records of inventory changes generated by business operations. Unlike the previously mentioned lifecycles, a stock movement doesn't need a multi-stage lifecycle.

A stock movement is generated when an associated inventory operation is confirmed or applied, such as:

- Opening stock registration;
- Confirmed supplier receiving;
- Internal transfer dispatch;
- Internal transfer receiving;
- External stock dispatch;
- Applied stock adjustment.

Each movement record should have the following information:

- Movement reference;
- Product;
- Quantity;
- Unit of measurement;
- Movement type;
- Originating location;
- Destination location, when applicable;
- External destination, when applicable;
- Source operation reference;
- Responsible user or system operation;
- Date and time.