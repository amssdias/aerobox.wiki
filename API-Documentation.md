## 📖 Introduction

The Aerobox API is built using Django REST Framework (DRF) to provide a robust backend for user authentication and file management.

### Base URL
- **Development:** http://127.0.0.1:8000/api/
- **Production:** ...

## 🔧 General Guidelines

= **Authentication:** All endpoints, unless stated otherwise, require token-based authentication (e.g., DRF's Token Authentication or JWT). Include the Authorization header in your requests:
```http
Authorization: Token <your-token>
```

- **Content Type:** Use `application/json` for all requests unless uploading files.
- **Error Responses:** All error messages follow the structure:
```json
{
  "error": "Detailed error message"
}
```

## 👤 Users App

### Base URL
`api/users/`

### 🛠️ Authentication

1. Login User

- **Endpoint:** POST `api/users/login/`
- **Description:** Authenticates a user and provides a token for future requests.
- **Request Body:**
```json
{
    "username": "user",
    "password": "mypassword"
}
```

2. Logout User (TODO)

- **Endpoint:** POST `api/users/logout/`
- **Description:** Invalidates the current token.
- **Headers:**
http
```
Authorization: Token <your-token>
```

### 👥 User Management

1. Create User

- **Endpoint:** POST `api/users/`
- **Description:** Creates a new user account.
- **Request Body:**
```json
{
    "username": "user",
    "email": "email@host.com",
    "password": "userpassword",
    "password2": "userpassword"
}
```

- **Response:**
```json
{
  "id": 1,
  "username": "newuser",
  "email": "email@example.com"
}
```

## ☁️ Cloud Storage App

### Base URL

`api/cloud/`

### 🛠️ Presigned URLs

Get Presigned Upload URL

- **Endpoint:** GET `api/cloud/get_s3_presigned_url/`
- **Description:** Retrieves a presigned URL for uploading files directly to cloud storage.
- **Headers:**
```http
Authorization: Token <your-token>
```
- **Request Body**:
```json
{
    "file_name": "test.png"
}
```
- **Response:**
```json
{
    "presigned-url": "<amazon-url>"
}
```
