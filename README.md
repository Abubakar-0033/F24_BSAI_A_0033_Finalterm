# CampusFix: University IT Helpdesk Ticket System

Django project `helpdesk_project`, app `tickets`, SQLite, Bootstrap 5 (loaded from a CDN, so styling needs internet).

## Run on Windows (PowerShell)

    py -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe manage.py migrate
    .\.venv\Scripts\python.exe manage.py runserver

If `db.sqlite3` is missing, run `manage.py createsuperuser` and add data in the admin.

## Pages

- `/` ticket list
- `/tickets/new/` new ticket
- `/tickets/<pk>/` detail, `/tickets/<pk>/edit/` edit (reporter only)
- `/accounts/login/`, `/register/`, `/admin/`

## Tests

    .\.venv\Scripts\python.exe manage.py test
