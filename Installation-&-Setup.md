# 🚀 Installation & Setup

Follow these steps to set up Aerobox on your local machine.

## 1️⃣ Clone the Repository
Open your terminal and run:

```shell
git clone https://github.com/amssdias/aerobox.git
cd aerobox
```

## 2️⃣ Configure Environment Variables
Create a .env file in the project root directory and add the necessary environment variables:

🔹 **Database Credentials**
```env
DB_USER=<your-user>
DB_PASSWORD=<db-password>
DB_HOST=127.0.0.1
DB_NAME=aerobox-db
```

🔹 **Django Application Secrets**
```env
SECRET_KEY=<random-secret-key>
```

🔹 **AWS S3 Configuration**
```env
AWS_ACCESS_KEY_ID=<aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<aws-secret-access-key>
AWS_STORAGE_BUCKET_NAME=<aws-storage-bucket-name>
AWS_S3_BUCKET_REGION=<aws-s3-bucket-region>
AWS_S3_BUCKET_FOLDER=<aws-s3-bucket-folder>
```
➡️ [Learn how to get AWS credentials](https://github.com/amssdias/aerobox/wiki/AWS-S3#how-to-retrieve-and-manage-aws-credentials)

🔹 **Redis Configuration**
```env
REDIS_PROTOCOL=redis
REDIS_PASSWORD=<redis-password>
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB_CELERY=0
```

🔹 **Email Configuration (Mailtrap)**
```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_PORT=587
EMAIL_HOST=<email-host>
EMAIL_HOST_USER=<email-host-user>
EMAIL_HOST_PASSWORD=<email-host-password>
DEFAULT_FROM_EMAIL=<default-from-email>
```
➡️ [How Mailtrap Works](https://github.com/amssdias/aerobox/wiki/Emails#heres-an-example-env-file-for-a-mailtrap-account)

🔹 **CSRF & CORS**
```env
CSRF_TRUSTED_ORIGINS=http://localhost.com,https://localhost.com
CORS_ALLOWED_ORIGINS=http://localhost.com,https://localhost.com
```

🔹 **Stripe API Keys**
```env
STRIPE_SECRET_KEY=<stripe-secret-key>
STRIPE_WEBHOOK_SECRET=<stripe-webhook-secret>
```
➡️ [How to Get Stripe Credentials](https://github.com/amssdias/aerobox/wiki/Stripe#integrating-stripe-with-the-project)