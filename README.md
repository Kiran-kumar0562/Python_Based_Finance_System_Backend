# 💰 Finance System — Django REST API

A clean, production-structured **Finance Tracking System** built with Django + Django REST Framework + MySQL.  
Supports full CRUD on financial records, role-based access control, JWT authentication, and analytics endpoints.

---

## 🏗 Project Structure

```
finance_system/
├── apps/
│   ├── users/                  # Custom user model, JWT auth, role logic
│   │   ├── models.py           # User model with role field (viewer/analyst/admin)
│   │   ├── serializers.py      # Register, login, profile serializers
│   │   ├── permissions.py      # Role-based DRF permission classes
│   │   ├── views.py            # Auth endpoints
│   │   └── urls.py
│   └── transactions/           # Core finance logic
│       ├── models.py           # Transaction + Category models
│       ├── serializers.py      # CRUD + analytics serializers
│       ├── services.py         # Business logic (summaries, analytics)
│       ├── filters.py          # URL-based filtering (date, category, type)
│       ├── views.py            # API views
│       ├── urls.py
│       └── management/
│           └── commands/
│               └── seed_data.py  # Demo data seeder
├── finance_system/
│   ├── settings.py
│   ├── urls.py                 # Root URL config + Swagger docs
│   └── wsgi.py
├── .env.example
├── manage.py
└── requirements.txt
```

---

## ⚙️ Setup Instructions

### 1. Clone and create a virtual environment

```bash
git clone <your-repo-url>
cd finance_system

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` with your MySQL credentials:

```
SECRET_KEY=your-secret-key
DEBUG=True
DB_NAME=finance_db
DB_USER=root
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=3306
```

### 4. Create the MySQL database

```sql
CREATE DATABASE finance_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Seed demo data

```bash
python manage.py seed_data
```

This creates 3 demo users and 60 sample transactions.

### 7. Start the server

```bash
python manage.py runserver
```

---

## 🔑 Demo Credentials (after seeding)

| Role     | Email                    | Password       |
|----------|--------------------------|----------------|
| Admin    | admin@finance.local      | Admin@1234     |
| Analyst  | analyst@finance.local    | Analyst@1234   |
| Viewer   | viewer@finance.local     | Viewer@1234    |

---

## 📡 API Endpoints

### Auth

| Method | Endpoint                      | Access | Description                   |
|--------|-------------------------------|--------|-------------------------------|
| POST   | `/api/auth/register/`         | Public | Register a new user           |
| POST   | `/api/auth/login/`            | Public | Login → returns JWT tokens    |
| POST   | `/api/auth/token/refresh/`    | Public | Refresh access token          |
| GET    | `/api/auth/me/`               | All    | Get current user profile      |
| GET    | `/api/auth/users/`            | Admin  | List all users                |

### Transactions

| Method | Endpoint                          | Access        | Description                  |
|--------|-----------------------------------|---------------|------------------------------|
| GET    | `/api/transactions/`              | All           | List own transactions        |
| POST   | `/api/transactions/`              | Admin         | Create a transaction         |
| GET    | `/api/transactions/<id>/`         | All           | Retrieve one transaction     |
| PUT    | `/api/transactions/<id>/`         | Admin         | Full update                  |
| PATCH  | `/api/transactions/<id>/`         | Admin         | Partial update               |
| DELETE | `/api/transactions/<id>/`         | Admin         | Delete a transaction         |

### Categories

| Method | Endpoint                              | Access | Description        |
|--------|---------------------------------------|--------|--------------------|
| GET    | `/api/transactions/categories/`       | All    | List categories    |
| POST   | `/api/transactions/categories/`       | Admin  | Create category    |
| GET    | `/api/transactions/categories/<id>/`  | All    | Retrieve category  |
| PUT    | `/api/transactions/categories/<id>/`  | Admin  | Update category    |
| DELETE | `/api/transactions/categories/<id>/`  | Admin  | Delete category    |

### Analytics

| Method | Endpoint                          | Access         | Description                                |
|--------|-----------------------------------|----------------|--------------------------------------------|
| GET    | `/api/transactions/summary/`      | All            | Income, expense, balance, monthly totals   |
| GET    | `/api/transactions/analytics/`    | Analyst, Admin | Detailed insights, ratio, top categories  |

### Docs

| URL               | Description              |
|-------------------|--------------------------|
| `/api/docs/`      | Swagger UI               |
| `/api/redoc/`     | ReDoc documentation      |

---

## 🔍 Filtering & Query Parameters

The list endpoint `/api/transactions/` supports:

| Param         | Example                  | Description               |
|---------------|--------------------------|---------------------------|
| `type`        | `?type=expense`          | Filter by income/expense  |
| `category`    | `?category=3`            | Filter by category ID     |
| `date_from`   | `?date_from=2024-01-01`  | Transactions from date    |
| `date_to`     | `?date_to=2024-06-30`    | Transactions up to date   |
| `search`      | `?search=rent`           | Search in notes           |
| `ordering`    | `?ordering=-amount`      | Sort by field             |
| `page`        | `?page=2`                | Pagination                |

---

## 🔐 Authentication

All protected endpoints require a Bearer JWT token in the `Authorization` header:

```
Authorization: Bearer <access_token>
```

Get your token by calling `POST /api/auth/login/` with email and password.

---

## 👥 Role Permissions Summary

| Action                        | Viewer | Analyst | Admin |
|-------------------------------|--------|---------|-------|
| View transactions             | ✅     | ✅      | ✅    |
| Filter transactions           | ✅     | ✅      | ✅    |
| View summary                  | ✅     | ✅      | ✅    |
| Access detailed analytics     | ❌     | ✅      | ✅    |
| Create / Update / Delete      | ❌     | ❌      | ✅    |
| Manage categories             | ❌     | ❌      | ✅    |
| List all users                | ❌     | ❌      | ✅    |

---

## 🧠 Design Decisions & Assumptions

- **Custom User model** replaces Django's default, using `email` as the login field with an added `role` field.
- **Service layer** (`services.py`) separates all business/analytics logic from views — keeping views thin and logic reusable and testable.
- **Transactions are user-scoped** — all queries are filtered by the authenticated user, so users only ever see their own data.
- **JWT tokens** carry the user's role in the payload, allowing stateless role verification.
- **Categories are shared** across all users (admin-managed). This is a reasonable assumption for a finance app where categories like "Food" or "Rent" are universal.
- **Soft assumption**: Admins are the only ones who can write data. In a real product, analysts might also be allowed to add their own transactions; this can be easily changed in `permissions.py`.

---

## 📦 Tech Stack

| Component       | Technology                        |
|-----------------|-----------------------------------|
| Framework       | Django 4.2                        |
| API Layer       | Django REST Framework 3.15        |
| Auth            | SimpleJWT (JWT tokens)            |
| Database        | MySQL (via mysqlclient)           |
| Filtering       | django-filter                     |
| API Docs        | drf-yasg (Swagger / ReDoc)        |
| Config          | python-decouple (.env support)    |
