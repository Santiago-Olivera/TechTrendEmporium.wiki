# SuperAdmin

## Overview

The SuperAdmin epic aims to empower administrators with enhanced functionalities to manage and oversee various tasks within the system. In particular, two key features are being introduced: **View Approval Jobs** and **Review Job**. These features provide administrators with the ability to view pending tasks requiring approval and subsequently approve or decline them, ensuring streamlined control over system operations.

## F02: View Approval Jobs

### Objective

As an administrator, the objective is to view all pending jobs that require approval from employees. This facilitates efficient decision-making and task management within the system.

### Endpoint

- **Method:** GET
- **Path:** `/api/jobs`

### Request Parameters

N/A

### Response Body

```json
{
  "jobs": [
    {
      "type": "product",
      "id": 1234,
      "operation": "delete"
    },
    {
      "type": "category",
      "id": 1234,
      "operation": "create"
    }
  ]
}
```

- type: Indicates whether the job pertains to a product or a category.
- id: Unique identifier for the product or category associated with the job.
- operation: Specifies the type of operation requested by the employee (create or delete).

### Description

The response body provides a structured overview of pending jobs, including details such as the type of task, associated identifier, and the operation to be performed. This enables administrators to review pending tasks comprehensively.

## F01: Review Job

### Objective

As an administrator, the objective is to approve or decline pending jobs initiated by employees. This ensures efficient task management and maintains the integrity of the system.

### Endpoint

- **Method:** POST
- **Path:** `/api/reviewJob`

### Query Parameters

- **type (String):** Identifies the type of job to be reviewed (category or product).

### Request Body

```json
{
  "id": 12345,
  "operation": "create/delete",
  "action": "approve/decline"
}
```

- id: Unique identifier for the product or category
- operation: Specifies the type of operation requested by the employee (create or delete)
- action: Indicates whether the job is to be approved or declined by the administrator.

```
{
  "message": "Success Approval"
}
```
message: Indicates the success of the approval process.

## Description

Upon receiving a review request, administrators can utilize the provided parameters to make informed decisions regarding job approval or decline. The response message confirms the successful execution of the approval process, ensuring seamless task management within the system.