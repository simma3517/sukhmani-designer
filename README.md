Sukhmani Designer – Boutique Website

A live, mobile-responsive website for Sukhmani Designer, a boutique offering bridal wear, Punjabi suits, party wear and custom tailoring. Customers can browse collections, view the gallery, leave reviews and book consultation appointments online. The owner is notified instantly by email and WhatsApp.

🌐 Live: sukhmanidesigner.store

✨ Features
Home, Collections, Gallery and Contact pages: a clean, mobile-first boutique storefront
Appointment booking: customers choose a service, date and time, and add notes
Services: Bridal Consultation, Punjabi Suit Design, Party Wear Styling, Custom Tailoring, Measurement Appointment
Bookings are saved to the database
The owner gets an email and an automatic WhatsApp alert
The customer gets a confirmation email (if they gave an email) and a pre-filled WhatsApp link to confirm directly
Customer reviews: visitors can post a 1–5★ rating and review. The rating is validated and kept within 1–5.
Admin panel: the owner manages appointments (search, filter by service or date) and reviews (approve or hide) through Django Admin
Non-blocking notifications: email and WhatsApp alerts run in a background thread, so the booking page responds instantly
Custom 404 and 500 error pages
🛠 Tech Stack
Layer	Technology
Backend	Python 3.12, Django 5.1
Frontend	Django Templates, HTML, CSS, JavaScript, Bootstrap 5 (crispy-forms)
Database	SQLite
Email	SMTP (Brevo) over SSL
WhatsApp	CallMeBot gateway, with fallback to the Meta WhatsApp Cloud API
Static files	WhiteNoise
Server	Gunicorn
Hosting	Render, with a custom domain
🏗 How Booking Works
Customer fills appointment form
        │
        ▼
POST /appointment/  →  validate required fields
        │
        ▼
Save Appointment to database
        │
        ├──► Background thread:
        │       • Email to owner
        │       • Confirmation email to customer
        │       • WhatsApp alert to owner (CallMeBot → Meta API fallback)
        │
        ▼
Success page + pre-filled WhatsApp link for the customer
📁 Project Structure
sukhmani-designer/
├── config/            # Project settings, URLs, WSGI/ASGI
├── boutique/          # Main app
│   ├── models.py      # Appointment, Review
│   ├── views.py       # Pages, booking, reviews, error handlers
│   ├── whatsapp.py    # WhatsApp alert logic (CallMeBot + Meta API)
│   ├── admin.py       # Admin panel configuration
│   └── urls.py
├── templates/         # HTML templates
├── static/            # CSS, JS, images
├── build.sh           # Render build script
├── requirements.txt
└── manage.py
Data Models

Appointment: name, phone, email, appointment_date, appointment_time, service, notes, created_at

Review: name, rating, review, is_approved, created_at

Routes
URL	Page
/	Home
/collections/	Collections
/gallery/	Gallery
/reviews/	View and post reviews
/contact/	Contact
/appointment/	Book an appointment
/admin/	Owner admin panel
🚀 Run Locally
bash
git clone https://github.com/simma3517/sukhmani-designer.git
cd sukhmani-designer

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # for the admin panel
python manage.py runserver

Open http://127.0.0.1:8000

🔐 Environment Variables

Set these on your host (for example in the Render dashboard). Never commit real values to Git.

Variable	Purpose
SECRET_KEY	Django secret key
DJANGO_DEBUG	True locally, False in production
ALLOWED_HOSTS	Comma-separated extra hostnames
EMAIL_HOST_PASSWORD	SMTP password for sending emails
WHATSAPP_API_TOKEN	Meta WhatsApp Cloud API token
WHATSAPP_PHONE_NUMBER_ID	Meta WhatsApp sender phone number ID
WHATSAPP_DESIGNER_PHONE	Owner's WhatsApp number to receive alerts
CALLMEBOT_API_KEY	CallMeBot API key (optional)
☁️ Deployment (Render)
Create a Web Service on Render from this repository
Build command: ./build.sh (installs packages, collects static files, runs migrations)
Start command: gunicorn config.wsgi:application
Add the environment variables above
Point the custom domain's DNS to Render. HTTPS is handled automatically.
🔭 Future Improvements
Move from SQLite to PostgreSQL for persistent production storage
Prevent double-booking of the same date and time slot
Add review moderation before reviews go live
Use a task queue (for example Celery) instead of threads for notifications
Add a product catalogue manageable from the admin panel
👤 Author

Simranjit Singh: designed, built and deployed this website for a family-run boutique business. GitHub: @simma3517
