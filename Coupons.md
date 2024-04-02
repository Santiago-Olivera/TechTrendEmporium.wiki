## Coupons Management

The Coupons Management feature allows the admin to create and delete coupons that users can apply to their orders for discounts. This documentation outlines the functionality of the Coupons Management feature and the endpoints associated with it.

### Coupons Endpoints

#### Adding a Coupon
**POST /api/admin/coupon/add**

This endpoint allows the admin to add a new coupon with a name and a discount percentage. If the coupon already exists, it will return an error message.

#### Deleting a Coupon
**DELETE /api/admin/coupon/delete**

This endpoint allows the admin to delete an existing coupon by its name. If the coupon does not exist, it will return an error message.

#### Retrieving All Coupons
**GET /api/admin/coupon/all**

This endpoint allows the admin to retrieve a list of all coupons.

### Implementation Details

#### CouponService

The `CouponService` class provides methods for adding, deleting, and retrieving coupons from the database.

- `addCoupon(String name, Integer discount)`: Adds a new coupon to the database with the specified name and discount percentage.
- `deleteCoupon(String name)`: Deletes an existing coupon from the database by its name.
- `existsCoupon(String name)`: Checks if a coupon with the given name already exists in the database.
- `getCoupons()`: Retrieves a list of all coupons from the database.

#### CouponController

The `CouponController` class defines REST endpoints for managing coupons.

- `addCoupon(AddCouponRequest request)`: Handles the `POST /api/admin/coupon/add` endpoint to add a new coupon.
- `deleteCoupon(DeleteCouponRequest request)`: Handles the `DELETE /api/admin/coupon/delete` endpoint to delete an existing coupon.
- `getCoupons()`: Handles the `GET /api/admin/coupon/all` endpoint to retrieve all coupons.

### Authorization

Only the admin user has access to the Coupons Management feature. Other users, including regular shoppers, cannot add or delete coupons.

### Conclusion

The Coupons Management feature allows the admin to create and manage coupons for discounts. By providing endpoints for adding, deleting, and retrieving coupons, the feature enhances the user experience and promotes customer loyalty.
