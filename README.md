# Task Management Application

A RESTful Task Management application built with Java and Spring Boot, featuring JWT authentication and role-based access control.

## Features

- User registration and authentication (JWT-based)
- Role-based access control (USER and ADMIN roles)
- CRUD operations for tasks
- Input validation
- Global exception handling
- MySQL database integration

## Technologies Used

- Java 25.0.1
- Spring Boot 4.0.1
- Spring Security
- Spring Data JPA
- MySQL 8.0.42
- JWT (JSON Web Tokens)
- Lombok
- Maven

## Prerequisites

- JDK 17 or higher
- Maven 3.6+
- MySQL 8.0+

## Database Setup

1. **Install MySQL** (if not already installed)
   - Download from [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/)
   - Or install via package manager:
```bash
     # Ubuntu/Debian
     sudo apt-get install mysql-server
     
     # macOS (using Homebrew)
     brew install mysql
     
     # Windows
     # Use MySQL Installer from official website
```

2. **Create the database:**
```bash
   # Login to MySQL
   mysql -u root -p
```
   
   Then run:
```sql
   CREATE DATABASE taskdb;
   EXIT;
```

3. **Update database credentials:**
   
   Edit `src/main/resources/application.properties`:
```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/taskmanagementdb?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
   spring.datasource.username=root
   spring.datasource.password=your_mysql_password
```

## Running the Application

1. Clone the repository
2. Navigate to the project directory
3. Make sure MySQL is running:
```bash
   # Check MySQL status
   sudo service mysql status  # Linux
   brew services list         # macOS
```

4. Run the application:
```bash
   mvn clean install
   mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## Database Schema

The application will automatically create the following tables:

### users
| Column   | Type         | Constraints                    |
|----------|--------------|--------------------------------|
| id       | BIGINT       | PRIMARY KEY, AUTO_INCREMENT    |
| username | VARCHAR(255) | NOT NULL, UNIQUE               |
| email    | VARCHAR(255) | NOT NULL, UNIQUE               |
| password | VARCHAR(255) | NOT NULL                       |
| role     | VARCHAR(255) | NOT NULL                       |

### tasks
| Column      | Type         | Constraints                    |
|-------------|--------------|--------------------------------|
| id          | BIGINT       | PRIMARY KEY, AUTO_INCREMENT    |
| title       | VARCHAR(255) | NOT NULL                       |
| description | TEXT         | NULL                           |
| created_at  | DATETIME     | NOT NULL                       |
| updated_at  | DATETIME     | NOT NULL                       |

## API Documentation

### Authentication Endpoints

#### Register a new user
```http
POST /auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "USER"
}
```

**Response (201 Created):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "john_doe",
  "email": "john@example.com",
  "role": "USER"
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "usernameOrEmail": "john_doe",
  "password": "password123"
}
```

**Response (200 OK):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "john_doe",
  "email": "john@example.com",
  "role": "USER"
}
```

### Task Endpoints

**Note:** All task endpoints require authentication. Include the JWT token in the Authorization header:
```
Authorization: Bearer <your_token_here>
```

#### Create a task
```http
POST /api/tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "createdAt": "2026-01-16T10:30:00",
  "updatedAt": "2026-01-16T10:30:00"
}
```

#### Get all tasks
```http
GET /api/tasks
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "title": "Complete project documentation",
    "description": "Write comprehensive API documentation",
    "createdAt": "2026-01-16T10:30:00",
    "updatedAt": "2026-01-16T10:30:00"
  }
]
```

#### Get task by ID
```http
GET /api/tasks/{id}
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "id": 1,
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "createdAt": "2026-01-16T10:30:00",
  "updatedAt": "2026-01-16T10:30:00"
}
```

#### Update a task
```http
PUT /api/tasks/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Updated title",
  "description": "Updated description"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "title": "Updated title",
  "description": "Updated description",
  "createdAt": "2026-01-16T10:30:00",
  "updatedAt": "2026-01-16T10:35:00"
}
```

#### Delete a task (ADMIN only)
```http
DELETE /api/tasks/{id}
Authorization: Bearer <token>
```

**Response (204 No Content)**

## Role-Based Access Control

| Action      | USER | ADMIN |
|-------------|------|-------|
| Create Task | ✓    | ✓     |
| Update Task | ✓    | ✓     |
| Delete Task | ✗    | ✓     |
| View Tasks  | ✓    | ✓     |

## Error Responses

### 400 Bad Request
```json
{
  "timestamp": "2026-01-16T10:30:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Username is already taken",
  "path": "/auth/register"
}
```

### 401 Unauthorized
```json
{
  "timestamp": "2026-01-16T10:30:00",
  "status": 401,
  "error": "Unauthorized",
  "message": "Invalid username or password",
  "path": "/auth/login"
}
```

### 403 Forbidden
```json
{
  "timestamp": "2026-01-16T10:30:00",
  "status": 403,
  "error": "Forbidden",
  "message": "You don't have permission to access this resource",
  "path": "/api/tasks/1"
}
```

### 404 Not Found
```json
{
  "timestamp": "2026-01-16T10:30:00",
  "status": 404,
  "error": "Not Found",
  "message": "Task not found with id: 1",
  "path": "/api/tasks/1"
}
```

### 500 Internal Server Error
```json
{
  "timestamp": "2026-01-16T10:30:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "An unexpected error occurred",
  "path": "/api/tasks"
}
```

## Testing with cURL

### 1. Register an Admin User
```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "email": "admin@example.com",
    "password": "admin123",
    "role": "ADMIN"
  }'
