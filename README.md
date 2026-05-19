# BloodHub

BloodHub is a Django-based web application for managing blood donation requests and donor/patient profiles. The project includes role-based authentication, blood request creation, donor search, and a dashboard view for donors and patients.

## Project Structure

- `BloodHubPrj/` - Django project configuration
- `core/` - main app containing models, views, forms, and URLs
- `templates/` - HTML templates for public pages and dashboards
- `static/` - static assets including CSS, JS, and images
- `BloodHub_DB/` - SQLite database file used by Django
- `manage.py` - Django management command entrypoint

## Key Features

- Custom user model `CustomUser` with donor/patient roles
- Blood request model `BloodRequest` with status tracking
- Donor search by blood group and city
- Role-specific dashboard views
- Email notification when creating a new user account
- Profile update support including password changes

## Requirements

- Python 3.10+ (Django 5.0.2 generated project)
- Django

## Setup Instructions

1. Create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install Django and required packages:

```powershell
pip install django
```

3. Configure environment settings if needed.

> The project currently stores a `SECRET_KEY` and Gmail SMTP credentials in `BloodHubPrj/settings.py`. For production or security-sensitive use, move these values to environment variables and avoid committing them to source control.

4. Run database migrations:

```powershell
python manage.py makemigrations
python manage.py migrate
```

5. Create a superuser (optional):

```powershell
python manage.py createsuperuser
```

6. Start the development server:

```powershell
python manage.py runserver
```

7. Open the app in a browser:

- `http://127.0.0.1:8000/` for the main site
- `http://127.0.0.1:8000/admin/` for the Django admin panel

## Application URLs

- `/` - registration page
- `/login/` - login page
- `/logout/` - logout action
- `/dashboard/` - role-based dashboard
- `/update-profile/` - update profile page
- `/search/` - donor search for patients
- `/search_donors/` - public donor search page
- `/request-blood/` - blood request submission
- `/approve_request/<id>/` - approve a blood request

## Data Models

### `CustomUser`

- Extends `AbstractUser`
- Stores donor or patient role
- Includes blood type, phone, address, city, zip code, date of birth, and emergency contact flag

### `BloodRequest`

- Stores patient name, required blood group, hospital details, contact number, and request status
- Generates a unique 12-character `request_id`

## Notes

- Email delivery uses Gmail SMTP settings in `BloodHubPrj/settings.py`.
- The app auto-generates a username from the first and last name during registration.
- When registering users, the system sends a randomly generated password to the provider
