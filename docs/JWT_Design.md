JWT Authentication Design — TaskFlow
1. Introduction
In the TaskFlow system, authentication is designed using JSON Web Tokens (JWT).
JWT is used to verify the identity of users and ensure that only authorized users can access protected APIs. Instead of storing user sessions on the server, the authentication data is stored inside a signed token that the client sends with every request.
This approach makes the system stateless, scalable, and suitable for REST APIs.

2. JWT Configuration
The JWT tokens used have the following configuration:

Algorithm: HS256
The token is signed using a secret key stored on the server.

Token Expiry: 1 hour
After one hour, the user must log in again to obtain a new token.

This helps improve security by limiting how long a token remains valid.

3. JWT Token Structure
Each JWT token contains several claims that store information about the authenticated user.

Claim	  Description
sub	User  ID
email	  User email
role	  User role (admin or user)
iat	      Token issued time
exp	      Token expiration time

Example token payload:
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "john@example.com",
  "role": "user",
  "iat": 1710000000,
  "exp": 1710003600
}
These claims allow the server to identify and authorize the user making the request.

4. JWT Generation
JWT tokens are generated when a user logs into the system.

Login API
POST /api/v1/auth/login
Example request:

{
  "email": "john@example.com",
  "password": "Password@123"
}
If the credentials are valid, the server returns a JWT token:
{
  "token": "jwt-access-token"
}

The client application (frontend or Postman) stores this token for future API requests.

5. Using JWT in API Requests
After login, the token must be included in the Authorization header when calling protected APIs.

Example:
Authorization: Bearer <token>
Example API request:
GET /api/v1/tasks
Authorization: Bearer <token>

The server verifies the token before returning the requested data.