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

## 🔎 `file_preview`

**Description:**

Enables users to preview supported files directly in the browser without downloading them.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
preview_file_types | List | Allowed file extensions for in-browser preview

**Example:**
```json
{
  "preview_file_types": ["pdf", "jpg", "png", "txt"]
}
```
If no metadata is provided, default supported formats will be used.

## 🔗 `file_sharing`

**Description:**

Allows users to generate shareable links to files that can be accessed by others.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
default_share_duration_minutes | Integer | Duration (in minutes) the presigned link remains valid


**Example:**
```json
{
  "default_share_duration_minutes": 120
}
```
The link will expire after this time. For more control (like setting custom durations or password protection), see Pro features.


## 📂 `folder_creation`

**Description:**

Enables users to create folders to organize their uploaded files.

**Metadata Keys:**

None required.

## 📬 `basic_support`


**Description:**

Provides access to basic support via email for free-tier users.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
support_email | String | Support contact email


**Example:**
```json
{
  "support_email": "support@example.com"
}

```
The link will expire after this time. For more control (like setting custom durations or password protection), see Pro features.


