# Dynamic Authentication
The Dynamic Authentication epic focuses on implementing authentication and authorization functionalities within the project. This epic consists of four features, each catering to different user roles and actions.

## Feature 01: Sign Up Administrator
Endpoint: /api/admin/auth
Administrators can create new users through this endpoint.
The system validates the uniqueness of user credentials.
Authentication is required for administrators, achieved through a bearer token.
Only users with a valid administrator role can access this functionality.
Normal users attempting to create new users are denied access.

## Feature 02: Sign Up Shopper
Endpoint: /api/auth
Shoppers can register on the platform and login through this endpoint.
User authentication is handled via bearer token.
The system validates the uniqueness of usernames and emails during registration.

## Feature 03: Login
Endpoint: /api/login
Registered users can log in to the platform successfully using this endpoint.
The system prevents multiple sessions for a single user.
Various validations are implemented, such as checking if the user is already logged in.

## Feature 04: Logout User
Endpoint: /api/logout
Allows users to log out of their current session.
Upon successful logout, the endpoint returns a status of OK.

## Implementation Details

Technology Stack
- Spring Security with JWT (JSON Web Tokens) is utilized for authentication and authorization.
- Spring Boot provides the framework for developing RESTful APIs.
- Bearer token authentication is employed to secure API endpoints.

Backend Implementation
Each feature is implemented as a separate API endpoint, following RESTful principles.
Role-based access control is enforced to ensure that only authorized users can perform specific actions.
Input validation is implemented to prevent duplicate entries and ensure data integrity.

Conclusion
The Dynamic Authentication epic enhances the security and user experience by providing robust authentication and authorization mechanisms. Features such as user registration, login, logout, and user creation by administrators are seamlessly integrated into the platform, ensuring a smooth and secure user experience. By leveraging Spring Security with JWT and adhering to RESTful API principles, we ensure that our authentication system is reliable, scalable, and flexible for future enhancements.