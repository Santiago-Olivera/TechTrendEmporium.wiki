## Purchases Management

The Purchases Management feature allows admin and employee users to manage purchases, including viewing all purchases, retrieving purchases by user ID, and updating purchase statuses. This documentation outlines the functionality of the Purchases Management feature and the endpoints associated with it.

### Purchases Endpoints

#### Retrieving All Purchases
**GET /api/employee/purchases/all**

This endpoint allows admin and employee users to retrieve a list of all purchases.

#### Retrieving Purchases by User ID
**GET /api/employee/purchases**

This endpoint allows admin and employee users to retrieve purchases for a specific user by providing the user ID in the request body.

#### Updating Purchase Status
**POST /api/employee/purchases**

This endpoint allows admin and employee users to update the status of a purchase by providing the sale ID and the new status in the request body. The employee role is restricted to only update the status to `TO_SEND`, while the admin role can update the status to any of the following:
- `APPROVED`: Purchase has been approved.
- `TO_SEND`: Purchase is ready to be sent.
- `SENT`: Purchase has been sent.
- `CLOSED`: Purchase is closed.

**Request Body:**
```json
{
  "sale_id": 123,
  "status": "TO_SEND"
}
```
### Implementation Details

#### PurchasesService

The `PurchasesService` class provides methods for retrieving all purchases, retrieving purchases by user ID, and updating purchase statuses.

- `getAllPurchases()`: Retrieves a list of all purchases from the database.
- `getPurchasesByUserId(Long userId)`: Retrieves purchases for a specific user by user ID.
- `updatePurchaseStatus(Long saleId, String status)`: Updates the status of a purchase by sale ID.

#### PurchaseController

The `PurchaseController` class defines REST endpoints for managing purchases.

- `getAllPurchases()`: Handles the `GET /api/employee/purchases/all` endpoint to retrieve all purchases.
- `getPurchasesByUserId(PurchaseRequest request)`: Handles the `GET /api/employee/purchases` endpoint to retrieve purchases by user ID.
- `updatePurchaseStatus(PurchaseRequest request)`: Handles the `POST /api/employee/purchases` endpoint to update purchase statuses.

### Authorization

Only admin and employee users have access to the Purchases Management feature. Regular shoppers do not have permission to manage purchases.

### Conclusion

The Purchases Management feature allows admin and employee users to view and manage purchases. By providing endpoints for retrieving all purchases, retrieving purchases by user ID, and updating purchase statuses, the feature enhances the user experience and promotes efficient management of purchases.
