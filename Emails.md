# Configuring Email Sending in the Project

By default, this project is not set up to send real emails. Instead, any email actions (like password resets or notifications) are logged in the terminal for debugging purposes. If you want the project to send actual emails, you’ll need to configure an `.env` file with the correct settings.


## What Needs to Be Done?

To enable email functionality, you need to create a file named `.env` in the same directory as the `manage.py` file. This file will store the necessary settings to configure your email service.

### Required Variables

Add the following variables to your `.env` file:

```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
DEFAULT_FROM_EMAIL=
```

### What Do These Variables Mean?

- **EMAIL_BACKEND:** Specifies the backend that sends the emails. To send real emails, set this to `django.core.mail.backends.smtp.EmailBackend`.
- **EMAIL_HOST:** The SMTP server for the email provider you want to use (e.g., `smtp.gmail.com` for Gmail).
- **EMAIL_PORT:** The port to connect to the SMTP server. Use `587` for TLS (recommended).
- **EMAIL_USE_TLS:** Set this to True to use encryption for your email communication.
- **EMAIL_HOST_USER:** Your email address (e.g., `yourname@example.com`).
- **EMAIL_HOST_PASSWORD:** The password for the email address above.
- **DEFAULT_FROM_EMAIL:** The email address that will appear as the sender in outgoing emails.

## Example Configuration

### Here’s an example .env file for a Gmail account:

```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=youremail@gmail.com
EMAIL_HOST_PASSWORD=yourpassword
DEFAULT_FROM_EMAIL=youremail@gmail.com
```
Replace the placeholders (youremail@gmail.com, yourpassword) with your actual email and password. And check for gmail configurations on your account.

### Here’s an example .env file for a MailTrap account:

```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=youruser
EMAIL_HOST_PASSWORD=yourpassword
DEFAULT_FROM_EMAIL=youremail@gmail.com
```

## Choosing Your Email Service

The values for EMAIL_HOST and EMAIL_PORT depend on the email service you choose. Below are some common examples:

### Gmail

```env
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
```

### Outlook/Hotmail

```env
EMAIL_HOST=smtp.office365.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
```

### Yahoo Mail

```env
EMAIL_HOST=smtp.mail.yahoo.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
```

For other email services, refer to their documentation to get the correct SMTP settings.

