# Non-Functional Requirements

## Purpose
This document defines the non-functional requirements of the Inventory & Warehouse Management System. It describes how well the system must operate and the constraints that must be applied.

## Document Organization
The requirements are organized into the following functional modules:

## Requirement Structure
Each non-requirement is represented by a row in a table containing the following columns:

| Column | Description |
| -- | -- |
| ID | Unique identifier assigned to each requirement. |
| Description | Description of the operation/constraint the system must apply. |
| Category | Category that a requirement belongs to |
| Priority | Importance of the requirement in a scale between one and three. |

Just like in the functional requirements defined, the priorities are set in a numerical scale from 1 to 3:
| Priority | Meaning |
| -- | -- |
| 1 | Essential for the initial application release. |
| 2 | Important functionality planned for a subsequent development phase. |
| 3 | Optional enhancement for lower-priority future functionality. |

| ID | Description | Priority | Category |
| -- | -- | -- | -- |
| NFR-001 | Enforce authentication and authorization on the server side, ensuring that users can only access functionality and information allowed by their assigned roles and location permissions. | 1 | Security |
| NFR-002 | User passwords must be stored using secure password-hashing mechanisms. | 1 | Security |
| NFR-003 | All communication between the application and the back-end must be encrypted when deployed in a production environment. | 1 | Security |
| NFR-004 | Authentication sessions must be protected against unauthorized access and must invalidate users when they are logged out, or their sessions expired. | 1 | Security |
| NFR-005 | Sensitive information, such as password, musntn't be exposed through application logs, error messages or publicly accessible responses. | 1 | Security |
| NFR-006 | Complete routine operations, such as viewing, registering and updating records, within 2 seconds for at least 90% of requests under normal operating conditions. | 1 | Performance |
| NFR-007 |  Provide visible feedback when an operation takes noticeable time to complete and prevent accidental duplicate submissions while the operation is being processed. | 1 | Performance |
| NFR-008 | Ensure that inventory-related operations are processed reliably, preventing partial updates when an operation fails. All related changes must be either be successfully committed or rolled back. | 1 | Reliability |
| NFR-009 | Maintain data consistency when multiple users perform operations that affect the same inventory records concurrently, preventing conflicting updates or unintended quantity changes. | 1 | Reliability |
| NFR-010 | Validate data before persistence to prevent invalid, incomplete or inconsistent records from being stored. | 1 | Reliability |
| NFR-011 | Provide clear visual feedback when the application or its dependent services are temporarily unavailable, preventing useres from mistaking failed operations for successful ones. | 1 | Availability |
| NFR-012 | Resume normal operation after temporary service interruptions once the affected services become available again, without requiring users to repeat operations that were already successfully completed. | 1 | Availability |
| NFR-013 | Provide health monitoring mechanisms to identify whether the application and its back-end services are operational. | 2 | Availability |
| NFR-014 | Identify required fields, accepted input formats and validation errors | 1 | Usability |
| NFR-015 | Support keyboard navigation for its main functionalities and provide visible focus indicators for interactive elements | 3 | Accessibility |
| NFR-016 | Be compatible with the latest stable versions of major desktop web browsers, including Google Chrome, Firefox, Microsoft Edge, Safari and Opera. | 1 | Compatibility |
| NFR-017 | Adapt to different screen resolutions and device sizes. | 1 | Responsiveness |
| NFR-018 | Provide a consistent user experience across supported browsers and devices | 1 | Compatibility |
| NFR-019 | Codebase must be organized into clearly defined modules and components, separating responsabilities to make maintenance and future development much easier. | 1 | Maintainability |
| NFR-020 | Provide consistent error handling, allowing unexpected errors to be identified and investigated without exposing internal implementaion details. | 1 | Maintainability |
| NFR-021 | Provide technical documentation covering its architecture, configuration, installation and relevant API endpoints. | 2 | Maintainability | 
| NFR-022 | System architecture must accommodate increases in the numnber of products, locations, users and inventory transactions without requiring fundamental changes to the overall structure. | 2 | Scalability |
| NFR-023 | Support increasing volumes of stored information while maintaining acceptable performance for routine operations. | 2 | Scalability |
| NFR-024 | Retrieve large datasets incrementally, allowing users to navigate extensive lists and records without loading the entire dataset at once. | 2 | Scalability |

