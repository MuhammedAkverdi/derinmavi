# Derin Mavi

Derin Mavi is the website of a student engineering team at Yildiz Technical University working on autonomous systems. It presents the team, its projects and its history to students, collaborators, and sponsors, and gives visitors a way to get in touch.

It is a Flask application with a password-protected admin area and a Vercel deployment configuration. The site's interface and content are in Turkish.

## What this project includes

- Home, team, projects, achievements, and contact pages
- Interactive 3D (STL) viewers for two projects on the projects page
- Team member profiles grouped into four departments, with optional photo and LinkedIn link
- Contact form whose messages are stored in the database
- Admin login at `/admin`: list and delete contact messages; add, edit, and delete project records
- Member management (add, edit, delete) on the team page while logged in as admin
- Image uploads to Cloudinary for member photos and project images
- Light/dark theme toggle on the public pages and responsive layouts

## Current limitations

- The public home, projects, and achievements pages have their content written directly in the templates. Project records added in the admin panel are stored in the database but are not shown on the public pages.
- The 3D model (STL) field in the "add project" form is not processed by the backend. The viewers load the fixed files in `static/stl/`.
- There is no sponsor page or sponsor management; the database only creates an empty `sponsorlar` table.
- Project thumbnails in the admin list do not display for images uploaded to Cloudinary.

## Technology stack

- **Python / Flask** — application backend
- **Jinja2** — server-rendered templates
- **Turso / libSQL** — persistent database storage, with a local SQLite file fallback
- **Cloudinary** — image hosting and uploads
- **Flask-WTF / CSRFProtect** — request protection
- **Flask-Limiter** — rate limiting
- **Three.js** — 3D model viewers (bundled in `static/js/`)
- **Gunicorn** — WSGI server, listed in the dependencies
- **Vercel** — deployment configuration

## Repository structure

```text
.
├── app.py               # Flask application and data layer
├── requirements.txt     # Python dependencies
├── templates/           # Jinja2 page templates
├── static/              # CSS, JavaScript, images and 3D models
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

Required (the application does not start without them):

```env
SECRET_KEY=replace-with-a-strong-secret
ADMIN_PASSWORD=replace-with-a-strong-admin-password
```

Cloud services:

```env
TURSO_DATABASE_URL=
TURSO_AUTH_TOKEN=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

- If either Turso variable is missing, the application uses a local `database.db` file.
- Without Cloudinary credentials, records are still saved but newly selected images are not uploaded.
- `FLASK_DEBUG=true` enables debug mode when running `python app.py`. Use it only for local development.

### 5. Run the application

```bash
python app.py
```

The site is then available at `http://127.0.0.1:5000`, and the admin login at `http://127.0.0.1:5000/admin`. Database tables are created automatically on startup.

## Deployment

`vercel.json` routes all requests to `app.py` using Vercel's Python builder. Set the environment variables above in the Vercel project settings. Use Turso for any deployment on Vercel: the local `database.db` fallback is not persistent storage there.

## Security notes

- Secrets are read from environment variables rather than committed to the repository.
- CSRF protection is enabled.
- Rate limits apply to the contact form, the admin login page, and the project edit page.
- Image uploads are limited by file extension (PNG, JPG, JPEG, GIF, WEBP), and requests are limited to 5 MB.

Do not commit `.env`, API keys, database credentials, or production secrets.

## Purpose

This repository is part of an ongoing student engineering effort. The website provides a central place to document technical projects and make the team's work easier to explore by students, collaborators, sponsors, and reviewers.

## Author

**Muhammed Ali Akverdi**  
Mechatronics Engineering student, Yildiz Technical University  
GitHub: https://github.com/MuhammedAkverdi

---

Built as a practical student engineering project and continuously improved as the team evolves.
