# Derin Mavi

Derin Mavi is a student engineering team/project website built to present the team's projects, members, achievements, sponsors, and contact information in a clear and maintainable way.

The repository contains the public-facing website and its administration features. It is designed as a lightweight Flask application with persistent project/team data, image hosting, and deployment support.

## What this project includes

- Project showcase pages
- Team member profiles and departments
- Achievements and competition history
- Sponsor showcase
- Contact form and message storage
- Admin panel for managing site content
- Image upload support
- Database-backed dynamic content
- Responsive web interface

## Technology stack

- **Python / Flask** — application backend
- **Jinja2** — server-rendered templates
- **Turso / libSQL** — persistent database storage, with local SQLite fallback
- **Cloudinary** — image hosting and uploads
- **Flask-WTF / CSRFProtect** — request protection
- **Flask-Limiter** — rate limiting
- **Gunicorn** — production WSGI server
- **Vercel** — deployment configuration

## Repository structure

```text
.
├── app.py               # Flask application and data layer
├── requirements.txt     # Python dependencies
├── templates/           # Jinja2 page templates
├── static/              # CSS, JavaScript, images and other assets
├── vercel.json          # Deployment configuration
└── .gitignore
```

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/MuhammedAkverdi/derinmavi.git
cd derinmavi
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file for local development.

Required application secrets:

```env
SECRET_KEY=replace-with-a-strong-secret
ADMIN_PASSWORD=replace-with-a-strong-admin-password
```

Optional cloud services:

```env
TURSO_DATABASE_URL=
TURSO_AUTH_TOKEN=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

If Turso credentials are not provided, the application falls back to a local `database.db` file.

### 5. Run the application

```bash
python app.py
```

## Security notes

- Secrets are read from environment variables rather than committed to the repository.
- CSRF protection is enabled.
- Request rate limiting is available through Flask-Limiter.
- Uploaded file types are restricted by the application.

Do not commit `.env`, API keys, database credentials, or production secrets.

## Purpose

This repository is part of an ongoing student engineering effort. The website provides a central place to document technical projects and make the team's work easier to explore by students, collaborators, sponsors, and reviewers.

## Author

**Muhammed Ali Akverdi**  
Mechatronics Engineering student, Yildiz Technical University  
GitHub: https://github.com/MuhammedAkverdi

---

Built as a practical student engineering project and continuously improved as the team evolves.
