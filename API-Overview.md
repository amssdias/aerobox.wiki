# 🌐 API Overview

The Aerobox API provides all backend functionality required for managing:

- users
- subscriptions
- file storage
- folders
- sharing
- features and plan limits
    

The API is built using **Django REST Framework (DRF)** and follows **RESTful principles**.

All API endpoints are exposed under the `/api/` namespace.

```
/api/
```



# 🧭 API Design Principles

Aerobox API follows a few core principles:

### Consistent resource naming

Endpoints represent **resources**, not actions.

Example:

```
GET    /api/files/  
POST   /api/files/  
GET    /api/files/{id}/  
DELETE /api/files/{id}/
```



### Predictable HTTP methods

Method | Purpose
-- | --
GET | Retrieve resources
POST | Create resources
PATCH | Partial updates
PUT | Full updates
DELETE | Remove resources


### Stateless requests

Each request must contain all information required to process it.

Authentication is handled via **tokens/JWT**, and the server does not store session state.




# 🧱 API Modules

The API is organized by **application modules**.

Module | Description
-- | --
Users | Account management and authentication
Profiles | User profile information
Cloud Storage | File and folder operations
Subscriptions | Subscription plans and billing
Payments | Payment handling and Stripe integration
Features | Plan-based feature access


Example structure:

```
/api/users/  
/api/profiles/  
/api/cloud-storage/  
/api/subscriptions/  
/api/payments/  
/api/features/
```



# 🔐 Authentication

Aerobox API requires authentication for most endpoints.

Authenticated requests must include an authorization header:

```http
Authorization: Bearer <token>
```

Authentication allows the API to:

- identify the user
- enforce permissions
- apply plan limits
- restrict access to resources



# 🔒 Permissions

Permissions ensure users can only access resources they own.

Typical permission rules include:

- users can only access **their own files**
- users can only access **their own folders**
- subscription features are validated before performing operations

Permissions are enforced at the **view layer**.




# 📦 Pagination

List endpoints use pagination to prevent large responses.

Example response structure:

```json
{  
  "count": 120,  
  "next": "/api/files/?page=2",  
  "previous": null,  
  "results": [...]  
}
```

Pagination ensures:

- predictable API performance
- efficient client-side loading
- scalable data retrieval




# 🔎 Filtering & Query Parameters

Many endpoints support filtering through query parameters.

Example:

```http
GET /api/files/?folder_id=123  
GET /api/files/?ordering=-created_at
```

Filtering allows clients to request **only the data they need**.




# 📚 API Documentation

Aerobox uses **OpenAPI documentation generated with `drf-spectacular`**.

Interactive documentation is available at:

```
/api/docs/
```

The API schema is available at:

```
/api/schema/
```

These endpoints allow developers to:

- explore available endpoints
- view request/response schemas
- test API calls interactively




# ⚠️ Error Handling

The API returns standard HTTP status codes.


Code | Meaning
-- | --
200 | Success
201 | Resource created
400 | Bad request
401 | Unauthorized
403 | Forbidden
404 | Resource not found
500 | Server error

Example error response:

```json
{  
  "detail": "Authentication credentials were not provided."  
}
```


# 🔜 Future Improvements

Planned improvements to the API include:

- API versioning
- rate limiting
- improved filtering capabilities
- API usage analytics
