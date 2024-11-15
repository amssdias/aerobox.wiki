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

## 2. Generating a Presigned URL in Postman

To obtain a presigned URL for uploading a file:

#### 1. Authentication:

- Ensure you are **logged** in to your application, as this endpoint requires authentication.
- Add your authentication token (if applicable) in the **Headers** section of Postman under the `Authorization` key.

#### 2. Make a POST Request:

- Endpoint: http://127.0.0.1:8000/cloud/get_s3_presigned_url/
- Method: POST
- Body: In Postman, select the Body tab, set the type to raw, and choose JSON. The body should look like this:
```json
{
    "file_name": "yourfile.extension"
}

```

#### 3. Response:

- The response will include a presigned URL, similar to the following:
```json
{
    "url": "https://your-bucket-name.s3.amazonaws.com/yourfile.extension"
}

```

## 3. Uploading a File Using the Presigned URL

After obtaining the presigned URL, you can upload the file:

#### 1. Make a PUT Request:

- **URL:** Use the URL provided in the response of the previous request.
- **Method:** `PUT`.

#### 2. Headers:

- If the presigned URL includes specific headers (e.g., Content-Type), include them in your request.

#### 3. Body:

- Select the Body tab in Postman, choose binary, and upload the file you wish to upload.

#### 4. Response:

- A successful upload will return a status code 200 OK or 204 No Content.

### Notes
- **Authentication:** Ensure you are logged in to generate the presigned URL.
- **Expiration:** The presigned URL will expire after a set period (default is 1 hour). Make sure to upload the file before the URL expires.
- **File Name:** The file name specified in the presigned URL request must match the file being uploaded.
