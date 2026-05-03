# Social Media Backend - Learning Documentation

## Overview
This documentation serves as a quick reference guide for understanding the Django backend project structure, setup, and concepts learned during development.

---

# Day 1: Django Setup & Project Structure

## What You Learned

### 1. **Django Project Architecture**

Django follows a **MVT (Model-View-Template)** architecture, but we're building an **API**, so it's more like **MVC (Model-View-Controller)**.

social_media_backend/ ├── config/ # Project configuration (like settings for entire app) │ ├── settings.py # Main settings file (database, installed apps, etc.) │ ├── urls.py # Main URL router (directs requests to apps) │ ├── asgi.py # Async web server config │ └── wsgi.py # Production web server config │ ├── api/ # Django app (handles all API logic) │ ├── models.py # Database models (will create User, Post, Comment, etc.) │ ├── views.py # API endpoints (will define Create, Read, Update, Delete) │ ├── urls.py # App-specific URL patterns │ ├── serializers.py # Data validation & conversion (to be created) │ ├── admin.py # Django admin configuration │ └── migrations/ # Database migration history │ ├── manage.py # Command-line tool for Django ├── .env # Environment variables (passwords, secrets) ├── .gitignore # Files to ignore in Git └── venv/ # Virtual environment (Python packages isolated)

Code

**Key Concept:** 
- **Project (config/)** = Settings & configuration for everything
- **App (api/)** = Business logic & endpoints for one feature

---

### 2. **Virtual Environment (venv)**

**Why?** Isolate your project's Python packages from your system Python.

