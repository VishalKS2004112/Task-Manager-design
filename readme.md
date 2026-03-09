Overview

In this project, I designed a simple backend system for a Task Manager application.
The goal was to focus on how the backend would be structured, rather than implementing the full application.

The system allows users to create tasks, add comments, and manage their tasks. I also included examples of different API styles and infrastructure setup to show how the backend could be organized in a real project.

What I Did
For this assignment, I designed several parts of a backend system:
A REST API structure for common operations like creating and updating tasks
A GraphQL schema to show how flexible queries could work
gRPC service definitions to demonstrate service-to-service communication
A PostgreSQL database schema with tables and relationships
A JWT authentication strategy
A Docker setup to run the database locally
A Postman collection to demonstrate how the APIs could be tested
An OpenAPI specifiation for documenting the REST endpoints
The idea was to show how different backend components fit together.

System Features
The designed system supports basic features such as:
Creating and managing tasks
Adding comments on tasks
Viewing and searching tasks
Exporting tasks (as an example of a longer running job)

Basic user authentication
These features help demonstrate common backend patterns like CRUD operations, relationships between entities, and API design.

Database
The system uses PostgreSQL as the database.

The main tables include:
Users
Projects
Tasks
Comments
Jobs

API Design
I designed the backend with multiple API approaches to demonstrate different styles of communication.

REST API
Standard HTTP endpoints
CRUD operations for tasks and comments
Filtering and searching
Nested resources

GraphQL
Allows clients to request only the fields they need
Supports queries and mutations for tasks and comments

gRPC
Demonstrates how internal services could communicate efficiently using RPC.

Authentication
Authentication is handled using JWT (JSON Web Tokens).
The token contains basic user information such as the user ID and role, and it is sent in the Authorization header when making requests to protected endpoints.

Docker Setup
A Docker configuration is included to run PostgreSQL locally.
When the container starts:
the database is created
tables are initialized
sample data can be inserted if needed
This makes it easy to run the database without installing PostgreSQL manually.

Testing

A Postman collection is included with example API requests.
This helps demonstrate how the endpoints would be tested and used.