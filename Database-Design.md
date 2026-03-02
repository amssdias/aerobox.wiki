# Aerobox – Database Design

## 1. Overview

Aerobox uses PostgreSQL as its primary database.
The database is designed around user ownership, file hierarchy,
and subscription-based feature control.


## 2. Core Entities

### 2.1 User
- Extends Django AbstractUser
- One-to-many relationship with:
  - Files
  - Folders
  - ShareLinks
  - Subscriptions
  - Payments


### 2.2 CloudFile

Purpose:
Stores metadata of uploaded files.

Important Fields:
- path (unique)
- s3_key (unique)
- status (PENDING, SUCCESS, FAILED)
- error_code / error_message
- size
- content_type

Indexes:
- user
- file_name

Design Decisions:
- Unique path ensures deterministic object structure.
- s3_key stored explicitly for safe physical deletion.
- Soft delete strategy prevents accidental data loss.


### 2.3 Folder

Purpose:
Hierarchical structure for file organization.

Constraints:
- unique_together(user, name, parent)

Design Decisions:
- Self-referencing FK for tree structure.
- Path built dynamically.
- Bulk update strategy when renaming folders.


### 2.4 ShareLink

Purpose:
Public access container for files or folders.

Important Concepts:
- token-based access
- expiration
- revocation
- optional password

Indexes:
- owner + created_at composite index

Design Decisions:
- M2M for files and folders
- Plan-based restrictions enforced before creation