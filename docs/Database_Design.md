# Database Design — TaskFlow

## 1. Database Choice

For this system, I used **PostgreSQL** as the database.

PostgreSQL is a reliable and widely used relational database. It supports complex queries, good performance, and strong data consistency, which makes it suitable for backend systems.

---

## 2. Normalization

The database tables are designed using **Third Normal Form (3NF)**.

Normalization helps in:

* Reducing data duplication
* Keeping the database organized
* Making updates easier and safer

For example, user information is stored only in the **users** table instead of being repeated in multiple tables.

---

## 3. Primary Keys

All tables use **UUIDs (Universally Unique Identifiers)** as their primary keys.

Example:

```
550e8400-e29b-41d4-a716-446655440000
```

UUIDs are useful because:

* They are globally unique
* They work well in distributed systems
* They are harder to guess compared to incremental IDs

---

# 4. Tables in the System

The system contains five main tables.

## 4.1 Users Table

This table stores information about the users of the system.

Fields:

* `id` – Unique identifier for each user
* `email` – User email address (must be unique)
* `password_hash` – Encrypted password
* `name` – User's name
* `role` – User role (for example: ADMIN or USER)

---

## 4.2 Projects Table

This table stores projects created by users.

Fields:

* `id` – Unique project ID
* `name` – Name of the project
* `owner_id` – ID of the user who owns the project

`owner_id` is a **foreign key** that references `users.id`.

This means each project belongs to a specific user.

---

## 4.3 Tasks Table

This table stores tasks that belong to projects.

Fields:

* `id` – Unique task ID
* `title` – Task title
* `description` – Task description
* `status` – Current status of the task
* `project_id` – The project this task belongs to

`project_id` is a **foreign key** referencing `projects.id`.

Example task statuses:

* OPEN
* IN_PROGRESS
* DONE

---

## 4.4 Comments Table

This table stores comments related to tasks.

Fields:

* `id` – Unique comment ID
* `content` – Comment text
* `task_id` – The task this comment belongs to

`task_id` references `tasks.id`.

Each task can have multiple comments.

---

## 4.5 Jobs Table

This table is used for **background jobs or long-running processes**.

For example, exporting a large set of project data.

Fields:

* `id` – Unique job ID
* `status` – Current job status
* `created_at` – Time when the job was created

---

# 5. Relationships Between Tables

The database follows a clear relationship structure.

* One **User** can create many **Projects**
* One **Project** can contain many **Tasks**
* One **Task** can contain many **Comments**

Structure:

```
User
 └── Projects
      └── Tasks
           └── Comments
```

This design keeps the data well organized and easy to manage.

---

# 6. Indexing Strategy

To improve database performance, indexes are added on columns that are frequently used in search and filtering operations.

Indexes are created on:

* `tasks.status`
* `tasks.project_id`
* `comments.task_id`

## Why Indexes Are Used

Indexes help the database find data faster.

Without an index, the database must scan every row in a table to find the matching records. This process is called a **full table scan**, and it becomes slow when the table contains a large amount of data.

An index works similarly to the **index at the end of a book**. Instead of reading the entire book to find a topic, you can check the index and go directly to the page that contains the information.

## Example

If the system runs a query like:

```
SELECT * FROM tasks WHERE status = 'OPEN';
```

Without an index, the database would check every task in the table.

With an index on `status`, the database can quickly locate only the rows where the status is `OPEN`.

## Why These Columns Were Indexed

**tasks.status**

This column is used when filtering tasks by their status, such as retrieving all tasks that are OPEN or IN_PROGRESS.

**tasks.project_id**

This column is used when listing all tasks that belong to a particular project.

**comments.task_id**

This column is used when retrieving comments for a specific task.

Since these columns are frequently used in queries, indexing them improves query performance.

## Trade-off

Indexes make read operations faster, but they slightly slow down write operations such as `INSERT`, `UPDATE`, and `DELETE`, because the index also needs to be updated.

However, the benefit of faster search and filtering makes indexes very useful for this system.

---

# 7. Summary

The database design focuses on:

* Clear table relationships
* Proper normalization
* Use of UUIDs for scalability
* Indexes for better performance

This structure ensures the system can handle data efficiently as it grows.
