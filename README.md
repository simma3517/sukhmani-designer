# Sukhmani Designer – Boutique Website

A live, mobile-responsive Django website for a family boutique, with online appointment booking and instant owner alerts.

🌐 **Live:** [sukhmanidesigner.store](https://sukhmanidesigner.store)

## Features
- **Pages:** Home, Collections, Gallery, Reviews, Contact
- **Appointment booking:** choose a service, date and time. Each booking is saved to the database.
- **Instant alerts:** an email and WhatsApp message to the owner, plus a confirmation email and a pre-filled WhatsApp link for the customer
- **Background notifications:** alerts run in a separate thread, so the page responds instantly
- **Reviews:** customers post 1–5★ reviews
- **Admin panel:** the owner manages appointments and reviews through Django Admin
- **Custom 404 and 500 pages**

## Tech Stack
Python · Django · SQLite · HTML/CSS/JS · Bootstrap 5 · Brevo SMTP · WhatsApp Cloud API / CallMeBot · WhiteNoise · Gunicorn · Render

## Run Locally
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Set `SECRET_KEY`, `EMAIL_HOST_PASSWORD`, `WHATSAPP_API_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID` and `WHATSAPP_DESIGNER_PHONE` as environment variables.

## Future Improvements
PostgreSQL · double-booking prevention · review moderation · Celery for notifications

**Author:** Simranjit Singh ([@simma3517](https://github.com/simma3517)), built for a family-run boutique
