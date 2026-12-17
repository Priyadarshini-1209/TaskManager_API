# Task Manager REST API

A RESTful Task Management API built using Django and Django REST Framework.

## Features

- User registration and login
- Token-based authentication
- Secure password hashing
- Create, read, update and delete tasks
- Users can access only their own tasks
- Input validation and proper HTTP status codes
- SQLite database

## Technologies Used

- Python 3.12
- Django
- Django REST Framework
- SQLite
- Postman

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Priyadarshini-1209/TaskManager_API
cd TaskManager_API
```

2. Create and activate virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run database migrations:

```bash
python manage.py migrate
```

5. Start the development server:

```bash
python manage.py runserver
```

API base URL:

`http://127.0.0.1:8000/api/`

## API Endpoints

### 1. User Registration

- Method: POST
- Endpoint: `/api/register/`

Request body:

```json
{
  "username": "priya",
  "email": "priya@gmail.com",
  "password": "YourStrongPassword"
}
```

Success response: `201 Created`

Returns user information and an authentication token.

### 2. User Login

- Method: POST
- Endpoint: `/api/login/`

Request body:

```json
{
  "username": "priya",
  "password": "YourStrongPassword"
}
```

Success response: `200 OK`

Returns a login token.

### 3. Create Task

- Method: POST
- Endpoint: `/api/tasks/`
- Authentication: Required

Request body:

```json
{
  "title": "Complete assignment",
  "description": "Finish the REST API assignment",
  "completed": false
}
```

Success response: `201 Created`

### 4. View All Tasks

- Method: GET
- Endpoint: `/api/tasks/`
- Authentication: Required

Success response: `200 OK`

Returns tasks belonging to the authenticated user.

### 5. View a Single Task

- Method: GET
- Endpoint: `/api/tasks/{id}/`
- Authentication: Required

Success response: `200 OK`

### 6. Update Task

- Method: PUT or PATCH
- Endpoint: `/api/tasks/{id}/`
- Authentication: Required

Example request body:

```json
{
  "title": "Updated task",
  "description": "Updated description",
  "completed": true
}
```

Success response: `200 OK`

### 7. Delete Task

- Method: DELETE
- Endpoint: `/api/tasks/{id}/`
- Authentication: Required

Success response: `204 No Content`

## Authentication

Protected endpoints require a token in the request header:

```text
Authorization: Token YOUR_AUTH_TOKEN
```

## HTTP Status Codes

| Status | Description |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Resource deleted |
| 400 | Invalid input |
| 401 | Authentication required or invalid credentials |
| 404 | Resource not found |

## Testing

The API endpoints were tested using Postman, including registration, login, CRUD operations, authentication, invalid input validation and missing-resource handling.

## Database

SQLite is used as the database. The database file is generated locally through Django migrations.

## Author

Priyadarshini R

## License

This project is developed for educational and internship purposes.