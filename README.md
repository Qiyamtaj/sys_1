# Roxy Davis Foundation: Volunteer Management System

A web app I built in 2023 for the Roxy Davis Foundation, a Cape Town non-profit that runs free surf therapy for people with disabilities. Its beach sessions rely on large teams of volunteers, and this system replaced paper sign-up sheets and manual hour counting.

## What it does

- **Registration:** online sign-up forms for volunteers and adaptive surfers, with emergency contacts, availability and ocean-confidence details.
- **QR-code check-in:** each volunteer gets a personal QR code. Scanning it at a session starts and stops a timer, so hours and attendance are tracked automatically.
- **Admin dashboard:** search and filter volunteers and surfers, view and edit profiles, and manage events on a calendar.
- **Reporting:** statistics on volunteer hours and attendance for the foundation's reports.

## Tech stack

- Python and Django 4.1, with a custom user model
- PostgreSQL
- Tailwind CSS with Flowbite
- jsQR for in-browser QR scanning
- Celery for scheduled background tasks

## Running it locally

1. Clone the repository and create a virtual environment:
   ```bash
   python -m venv env
   source env/bin/activate
   pip install -r requirements.txt
   npm install
   ```
2. Copy `.env.example` to `.env` and fill in your own secret key and database details.
3. Create a PostgreSQL database matching your `.env`, then run:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   npm run dev          # builds the Tailwind CSS
   python manage.py runserver
   ```

## Security notes

All secrets (Django secret key, database password) are loaded from environment variables and are never committed. Personal data, uploads and database backups are excluded through `.gitignore`.

## Screenshots

Shown with made-up demo data; no real volunteer information is used.

**QR code check-in:** scanning a volunteer's code starts tracking their hours.

![QR code check-in](docs/screenshots/qr-check-in.png)

**Advanced search and export:** filter members and export selected records to Excel.

![Advanced search and export](docs/screenshots/advanced-search.png)

**Admin dashboard**

![Admin dashboard](docs/screenshots/admin-dashboard.png)

**Events calendar**

![Events calendar](docs/screenshots/events-calendar.png)

**Volunteer profile** with personal QR code

![Volunteer profile](docs/screenshots/volunteer-profile.png)

**Public homepage**

![Homepage](docs/screenshots/homepage.png)
