# Requirements Document

## Introduction
This document outlines the functional and non-functional requirements for the disaster inventory management system. The system is designed to manage district inventories, requests, and facilitate resource transfer.

## User Requirements

### General Users (Not Logged In)
- **UR1:** The system shall allow general users to make new requests.
- **UR2:** The system shall ensure only valid data is submitted through forms, with appropriate error handling.

### Field Volunteers
- **UR3:** The system shall allow field volunteers to view a list of districts.
- **UR4:** The system shall allow field volunteers to view details of a specific district, including inventory and requests.
- **UR5:** The system shall allow field volunteers to resolve pending requests if the inventory is sufficient.
- **UR6:** The system shall allow field volunteers to make new requests.
- **UR7:** The system shall display success or error messages for all actions performed by field volunteers.

### Admins
- **UR8:** The system shall allow admins to view a list of districts.
- **UR9:** The system shall allow admins to view details of a specific district, including inventory and requests.
- **UR10:** The system shall provide admins with a dashboard to monitor system activity.
- **UR11:** The system shall allow admins to manage district inventories, including adding or removing items.
- **UR12:** The system shall enable admins to transfer inventory items from one district to another.
- **UR13:** The system shall allow admins to resolve pending requests if the inventory is sufficient.
- **UR14:** The system shall allow admins to make new requests.
- **UR15:** The system shall provide a map-based interface for location-based inventory and request management.
- **UR16:** The system shall ensure only valid data is submitted through forms, with appropriate error handling for admin actions.


## Request Management Requirements
- **RR1:** The system shall allow users to create new requests for a specific district.
- **RR2:** The system shall categorize requests based on type and subtype (e.g., water, medical, shelter).
- **RR3:** The system shall allow users to specify quantities for each request.
- **RR4:** The system shall display all pending requests for a district.
- **RR5:** The system shall provide a "Resolve" button for pending requests.
- **RR6:** The system shall resolve a request only if sufficient inventory is available in the district.
- **RR7:** The system shall update the district inventory when a request is resolved.
- **RR8:** The system shall change the status of resolved requests to "resolved."

### Request Type Requirements
- **RTR1:** The system shall allow users to create requests categorized by predefined types, including "clothes," "medical," "hygiene," "water," "food," and "shelter."
- **RTR2:** The system shall allow users to select subtypes for each request type, such as specific clothing items (e.g., "Coat," "T-Shirt"), medical supplies (e.g., "Antibiotics," "Painkillers"), and hygiene products (e.g., "Soap," "Toothbrush").
- **RTR3:** The system shall provide size options for clothing items, including standard sizes (e.g., "XS," "S," "M," "L," etc.) and shoe sizes.
- **RTR4:** The system shall allow users to specify quantities for each request type to ensure accurate resource allocation.
- **RTR5:** The system shall validate the subtype and size combinations during request creation to prevent invalid entries.
- **RTR6:** The system shall use external data sources (e.g., a medicines JSON file) to populate the list of available medical subtypes dynamically.
- **RTR7:** The system shall group hygiene items into logical categories, such as "Feminine Hygiene," "General Hygiene," and "Cleaning Supplies," and allow users to select specific items from these categories.
- **RTR8:** The system shall display all request details, including type, subtype, size (if applicable), and quantity, in both the district details view and the request management interface.


## Inventory Management Requirements
- **IMR1:** The system shall allow users (logged in) to view the current inventory of a district.
- **IMR2:** The system shall allow admins to update inventory for a district.
- **IMR3:** The system shall enable admins to add items to the inventory using a structured format (type, subtype, size, etc.).
- **IMR4:** The system shall support the removal of inventory items by specifying negative quantities.
- **IMR5:** The system shall provide feedback to users after inventory updates.
- **IMR6:** The system shall validate inventory updates to ensure items do not drop below zero.

## Inventory Transfer Requirements
- **ITR1:** The system shall allow admins to transfer inventory items from one district to another.
- **ITR2:** The system shall validate that the source district has sufficient inventory before transferring.
- **ITR3:** The system shall update the inventory of both source and target districts upon a successful transfer.
- **ITR4:** The system shall display both the source and target district inventories during the transfer process.
- **ITR5:** The system shall ensure atomicity in inventory transfer operations (either both inventories are updated, or none).
- **ITR6:** The system shall provide success or error messages for inventory transfer actions.

## Map and Location Requirements
- **MLR1:** The system shall display district locations on a map.
- **MLR2:** The system shall allow users (logged in) to select a district by clicking on a map pin.
- **MLR3:** The system shall provide detailed information about a district upon selection, including inventory and requests.
- **MLR4:** The system shall allow admins to update inventory and resolve requests directly from the map view.

### Background Task Requirements
- **BTR1:** The system shall automatically increase the priority of unresolved requests based on their type and time elapsed since creation.
- **BTR2:** The system shall execute background tasks periodically to evaluate the priority of all pending requests.
- **BTR3:** The system shall notify relevant users (e.g., admins or field volunteers) when a request’s priority has been increased due to elapsed time or criticality on the dashboard ( for admins ) or requests tab within district.
- **BTR4:** The system shall ensure that background tasks run asynchronously without affecting the responsiveness of the frontend or other operations.

## Non-Functional Requirements
- **NFR1:** The system shall ensure high responsiveness with an average response time below 2 seconds.
- **NFR2:** The system shall validate all user inputs to prevent data corruption.
- **NFR3:** The system shall be accessible via modern web browsers.
- **NFR4:** The system shall provide a user-friendly interface with intuitive navigation.
- **NFR5:** The system shall handle concurrent user actions gracefully without data inconsistencies.

