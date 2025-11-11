# Using Presigned URLs to Upload Files via Postman

This document explains how to use the **presigned URL** endpoints in your project to upload files to AWS S3 using **Postman**. Follow the steps below to configure your environment, generate a presigned URL, and use it to upload a file.


## 1. Configure Your `.env` File

Before interacting with AWS services, ensure your `.env` file is correctly set up with the required credentials. If you don’t have AWS credentials, refer to the separate document explaining how to obtain them.

Your `.env` file should look like this:
```makefile
SECRET_KEY=<your-django-secret-key>
AWS_ACCESS_KEY_ID=<your-aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<your-aws-secret-access-key>
AWS_STORAGE_BUCKET_NAME=<your-bucket-name>
AWS_S3_REGION_NAME=<your-region-name>
```

## 2. Generating a Presigned POST URL in Postman

This method uses HTML-style form uploads (POST) instead of `PUT`.
It’s more secure and flexible, allowing you to enforce file size, content type, and metadata rules directly in S3.

#### 1. Authentication:

- Ensure you are **logged** in to your application, as this endpoint requires authentication.
- Add your authentication token (if applicable) in the **Headers** section of Postman under the `Authorization` key.

#### 2. Make a POST Request:

- Endpoint: http://127.0.0.1:8000/cloud/get_s3_presigned_url/
- Method: POST
- Body: In Postman, select the Body tab, set the type to raw, and choose JSON. The body should look like this:
```json
{
    "file_name": "test100-1.png",
    "folder": null,
    "size": 151,
    "content_type": "image/png"
}

```
- The backend will verify the user’s available storage space and then generate a presigned POST with constraints such as file size, MIME type, and metadata.

#### 3. Response:

- The backend returns a JSON payload like this:
```json
{
    "presigned-url": {
        "url": "https://aerobox-app.s3.amazonaws.com/",
        "fields": {
            "x-amz-meta-user-id": "<user-id>",
            "Content-Type": "image/png",
            "key": "<key-to-upload>",
            "AWSAccessKeyId": "<access-key-id>",
            "policy": "<policy>",
            "signature": "<unique-signature>"
        }
    },
    "id": "<file-id>",
    "file_name": "<file-name>",
    "size": "<file-size>",
    "content_type": "<content-type>",
    "path": "<file-path>",
    "created_at": "<file-created-date-time>",
    "deleted_at": null
}
```

## 3. Uploading a File Directly to S3

Once you have the presigned POST response, you’ll upload the file directly to S3 — not through your backend.

#### 1. Create the POST request in Postman:

- **URL:** [Use the URL provided in the response of the previous request.](https://your-bucket-name.s3.amazonaws.com/)
- **Method:** `POST`.
- **Body:** Choose **form-data**.

Then add the fields exactly as returned in the response:

KEY | VALUE | TYPE
-- | -- | --
key | users/42/28b7a839-6dc9-4f27-a2a1-ff1d68ed87e7 | Text
x-amz-meta-user-id | 42 | Text
policy | eyJleHBpcmF0aW9uIjoiMjAyNS0xMS0xMFQxNTowMDozMVoiLC... | Text
signature | 4b6a6c4d99c8a... | Text
Content-Type | image/jpeg | Text
file | (select your file) | File ✅

> ⚠️ **Order matters:**
The **file** field must be the last one, and the **key** field must come before it.
All fields above must match exactly what the backend returned.

#### 2. Send the request

If everything is correct, S3 will return:
- **204 No Content** (empty response) — success ✅
- or **201 Created** (small XML response) if you used "success_action_status": "201"

Your file is now uploaded directly to your bucket.


### 4. Finalizing the Upload (Backend Verification)

After uploading, your frontend should notify your backend (e.g., `PATCH /cloud/finalize_upload/`) with the file key.

The backend will then:
1. Call `HeadObject` on S3.
2. Verify the `x-amz-meta-user-id` matches the current user.
3. Retrieve and store file info (`ContentLength`, `ContentType`, etc.) in your database.
4. Update the user’s storage usage.


### 5. Understanding “Fields” vs. “Conditions”

Concept | Description | Checked by
-- | -- | --
Fields | Key/value pairs your frontend must include in the POST form. They’re like hidden <input> fields in an HTML form. | The client (frontend) must send them exactly as-is.
Conditions | Rules embedded inside the policy that S3 verifies before accepting the upload. | Enforced by S3 — cannot be bypassed.

💡 Anything you want S3 to enforce (like `Content-Type`, size limit, or metadata) should appear in both Fields and Conditions:
- **Fields** ensure the frontend includes them.
- **Conditions** ensure S3 rejects if they’re modified.

### 6. Notes & Best Practices

- **Always use HTTPS** for uploads (`https://your-bucket.s3.amazonaws.com`).
- **Don’t include ACLs** if your bucket has Object Ownership: Bucket owner enforced.
- **Never expose your secret access key** — only the presigned fields go to the frontend.
- **Short expiry:** keep `ExpiresIn` around 300 seconds (5 min).
- **Metadata:** must start with `x-amz-meta-` to be saved.
- **CORS:** your S3 bucket must allow `POST` for your frontend origin.
- **Size validation:** enforced by `["content-length-range", min, max]` in Conditions.
- **Filename mismatch:** S3 doesn’t care about filename — it uses your key.
