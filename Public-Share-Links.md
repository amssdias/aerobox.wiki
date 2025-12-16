# Public Share Links

Public Share Links allow users to securely share files and folders with external users via a public URL, with optional password protection and expiration.

## Overview

A **Share Link** can be created for:
- One or more **files**
- One or more **root folders**

Once created, anyone with the link can access the shared content, subject to the link’s configuration.

## Share Link Creation

When creating a Share Link, the owner can configure:

### 1. Password Protection (optional)
- If a password is set, access to the link requires validation before content is accessible.

### 2. Expiration Time (subscription-based)
- Only subscribed users can define an expiration date.
- After expiration, the link becomes inaccessible.

### 3. Shared Content
- One or more **root folders**
- (Files may also be shared, depending on configuration)


## Share Link States

A Share Link can be:

- **Revoked** → Manually disabled by the owner
- **Expired** → Automatically disabled after expiration time

Revoked or expired links always return an error.


## Public Access Flow

### Step 1: Access the Share Link
When a user opens a share link URL:

- If the link has **no password**, content is accessible immediately.
- If the link **requires a password**, the backend will reject access until validated.

### Step 2: Password Validation (if required)

When a password is required:

- The frontend sends the password to the backend.
- If valid, the backend generates a **time-limited access token**.
- This token must be sent in every subsequent request.

#### Access Header
```http
X-ShareLink-Access: <access_token>
```

The token expires after a fixed time and must be regenerated if expired.

## Folder Navigation

Navigation inside shared folders is done via the following endpoint.

Endpoint
```http
GET /api/cloud/share/{share_link_token}/folders/{folder_id}/
```

### Description

Returns:
- Folder metadata
- Subfolders
- Files inside the folder

### Important Rules

- The requested folder must belong to a root folder included in the Share Link
- If the folder is outside the shared scope → access is denied
- The access token (if required) must be sent on every request


## Example Request

```http
GET /api/cloud/share/abc123/folders/45/
X-ShareLink-Access: eyJhbGciOi...
```


## Example Response

```http
{
  "id": 45,
  "name": "Documents",
  "parent": {
    "id": 12,
    "name": "Root Folder"
  },
  "subfolders": [
    { "id": 46, "name": "Invoices" }
  ],
  "files": [
    { "id": 90, "name": "contract.pdf" }
  ]
}
```

## Error Handling

Status | Reason
-- | --
401 | Password required / invalid / expired access token
404 | Share link not found or folder outside shared scope
410 | Share link revoked or expired

## Security Notes

- Access tokens are time-limited and scoped to a single Share Link
- Folder access is strictly validated against shared root folders
