# 📦 Basic Features Overview

This page documents the available basic features for the Dropbox-like app. Each feature includes a description and relevant metadata (if applicable).



## 🧠 Feature System Architecture

Aerobox uses a metadata-driven feature system.

Each feature:

- Is identified by a unique `code`
- Can contain optional `metadata`
- Can be enabled/disabled per subscription plan
- Can be overridden at plan level



## 🔗 Feature Dependencies

Some features depend on others:

- `file_preview` requires `cloud_storage`
- `file_sharing` requires `cloud_storage`
- `basic_support` is independent



## 📁 `cloud_storage`

**Description:**

Allows the user to upload and store files in the cloud.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
max_storage_mb | Integer | Maximum total storage in megabytes.
max_file_size_mb | Integer | Maximum size of a single uploaded file.
blocked_file_types| List | Not allowed file extensions for upload.

**Example**:
```json
{
  "max_storage_mb": 2048,
  "max_file_size_mb": 200,
  "blocked_file_types": ["exe", "sh", "bat"]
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
Users can share files or folders through secure public links, with capabilities determined by their subscription plan.
All shared content is tracked through the `ShareLink` model, which manages link tokens, expiration policies, password protection, and the list of included files or folders.

**Metadata Keys:**

Key | Type | Description
-- | -- | --
`allow_folder_sharing` | Bool | If true, user can create share links for folders (not just single files).
`allow_password` | Bool | If true, user is allowed to create password-protected links. Password itself is stored per share link, this flag only controls availability.
`allow_choose_expiration` | Bool | If true, user can choose the expiration date of the share link. If false, app uses a default (e.g. `max_expiration_days`) without user control.
`max_expiration_minutes` | Int/Null | Maximum number of minutes a link is allowed to stay active from creation (Null is infinite).
`max_active_links` | Int | Maximum number of active share links a user can have at the same time.
`allow_custom_message` | Bool | If true, user can add a small message/description to the share page (e.g. “Here are the files from our meeting”).

**Example:**
```json
{
    "allow_folder_sharing": true,
    "allow_password": true,
    "allow_choose_expiration": true,
    "max_expiration_minutes": 1440,
    "max_active_links": 50,
    "allow_custom_message": true
}
```

For more info: [Documentation](https://github.com/amssdias/aerobox/wiki/File-Sharing-System)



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


