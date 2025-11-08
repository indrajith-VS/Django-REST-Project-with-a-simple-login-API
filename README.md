# Django REST Login API Project

A simple Django REST Framework project with a beautiful login API and frontend interface.

## Features

- 🔐 User authentication with token-based login
- ✨ User registration with password confirmation
- 🏠 Dashboard/home page with user information
- 🎨 Modern, responsive HTML/CSS login and registration interfaces
- 🚀 Django REST Framework API endpoints
- 🔒 CSRF protection and secure authentication
- 📱 Mobile-responsive design
- 🚪 Logout functionality

## Installation

1. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

4. **Create a superuser (optional, for admin access):**
   ```bash
   python manage.py createsuperuser
   ```

5. **Run the development server:**
   ```bash
   python manage.py runserver
   ```

6. **Access the application:**
   - Login page: http://127.0.0.1:8000/
   - Registration page: http://127.0.0.1:8000/register/
   - Home page: http://127.0.0.1:8000/home/ (requires authentication)
   - Admin panel: http://127.0.0.1:8000/admin/
   - API endpoints: http://127.0.0.1:8000/api/auth/

## API Endpoints

### Register
- **URL:** `/api/auth/register/`
- **Method:** `POST`
- **Body:**
  ```json
  {
    "username": "your_username",
    "password": "your_password",
    "confirm_password": "your_password"
  }
  ```
- **Response (Success):**
  ```json
  {
    "token": "your_auth_token",
    "user_id": 1,
    "username": "your_username",
    "message": "Registration successful"
  }
  ```
- **Validation:**
  - Username must be unique
  - Password must be at least 8 characters
  - Passwords must match

### Login
- **URL:** `/api/auth/login/`
- **Method:** `POST`
- **Body:**
  ```json
  {
    "username": "your_username",
    "password": "your_password"
  }
  ```
- **Response (Success):**
  ```json
  {
    "token": "your_auth_token",
    "user_id": 1,
    "username": "your_username",
    "email": "your_email@example.com",
    "message": "Login successful"
  }
  ```

### Logout
- **URL:** `/api/auth/logout/`
- **Method:** `GET`
- **Headers:** `Authorization: Token your_auth_token`
- **Response:**
  ```json
  {
    "message": "Logout successful"
  }
  ```

### User Info
- **URL:** `/api/auth/user/`
- **Method:** `GET`
- **Headers:** `Authorization: Token your_auth_token`
- **Response:**
  ```json
  {
    "user_id": 1,
    "username": "your_username",
    "email": "your_email@example.com"
  }
  ```

## Project Structure

```
rest/
├── authentication/          # Authentication app
│   ├── __init__.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── urls.py
├── rest_project/           # Main project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── templates/              # HTML templates
│   ├── login.html
│   ├── register.html
│   └── home.html
├── static/                 # Static files
│   ├── css/
│   │   ├── style.css
│   │   └── home.css
│   └── js/
│       ├── login.js
│       ├── register.js
│       └── home.js
├── manage.py
├── requirements.txt
└── README.md
```

## Usage

1. **Register a new user account:**
   - Visit the registration page at `http://127.0.0.1:8000/register/`
   - Enter a username (minimum 3 characters)
   - Enter a password (minimum 8 characters)
   - Confirm your password
   - Click "Sign Up" to create your account
   - You'll be automatically redirected to the home page upon successful registration
   - Your authentication token will be stored in localStorage

2. **Login:**
   - Visit the login page at `http://127.0.0.1:8000/`
   - Enter your username and password
   - On successful login, you'll be automatically redirected to the home page
   - Your authentication token will be stored in localStorage
   - You can also click "Sign up here" if you don't have an account

3. **Home Page:**
   - After successful login or registration, you'll be redirected to the home page
   - The home page displays your user information, authentication token, and API status
   - You can copy your authentication token from the home page
   - Use the logout button to sign out and return to the login page

4. **Use the API:**
   - The login/registration token can be used to authenticate API requests
   - Include the token in the Authorization header: `Authorization: Token your_token_here`
   - You can copy your token from the home page dashboard

5. **Admin access (optional):**
   - Create a superuser via Django admin panel at `/admin/`
   - Or use Django shell: `python manage.py createsuperuser`

## Technologies Used

- Django 4.2.7
- Django REST Framework 3.14.0
- Django CORS Headers 4.3.1
- HTML5/CSS3
- JavaScript (Vanilla JS)

## Security Notes

- Change the `SECRET_KEY` in `settings.py` for production
- Set `DEBUG = False` in production
- Configure proper `ALLOWED_HOSTS` for production
- Use HTTPS in production
- Consider using environment variables for sensitive settings

## License

This project is open source and available for educational purposes.

