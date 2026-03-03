# 🧠 Plans & Feature System

Aerobox uses a **metadata-driven feature system** to control what functionality is available to users based on their subscription plan.

This system allows:

- Flexible feature enablement
- Plan-based configuration
- Per-feature metadata overrides
- Future extensibility without schema changes



# 🏗 Core Concepts

Aerobox separates business capabilities into three layers:

1. **Feature** → What functionality exists
2. **Plan** → What a user subscribes to
3. **PlanFeature** → How a feature behaves inside a specific plan



## 🧩 Feature

Represents a capability of the system.

Examples:

- `cloud_storage`
- `file_preview`
- `file_sharing`
- `folder_creation`
- `basic_support`

Each Feature contains:

- `code` (unique identifier)
- `name`
- `description`
- `metadata` (default configuration)
- `is_active`

Metadata allows a feature to define configurable behavior.

Example:

```json
{
  "max_storage_mb": 2048,
  "max_file_size_mb": 200
}
```


## 📦 Plan

Represents a subscription tier.

A Plan:

- Has pricing (monthly/yearly)
- Can include multiple features
- May override feature metadata
- Can be marked as is_free

Examples:

- Free
- Pro
- Business

A user can have only one active subscription at a time.



## 🔗 PlanFeature (Override Layer)

`PlanFeature` connects a Plan with a Feature and allows metadata overrides.

This enables:

Feature default metadata

Plan-specific metadata override
= Effective configuration

Example:

Feature (cloud_storage default):
```json
{
  "max_storage_mb": 500
}
```

Pro Plan override:
```json
{
  "max_storage_mb": 2048
}
```

Effective result:
```json
{
  "max_storage_mb": 2048
}
```



## ⚙️ Effective Configuration Resolution

When the system needs feature configuration:

`plan.effective_feature_metadata(feature_code)`

Resolution logic:

1. Get default Feature metadata
2. Merge PlanFeature metadata (if exists)
3. Override default keys
4. Return final dictionary

This keeps the system:

- Clean
- Extensible
- Database-efficient
- Schema-stable



## 🚀 Adding a New Feature

One of the main advantages of this architecture is that adding a new feature does not require schema changes to the Plan or Subscription models.

To introduce a new feature:

1. Add a new unique `code` to the `Feature` model (via migration).
2. Optionally define default `metadata` values for that feature.
3. Link the feature to one or more Plans through PlanFeature.
4. Implement business logic that reads the feature configuration using:
`plan.effective_feature_metadata(feature_code)`