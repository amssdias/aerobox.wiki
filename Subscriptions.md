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
