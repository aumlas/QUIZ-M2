M5 Lesson 2 - Connect to PostgreSQL and Display Data

This project demonstrates the M2 lesson requirements:
- Create a Django model `Member`
- Register `Member` in `admin.py`
- Configure PostgreSQL settings via environment variables
- Run migrations
- Display `Member` data on the index page

Run locally:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

For Docker Compose with PostgreSQL:

```bash
docker compose up --build
```

Open `http://127.0.0.1:8000/` and use Django admin at `http://127.0.0.1:8000/admin`.