```bash
# Create virtual environment
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate
You know it's activated when you see (venv) in your terminal prompt.

3. Required Packages & Their Roles
Package	Version	Purpose
django	4.2.0	Web framework - handles routing, databases, etc.
djangorestframework	3.14.0	Builds REST APIs on top of Django
django-cors-headers	4.0.0	Allows frontend (different domain) to call your API
PyMySQL	1.1.0	Connects Python to MySQL database
python-decouple	3.8	Manages environment variables safely
PyJWT	2.8.0	Creates & validates JWT tokens (authentication)
djangorestframework-simplejwt	5.3.1	Easy JWT authentication for DRF
4. Database Setup: MySQL
What is MySQL?
Database server - stores all your data (users, posts, comments, etc.)
Runs on your local machine on port 3306
Setup Steps Done:
SQL
-- Creates database
CREATE DATABASE social_media_db;

-- Creates user with specific permissions
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'dev_password123';

-- Grants user access to the database
GRANT ALL PRIVILEGES ON social_media_db.* TO 'dev_user'@'localhost';
Django Connection (in config/settings.py):
Python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',  # Use MySQL
        'NAME': 'social_media_db',             # Database name
        'USER': 'dev_user',                    # Username
        'PASSWORD': 'dev_password123',         # Password
        'HOST': 'localhost',                   # Where MySQL is running
        'PORT': '3306',                        # MySQL port
    }
}
5. Django Settings Configuration
config/settings.py - Key Sections:
INSTALLED_APPS - All apps & packages to use:

Python
INSTALLED_APPS = [
    'django.contrib.admin',      # Admin panel
    'django.contrib.auth',       # User authentication
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'rest_framework',            # Our REST API package
    'corsheaders',               # Handle cross-origin requests
    'api',                       # Our custom app
]
MIDDLEWARE - Processes every request/response:

Python
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # Added for CORS
    # ... other middleware
]
CORS_ALLOWED_ORIGINS - Which websites can call your API:

Python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",    # Frontend on port 3000
    "http://localhost:8000",    # Local testing
]
REST_FRAMEWORK - API settings:

Python
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.AllowAny',  # Anyone can access (for now)
    ),
}
6. URL Routing - How Requests Get to Your Code
Flow:

Code
Browser requests: http://127.0.0.1:8000/api/posts/
         ↓
    config/urls.py (main router)
         ↓
    path('api/', include('api.urls'))  → Routes to api/urls.py
         ↓
    api/urls.py (app router)
         ↓
    Finds matching endpoint (to be created in Day 2)
Example (what we'll do in Day 2):

Python
# api/urls.py
urlpatterns = [
    path('posts/', views.PostListCreateView.as_view()),  # GET /api/posts/ or POST
    path('posts/<int:id>/', views.PostDetailView.as_view()),  # GET/PUT/DELETE /api/posts/1/
]
7. Migrations - Database Schema Management
What? Migrations track changes to your database structure.

Commands:

bash
# Create migration file (based on model changes)
python manage.py makemigrations

# Apply migrations to actual database
python manage.py migrate
What we did:

bash
python manage.py migrate
This ran Django's built-in migrations, creating tables like:

auth_user (users)
auth_group (user groups)
django_session (session data)
etc.
8. Superuser - Django Admin Account
Created with:

bash
python manage.py createsuperuser
Used for:

Accessing Django admin panel: http://127.0.0.1:8000/admin/
Managing data through web interface
Testing authentication
9. Development Server
Started with:

bash
python manage.py runserver
What it does:

Starts a local web server at http://127.0.0.1:8000/
Auto-reloads when you change Python files
Shows you errors in detail (because DEBUG = True)
To stop: Press CTRL+BREAK (Windows) or CTRL+C (Mac/Linux)

10. Environment Variables (.env)
Why? Never hardcode passwords/secrets in code!

Code
# .env file
DEBUG=True
SECRET_KEY=your-secret-key-here
DB_NAME=social_media_db
DB_USER=dev_user
DB_PASSWORD=dev_password123
DB_HOST=localhost
DB_PORT=3306
To use in code:

Python
from decouple import config

db_name = config('DB_NAME')
db_user = config('DB_USER')
11. Git - Version Control
What we did:

bash
git init                                    # Initialize repository
git add .                                   # Stage all files
git commit -m "Initial Django project..."   # Create first commit
Why?

Track changes over time
Revert to old versions if something breaks
Collaborate with others
Status check:

bash
git status     # See what's changed
git log        # See commit history
Key Concepts to Remember
REST API Basics
GET - Retrieve data
POST - Create new data
PUT - Update existing data
DELETE - Remove data
Django Request/Response Flow
Code
User Request
    ↓
URL Router (config/urls.py, api/urls.py)
    ↓
View (handles logic)
    ↓
Model (queries database)
    ↓
Database (MySQL)
    ↓
Response sent back
Important Files for Day 1 Setup
File	Purpose
config/settings.py	All project configuration
config/urls.py	Main URL routing
api/urls.py	App-specific URL routing
.env	Secrets & configuration
.gitignore	Files to ignore in Git
manage.py	Django command-line tool
Day 1 Completion Checklist
✅ Virtual environment created & activated
✅ All packages installed
✅ Django project created (config/)
✅ Django app created (api/)
✅ MySQL database configured & connected
✅ Initial migrations run
✅ Superuser created
✅ Development server running
✅ Git repository initialized
✅ No errors on startup
Common Issues & Solutions
"ModuleNotFoundError: No module named 'django'"
Solution: Activate virtual environment: venv\Scripts\activate (Windows)

"Can't connect to MySQL server"
Solution:

Verify MySQL is running
Check credentials in config/settings.py
Verify database exists: mysql -u root -p then SHOW DATABASES;
"Port 8000 already in use"
Solution: python manage.py runserver 8001 (use different port)

"SyntaxError: source code string cannot contain null bytes"
Solution: Don't use echo $null > to create Python files. Use VS Code instead.

Quick Commands Reference
bash
# Activate virtual environment
venv\Scripts\activate

# Install packages
pip install package_name

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Start development server
python manage.py runserver

# Check project configuration
python manage.py check

# Access Django shell (Python REPL with Django context)
python manage.py shell
Next Steps (Day 2)
On Day 2, we'll create:

User model - store user data
Post model - blog posts
Comment model - comments on posts
Follow model - user relationships
Like model - likes on posts
And set up serializers to convert Python objects to JSON.

Resources
Django Documentation: https://docs.djangoproject.com/
Django REST Framework: https://www.django-rest-framework.org/
MySQL Documentation: https://dev.mysql.com/doc/
PyMySQL Documentation: https://pymysql.readthedocs.io/
Notes
DEBUG = True is for development only. Set to False in production!
Never commit .env file - it contains secrets
Always use virtual environments - keeps projects isolated
Run migrations after model changes - keeps database in sync
Last Updated: Day 1 Completion
Status: Ready for Day 2 ✅

Code

---

## **Step 5: Paste into VS Code**

1. **Select all the markdown code above** (Ctrl+A on the text)
2. **Copy it** (Ctrl+C)
3. **Click in the empty file** in VS Code
4. **Paste** (Ctrl+V)
5. **Save** (Ctrl+S)

---

## **Step 6: View the Formatted Documentation**

Two ways to see the beautiful formatting:

**Option A: Preview Mode**
- Press `Ctrl+Shift+V` or click the preview icon (top right)
- See the formatted markdown side-by-side

**Option B: Just read in editor**
- VS Code automatically displays markdown with syntax highlighting
- Headers, code blocks, tables will all be highlighted

---

## **Step 7: Commit to Git**

```bash
git add LEARNING_DOCUMENTATION.md
git commit -m "Add Day 1 learning documentation"
git log