```

### 2. Register a Regular User
```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "user1",
    "email": "user1@example.com",
    "password": "user123",
    "role": "USER"
  }'
```

### 3. Login
```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "usernameOrEmail": "admin",
    "password": "admin123"
  }'
```

### 4. Create a Task (replace TOKEN with actual token from login)
```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "My First Task",
    "description": "This is a test task"
  }'
```

### 5. Get All Tasks
```bash
curl -X GET http://localhost:8080/api/tasks \
  -H "Authorization: Bearer TOKEN"
```

### 6. Update a Task
```bash
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "Updated Task Title",
    "description": "Updated description"
  }'
```

### 7. Delete a Task (Admin only)
```bash
curl -X DELETE http://localhost:8080/api/tasks/1 \
  -H "Authorization: Bearer TOKEN"
```

## Testing with Postman

1. **Import Collection:** Create a new collection in Postman
2. **Set Environment Variable:**
   - Create a variable named `baseUrl` with value `http://localhost:8080`
   - Create a variable named `token` (will be set after login)

3. **Register Request:**
   - Method: POST
   - URL: `{{baseUrl}}/auth/register`
   - Body (JSON):
```json
     {
       "username": "admin",
       "email": "admin@example.com",
       "password": "admin123",
       "role": "ADMIN"
     }
```

4. **Login Request:**
   - Method: POST
   - URL: `{{baseUrl}}/auth/login`
   - Body (JSON):
```json
     {
       "usernameOrEmail": "admin",
       "password": "admin123"
     }
```
   - In Tests tab, add:
```javascript
     var jsonData = pm.response.json();
     pm.environment.set("token", jsonData.token);
```

5. **For Protected Endpoints:**
   - Go to Authorization tab
   - Type: Bearer Token
   - Token: `{{token}}`

## Troubleshooting

### MySQL Connection Issues

If you get connection errors:

1. **Check if MySQL is running:**
```bash
   sudo service mysql status
```

2. **Start MySQL if stopped:**
```bash
   sudo service mysql start
```

3. **Verify credentials:**
```bash
   mysql -u root -p
```

4. **Check if database exists:**
```sql
   SHOW DATABASES;
```

### Common Errors

**Error: "Access denied for user"**
- Solution: Update username/password in `application.properties`

**Error: "Unknown database 'taskdb'"**
- Solution: Create the database using `CREATE DATABASE taskdb;`

**Error: "Public Key Retrieval is not allowed"**
- Solution: Already handled in the connection URL with `allowPublicKeyRetrieval=true`

## Project Structure
```
src/main/java/com/taskmanagement/todoapp/
├── controller/          # REST controllers
│   ├── AuthController.java
│   └── TaskController.java
├── dto/                 # Data Transfer Objects
│   ├── RegisterRequest.java
│   ├── LoginRequest.java
│   ├── AuthResponse.java
│   ├── TaskRequest.java
│   ├── TaskResponse.java
│   └── ErrorResponse.java
├── entity/              # JPA entities
│   ├── User.java
│   ├── Role.java
│   └── Task.java
├── exception/           # Custom exceptions and global handler
│   ├── ResourceNotFoundException.java
│   ├── BadRequestException.java
│   └── GlobalExceptionHandler.java
├── repository/          # JPA repositories
│   ├── UserRepository.java
│   └── TaskRepository.java
├── security/            # Security configuration and JWT
│   ├── SecurityConfig.java
│   ├── JwtTokenProvider.java
│   ├── JwtAuthenticationFilter.java
│   └── CustomUserDetailsService.java
└── service/             # Business logic
    ├── AuthService.java
    └── TaskService.java
