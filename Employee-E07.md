# Employee Epic Documentation

## Overview

The Employee epic focuses on empowering employees to perform various operations related to products and categories within the system. This includes creating, viewing, updating, and deleting products and categories. Additionally, the system handles pending operations initiated by employees, requiring approval from administrators.

## F01: Create Product

### Objective

Employees can create new products within the system.

### Endpoint

- **Method:** POST
- **Path:** `/api/product`

### Request Body

```json
{
  "title": "Product Title",
  "price": 100,
  "description": "Product Description",
  "category": "electronics/categoryId",
  "image": "https://example.com/image.jpg",
  "rating": {
    "rate": 4.5,
    "count": 100
  },
  "inventory": {
    "total": 50,
    "available": 25
  }
}
```

### Response Body

```json
{
  "message": "Product created successfully",
  "productId": "generatedProductId"
}
```

### Description
The employee can create a new product by providing all necessary details in the request body. Upon successful creation, the system generates a unique product ID.

## F02: View Products
### Objective
Employees can view all products available in the system.

### Endpoint

- Method: GET
- Path: /api/product
- Request Parameters : N/A
```
{
  "products": [
    {
      "productId": "1234",
      "title": "Product Title",
      "price": 100,
      "description": "Product Description",
      "category": "electronics/categoryId",
      "image": "https://example.com/image.jpg",
      "rating": {
        "rate": 4.5,
        "count": 100
      },
      "inventory": {
        "total": 50,
        "available": 25
      }
    },
    ...
  ]
}
```
### Description
The response body contains a list of all products available in the system, along with their details.

## F03: Update Product
###Objective
Employees can update existing products within the system.

- Endpoint
- Method: PUT
- Path: /api/product
```
{
  "id": "1234",
  "title": "Updated Product Title",
  "price": 120,
  "description": "Updated Product Description",
  "category": "electronics/categoryId",
  "image": "https://example.com/updated-image.jpg",
  "rating": {
    "rate": 4.7,
    "count": 120
  },
  "inventory": {
    "total": 60,
    "available": 35
  }
}
```
### Response Body : 
```
{
  "message": "Product updated successfully"
}
```
### Description
Employees can update an existing product by providing the product ID along with the updated details in the request body.

## F04: Delete Product
### Objective
Employees can delete existing products within the system.

Endpoint
- Method: DELETE
- Path: /api/product

### Request Body
```
{
  "id": "1234"
}
```
###Response Body
```
{
  "message": "Product deleted successfully"
}
```
### Description
Employees can delete a product by providing its ID in the request body.

## F05: Create Category
### Objective
Employees can create new categories within the system.

Endpoint
- Method: POST
- Path: /api/category

### Request Body
```
{
  "name": "Category Name"
}
```
### Response Body : 
```
{
  "message": "Category created successfully",
  "categoryId": "generatedCategoryId"
}
```
### Description
Employees can create a new category by providing its name in the request body. Upon successful creation, the system generates a unique category ID.

## F06: View Category
### Objective
Employees can view all categories available in the system.

Endpoint
- Method: GET
- Path: /api/category
- Request Parameters
N/A

### Response Body
```
{
  "categories": [
    {
      "categoryId": "1234",
      "name": "Category Name"
    },
    ...
  ]
}
```
### Description
The response body contains a list of all categories available in the system, along with their IDs.

## F07: Update Category
### Objective
Employees can update existing categories within the system.

Endpoint
- Method: PUT
- Path: /api/category

### Request Body
```
{
  "id": "1234",
  "name": "Updated Category Name"
}
```
### Response Body 
```
{
  "message": "Category updated successfully"
}
```
### Description
Employees can update an existing category by providing its ID along with the updated name in the request body.

## F08: Delete Category
### Objective
Employees can delete existing categories within the system.

Endpoint
- Method: DELETE
- Path: /api/category

### Request Body
```
{
  "id": "1234"
}
```
### Response Body
```
{
  "message": "Category deleted successfully"
}

```
### Description
Employees can delete a category by providing its ID in the request body.

## Pending Operations
Employees' operations on products and categories result in pending status until approved by administrators. This ensures proper authorization and control over system changes.
