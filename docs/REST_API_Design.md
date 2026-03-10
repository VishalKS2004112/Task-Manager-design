REST API Design — TaskFlow
1. Introduction

In this project, I designed the backend API structure for a task management system called TaskFlow.
TaskFlow is a simple platform where users can create tasks, manage them, and collaborate through comments.

The goal of this project is not to implement the backend code, but to design how the backend APIs would work if the system were developed.
The APIs are designed using REST principles, which means the system uses standard HTTP methods to interact with resources.

Common HTTP methods used in this project include:
GET – retrieve data
POST – create new data
PUT – update existing data
PATCH – partially update data
DELETE – remove data

All APIs follow a common base URL:
/api/v1
Example:
http://localhost:5432/api/v1/tasks

The v1 represents the API version.
Using versioning ensures that if the API changes in the future, a new version like /api/v2 can be introduced without breaking existing applications.

2. System Resources
Before designing the APIs, I first identified the main resources in the system.
Resources represent the main entities that would normally be stored in the database and managed by the backend.

In the TaskFlow system, the main resources are:
Users
Projects
Tasks
Comments
Jobs

Each of these resources represents an important part of the application.

Explanation of Resources
Users
Users are the people who use the TaskFlow application.
They can create projects, manage tasks, and participate in discussions through comments.

Projects
Projects help organize work into groups.
Each project can contain multiple tasks related to a specific goal or activity.

Tasks
Tasks represent individual units of work that need to be completed within a project.

Each task usually contains information such as:

title
description
status
assigned user
creation date
Comments

Comments allow users to discuss tasks and collaborate with other team members.

Each comment belongs to a specific task.
Jobs
Jobs represent long-running background operations such as exporting project data or generating reports.

Resource Relationships
The resources in the system are connected to each other in the following way:

User
  └── Projects
        └── Tasks
              └── Comments

Explanation of the relationships:
A user can create multiple projects
Each project can contain multiple tasks
Each task can have multiple comments
Jobs are used to track background processes related to projects or tasks
These relationships helped guide the design of the API endpoints used in the system.

3. How APIs Are Designed in This Project
In this project, the APIs are designed and documented, rather than implemented in backend code.
To clearly demonstrate how the APIs work, the design is presented in three main components.

1. REST API Documentation
This file explains:
API endpoints
request formats
response formats
where the APIs are used in the system
This document helps developers understand the structure and purpose of each API.

2. OpenAPI Specification (Swagger)
This file contains a formal API specification using the OpenAPI standard.
It can be used with tools like Swagger UI to:
automatically generate API documentation
visualize all endpoints
test APIs directly from the browser

3. Postman API Collection
File location:
postman/TaskFlow.postman_collection.json
This file contains all API requests in Postman format.
It allows developers to:
test APIs easily
send requests
inspect responses
Together, these files show:
how the APIs are designed
how they can be tested
how they connect to the overall system

4. Authentication APIs
Authentication APIs allow users to register and log in to the system.
Register User
Endpoint
POST /api/v1/auth/register
Purpose
This API creates a new user account.

Request Example

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password@123"
}

Response
201 Created
Where this API is used
This API is used when a new user signs up for the TaskFlow application.

Login User
Endpoint
POST /api/v1/auth/login
Request Example

{
  "email": "john@example.com",
  "password": "Password@123"
}

Response Example

{
  "token": "jwt-access-token"
}

The response returns a JWT token, which is used to authenticate future requests.
Technology used
JSON Web Token (JWT)
Where this API is used
When a user logs into the system.
After login, the token is included in requests like this:

Authorization: Bearer <token>
This ensures only authenticated users can access protected APIs.

5. User APIs
User APIs allow administrators to manage users in the system.
List User
Endpoint
GET /api/v1/users

Response Example

[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
]

Where this API is used
This API is used in the admin dashboard to display all registered users.

Create User
Endpoint
POST /api/v1/users
Request Example

{
  "name": "Jane Smith",
  "email": "jane@example.com"
}

Response
201 Created
This API allows administrators to create new users.

6. Task APIs
Tasks are the main resource in the TaskFlow system.
Users interact with tasks to organize and track their work.
Create Task
Endpoint
POST /api/v1/tasks

Request Example

{
  "title": "Finish API design",
  "description": "Design REST API documentation",
  "status": "OPEN"
}

Response Example

{
  "id": 10,
  "title": "Finish API design",
  "status": "OPEN"
}

Where it is used
This API is used when a user creates a new task from the dashboard.
List Tasks
Endpoint
GET /api/v1/tasks

Example Response

[
  {
    "id": 10,
    "title": "Finish API design",
    "status": "OPEN"
  }
]

Where it is used
This API is used on the task dashboard to display all tasks created by a user.

Update Task
Endpoint
PUT /api/v1/tasks/{id}
This API replaces the entire task resource with updated information.

Delete Task
Endpoint
DELETE /api/v1/tasks/{id}

Response
204 No Content

Where it is used
This API is used when a user deletes a task from the system.

7. Nested Resource — Comments

Each task can contain multiple comments.
Because comments belong to tasks, they are designed as nested resources.

Get Comments
GET /api/v1/tasks/{taskId}/comments

Returns all comments related to a task.

Create Comment
POST /api/v1/tasks/{taskId}/comments

Example Request

{
  "message": "This task needs review"
}

Where it is used
This API is used when users add discussion comments to a task.

8. Long-Running Job API
Some operations in real systems may take a long time.
For example:
exporting large reports
generating analytics data
To handle such cases, a job system is designed.

Start Export Job

Endpoint
POST /api/v1/projects/{id}/export

Response
202 Accepted

This means the request has been accepted and is being processed asynchronously.

Check Job Status
Endpoint
GET /api/v1/jobs/{jobId}
Example Response

{
  "jobId": 45,
  "status": "completed"
}

This allows the client application to check whether the job has finished.

9. HTTP Status Codes
The API uses standard HTTP status codes to communicate results clearly.
Code	Meaning
200	Successful request
201	Resource created
202	Request accepted for processing
204	No content
400	Bad request
401	Unauthorized
403	Forbidden
404	Resource not found
409	Conflict

Using proper status codes helps developers quickly understand the result of an API request.

10. API Versioning Strategy
The APIs use URL-based versioning.

Base URL:
/api/v1
Example endpoints:

/api/v1/users
/api/v1/tasks
/api/v1/jobs

If the API evolves in the future, a new version can be created:
/api/v2

This prevents existing applications from breaking when the API changes.

11. OpenAPI (Swagger) Specification

The APIs in this project are formally described using the OpenAPI specification.
The tool used for visualization and testing is Swagger.
Swagger provides an interface where developers can:
view all available endpoints
see request and response formats
test APIs directly from the browser
Example APIs visible in Swagger:

GET     /api/v1/users
POST    /api/v1/users
GET     /api/v1/tasks
POST    /api/v1/tasks
DELETE  /api/v1/tasks/{id}
GET     /api/v1/jobs/{jobId}
o
12. How APIs Connect to the Whole Project
The APIs act as the communication layer between the frontend application and the backend system.
The architecture of the project works like this:

Frontend (Client)
        ↓
REST API Endpoints
        ↓
Authentication (JWT)
        ↓
Business Logic
        ↓
Database