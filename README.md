# Budget-Bloom

Budget-Bloom is a Flask-based personal expense tracker starter project. It currently provides a branded landing page plus registration and login screens, with the core expense-management and database features still planned rather than fully implemented.

The app branding is `Budget-Bloom`, while the current local folder may still be named `expense-tracker`.

## Overview

This project is intended to become a simple personal finance tracker where users can:

- create an account
- sign in
- add expenses
- edit or delete expenses
- review spending patterns over time

At the moment, the implemented Flask app serves:

- a landing page at `/`
- a register page at `/register`
- a login page at `/login`

Several additional routes already exist as placeholders for future work:

- `/logout`
- `/profile`
- `/expenses/add`
- `/expenses/<id>/edit`
- `/expenses/<id>/delete`

## Current Status

This repository is a work in progress.

Implemented today:

- Flask application entrypoint
- shared base template with navbar and footer
- landing page UI
- login page UI
- register page UI
- static CSS and a placeholder JavaScript file

Not implemented yet:

- form submission handling for login and registration
- database connection and schema setup
- user authentication
- expense CRUD logic
- profile page
- tests for application behavior

## Tech Stack

- Python 3
- Flask
- Werkzeug
- Jinja2 templating through Flask
- HTML, CSS, JavaScript
- Planned SQLite database layer
- Pytest and `pytest-flask` for testing

## Project Structure

```text
expense-tracker/
|-- app.py
|-- requirements.txt
|-- README.md
|-- database/
|   |-- __init__.py
|   `-- db.py
|-- static/
|   |-- css/
|   |   `-- style.css
|   `-- js/
|       `-- main.js
|-- templates/
|   |-- base.html
|   |-- landing.html
|   |-- login.html
|   `-- register.html
`-- venv/
```

## Key Files

- `app.py`: main Flask application and route definitions
- `database/db.py`: planned database helper module
- `templates/base.html`: shared layout and Budget-Bloom branding
- `templates/landing.html`: marketing-style landing page
- `templates/login.html`: login form UI
- `templates/register.html`: registration form UI
- `static/css/style.css`: visual styling
- `static/js/main.js`: placeholder for future frontend behavior

## Installed Dependencies

Dependencies declared in `requirements.txt`:

- `flask==3.1.3`
- `werkzeug==3.1.6`
- `pytest==8.3.5`
- `pytest-flask==1.3.0`

## Getting Started

### 1. Create a virtual environment

```powershell
python -m venv venv
```

### 2. Activate the virtual environment

PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Command Prompt:

```bat
venv\Scripts\activate.bat
```

### 3. Install dependencies

Use `python -m pip` so the install definitely targets the active interpreter:

```powershell
python -m pip install -r requirements.txt
```

### 4. Run the app

```powershell
python app.py
```

The development server runs on:

```text
http://127.0.0.1:5001
```

## Available Routes

| Route | Method | Status | Purpose |
|---|---|---|---|
| `/` | `GET` | Implemented | Landing page |
| `/register` | `GET` | Implemented | Registration page UI |
| `/login` | `GET` | Implemented | Login page UI |
| `/logout` | `GET` | Placeholder | Logout flow |
| `/profile` | `GET` | Placeholder | User profile page |
| `/expenses/add` | `GET` | Placeholder | Add expense |
| `/expenses/<id>/edit` | `GET` | Placeholder | Edit expense |
| `/expenses/<id>/delete` | `GET` | Placeholder | Delete expense |

## Important Notes

- The login and register templates submit forms with `POST`, but the Flask routes are not yet implemented to process those submissions.
- The database module is still only a stub and does not yet create or connect to a real SQLite database.
- The JavaScript file is currently just a placeholder for future features.
- The repository ignores `venv/`, `expense_tracker.db`, Python cache files, and `.env`.

## Development Roadmap

Suggested next implementation order:

1. Build `database/db.py` with SQLite connection helpers and schema creation.
2. Add database models/tables for users and expenses.
3. Implement `POST /register` and `POST /login`.
4. Add session handling, logout, and profile flow.
5. Build expense creation, editing, deletion, and listing.
6. Add tests with `pytest` and `pytest-flask`.

## Troubleshooting

### PowerShell says `source` is not recognized

That command is for Unix-like shells. In PowerShell, use:

```powershell
.\venv\Scripts\Activate.ps1
```

### `python3` is not found on Windows

Use:

```powershell
python --version
```

and run commands with `python`, not `python3`, unless your system is configured differently.

### `pip` installs to the user site-packages instead of the virtual environment

That usually means the virtual environment was not active in the current shell. Activate it first, then install with:

```powershell
python -m pip install -r requirements.txt
```

## Future Enhancements

- monthly and category-wise expense summaries
- dashboard charts
- search and date-range filters
- recurring expense support
- export to CSV
- improved validation and error handling

## License

No license file is currently included in this repository.
