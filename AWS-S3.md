# How to Retrieve and Manage AWS Credentials

## Overview
This wiki serves as a guide on how to securely generate, manage, and retrieve AWS credentials for use in your projects. It includes steps for creating a new IAM user with S3 access, securely storing the credentials, and accessing existing credentials.

## Create an IAM User with S3 Access

### Step 1: Log In to AWS Console
1. Navigate to the [AWS Management Console](https://aws.amazon.com/console/).
2. Search for and select IAM (Identity and Access Management) from the services menu.

### Step 2: Create a New User
1. In the IAM dashboard, click Users > Add User.
2. Enter a username (e.g., s3-access-user).
3. For Access type, select Programmatic access to generate an Access Key ID and Secret Access Key.
4. Click Next.

### Step 3: Attach S3 Permissions (Recommended)

Avoid using `AmazonS3FullAccess` in production.

Instead, create a **least-privilege** policy that only allows the actions Aerobox needs
and only for the target bucket (and optionally a restricted prefix such as `users/*`).

There are two ways to grant S3 access: using an existing policy or creating a custom one.

#### Option 1: Attach an Existing Policy

1. In the permissions step, select Attach existing policies directly.
2. Search for and select the custom minimal policy.

#### Option 2: Create a Custom Policy (Optional)

1. Choose Create Policy.
2. Add the following custom policy to grant limited access to a specific bucket:

```json
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Effect": "Allow",
         "Action": [
            "s3:PutObject",
            "s3:GetObject",
            "s3:DeleteObject",
            "s3:ListBucket"
         ],
         "Resource": [
            "arn:aws:s3:::your-bucket-name",
            "arn:aws:s3:::your-bucket-name/*"
         ]
      }
   ]
}
```
Replace `your-bucket-name` with your actual S3 bucket name.

### Step 4: Complete User Creation
1. Proceed with the steps to review and create the user.
2. On the final page, download or copy the **Access Key ID** and **Secret Access Key**.

**Important:** These credentials are displayed only once. Save them in a secure location like a password manager.


## S3 CORS Configuration

Because uploads are performed directly from the browser using presigned URLs,
the S3 bucket must allow CORS.

Example configuration:

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["POST", "GET"],
    "AllowedOrigins": ["https://your-frontend-domain.com"],
    "ExposeHeaders": ["ETag"]
  }
]
```

Without proper CORS configuration, browser uploads will fail.

## Configure and Use AWS Credentials

Once you have created your IAM user, you need to configure your project to use these credentials.

### Store Credentials in Environment Variables

Access these variables in your Django or other project settings:
```python
import os

AWS_ACCESS_KEY_ID = os.getenv('AWS_ACCESS_KEY_ID')
AWS_SECRET_ACCESS_KEY = os.getenv('AWS_SECRET_ACCESS_KEY')
```

Your `.env` file should look like this:

```env
SECRET_KEY=<your-django-secret-key>
AWS_ACCESS_KEY_ID=<your-aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<your-aws-secret-access-key>
AWS_STORAGE_BUCKET_NAME=<your-bucket-name>
AWS_S3_REGION_NAME=<your-region-name>
```

## Retrieve AWS Credentials for an Existing IAM User

If you already have an IAM user and need to retrieve or regenerate credentials, follow these steps:

### Step 1: Log In to AWS Console
1. Go to the [AWS IAM Console](https://console.aws.amazon.com/iam/).

### Step 2: Select the User

1. In the IAM dashboard, select Users.
2. Choose the user for whom you want to retrieve or create new credentials.

### Step 3: Manage Security Credentials
1. Under the Security credentials tab, scroll down to the Access keys section.
2. If the user already has an Access Key, you can copy it from here.

**Note:** The Secret Access Key is not retrievable after creation, so if you need it again, you’ll need to create a new set of credentials.
- To create new credentials:
1. Click Create access key.
2. Save the new Access Key ID and Secret Access Key in a secure location.

## Verify IAM User's Policies and Permissions

You may want to verify if the IAM user has the correct permissions to access S3 or other AWS services.

### Step 1: Go to the IAM Console

1. In the [AWS IAM Console](https://console.aws.amazon.com/iam/), go to Users and select the IAM user you want to verify.

### Step 2: Review Attached Policies

1. Under the Permissions tab, you’ll see all the policies attached to the user.
2. Click on each policy to review the permissions it grants.
3. You can also simulate policy permissions using the Policy Simulator in IAM, which allows you to test if the user has the necessary permissions for specific actions (e.g., s3:PutObject or s3:GetObject).

### Step 3: Add or Update Policies (if needed)

1. If the required permissions are missing, attach an additional policy or update the existing ones to ensure the user can interact with S3 properly.

## Best Practices for Managing AWS Credentials

- Do not hardcode credentials in your codebase. Always use environment variables or AWS Secrets Manager to store sensitive information.
- Rotate credentials regularly to minimize security risks.
- If deploying on AWS services like EC2, use IAM roles instead of embedding credentials in your application.
- Use least privilege: Ensure that your IAM users and roles have only the permissions they need to perform their tasks.

