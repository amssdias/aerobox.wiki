# 🧪 Testing Strategy

Aerobox follows a **backend-first testing strategy** to ensure the reliability of business logic, API endpoints, and core services.

The goal of the testing strategy is to:

- Ensure **core functionality works correctly**
- Prevent **regressions when adding new features**
- Maintain **confidence when refactoring**
- Guarantee **safe deployments through CI**

Tests run automatically in **GitHub Actions** on every push to `master`.



# 🎯 Testing Principles

Aerobox testing follows a few simple principles:

### Test business logic first

Critical logic (services, permissions, storage logic, subscriptions) should always be tested.

### Keep tests fast

Tests should run quickly so they can be executed frequently during development and CI.

### Test behaviour, not implementation

Tests verify **expected outcomes**, not internal implementation details.

### Avoid unnecessary mocks

Prefer testing real interactions unless external services are involved.



# 🧩 Types of Tests

Aerobox mainly uses **unit tests** and **integration tests**.



## Unit Tests

Unit tests verify **isolated logic** such as:

- Services
- Model methods
- Utility functions
- Feature flag logic
- Storage calculations

Example:

```python
class StorageQuotaServiceTests(TestCase):  
  
    def test_user_cannot_exceed_storage_limit(self):  
        ...
```

Unit tests should be:

- Fast
- Focused
- Independent



## Integration Tests

Integration tests verify that **multiple components work together**.

Examples:

- API endpoints
- Authentication flows
- Subscription activation
- File upload workflow

Example:

```python
class FileUploadAPITest(APITestCase):  
  
    def test_user_can_upload_file(self):  
        ...
```

These tests validate:

- serializers
- views
- permissions
- database interactions



# 🧱 Test Structure

Tests are organized **per app**.

Example:

```
apps/  
  cloud_storage/  
    tests/  
      test_models.py  
      test_services.py  
      test_views.py  
  
  subscriptions/  
    tests/  
      test_plans.py  
      test_payments.py
```

This keeps tests **close to the code they verify**.



# ⚙️ Running Tests

### Run all tests

```bash
pipenv run python manage.py test --settings=config.settings.settings_tests
```

### Run tests in parallel

```bash
pipenv run python manage.py test --parallel auto
```

Parallel execution speeds up test runs locally and in CI.


### Run tests for a specific app

```bash
pipenv run python manage.py test apps.cloud_storage
```

### Run a specific test file

```bash
pipenv run python manage.py test apps.cloud_storage.tests.test_services
```



# 📊 Test Coverage

Coverage is tracked using **coverage.py**.

### Run coverage locally

```bash
pipenv run coverage run manage.py test --settings=config.settings.settings_tests  
pipenv run coverage report
```

Coverage helps identify **untested areas of the codebase**.

Currently coverage is **reported but not enforced with a threshold**.



# 🧪 CI Testing

All tests are executed in **GitHub Actions**.

Pipeline checks include:

Check | Purpose
-- | --
🧪 Tests | Ensure code works correctly
📊 Coverage | Track test coverage
📋 Migration checks | Prevent missing migrations


If any check fails, the pipeline fails.

This ensures **broken code never reaches production**.



# 🧰 Test Settings

Tests use a dedicated Django settings module:

```
config.settings.settings_tests
```

This configuration ensures:

- Isolated database
- Fast test execution
- Safe environment variables




# 🧱 Factories & Test Data

Factories are used to generate test data.

Factories live inside the corresponding app.

Example:

```
apps/users/factories.py  
apps/cloud_storage/factories.py
```

Factories allow tests to create objects easily:

```python
user = UserFactory()  
file = FileFactory(owner=user)
```



# 🚫 What We Avoid Testing

The following are **not usually tested directly**:

- Django internals
- Simple model fields without logic
- Third-party libraries

Tests should focus on **our own business logic**.



# 🔜 Future Testing Improvements

Planned improvements to the testing strategy include:

- API contract testing
- Load testing for file uploads
- Integration tests with S3
- Stripe webhook testing
- Minimum coverage threshold enforcement

