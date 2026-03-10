# GraphQL Design — TaskFlow

In addition to REST, I designed GraphQL APIs for the same system.

GraphQL endpoint:
POST /graphql

GraphQL allows client to request only required data instead of full object.

---

## Schema Design

type User {
  id: ID!
  email: String!
  name: String!
  role: String!
}

type Project {
  id: ID!
  name: String!
  tasks: [Task]
}

type Task {
  id: ID!
  title: String!
  description: String
  status: String!
  project: Project!
  comments: [Comment!]!
  createdAt: String!
}
type Comment {
  id: ID!
  content: String!
  task: Task!
  author: User!
  createdAt: String!
}

type Job {
  id: ID!
  type: String!
  status: String!
  resultUrl: String
  createdAt: String!
  updatedAt: String
}

---
## Input Types

input CreateProjectInput {
  name: String!
}

input CreateTaskInput {
  title: String!
  description: String
  projectId: ID!
}

input CreateCommentInput {
  taskId: ID!
  content: String!
}

## Queries

type Query {
  users: [User!]!
  user(id: ID!): User

  projects: [Project!]!
  project(id: ID!): Project

  tasks(status: String, projectId: ID): [Task!]!
  task(id: ID!): Task

  comments(taskId: ID!): [Comment!]!

  job(id: ID!): Job
}
---

## Mutations

type Mutation {

  createProject(input: CreateProjectInput!): Project!
  createTask(input: CreateTaskInput!): Task!
  updateTask(id: ID!, status: String, title: String): Task!
  deleteTask(id: ID!): Boolean!
  createComment(input: CreateCommentInput!): Comment!
}

Example:
query {
  project(id: "123") {
    name
    tasks {
      title
      status
      comments {
        content
      }
    }
  }
}

## Authentication

All GraphQL requests require JWT authentication.

Header:

Authorization: Bearer <token>

The token contains claims such as:

- sub (user id)
- email
- role

Resolvers use the `sub` claim to determine the authenticated user.


Reason I used GraphQL:
GraphQL is useful when frontend needs nested data like:
Project → Tasks → Comments in single request.