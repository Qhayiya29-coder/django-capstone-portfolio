# Django News Portal

## Description

A comprehensive Django-based news portal application with role-based access control, subscription management, email notifications, and Twitter/X integration. This application allows readers to subscribe to publishers and journalists, journalists to create and publish articles, and editors to review and approve content before publication.

## Features

- **Custom User Model** with three roles: Reader, Editor, and Journalist
- **Publisher Management** with editor and journalist associations
- **Article Management** with approval workflow
- **Newsletter System** for periodic content distribution
- **Subscription System** for readers to follow publishers and journalists
- **Email Notifications** when articles are approved
- **Twitter/X Integration** for automatic posting of approved articles
- **RESTful API** with authentication and pagination
- **Responsive Bootstrap 5 UI** for all views
- **Comprehensive Admin Interface** with customizations
- **Unit and Integration Tests** for all components

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Docker (optional, for containerized deployment)
- MariaDB/MySQL (optional, SQLite used by default for development)

## Installation & Setup

### Method 1: Local Development with Virtual Environment

1. Clone the repository:

```bash
git clone https://github.com/Qhayiya29-coder/django-capstone-portfolio.git
cd django-capstone-portfolio
```

2. Create and activate virtual environment:

```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On Linux/Mac
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure environment variables:

   - Create a `.env` file in the project root
   - Add your configuration (see Environment Variables section below)

5. Run migrations:

```bash
python manage.py migrate
python manage.py setup_groups
```

6. Create superuser (optional):

```bash
python manage.py createsuperuser
```

7. Create sample data (optional):

```bash
python manage.py create_sample_data
```

8. Run the development server:

```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000`

### Method 2: Docker Deployment

1. Clone the repository:

```bash
git clone https://github.com/Qhayiya29-coder/django-capstone-portfolio.git
cd django-capstone-portfolio
```

2. Create a `.env` file with your configuration (see Environment Variables section)

3. Build the Docker image:

```bash
docker build -t django-capstone .
```

4. Run the container:

```bash
docker run -p 8000:8000 --env-file .env django-capstone
```

   Or use docker-compose:

```bash
docker-compose up
```

The application will be available at `http://localhost:8000`

## Environment Variables

Create a `.env` file with the following variables:

- `SECRET_KEY`: Django secret key (generate using `python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'`)
- `DEBUG`: Set to `False` in production, `True` for development
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts (e.g., `localhost,127.0.0.1,yourdomain.com`)
- `USE_SQLITE`: Set to `True` for SQLite (default) or `False` for MariaDB/MySQL
- `DB_NAME`: Database name (if using MariaDB/MySQL)
- `DB_USER`: Database user (if using MariaDB/MySQL)
- `DB_PASSWORD`: Database password (if using MariaDB/MySQL)
- `DB_HOST`: Database host (default: `localhost`)
- `DB_PORT`: Database port (default: `3306`)
- `EMAIL_HOST`: SMTP server (e.g., `smtp.gmail.com`)
- `EMAIL_PORT`: SMTP port (e.g., `587`)
- `EMAIL_USE_TLS`: Set to `True` for TLS
- `EMAIL_HOST_USER`: Your email address
- `EMAIL_HOST_PASSWORD`: Your email app password
- `TWITTER_API_KEY`: Twitter API key (optional)
- `TWITTER_API_SECRET`: Twitter API secret (optional)
- `TWITTER_ACCESS_TOKEN`: Twitter access token (optional)
- `TWITTER_ACCESS_TOKEN_SECRET`: Twitter access token secret (optional)
- `TWITTER_BEARER_TOKEN`: Twitter bearer token (optional)

## Documentation

Comprehensive API and code documentation is available in the `docs/` directory. To view:

1. Navigate to `docs/build/html/`
2. Open `index.html` in a web browser

To regenerate documentation:

```bash
cd docs
make html
# Or on Windows:
python -m sphinx -b html source build/html
```

## Project Structure

```
django-capstone-portfolio/
├── news/                    # Main application
│   ├── models.py           # Database models
│   ├── views.py            # View functions
│   ├── api_views.py        # REST API views
│   ├── serializers.py      # API serializers
│   ├── forms.py            # Django forms
│   ├── urls.py             # URL patterns
│   ├── admin.py            # Admin configuration
│   ├── signals.py          # Django signals
│   ├── tests.py            # Test suite
│   ├── management/         # Management commands
│   ├── templates/          # HTML templates
│   └── static/             # Static files
├── news_portal/            # Project configuration
│   ├── settings.py         # Django settings
│   ├── urls.py             # Root URL config
│   └── wsgi.py             # WSGI config
├── docs/                   # Sphinx documentation
│   ├── source/             # Documentation source
│   └── build/              # Generated documentation
├── Dockerfile              # Docker configuration
├── docker-compose.yml      # Docker Compose config
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore rules
└── manage.py              # Django management script
```

## User Roles

### Reader
- View approved articles and newsletters
- Subscribe to publishers and journalists
- Access personalized dashboard with subscribed content

### Journalist
- Create and edit articles
- Create newsletters
- View own articles and statistics
- Publish independently or through publishers

### Editor
- Approve/reject articles
- View all articles (approved and pending)
- Manage content quality

## API Documentation

The REST API uses Token Authentication. Get your token:

```bash
POST /api/token/
Content-Type: application/json

{
    "username": "your_username",
    "password": "your_password"
}
```

### Available Endpoints

- `GET /api/articles/subscribed/` - Get articles from subscribed sources
- `GET /api/articles/publisher/{id}/` - Get articles by publisher
- `GET /api/articles/journalist/{id}/` - Get articles by journalist
- `GET /api/publishers/` - List all publishers

See the full API documentation in `docs/build/html/api.html`

## Testing

Run the test suite:

```bash
python manage.py test
```

## License

This project is licensed under the MIT License.

## Contact

GitHub: [Qhayiya29-coder](https://github.com/Qhayiya29-coder)

Repository: https://github.com/Qhayiya29-coder/django-capstone-portfolio.git
