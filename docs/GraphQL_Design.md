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
  comments: [Comment]
}

type Comment {
  id: ID!
  content: String!
}

---

## Queries

type Query {
  users: [User]
  user(id: ID!): User
  tasks(status: String): [Task]
}

---

## Mutations

type Mutation {
  createUser(email: String!, name: String!): Boolean
  createTask(title: String!, projectId: ID!): Task
}

Reason I used GraphQL:

GraphQL is useful when frontend needs nested data like:
Project → Tasks → Comments in single request.