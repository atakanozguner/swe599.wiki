# Software Requirements Specification
## Definitions

- **District**: A geographical area managed within the system, containing inventory and handling requests. Hardcoded within static json file. Requests are assigned to the closest districts automatically.  
- **Inventory**: A collection of items managed by a district, such as water, food, clothes, medical supplies, etc.
- **Request**: A demand for specific resources by users, categorized by type, subtype, and quantity.
- **Admin**: A user with elevated permissions who can manage inventories, resolve requests, and transfer resources.
- **Field Volunteer**: A user who can manage requests and view district details.
- **User**: General users who can make requests but cannot manage inventories or resolve requests.

## Labels

- **[General]**: Requirements applicable to all users.
- **[Field Volunteer]**: Requirements specific to field volunteers.
- **[Admin]**: Requirements specific to administrators.
- **[Functional]**: High-level system functionality.
- **[Non-Functional]**: Performance or operational constraints.
- **[Background Task]**: Requirements related to system-automated processes.

---

## Document Overview

This document outlines the functional and non-functional requirements for the disaster inventory management system. It provides a detailed description of user roles, request management, inventory management, transfer processes, and system constraints. Background tasks and specific request types are also included.

---

## General Descriptions

### Product Perspective

The system manages resource allocation for disaster relief by facilitating inventory tracking, requests, and transfers among districts. Key features include user role management, request prioritization, and inventory synchronization.

### Product Functions

- **Request Management**: Users can create and manage resource requests.
- **Inventory Management**: Admins can update and transfer inventory between districts.
- **Request Resolution**: Requests are resolved by deducting resources from inventory.
- **Background Tasks**: Automates priority updates and ensures timely response.

---

## Functional Requirements

### User Requirements

#### [General]
- **UR1 [General]**: General users shall be able to make new requests.
- **UR2 [General]**: The system shall validate all form submissions to prevent invalid data.

#### [Field Volunteer]
- **UR3 [Field Volunteer]**: Field volunteers shall view district inventories and requests.
- **UR4 [Field Volunteer]**: Field volunteers shall resolve requests with sufficient inventory.
- **UR5 [Field Volunteer]**: Field volunteers shall create new resource requests.

#### [Admin]
- **UR6 [Admin]**: Admins shall manage district inventories by adding or removing items.
- **UR7 [Admin]**: Admins shall transfer inventory between districts.
- **UR8 [Admin]**: Admins shall resolve pending requests based on inventory availability.
- **UR9 [Admin]**: Admins shall monitor system activity via a dashboard.

### Request Management

- **RR1 [General]**: Requests shall include type, subtype, and quantity fields.
- **RR2 [General]**: Requests shall support predefined types, including water, food, shelter, clothes, medical, and hygiene.
- **RR3 [Admin]**: The system shall allow request resolution only if inventory meets the required quantity.

### Inventory Management

- **IMR1 [Admin]**: Admins shall update inventories using structured formats (type, subtype, size, etc.).
- **IMR2 [Admin]**: Inventory updates shall not allow negative values unless explicitly removing items.
- **IMR3 [Admin]**: Inventory changes shall be logged for tracking.

### Inventory Transfer

- **ITR1 [Admin]**: Admins shall transfer inventory between districts with validation of source inventory.
- **ITR2 [Admin]**: Both source and target district inventories shall update atomically.
- **ITR3 [Admin]**: The system shall display inventories of both districts before and after the transfer.

---

## Background Task Requirements

- **BTR1 [Background Task]**: Requests older than a configurable threshold shall have their priority increased.
- **BTR2 [Background Task]**: Background tasks shall notify relevant users of critical updates.
- **BTR3 [Background Task]**: Tasks shall run asynchronously to avoid impacting user experience.

---

## Attributes

### Non-Functional Requirements

- **NFR1**: Average system response time shall be under 2 seconds.
- **NFR2**: The system shall handle concurrent user actions without data inconsistencies.
- **NFR3**: User data shall be validated for format and completeness.

