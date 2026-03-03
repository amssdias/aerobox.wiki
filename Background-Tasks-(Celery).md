# ⚙️ Background Tasks (Celery)

Aerobox uses **Celery** for background processing to handle long-running and non-blocking operations such as:

- Permanent file deletion
- Subscription-related emails
- Scheduled cleanup jobs

Redis is used as the **message broker**.  
Celery Beat is used for **scheduled tasks**.



## 🧠 Why Background Tasks?

Certain operations should not block the HTTP request/response cycle:

- Deleting many files from S3
- Sending transactional emails
- Running scheduled cleanup processes

By offloading these to Celery:

- API responses stay fast
- Operations can run in parallel
- Failures can be logged and isolated
- The system scales independently



## 🧩 Architecture Overview

**Components**

- Django API
- Celery Worker
- Celery Beat
- Redis (broker only)

Flow:

User Action / Webhook  
→ Django  
→ Celery Task Queued in Redis  
→ Worker Executes Task  



## 📂 Task Organization

Each Django app contains a `tasks` package.

Example structure:
```
apps/cloud_storage/tasks/delete_files.py
apps/subscriptions/tasks/emails.py
```


Example task path:

```
apps.cloud_storage.tasks.delete_files.clear_all_deleted_files_from_user
```


All tasks use the default queue.




# ✅ Implemented Tasks



## 🗑 clear_all_deleted_files_from_user

**Path**  
`apps.cloud_storage.tasks.delete_files.clear_all_deleted_files_from_user`

**Purpose**  
Permanently deletes soft-deleted files for a given user.

**Parameters**

- `user_id: int`
- `days: int`

**Behavior**

- Finds files that:
  - Belong to the user
  - Were soft-deleted
  - Have been deleted for more than `days`
- Deletes:
  - S3 object
  - Database record (hard delete)

**Failure Handling**

- If S3 deletion fails → skip + log
- If DB deletion fails → skip + log
- Task continues processing remaining files

**Important**

This performs a **real deletion** (not soft delete).



## 🧹 delete_old_files (Scheduled)

**Path**  
`apps.cloud_storage.tasks.delete_files.delete_old_files`

**Purpose**

Nightly cleanup of old soft-deleted files for users on the free plan.

**Schedule**

Runs daily at **02:00 AM** via Celery Beat.

```python
CELERY_BEAT_SCHEDULE = {
    "delete_old_files": {
        "task": "apps.cloud_storage.tasks.delete_files.delete_old_files",
        "schedule": crontab(hour="02", minute="00"),
    },
}
```

**Behavior:**

1. Finds users with:

- `plan.is_free = True`
- `status = ACTIVE`

2. Dispatches parallel tasks:

```python
group([
    clear_all_deleted_files_from_user.s(user_id, 30)
])
```

3. Each user is processed independently.

**Retention Policy**

Files older than 30 days (soft-deleted) are permanently removed.

## 📧 Subscription Email Tasks

Triggered primarily by Stripe webhooks.

These tasks send transactional emails asynchronously to avoid blocking webhook responses.

### `send_invoice_payment_success_email`

**Purpose**

Notifies the user that a payment was successful.

### `send_invoice_payment_failed_email`

**Purpose**

Notifies the user that a payment failed.

### `send_scheduled_cancellation_email`

**Purpose**

Informs the user that their subscription is scheduled for cancellation.

### `send_subscription_cancelled_email`

**Purpose**

Confirms that the subscription has been cancelled.



## 🔁 Reliability & Design Principles

### Parallel Execution

The delete_old_files task uses a Celery group() to process users in parallel, improving scalability.


### Fault Tolerance

Deletion tasks:

- Skip individual failures
- Log errors
- Continue processing remaining items

This prevents partial failure from stopping the entire cleanup job.

