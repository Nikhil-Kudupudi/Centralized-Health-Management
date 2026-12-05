# Centralized Health Management

A Django project that models a hospital network's data (users, patients, doctors, hospitals, appointments, diagnoses, prescriptions, reports, visits, payments) and exposes it through a chart dashboard and a raw query page. The same domain is implemented twice: a relational version (`management`, MySQL) and a document version (`management_mongo`, MongoDB).

## Features

- **Analytics dashboard** at `/`: five matplotlib charts rendered server-side (as inline base64 PNGs) from SQL aggregates:
  - hospitals with above-average appointment counts
  - appointments per month
  - share of patients treated per specialization
  - doctors per specialization
  - payment status by hospital
- **SQL console** at `/api/run_query`: submit a SQL statement via the `query` form field and see the rows in a table.
- **Mongo browser** at `/api/run_mongoquery`: enter a collection name in the `query` field and see its documents.
- Relational schema (11 tables) in `management/models.py` with migrations; equivalent mongoengine documents in `management_mongo/models.py`.

## Tech stack

| Layer | Technology |
|---|---|
| Web framework | Django 5.1 (Django REST framework listed in `INSTALLED_APPS`, not otherwise used) |
| SQL database | MySQL (`mysqlclient` driver), database `healthmanagement` |
| Document database | MongoDB (`mongoengine`, `pymongo`; a `djongo` entry also appears in settings) |
| Charts / data | pandas, matplotlib |

## Project structure

```
HealthManagement/    project settings, URL routing, wsgi/asgi
management/          SQL models, migrations, dashboard + SQL console views, templates
management_mongo/    mongoengine models, Mongo collection viewer, template
manage.py
```

## Setup and run

There is no requirements file; install the packages the code imports:

```bash
pip install django djangorestframework mysqlclient pandas matplotlib mongoengine pymongo djongo
```

1. Start MySQL and create a database named `healthmanagement`.
2. Edit the `DATABASES` block in `HealthManagement/settings.py` to match your MySQL user/password/host (the committed values are placeholders for a local setup).
3. Apply migrations and run:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
4. Load your own data into the tables; no seed data is included. The dashboard needs rows in `appointment`, `hospital`, `doctor`, `patient_doctor` and `payment`.
5. For the Mongo page, run MongoDB on `localhost:27017` with a `healthmanagement` database (the address is hardcoded in `management_mongo/views.py`).

## Configuration

All configuration is hardcoded in `HealthManagement/settings.py` (database engine/name/user/password/host/port, `SECRET_KEY`, `ALLOWED_HOSTS`) and the Mongo URI in `management_mongo/views.py`. Nothing is read from environment variables.

## Known limitations / next steps

- **Do not expose this app.** `/api/run_query` is CSRF-exempt, unauthenticated, and executes arbitrary SQL; the Mongo endpoint is likewise unauthenticated. Treat it as a local learning project only.
- Credentials and `SECRET_KEY` are hardcoded dev values; move them to environment variables and set `DEBUG`/`ALLOWED_HOSTS` properly before any deployment.
- No automated tests (`tests.py` files are stubs), no dependency pinning, no Docker or CI.
- The Mongo models and the Mongo view are not wired together (the view uses `pymongo` directly), and an empty collection raises an error.
- The Mongo model set omits the `PatientDoctor` link table.