---


# Use Cases and User Scenarios

## Use Case 1: Make a Request for Resources
**Actor:** General User (Not Logged In)

**Preconditions:**
- The user must access the system via a web browser.

**Basic Flow:**
1. The user navigates to the "Make a Request" page.
2. The user selects the resource type (e.g., water, food, shelter).
3. The user provides additional details, such as subtype, quantity, and location.
4. The user submits the request.
5. The system validates the input and saves the request.

**Postconditions:**
- The request is stored in the system with a "pending" status.
- The system notifies relevant admins or volunteers about the new request.

**Alternate Flows:**
- **Invalid Input:** The system displays an error message if mandatory fields are missing or contain invalid data.

---

## Use Case 2: Resolve a Request
**Actor:** Field Volunteer

**Preconditions:**
- The volunteer must be logged in to the system.
- The district must have sufficient inventory to fulfill the request.

**Basic Flow:**
1. The volunteer views the list of requests for a specific district.
2. The volunteer selects a request with a "pending" status.
3. The volunteer clicks the "Resolve" button.
4. The system checks if the inventory has enough resources to fulfill the request.
5. The request is marked as "resolved," and the inventory is updated.

**Postconditions:**
- The inventory is updated, and the request status changes to "resolved."
- The volunteer receives confirmation of successful resolution.

**Alternate Flows:**
- **Insufficient Inventory:** The system prevents the resolution and displays an error message.

---

## Use Case 3: Transfer Inventory Between Districts
**Actor:** Admin

**Preconditions:**
- The admin must be logged in to the system.
- Both the source and target districts must exist in the system.

**Basic Flow:**
1. The admin navigates to the "Transfer Inventory" page.
2. The admin selects the source district and views its inventory.
3. The admin selects the target district and views its inventory.
4. The admin specifies the resources and quantities to transfer.
5. The admin submits the transfer request.
6. The system validates the input and updates the inventories for both districts.

**Postconditions:**
- The inventory in the source district is reduced by the specified quantity.
- The inventory in the target district is increased by the specified quantity.
- A success message is displayed.

**Alternate Flows:**
- **Insufficient Inventory in Source District:** The system prevents the transfer and displays an error message.

---

## Use Case 4: Update District Inventory
**Actor:** Admin

**Preconditions:**
- The admin must be logged in to the system.

**Basic Flow:**
1. The admin navigates to the "Manage Inventory" page for a specific district.
2. The admin adds or removes items by specifying the resource type, subtype, and quantity.
3. The admin submits the update.
4. The system validates the input and updates the district's inventory.

**Postconditions:**
- The district's inventory is updated.
- A success message is displayed.

**Alternate Flows:**
- **Invalid Input:** The system displays an error message for invalid data.

---

## User Scenario 1: Critical Request Resolution
**Scenario:** A request for medical supplies is marked as critical due to its high priority.

1. The system automatically increases the priority of unresolved requests for "medical" resources after 12 hours.
2. A field volunteer logs in and views the district's pending requests.
3. The volunteer sees the critical request in the list.
4. The volunteer resolves the request using available inventory.
5. The system updates the inventory and marks the request as "resolved."

---

## User Scenario 2: Real-Time Inventory Monitoring
**Scenario:** Admin monitors inventory levels across multiple districts.

1. The admin logs in and navigates to the dashboard.
2. The dashboard displays real-time inventory data for all districts.
3. The admin identifies a district with low water inventory.
4. The admin transfers water from another district with surplus inventory.
5. The system updates the inventories for both districts.

---

## User Scenario 3: Request Creation for Emergency Shelter
**Scenario:** A general user requests emergency shelter.

1. A general user accesses the "Make a Request" page.
2. The user selects "Shelter" as the resource type and specifies "Tent" as the subtype.
3. The user enters the quantity and location details.
4. The user submits the request.
5. The system validates and saves the request with a "pending" status.
6. Field volunteers and admins are notified of the new shelter request.

---

