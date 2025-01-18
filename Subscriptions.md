# Subscription Status Overview
The subscription system uses a set of statuses to define the lifecycle of a user's subscription. This document explains each status, its purpose, transitions, and examples for clarity.

## Status Definitions

- `active`: The subscription is currently in use.
- `inactive`: The subscription is queued for future use or paused temporarily.
- `expired`: The subscription has naturally ended after reaching its `end_date`.
- `canceled`: The subscription was explicitly terminated by the user before its `end_date`.

Active → Expired: The subscription ends when the end_date passes.
Active → Canceled: The user cancels the subscription early.
Inactive → Active: A queued subscription becomes active when start_date is reached.
Inactive → Canceled: A queued subscription is canceled before activation.

