# Aerobox – File Sharing System

## Overview

The File Sharing System allows users to securely share files and folders
with external users via public URLs.

The feature supports:

- Password protection
- Expiration control
- Manual revocation
- Subscription-based restrictions

All sharing rules are enforced server-side.

ShareLink behavior depends on the user’s plan configuration.

See: [Plans & Feature System](https://github.com/amssdias/aerobox/wiki/Aerobox-features#-file_sharing)



## Terminology

- **ShareLink token**: Public token in the URL identifying the ShareLink.
- **Access token**: Short-lived signed token required only for password-protected links.



## ShareLink Model

A ShareLink is a container that references:

- One or more files
- One or more root folders

Each ShareLink contains:

- Unique public token
- Owner
- Optional password (hashed)
- Optional expiration date (`expires_at`)
- Revocation timestamp (`revoked_at`)

Access is validated on every request.



## Plan-Based Restrictions

Share link behavior depends on the user’s subscription plan.

Before creating or updating a ShareLink, the system validates:

- Whether folder sharing is allowed
- Maximum number of active share links
- Whether password protection is allowed
- Whether custom expiration is allowed
- Maximum expiration duration

These restrictions are enforced at the service layer.

If validation fails, link creation is rejected.



## ShareLink States

A ShareLink may be:

- **Active**
- **Revoked** (manually disabled)
- **Expired** (automatic)

Revoked or expired links return **410 Gone**.

### Revocation & Re-activation

- The owner can revoke a ShareLink by setting `revoked_at`.
- A revoked ShareLink returns **410 Gone** for public access.
- The owner may re-activate the ShareLink by clearing `revoked_at`.



## Expiration Rules

- If the plan allows choosing expiration (`allow_choose_expiration = true`), the user may set `expires_at`, limited by `max_expiration_minutes`.
- If the plan does not allow choosing expiration, the system applies a default expiration defined in settings (`DEFAULT_SHARELINK_EXPIRATION_MINUTES`, currently 24 hours).
- Expiration is enforced dynamically on access.
- Expired ShareLinks return **410 Gone**.



## Public Access Flow

User opens:
```http
/share/<share_link_token>
```

The backend validates:

- ShareLink exists
- Not revoked
- Not expired

If password is not required → content is accessible immediately.



## Password-Protected Flow

If a ShareLink is password-protected:

1. The user submits the password.
2. The backend validates the hashed password.
3. If valid, the backend issues a short-lived **access token**.
4. The client must include the token in subsequent requests:

```http
X-ShareLink-Access: <access_token>
```


## Access Token Implementation

Aerobox uses Django’s `TimestampSigner` to generate and validate access tokens.

- Tokens are signed and include a timestamp.
- On each request, the backend verifies:
  - Signature validity
  - Token is not older than max_age
  - Token payload matches the requested ShareLink

The backend returns the token max_age to the client so the frontend can discard it locally after expiration (UX optimization).

**Security note:**
Token expiration is enforced server-side via `max_age`. Frontend cleanup is not relied upon for security.



## Folder Scope Validation

Access is restricted to the scope defined in the ShareLink.

Rules:
- Only root folders explicitly included in the ShareLink are accessible.
- Nested folders are accessible only if they belong to a shared root.
- Files outside the shared scope are inaccessible.

To prevent unauthorized folder traversal, each navigation request resolves the folder’s root and verifies that the root folder is explicitly shared.



## Navigation Endpoint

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



## Security Model

The File Sharing System protects against:
- Unauthorized folder traversal
- Access outside shared scope
- Password reuse exposure (passwords are hashed)
- Expired or revoked link access
- Access token tampering (signature validation)

ShareLink is the only public access mechanism for private files.



## Token Generation

ShareLink public tokens are generated using Python’s secrets module:

```python
secrets.token_urlsafe(16)
```

This produces a URL-safe, cryptographically secure random token designed to resist guessing and enumeration attacks.



## Error Handling

| Status | Reason |
|--------|--------|
| 401 | Password required, invalid password, expired access token, or invalid access token |
| 404 | ShareLink not found or requested folder is outside the shared scope |
| 410 | ShareLink revoked or expired |



## Design Decisions

- ShareLink acts as an access boundary.
- Root folder sharing simplifies scope validation.
- Passwords are stored using Django’s password hasher.
- Signed access tokens provide stateless, time-limited password sessions.
- Plan-based validation ensures SaaS monetization control.


## Future Improvements

- Download limits per ShareLink
- View tracking / analytics
- ShareLink activity logs
- Rate limiting per link
- IP-based restrictions
