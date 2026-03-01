# Django REST Framework - JWT Authentication API

A secure REST API built with Django and Django REST Framework featuring JWT (JSON Web Token) authentication for user registration, login, logout, and protected routes.

## 🚀 Features

- **User Registration** - Create new user accounts with hashed passwords
- **User Login** - Authenticate users and receive JWT access & refresh tokens
- **Protected Dashboard** - Access authenticated user information
- **Token Refresh** - Renew access tokens using refresh tokens
- **Logout** - Blacklist refresh tokens for secure logout
- **Password Security** - Passwords are properly hashed using Django's authentication system

## 🛠️ Technologies Used

- **Django 6.0.2** - High-level Python web framework
- **Django REST Framework 3.16.1** - Powerful toolkit for building Web APIs
- **djangorestframework-simplejwt 5.5.1** - JSON Web Token authentication
- **Python 3.x** - Programming language
- **SQLite** - Default database (can be configured to use PostgreSQL, MySQL, etc.)

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

## ⚙️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd Api-Authentication
```

2. **Create and activate virtual environment**
```bash
python -m venv .venv

# On Linux/Mac
source .venv/bin/activate

# On Windows
.venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Run migrations**
```bash
python manage.py migrate
```

5. **Create a superuser (optional)**
```bash
python manage.py createsuperuser
```

6. **Run the development server**
```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`

## 📚 API Endpoints

### Base URL: `http://127.0.0.1:8000/api/`

| Endpoint | Method | Description | Authentication |
|----------|--------|-------------|----------------|
| `/api/register/` | POST | Register a new user | No |
| `/api/login/` | POST | Login and get JWT tokens | No |
| `/api/logout/` | POST | Logout and blacklist token | Yes |
| `/api/dashboard/` | GET | Access protected user dashboard | Yes |
| `/api/token/` | POST | Obtain JWT token pair | No |
| `/api/token/refresh/` | POST | Refresh access token | No |

## 📖 API Usage Examples

### 1. Register a New User

**Endpoint:** `POST /api/register/`

**Request Body:**
```json
{
    "username": "johndoe",
    "email": "john@example.com",
    "password": "securepassword123"
}
```

**Response:** `201 Created`
```json
{
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com"
}
```

---

### 2. Login

**Endpoint:** `POST /api/login/`

**Request Body:**
```json
{
    "username": "johndoe",
    "password": "securepassword123"
}
```

**Response:** `200 OK`
```json
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john@example.com"
    }
}
```

---

### 3. Access Dashboard (Protected Route)

**Endpoint:** `GET /api/dashboard/`

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:** `200 OK`
```json
{
    "message": "Welcome to the dashboard!",
    "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john@example.com"
    }
}
```

---

### 4. Refresh Access Token

**Endpoint:** `POST /api/token/refresh/`

**Request Body:**
```json
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Response:** `200 OK`
```json
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

---

### 5. Logout

**Endpoint:** `POST /api/logout/`

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body:**
```json
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Response:** `205 Reset Content`
```json
{
    "message": "Logout successful"
}
```

## 🔒 Authentication

This API uses **JWT (JSON Web Token)** authentication. After logging in, you'll receive:
- **Access Token** - Short-lived token (default: 5 minutes) used to authenticate API requests
- **Refresh Token** - Long-lived token (default: 1 day) used to obtain new access tokens

### Using Tokens

Include the access token in the Authorization header for protected endpoints:
```
Authorization: Bearer <your_access_token>
```

## 📁 Project Structure

```
Api-Authentication/
├── api/                      # Main API application
│   ├── migrations/          # Database migrations
│   ├── __init__.py
│   ├── admin.py            # Admin panel configuration
│   ├── apps.py             # App configuration
│   ├── models.py           # Database models
│   ├── serializers.py      # DRF serializers
│   ├── urls.py             # API routes
│   └── views.py            # API views/endpoints
├── djangoJWT/              # Project configuration
│   ├── __init__.py
│   ├── asgi.py            # ASGI configuration
│   ├── settings.py        # Project settings
│   ├── urls.py            # Main URL configuration
│   └── wsgi.py            # WSGI configuration
├── .gitignore             # Git ignore file
├── db.sqlite3             # SQLite database (auto-generated)
├── manage.py              # Django management script
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## 🧪 Testing the API

You can test the API using:

### Using cURL
```bash
# Register
curl -X POST http://127.0.0.1:8000/api/register/ \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@test.com","password":"test1234"}'

# Login
curl -X POST http://127.0.0.1:8000/api/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"test1234"}'
```

### Using Postman or Thunder Client
1. Import the endpoints listed above
2. Set the request method and URL
3. Add JSON body for POST requests
4. Add Authorization header with Bearer token for protected routes

## 🔧 Configuration

### JWT Settings

JWT settings can be configured in `djangoJWT/settings.py`. Default settings:

```python
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=5),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=1),
    'ROTATE_REFRESH_TOKENS': True,
    'BLACKLIST_AFTER_ROTATION': True,
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)

## 🙏 Acknowledgments

- Django Documentation
- Django REST Framework Documentation
- djangorestframework-simplejwt Documentation

---

⭐ If you find this project helpful, please give it a star!
