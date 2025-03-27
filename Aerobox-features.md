# 📦 Basic Features Overview

This page documents the available basic features for the Dropbox-like app. Each feature includes a description and relevant metadata (if applicable).

## 📁 `cloud_storage`
**Description:**

Allows the user to upload and store files in the cloud.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
max_storage_mb | Integer | Maximum total storage in megabytes.
max_file_size_mb | Integer | Maximum size of a single uploaded file.
file_types_allowed | List | Allowed file extensions for upload.

**Example**:
```json
{
  "max_storage_mb": 2048,
  "max_file_size_mb": 200,
  "file_types_allowed": ["pdf", "jpg", "png", "docx"]
}
```
