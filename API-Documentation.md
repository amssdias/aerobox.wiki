## 📖 Introduction

The Aerobox API is built using Django REST Framework (DRF) to provide a robust backend for user authentication and file management.

### Base URL
- **Development:** http://127.0.0.1:8000/api/
- **Production:** ...

## 🔧 General Guidelines

- **Authentication:** All endpoints, unless stated otherwise, require token-based authentication (e.g., DRF's Token Authentication or JWT). Include the Authorization header in your requests:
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

#### Login User

- **Endpoint:** POST `api/users/login/`
- **Description:** Authenticates a user and provides a token for future requests.
##### **Request Body:**
```json
{
    "username": "user",
    "password": "mypassword"
}
```
---
#### Logout User (TODO)

- **Endpoint:** POST `api/users/logout/`
- **Description:** Invalidates the current token.
- **Headers:**
http
```
Authorization: Token <your-token>
```


### 👥 User Management

#### Create User

- **Endpoint:** POST `api/users/`
- **Description:** Creates a new user account in the system. This endpoint registers a new user and requires a unique email and username, along with a password confirmation.

##### **Request Body:**
```json
{
    "username": "user",
    "email": "email@host.com",
    "password": "userpassword",
    "password2": "userpassword"
}
```
##### Field Descriptions:

- **username (string, required):** Unique identifier for the user.
- **email (string, required):** User's email address, which must be unique.
- **password (string, required):** Password for the new user account.
- **password2 (string, required):** Confirmation of the password. It must match the "password" field.

##### **Response:**
```json
{
  "id": 1,
  "username": "newuser",
  "email": "email@example.com"
}
```

##### Possible Errors:

- **400 Bad Request:** If the email or username is already taken, or if password and password2 do not match.
```json
{
  "username": ["This field must be unique."],
  "email": ["This email is already in use."],
  "password": ["Passwords do not match."]
}
```

---
#### Reset Password

- **Endpoint:** POST `api/users/reset-password/`
- **Description:** Sends a password reset email with a link to reset the user's password. The email must be associated with an existing user account.
##### **Request Body:**
```json
{
    "email": "email@host.com",
}
```

##### Field Descriptions
- **email (string, required):** The email address associated with the user's account.

##### Possible errors:

- `400 Bad Request`: If the email address is not registered in the system.
```json
{
    "error": "User with this email does not exist."
}
```

##### **Response:**
```json
{
    "message": "Password reset link sent."
}
```

---
#### Reset Password Confirm

- **Endpoint:** POST `api/users/reset-password-confirm/<uid>/<token>/`
- **Description:** Confirms a user's password reset request and sets a new password. This endpoint is called after the user clicks the link sent to their email.
##### **Request Body:**
```json
{
    "new_password1": "newpassword",
    "new_password2": "newpassword"
}
```

##### Field Descriptions
- **new_password1 (string, required):** The new password the user wants to set.
- **new_password2 (string, required):** Confirmation of the new password. Must match **new_password1**.

##### Possible errors:

- `400 Bad Request`: If the tokens are invalid or expired, or if the passwords do not match.

```json
{
    "error": "Invalid token."
}
```

##### **Response:**
```json
{
    "message": "Password has been reset."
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
