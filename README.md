# 🍋 Little Lemon: Meta Back-End Developer Capstone

A Django REST API for **Little Lemon**, a fictional restaurant. It handles the menu, table bookings and user authentication, and serves a simple landing page. It is the capstone project for the [Meta Back-End Developer Professional Certificate](https://www.coursera.org/professional-certificates/meta-back-end-developer) on Coursera.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## ✨ Features

- **Menu management**: list, create, retrieve, update and delete menu items through a REST API
- **Table bookings**: create and manage reservations (name, date, time slot)
- **Authentication**: token-based auth using DRF's `TokenAuthentication` plus user registration and login through [Djoser](https://djoser.readthedocs.io/)
- **Protected endpoints**: all API views require authentication by default (`IsAuthenticated`)
- **Django admin**: manage menu items from the admin panel
- **Landing page**: a simple HTML welcome page served at `/restaurant/`

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Framework | Django, Django REST Framework |
| Auth | DRF Token Authentication, Djoser |
| Database | SQLite |

## 📁 Project Structure

```
Meta-Backend-Capstone/
└── littlelemon/
    ├── manage.py
    ├── db.sqlite3
    ├── littlelemon/          # Project config (settings, root URLs, WSGI/ASGI)
    ├── restaurant/           # Main app
    │   ├── models.py         # Booking, Menu, MenuItem
    │   ├── serializers.py    # Menu, Booking and User serializers
    │   ├── views.py          # API views and viewsets
    │   ├── urls.py           # Restaurant routes
    │   └── migrations/
    ├── templates/index.html  # Landing page
    ├── static/css/
    └── tests/
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or newer
- `pip`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Husain-Vora/Meta-Backend-Capstone.git
cd Meta-Backend-Capstone/littlelemon

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install django djangorestframework djoser

# 4. Apply migrations
python manage.py migrate

# 5. (Optional) Create an admin user
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

The app is now available at **http://127.0.0.1:8000/restaurant/**.

## 🔌 API Endpoints

All API endpoints require an `Authorization: Token <your-token>` header unless noted.

### Authentication

| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| `POST` | `/auth/users/` | Register a new user | No |
| `POST` | `/auth/token/login/` | Log in and get a token (Djoser) | No |
| `POST` | `/restaurant/api-token-auth/` | Get a token (DRF built-in) | No |

### Menu

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/restaurant/menu/` | List all menu items |
| `POST` | `/restaurant/menu/` | Create a menu item |
| `GET` | `/restaurant/menu/<id>` | Retrieve a menu item |
| `PUT` / `PATCH` | `/restaurant/menu/<id>` | Update a menu item |
| `DELETE` | `/restaurant/menu/<id>` | Delete a menu item |

`/restaurant/menu-items/` is an alias for the same routes.

### Bookings

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/restaurant/booking/tables/` | List all bookings |
| `POST` | `/restaurant/booking/tables/` | Create a booking |
| `GET` / `PUT` / `PATCH` / `DELETE` | `/restaurant/booking/tables/<id>/` | Retrieve, update or delete a booking |

### Other

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/restaurant/` | Landing page (HTML) |
| `GET` | `/restaurant/message/` | Protected test endpoint |
| `GET` | `/admin/` | Django admin |

### Example usage

```bash
# Register
curl -X POST http://127.0.0.1:8000/auth/users/ \
  -H "Content-Type: application/json" \
  -d '{"username": "husain", "password": "a-strong-password", "email": "you@example.com"}'

# Get a token
curl -X POST http://127.0.0.1:8000/auth/token/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "husain", "password": "a-strong-password"}'
# → {"auth_token": "<token>"}

# Create a menu item
curl -X POST http://127.0.0.1:8000/restaurant/menu/ \
  -H "Authorization: Token <token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Greek Salad", "price": 12, "menu_item_description": "Feta, olives, cucumber"}'

# Book a table
curl -X POST http://127.0.0.1:8000/restaurant/booking/tables/ \
  -H "Authorization: Token <token>" \
  -H "Content-Type: application/json" \
  -d '{"first_name": "Husain", "reservation_date": "2026-11-10", "reservation_slot": 12}'
```

## 🗄️ Data Models

| Model | Fields |
|---|---|
| **Menu** | `name`, `price` (integer), `menu_item_description` |
| **Booking** | `first_name`, `reservation_date`, `reservation_slot` (default `10`) |
| **MenuItem** | `title`, `price` (decimal), `inventory` |

## 🛣️ Possible Improvements

- Add a `requirements.txt` to pin dependencies
- Move `SECRET_KEY` and `DEBUG` into environment variables
- Update the model tests in `tests/` and rename the file so Django can discover it (`test_models.py`)
- Add tests for the API endpoints
- Deploy to the cloud (AWS or similar) with a production database

## 👤 Author

**Husain Vora**: [GitHub](https://github.com/Husain-Vora) · [LinkedIn](https://www.linkedin.com/in/YOUR_LINKEDIN)

## 📄 License

Built as a learning project for the Meta Back-End Developer Professional Certificate.
