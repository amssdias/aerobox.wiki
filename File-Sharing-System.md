# Aerobox – File Sharing System

## Overview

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

## ShareLink Model Overview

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


## Share Link States

A ShareLink may be:

- Active
- Revoked (manually disabled)
- Expired (automatic)

Revoked or expired links return:

- 410 Gone

Expiration is validated dynamically on access.

### Revocation & Re-activation

- The owner can manually revoke a ShareLink (`revoked_at` is set).
- A revoked ShareLink returns **410 Gone** for public access.
- The owner may re-activate the ShareLink by clearing `revoked_at`.

## Expiration Rules

- If the plan allows choosing expiration (`allow_choose_expiration = true`), the user may set `expires_at`,
  limited by `max_expiration_minutes`.
- If the plan does not allow choosing expiration, the system applies a default expiration
  defined in settings (`DEFAULT_SHARELINK_EXPIRATION_MINUTES`, currently 24 hours).
- Expired ShareLinks return **410 Gone**.


## Public Access Flow

User opens:

```
/share/<share_link_token>
```

The backend validates:

- Token exists
- Not revoked
- Not expired

If password is not required → access granted.


## Access Token (Password Gate)

If a ShareLink is password-protected:

1. The user submits the password to the backend.
2. The backend validates the hashed password.
3. If the password is valid, the backend generates and returns **access token**.
4. The client must include the token in subsequent requests:

```http
X-ShareLink-Access: <access_token>
```

### Token Implementation

Aerobox uses Django's `TimestampSigner` to generate and validate access tokens.

- Tokens are signed and include a timestamp.
- On each request, the backend verifies:
  - Signature validity
  - Token is not older than `max_age`

The backend returns the token `max_age` to the client so the frontend can discard the token locally after expiration (UX optimization).

**Security note:**
- Token expiration is enforced server-side via `max_age` validation; frontend cleanup is not relied upon for security.


## Token Lifecycle

Share link tokens are validated dynamically on each request.

- Tokens remain stored in the database after expiration.
- Expiration is enforced by checking `expires_at` during validation.
- Expired tokens are treated as invalid but are not immediately deleted.

This simplifies token management and avoids unnecessary background cleanup tasks.

Future improvement:
Expired tokens may be periodically removed by a background cleanup job.


## Folder Scope Validation

Access is restricted to the scope defined in the ShareLink.

Rules:

- Only root folders included in the ShareLink are accessible.
- Nested folders are accessible only if they belong to a shared root.
- Files outside the shared scope are inaccessible.

To prevent path traversal and unauthorized browsing, every folder navigation request resolves the folder’s root and verifies that the root is explicitly included in the ShareLink.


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


## Security Design

Security mechanisms include:

- Hashed password storage
- Expiration enforcement
- Revocation enforcement
- Time-limited access tokens
- Scope validation per request
- No direct file access without ShareLink validation

ShareLink is the only public access mechanism.


## Access Token Validation

For password-protected ShareLinks, every request must include `X-ShareLink-Access`.

The backend validates:

1. The token is present
2. The token signature is valid
3. The token is not expired (`max_age`)
4. The token is scoped to the requested ShareLink (token payload must match the ShareLink id)

If any check fails, access is denied.


## Token Generation

ShareLink public tokens are generated using Python’s `secrets` module:

- `secrets.token_urlsafe(16)`

This produces a URL-safe, cryptographically secure random token, designed to be resistant to guessing attacks.

## Error Handling

Status | Reason
-- | --
401 | Password required / invalid / expired access token
404 | ShareLink not found or folder outside shared scope
410 | ShareLink revoked or expired


## Design Decisions

- ShareLink acts as an access boundary.
- Root folder sharing simplifies scope validation.
- Passwords are hashed using Django's password hasher.
- Access tokens reduce repeated password submission.
- Plan-based validation ensures SaaS monetization control.


## Future Improvements

- Download limits per ShareLink
- View tracking / analytics
- ShareLink activity logs
- Rate limiting per link
- IP-based restrictions
