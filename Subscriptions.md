# Subscription Status Overview
The subscription system uses a set of statuses to define the lifecycle of a user's subscription. This document explains each status, its purpose, transitions, and examples for clarity.

## Status Definitions

- `active`: The subscription is currently in use.
- `inactive`: The subscription is not currently in use but may be reactivated later. Typically used for free plans.
- `past_due`: The latest payment attempt has failed, and the subscription is in a grace period while Stripe retries the charge. The user should be prompted to update their payment method.
- `expired`: The subscription has naturally ended after reaching its `end_date`.
- `canceled`: The subscription was terminated before its end_date, either by the user or due to a failed automatic renewal payment that was not recovered (stripe).

## Lifecycle Transitions

1. `active` → `expired`

- **When:** The subscription naturally ends after its `end_date`.
- **Action:** No further user activity is possible. The subscription becomes archival.
- **Example:**
  - User subscribes to a monthly plan starting on January 1. The plan ends on January 31 and transitions to `expired`.

2. `active` → `canceled`

- **When:** The user cancels the subscription before its natural end.
- **Action:** The subscription is terminated immediately or at the end of the current cycle (based on policy).
- **Example:**
  - User subscribes to a yearly plan starting on January 1. They cancel on March 15, and the subscription becomes `canceled`.

3. `inactive ` → `active`

- **When:** A queued subscription reaches its `start_date`.
- **Action:** The subscription is activated, allowing the user to use the plan's features.
- **Example:**
  - User upgrades their subscription to a new plan starting next month. The new subscription becomes active on February 1.

4. `inactive ` → `canceled`

- **When:** The user cancels a queued or paused subscription before activation.
- **Action:** The subscription is discarded and marked as canceled.
- **Example:**
  - User queues an upgrade for March 1 but decides to cancel it before it starts.
  - User payment failed all attempts.

5. `active` → `inactive`

- **When:** The subscription payment fails, and Stripe is retrying the charge.
- **Action:** The user still has a chance to update payment details before the subscription is fully canceled or marked as unpaid.
- **Example:**
  - A user subscribes to a monthly plan starting on January 1. The renewal attempt on February 1 fails, triggering Stripe's retry process. The subscription enters inactive status while retries are ongoing.

## Subscription Downgrade Flow

This document explains how subscription downgrades are handled in the system and why the implementation was designed this way.

### Endpoint: 
`POST /subscriptions/{id}/change-plan/`

Allows an authenticated user to downgrade their subscription to a lower plan.

### Request
```json
{
  "target_plan": 3
}
```

target_plan: ID of the plan to downgrade to.

### Responses

- `200` OK → Subscription downgrade requested successfully.
- `400` Bad Request → User is already on the lowest (free) plan.
- `403` Forbidden → User’s current storage usage exceeds the new plan’s limit.
- `500` Internal Server Error → Stripe modification failed.

## Key Logic

- Prevent invalid downgrades
  - If already on free → cannot downgrade further.
  - If storage usage > target plan limit → block until user reduces usage.
- Stripe integration
  - **Free plan** → use `cancel_at_period_end=True` (subscription ends gracefully).
  - **Paid** → **Paid downgrade** →
    - Update subscription with new price.
    - Use `proration_behavior="create_prorations"` to ensure correct billing.
    - Keep the `billing_cycle_anchor="unchanged"` so cycle doesn’t reset.
    - Use `payment_behavior="allow_incomplete"` to avoid hard failures.
- Error handling
  - Failures in Stripe modification return 500 with a user-friendly message.
  - All errors are logged with user ID, subscription ID, and target plan for debugging.

## Webhooks

```
customer.subscription.updated
```

- Added specifically to confirm subscription changes after Stripe applies them.
- Ensures backend is always in sync with Stripe state.
- Triggered after successful downgrade (including end-of-cycle changes).

