# Integrating Stripe with the Project

To integrate Stripe with our Django project, we need to first create a Stripe account. Once the account is created, we must obtain the **Stripe Secret Key** from the Stripe dashboard and store it in our project's environment variables.

### Steps:
1. Retrieve your **Stripe Secret Key** from the Stripe dashboard.
2. Store the key in the `.env` file:

   ```env
   STRIPE_SECRET_KEY=sk_live_XXXXXXXXXXXXXXXXXXXXXXXX
   ```

This secret key will be used to authenticate API requests to Stripe.


# Customers

For each user created in our Django project, we will create a corresponding customer in Stripe. This ensures that each user has a unique record in Stripe, which we will use for subscription management and payment tracking.

### Customer Creation:
When a user registers in our Django app, we create a customer in Stripe with the following details:
- **Email**: User's email address
- **Metadata**: Includes the user ID from our database

We store the **Stripe customer ID** in our database for later use in subscription management.

# Products

In Stripe, a **Product** represents a service we offer for subscription. Each product defines a pricing plan that users can subscribe to.

### Creating Products
We will create products in Stripe to represent the subscription plans we offer. Each product will have:
- **Name**: The plan name
- **Description**: A brief description of what the plan includes
- **Recurring Pricing**: Monthly or yearly
- **Metadata**: Any additional details we may need

### Example Products

#### **Basic Plan**
- Name: `Basic Subscription`
- Description: `Allows users to store up to 100GB of data.`
- Price: `$5 per month`
- Stripe Pricing ID: `price_1XYZ12345` (this ID will be stored in our database)

#### **Premium Plan**
- Name: `Premium Subscription`
- Description: `Allows users to store up to 1TB of data.`
- Price: `$15 per month`
- Stripe Pricing ID: `price_1XYZ67890`

We store the **price ID** in our database to associate it with the plan.

