# 💳 Stripe Integration Guide
This document explains how Stripe is integrated into our Django project for customer management, subscription handling, and payment processing.

## 🚀 Getting Started
To integrate Stripe, you need to create a Stripe account and retrieve your API keys.

### 1️⃣ Obtain Your Stripe API Keys

1. Log in to your [Stripe Dashboard](https://dashboard.stripe.com/).
2. Navigate to Developers → API Keys.
3. Copy the Secret Key and Webhook Secret (for handling Stripe events).

#### Current API Version

- 2025-04-30.basil

### 2️⃣ Store API Keys in Environment Variables
Add the keys to your .env file:

```env
# Stripe API Keys
STRIPE_SECRET_KEY=sk_live_XXXXXXXXXXXXXXXXXXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_XXXXXXXXXXXXXXXXXXXXX
```

## 🔧 Stripe Configuration Requirements

To ensure smooth subscription management and payment handling, make sure the following settings are properly configured in your Stripe account:

### 1️⃣ Failed Payment Retries
- Configure the number of days and attempts for retrying failed payments under Billing → Subscriptions → Retry Rules in your Stripe Dashboard.
- Define to cancel the subscription as unpaid after all retry attempts are exhausted.

### 2️⃣ Subscription Status After Failed Payments
- Decide how subscriptions should behave when all retry attempts fail:
  - Cancel the subscription (removes access).
  - Set this under Billing → Subscriptions → Manage Failed Payments in Stripe.

### 3️⃣ Invoice URLs for Users
- Enable hosted invoice pages so users can access, view, and pay invoices directly via Stripe.
- Ensure that invoice links are included in your customer communication (emails, UI, or support responses).
- You can retrieve these URLs via the Stripe API (invoice.hosted_invoice_url).


By correctly setting up these configurations, you ensure a more reliable billing experience for your users and minimize disruptions due to failed payments.

## 👤 Customers in Stripe

Every user in our Django app is associated with a Stripe customer.

### 🔹 When is a Customer Created?
A Stripe customer is created when a new user registers in our app. The customer is created with:

- **Email** → User’s registered email
- **Metadata** → Stores user_id from our database
- **Stripe Customer ID** → Stored in our database for future reference

## 📦 Products & Subscription Plans

Stripe Products represent the services or subscription plans we offer. Each Product has an associated Price ID that determines the cost.

### 🔹 Creating Products in Stripe
You can create products via the Stripe Dashboard or via API.

#### Example Plans

| **Plan Name**    | **Description**   | **Price**     | **Stripe Price ID** |
|--------------|---------------|-----------|-----------------|
| **Basic Plan**   | 100GB storage | 5€/month  | price_4123412   |
| **Premium Plan** | 1TB storage   | 15€/month | price_1234123   |

👉 Store the Stripe Price ID in the database to associate it with a plan.

## 🔄 Handling Payments & Webhooks

### ✅ Payment Flow
1. User selects a subscription plan in our app.
2. We use Stripe’s Checkout Session or PaymentIntent API to process the payment.
3. Stripe confirms the payment and triggers a webhook event.
4. The webhook updates the user's subscription status in our database.

### ⚠️ Handling Stripe Webhooks in Django

Stripe sends webhook events when payments succeed, fail, or subscriptions are canceled.

#### 📌 Webhook Events We Handle:

- `invoice.created` → Creates invoice (Payments)
- `invoice.finalized` → Marks an invoice as finalized and ready for payment processing
- `invoice.paid` → Confirms a successful payment (WIP)
- `invoice.payment_failed` → A scheduled renewal payment attempt failed.
- `customer.subscription.create` → Create user’s subscription
- `customer.subscription.updated` → Updates user’s subscription details
- `customer.subscription.deleted` → Cancels a user’s subscription


##### 👉 Webhook URL:

Set up the webhook URL in **Stripe Dashboard**:

`https://yourdomain.com/api/stripe/webhook/`

## Code

### 🧾 `stripe.checkout.Session.create(...)` Parameter Reference


<!--StartFragment-->
Parameter | Description
-- | --
customer | The ID of the Stripe Customer object. Links the checkout session to a specific customer.
payment_method_types | List of accepted payment methods (e.g., ["card"]). Uses your PaymentMethodChoices.values.
line_items | Items being purchased. Here, it's a subscription price (price) and quantity of 1.
mode | Type of Checkout: "subscription" is used for recurring billing.
success_url | Redirect URL after successful payment. Usually leads to a confirmation or dashboard page.
cancel_url | Redirect URL if the customer cancels the payment. Usually leads back to pricing or checkout page.
automatic_tax | { "enabled": True } enables Stripe’s automatic tax calculation for sales tax, VAT, etc.
customer_update | { "address": "auto" } automatically updates the customer’s saved address if modified at checkout.
<!--EndFragment-->
