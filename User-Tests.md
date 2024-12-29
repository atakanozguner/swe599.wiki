# User Test Scenarios

## Test Scenario 1: General User Request Creation
- **Objective**: Verify that a general user can create a new request.
- **Preconditions**:
  - User is not logged in.
- **Steps**:
  1. Navigate to the district details page.
  2. Go to request form.
  3. Fill in the request details (type, subtype, quantity, location, etc.).
  4. Submit the form.
- **Expected Outcome**:
  - Request is created successfully.
  - A success message is displayed.

## Test Scenario 2: Field Volunteer Resolving a Request
- **Objective**: Verify that a field volunteer can resolve a pending request.
- **Preconditions**:
  - User is logged in as a field volunteer.
  - District has sufficient inventory to fulfill the request.
- **Steps**:
  1. Navigate to the district details page.
  2. Locate a pending request in the request list.
  3. Click the "Resolve" button next to the request.
- **Expected Outcome**:
  - The request status changes to "resolved."
  - The district inventory is updated accordingly.
  - A success message is displayed.

## Test Scenario 3: Admin Transferring Inventory Between Districts
- **Objective**: Verify that an admin can transfer inventory from one district to another.
- **Preconditions**:
  - User is logged in as an admin.
  - Both source and target districts have valid inventories.
- **Steps**:
  1. Navigate to the inventory transfer page.
  2. Select the source and target districts.
  3. Select the inventory item and specify the quantity.
  4. Click the "Transfer" button.
- **Expected Outcome**:
  - The inventory is deducted from the source district and added to the target district.
  - Both inventories are updated and displayed correctly.
  - A success message is displayed.

## Test Scenario 4: Map View and District Selection
- **Objective**: Verify that users can view districts on the map and select one to view details.
- **Preconditions**:
  - Map-based district view is enabled.
- **Steps**:
  1. Navigate to the map view page.
  2. Click on a district pin on the map.
  3. Observe the district details displayed.
- **Expected Outcome**:
  - Clicking on a district pin opens the district details page.
  - The district details page displays accurate information (inventory, requests, etc.).

## Test Scenario 5: Background Task for Priority Update
- **Objective**: Verify that the system updates request priorities based on time elapsed.
- **Preconditions**:
  - A request is pending for a specified duration.
  - Background task is scheduled to run periodically.
- **Steps**:
  1. Wait for the background task to execute.
  2. Refresh the request list.
- **Expected Outcome**:
  - Request priority is updated as per the defined rules.

## Test Scenario 6: Invalid Inventory Update by Admin
- **Objective**: Verify that the system prevents invalid inventory updates.
- **Preconditions**:
  - User is logged in as an admin.
  - District inventory has a valid initial state.
- **Steps**:
  1. Navigate to the district inventory management page.
  2. Attempt to update an inventory item with a negative quantity exceeding the available stock.
  3. Submit the form.
- **Expected Outcome**:
  - Inventory update is rejected.
  - An error message is displayed explaining the issue.
  - No changes are made to the district inventory.

## Test Scenario 7: User Logging in with Invalid Credentials
- **Objective**: Verify that users cannot log in with invalid credentials.
- **Preconditions**:
  - User has an existing account.
- **Steps**:
  1. Navigate to the login page.
  2. Enter an incorrect username or password.
  3. Click the "Login" button.
- **Expected Outcome**:
  - Login is rejected.
  - An error message is displayed: "Invalid username or password."
  - User remains on the login page.

## Test Scenario 8: Admin Viewing Dashboard
- **Objective**: Verify that the admin dashboard displays accurate system-wide data.
- **Preconditions**:
  - User is logged in as an admin.
- **Steps**:
  1. Navigate to the admin dashboard.
  2. Observe the displayed data (total requests, pending requests, inventory status, etc.).
- **Expected Outcome**:
  - The dashboard displays up-to-date and accurate data.
  - Admin can navigate to individual district details from the dashboard.

## Test Scenario 9: Field Volunteer Resolving a Request with Insufficient Inventory
- **Objective**: Verify that resolving a request fails if the district inventory is insufficient.
- **Preconditions**:
  - User is logged in as a field volunteer.
  - District inventory does not have enough stock for the request.
- **Steps**:
  1. Navigate to the district details page.
  2. Locate a pending request in the request list.
  3. Click the "Resolve" button next to the request.
- **Expected Outcome**:
  - Request resolution fails.
  - An error message is displayed: "Insufficient inventory to resolve the request."
  - No changes are made to the request or the inventory.

