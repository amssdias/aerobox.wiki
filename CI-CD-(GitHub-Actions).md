# CI/CD — Current Pipeline (GitHub Actions)

This page documents the **current CI pipeline** for **Aerobox**.  
Right now we focus on **validating code quality through tests, coverage, and migration safety checks** on every push to `master`.


## 🎯 Goals (for now)

- ✅ Catch broken logic with automated tests
- ✅ Track code coverage and spot untested areas
- ✅ Prevent “forgot to run makemigrations” surprises
- 🚫 No automatic deployment yet (deployment checks are currently disabled)



## 🧠 When it runs

### Trigger

The workflow runs on:

- **push** → branch **`master`**
    
```yaml
on:  
  push:  
    branches:  
      - master
```



## 🧩 Jobs Overview

Job | Purpose | Outcome
-- | -- | --
🧪 Tests | Run Django tests on key apps (parallel) | Fails if tests fail
📊 Coverage | Run tests with coverage and print report | Fails if tests/coverage command fails
📋 Migrations | Ensure no pending migrations exist | Fails if makemigrations --check detects changes
🚀 Deployment Checks | Django check --deploy | Disabled (if: false)



## 🧪 Job: Tests

### What it does

Runs Django tests in parallel for selected apps:

- `apps.cloud_storage`
- `apps.features`
- `apps.payments`
- `apps.profiles`
- `apps.subscriptions`
- `apps.users`

### Command

```bash
pipenv run python3 manage.py test --parallel auto \  
  apps.cloud_storage apps.features apps.payments apps.profiles apps.subscriptions apps.users \  
  --settings=config.settings.settings_tests
```

### Key notes

- Uses a reusable composite action to set up the environment (Python, dependencies, translations).
- `--parallel auto` speeds up CI.



## 📊 Job: Coverage

### What it does

Runs tests under `coverage`, then prints a coverage report.

### Commands

```bash
pipenv run coverage run --rcfile=.coveragerc manage.py test --settings=config.settings.settings_tests  
pipenv run coverage report
```

### Key notes

- Currently only prints report output in logs.
- No minimum threshold enforced yet (we can add later if needed).



## 📋 Job: Migrations

### What it does

Ensures there are **no pending migration changes**.

This catches cases where someone changes models but forgets to commit migration files.

### Command

```bash
pipenv run python manage.py makemigrations --check --dry-run --settings=config.settings.settings_tests
```

### Key notes

- This job **does not** use the reusable action yet.
- It installs dependencies with plain `pipenv install` (no `--dev`).



## 🚀 Job: Deployment Checks (currently disabled)

### Status

This job is intentionally disabled:

```yaml
if: false
```

### What it would do (when enabled)

Runs Django production safety checks:

```bash
pipenv run python manage.py check --deploy --settings=config.settings.settings_production
```

### Secrets required

- `SECRET_KEY`
- `CSRF_TRUSTED_ORIGINS`



## ♻️ Reusable Action: `setup-environment-test`

We use a composite action to avoid repeating boilerplate across jobs.

### Name

**🛠️ Setup Python and Project Dependencies**

### What it installs / prepares

- Python **3.9**
- `gettext` (required for translation compilation)
- `pipenv`
- Cached Pipenv virtualenvs (`~/.local/share/virtualenvs`)
- Project dependencies with `pipenv install --dev`
- Compiles translations via `compilemessages`


### Why we compile translations in CI

If translation files (`.po`) were updated but `.mo` compilation is required, this step prevents runtime issues and ensures CI reflects real execution.

