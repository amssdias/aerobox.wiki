# Aerobox – Cloud Storage System

## 1. Purpose

The Cloud Storage System is responsible for securely storing user files,
enforcing plan-based storage limits, and ensuring scalable and performant uploads.

Files are stored in AWS S3 using a direct-to-S3 upload strategy
with presigned URLs to optimize performance and security.


## 2. Storage Strategy

### 2.1 AWS S3 as Object Storage

Aerobox uses AWS S3 as the primary object storage system.

Design goals:
- Scalability
- High availability
- Cost efficiency
- Secure access control


### 2.2 Presigned URL Upload Flow

To reduce backend load and improve scalability,
file uploads are performed directly from the client to S3.

Flow:

1. User requests upload initialization.
2. Backend validates:
   - Authentication
   - Plan storage limits
   - Maximum file size
3. Backend creates a `CloudFile` record with status `PENDING`.
4. Backend generates a presigned URL.
5. Client uploads file directly to S3.
6. Client uploads file directly to S3.
7. Client calls a confirmation endpoint.
8. Backend verifies the object exists in S3.
9. File status transitions to SUCCESS.

Benefits:
- Backend does not handle large file payloads.
- Reduced memory and bandwidth usage.
- Improved horizontal scalability.

### Presigned POST Uploads

Aerobox uses **presigned POST policies** for direct browser uploads to S3.

Benefits over presigned PUT:
- Allows enforcing policy conditions (e.g., max file size, content-type constraints)
- Works well with multipart/form-data uploads from browsers

After the client uploads to S3, it calls a confirmation endpoint.
The backend validates the upload by calling `head_object` and verifying:
- The object exists
- The uploaded size matches the expected size


## 3. AWS Security Model

### 3.1 Restricted IAM User

Aerobox uses a dedicated AWS IAM user with restricted permissions.

Permissions include:
- Upload objects
- Read objects
- Delete objects (for cleanup tasks)

The IAM user does NOT have:
- Full S3 administrative permissions
- Access to unrelated AWS services

This follows the principle of least privilege.


### 3.2 Object Naming Strategy

Files uploaded to S3 use hashed object names.

Reasons:
- Prevent predictable object paths
- Avoid exposing original filenames
- Improve security against enumeration attacks

The original filename is stored only in the database.

Renaming a file:
- Updates the database `file_name`
- Does NOT modify the S3 object key
- Prevents expensive object rename operations in S3

### Infrastructure Configuration

S3 bucket and IAM configuration details are documented separately.

See: [AWS S3 Configuration](https://github.com/amssdias/aerobox/wiki/AWS-S3)


## 4. S3 Bucket Structure

Objects are stored using a structured key pattern to ensure:

- Logical organization
- Fast lookup
- Safe multi-user separation

Example structure:

```
bucket/users/<user_id>/<hashed_object_key>
```

This guarantees user-level isolation at the object path level.


## 5. Data Ownership & Access Validation

All file operations enforce strict ownership validation.

Rules:
- A user can only list, update, or delete their own files.
- File retrieval endpoints verify ownership before returning presigned download URLs.
- ShareLink is the only public access mechanism.

Access control is enforced at the API layer before any S3 operation.


## 6. Soft Delete Strategy

Files are not immediately removed from S3 upon deletion.

Instead:

- The file is marked as soft deleted (`deleted_at` set).
- The file is hidden from normal listing.
- It becomes accessible via the "Recycle Bin" endpoint.
- The file still counts toward the user's storage quota.

Reasons:
- Prevent accidental data loss
- Allow file recovery
- Improve user experience


## 7. Permanent Deletion Policy

A Celery Beat scheduled task runs daily.

Task logic:

1. Find files soft deleted for more than 30 days.
2. Permanently delete the object from S3.
3. Remove the database record.

This ensures:
- Storage cleanup
- Cost control
- Automated lifecycle management


## 8. Storage Limits & Plan Enforcement

Storage limits are defined per plan.

Before upload:

- The system verifies:
  - Current storage usage
  - Maximum storage allowed
  - Maximum file size allowed

Files that exceed plan limits are rejected before presigned URL generation.

Important:
Soft-deleted files still count toward storage limits
until permanently deleted.


## 9. Design Decisions

- Direct-to-S3 uploads for scalability.
- Soft delete for safety and UX.
- Hashed S3 keys for security.
- Plan-based storage enforcement at the backend.
- Daily async cleanup via Celery Beat.
- No S3 rename operations for performance reasons.


## 10. Future Improvements

Potential enhancements:

- Versioning support
- Multi-region storage
- Encryption per object
- Event-driven status updates via S3 notifications