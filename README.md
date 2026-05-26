# JiranLike-Task-Management-System

Project Overview:

Build a backend system similar to Jira or other project management tools using Spring Boot. The
system should allow organizations to create projects, manage tasks, assign work to team members,
track progress, and maintain activity history. The objective of this assignment is to design a scalable
backend with clean architecture, proper layering, and enterprisenlevel coding standards. The
application should expose REST APIs that allow teams to collaborate on projects. Each project
contains multiple tasks, and each task can be assigned to users with different statuses and
priorities.


Core Functional Requirements:

• User management module (create users, update user details, fetch user list).
• Project management module where users can create and manage projects.
• Task creation inside a project.
• Assign tasks to specific users.
• Update task status (OPEN, IN_PROGRESS, BLOCKED, DONE).
• Task priority levels (LOW, MEDIUM, HIGH, CRITICAL).
• View tasks by project, user, or status.
• Add comments to tasks.
• Track task activity history.
• Provide APIs to list all tasks assigned to a user.

Advanced Functional Requirements:

• Implement pagination and filtering for task listing APIs.
• Allow searching tasks by keyword.
• Maintain audit history whenever a task is updated.
• Support task due dates and overdue detection.
• Implement project progress calculation based on task completion.
• Provide API endpoints for dashboard metrics such as total tasks, completed tasks, and pending
tasks.


Technical Requirements:

• Use Spring Boot 3 for application development.
• Use Spring Data JPA / Hibernate for database interaction.
• Use MySQL or PostgreSQL as the relational database.
• Implement layered architecture (Controller, Service, Repository).
• Use DTO pattern for API requests and responses.
• Global exception handling using @ControllerAdvice.
• Proper logging using SLF4J / Logback.
• API documentation using Swagger / OpenAPI.
• Input validation using Spring Validation.

Database Entities:

• User (id, name, email, role, created_at).
• Project (id, name, description, created_by, created_at).
• Task (id, title, description, status, priority, assigned_user_id, project_id, due_date).
• TaskComment (id, task_id, user_id, comment_text, created_at).
• TaskActivity (id, task_id, activity_type, old_value, new_value, updated_by, timestamp).

API Examples:

• POST /users – Create a new user
• POST /projects – Create a project
• GET /projects – List all projects
• POST /tasks – Create a new task
• PUT /tasks/{id} – Update task details
• GET /tasks/project/{projectId} – Fetch tasks by project
• GET /tasks/user/{userId} – Fetch tasks assigned to a user
• POST /tasks/{taskId}/comments – Add comment to task

CREATE SPRING BOOT PROJECT by ADDING this Dependencies:

Spring Web
Spring Data JPA
MySQL Driver
Validation
Lombok
Spring Boot DevTools
Springdoc OpenAP

AUTHOR
MOHAN
JAVA DEVELOPER.
