# 🔐 Authentication & Permissions

This page documents how Aerobox authenticates users and enforces access control across the API.

Aerobox has two main access patterns:

1. **Authenticated API access** (user logged in)
2. **Public access via ShareLinks** (token-based public URLs)



## ✅ Authentication Methods

Aerobox uses Django REST Framework authentication:

- **Token Authentication** (primary for API clients)
- **Session Authentication** (used for Django Admin and local dev)

Current settings:

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
}
```



## 🔑 Token Authentication (API)

### How it works

After login, the client receives a token and must include it in every request.

### Request header

```http
Authorization: Token <your_token>
```

### When to use

- Web app frontend → API requests
- Mobile clients
- External integrations / scripts

### Security notes

- Treat tokens like passwords (never store in plain text logs)
- Use HTTPS in production
- Rotate tokens if compromised



## 🛡 Permissions Model

Aerobox follows a default-deny approach:

- Most API endpoints require authentication
- Users can only access their own files/folders/share links
- Public users can only access data exposed via a valid ShareLink token



## 👤 Ownership-based permissions

Most objects are user-owned:

- `CloudFile.user`
- `Folder.user`
- `ShareLink.owner`

Rules:

- A user may only read/update/delete objects they own
- Cross-user access is rejected

Examples:

- A user cannot access another user’s CloudFile
- A user cannot delete another user’s folder
- A user cannot revoke another user’s ShareLink



## 🌍 Public Access via ShareLink

Some endpoints allow **unauthenticated** access via a ShareLink token.

This is not user authentication — it only grants access to the resources exposed by the link.

See: [[File Sharing System]]