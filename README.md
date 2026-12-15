# School Management System

[![Python](https://img.shields.io/badge/Python-Django-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Status](https://img.shields.io/badge/Status-Learning%20Prototype-blue)](#project-status)

A Django web application prototype for capturing and managing student registration records. The project demonstrates form handling, server-side validation, Django models and migrations, database persistence, and administration through Django Admin.

## Project Overview

The application provides a student registration form that captures a student's name, email, course, registration date, age, and phone number. Valid submissions are saved using Django's ORM and can be managed through the built-in administration site.

This repository is an early-stage portfolio project. The README distinguishes implemented behavior from planned improvements so reviewers can assess the current scope accurately.

## Features Implemented

- Student registration form built with a Django `ModelForm`.
- Server-side form validation before saving records.
- CSRF protection on the registration form.
- Success feedback after a student record is saved.
- Student model with database migrations.
- Django Admin registration for managing student records.
- SQLite configured as the development database.

## Student Record

| Field | Purpose |
|---|---|
| Name | Student's name |
| Email | Contact email address |
| Course | Course or program name |
| Registration date | Date the student registered |
| Age | Student age |
| Phone number | Contact number |

## Application Flow

```text
User submits registration form
              |
              v
Django ModelForm validates submitted data
              |
        valid form?
          /       \
        yes        no
         |          |
         v          v
Save Student     Redisplay form with validation errors
         |
         v
Show success message
```

## Routes

| Route | Current behavior |
|---|---|
| `/` | Displays a basic welcome response |
| `/register/` | Displays and processes the student registration form |
| `/admin/` | Django Admin interface for authorized staff |

## Technology Stack

- Python
- Django
- Django ORM and migrations
- SQLite
- Django templates and forms
- HTML

## Run Locally

The repository currently has no dependency lockfile or `requirements.txt`. Create and activate a virtual environment, then install a Django version compatible with the project's migration history.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install Django
```

Before running the application, complete the `phone_number` model field by specifying its `max_length`; Django's model checks require a maximum length for a `CharField`. Then initialize the database and start the development server:

```bash
python manage.py check
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/register/` to view the registration form. To use `/admin/`, create a staff account with `python manage.py createsuperuser`.

## Project Status and Next Steps

This is a learning prototype, not a production-ready student information system. The registration flow and Django Admin integration are present; the root page is still a placeholder, and the student-list view is not yet connected to the active URL configuration.

Planned improvements include:

- Add a student directory with pagination, search, and filtering.
- Add authorized update and delete workflows.
- Add automated tests for form validation, registration, and access control.
- Add a pinned dependency manifest and repeatable setup instructions.
- Add authentication and role-based permissions for staff workflows.
- Move secrets and deployment settings to environment variables and complete Django's production deployment checklist.
- Add screenshots after the main user flows are complete.

## What This Project Demonstrates

- Translating a simple record-management requirement into Django models and forms.
- Validating and persisting user-submitted data through the ORM.
- Using migrations to evolve a relational data model.
- Applying CSRF protection and Django's built-in administration tooling.
- Identifying maintainability, testing, and deployment work needed before production use.

## Repository Purpose

This repository documents the development of a Django-based student registration application and the practical skills gained while building it. It is intended as a transparent portfolio project that can grow into a more complete, tested, and deployable school-management application.
