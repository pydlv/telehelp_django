# Telehelp Django Backend

Django REST API backend for the [Telehelp](https://github.com/pydlv/telehelprn) mobile application — a telehealth platform connecting patients with healthcare providers for virtual appointments.

## Features

- **User authentication** — token-based auth, registration, email verification, and password reset
- **Two account types** — patients and providers
- **Provider discovery** — patients can browse and request providers
- **Availability scheduling** — providers define their available time slots
- **Appointment management** — request, confirm, and cancel appointments
- **Video sessions** — OpenTok (TokBox) integration for in-app video calls
- **Profile management** — edit profile info and upload profile pictures to S3/DigitalOcean Spaces
- **Push notifications** — send notifications to mobile devices via APNs/FCM

## Tech Stack

- **Python 3 / Django 3.1**
- **Django REST Framework** — API layer
- **PostgreSQL** — primary database
- **OpenTok (TokBox)** — video calling
- **AWS S3 / DigitalOcean Spaces** — file storage (profile images)
- **django-push-notifications** — mobile push notifications

## Prerequisites

- Python 3.8+
- PostgreSQL

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pydlv/telehelp_django.git
cd telehelp_django
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the database

Create a PostgreSQL database named `telehelp_django` and update the database credentials in `telehelp_django/settings/base.py` (or override them in a local settings file).

### 5. Run migrations

```bash
python manage.py migrate
```

### 6. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

The API will be available at `http://localhost:8000`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api-token-auth/` | Obtain an auth token (login) |
| POST | `/signup/` | Register a new user account |
| GET/POST | `/verify/` | Email verification |
| POST | `/reset-password/` | Request a password reset |
| GET | `/profile/` | Get the authenticated user's profile |
| PATCH | `/editprofile` | Update profile information |
| POST | `/upload-profile-picture` | Upload a profile picture |
| GET | `/providers/` | List available providers |
| POST | `/providers/request` | Send a provider request |
| GET | `/get-availability-schedules` | Get the authenticated provider's schedules |
| GET | `/get-availability-schedules/<provider_uuid>` | Get a specific provider's schedules |
| POST | `/availability-schedules/create` | Create an availability schedule |
| DELETE | `/availability-schedules/delete` | Delete an availability schedule |
| GET | `/get-my-appointments` | List the authenticated user's appointments |
| GET | `/get-available-appointments` | List available appointment slots |
| POST | `/cancel-appointment` | Cancel an appointment |
| GET | `/get-ot-token/<appointment_uuid>` | Get an OpenTok token for a video session |
| POST | `/end-appointment/<appointment_uuid>` | Mark an appointment as ended |
| POST/GET | `/device/` | Register a device for push notifications |

Authentication is required for all endpoints except login, signup, and email verification. Pass the token in the `Authorization` header:

```
Authorization: Token <your-token>
```

## Related

- **Mobile frontend:** [pydlv/telehelprn](https://github.com/pydlv/telehelprn) — React Native app for iOS and Android
