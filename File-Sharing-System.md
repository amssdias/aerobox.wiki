# Aerobox – File Sharing System

## 1. Overview

The File Sharing System allows users to securely share files and folders
with external users via public URLs.

The feature supports:
- Password protection
- Expiration control
- Revocation
- Subscription-based restrictions

All sharing rules are enforced server-side.
ShareLink behavior depends on the user’s plan configuration.

See: [Plans & Feature System](https://github.com/amssdias/aerobox/wiki/Aerobox-features#-file_sharing)


## 2. ShareLink Model Overview

A ShareLink is a container that references:

- One or more files
- One or more root folders

Each ShareLink contains:

- Unique public token
- Owner
- Optional password (hashed)
- Optional expiration date
- Revocation timestamp

Access is validated on every request.


## 3. Plan-Based Restrictions

Share link behavior depends on the user’s subscription plan.

Before creating or updating a ShareLink, the system validates:

- Whether folder sharing is allowed
- Maximum number of active share links
- Whether password protection is allowed
- Whether custom expiration is allowed
- Maximum expiration duration

These restrictions are enforced at the service layer.

If validation fails, link creation is rejected.


## 4. Share Link States

A ShareLink may be:

- Active
- Revoked (manually disabled)
- Expired (automatic)

Revoked or expired links return:

- 410 Gone

Expiration is validated dynamically on access.


## 5. Public Access Flow

### Step 1 – Access URL

User opens:

```
/share/<share_link_token>
```

The backend validates:

- Token exists
- Not revoked
- Not expired

If password is not required → access granted.


### Step 2 – Password Validation (if required)

If the link has a password:

- Frontend sends password to backend.
- Backend validates hashed password.
- If valid, backend issues a time-limited access token.

Access token must be sent on all subsequent requests:

```http
X-ShareLink-Access: <access_token>
```

Token is:
- Scoped to one ShareLink
- Time-limited
- Stateless (if using JWT or similar)


## 6. Folder Scope Validation

Access is restricted to the scope defined in the ShareLink.

Rules:

- Only root folders included in the ShareLink are accessible.
- Nested folders are accessible only if they belong to a shared root.
- Files outside the shared scope are inaccessible.

To prevent path traversal and unauthorized browsing, every folder navigation request resolves the folder’s root and verifies that the root is explicitly included in the ShareLink.


## 7. Navigation Endpoint

```http
GET /api/cloud/share/{share_link_token}/folders/{folder_id}/
```

Validates:

- ShareLink exists
- Folder belongs to a shared root
- Access token (if required) is valid

Returns:

- Folder metadata
- Subfolders
- Files


## 8. Security Design

Security mechanisms include:

- Hashed password storage
- Expiration enforcement
- Revocation enforcement
- Time-limited access tokens
- Scope validation per request
- No direct file access without ShareLink validation

ShareLink is the only public access mechanism.


## 9. Error Handling

Status | Reason
-- | --
401 | Password required / invalid / expired access token
404 | ShareLink not found or folder outside shared scope
410 | ShareLink revoked or expired


## 10. Design Decisions

- ShareLink acts as an access boundary.
- Root folder sharing simplifies scope validation.
- Passwords are hashed using Django's password hasher.
- Access tokens reduce repeated password submission.
- Plan-based validation ensures SaaS monetization control.


## 11. Future Improvements

- Download limits per ShareLink
- View tracking / analytics
- ShareLink activity logs
- Rate limiting per link
- IP-based restrictions
