# Library Management

A server-rendered Django catalog backed by PostgreSQL. Add a book, find it by title or author, narrow the results by price or date, and edit the record from the same list.

[Local setup](#local-setup) · [Try the catalog](#try-the-catalog) · [Request flow](#request-flow) · [Docker notes](#docker-notes)

## Local setup

The steps below were tested with Python 3.11, Django 5.1 and PostgreSQL 17. Use an isolated local database for this demo.

```sh
git clone https://github.com/amirkian-developer/Library-Management.git
cd Library-Management
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. The local installation needs a PostgreSQL driver in addition to the packages in [requirements.txt](./requirements.txt).

```sh
python -m pip install -r requirements.txt psycopg2-binary
```

### 1. Prepare PostgreSQL

In `psql`, connect to your **local development instance** as a role with permission to create roles and databases. If you already have a dedicated database and owner, skip this step and use their details below.

```sql
CREATE ROLE library_admin LOGIN;
\password library_admin
CREATE DATABASE library_management OWNER library_admin;
```

The `\password` prompt sets the role password without putting it in the SQL text.

### 2. Configure Django

Generate a local Django key with `python -c "import secrets; print(secrets.token_urlsafe(50))"`. Create an untracked `.env` next to `manage.py`. Replace both placeholders and adjust the port if necessary.

```dotenv
SECRET_KEY=<generated-key>
DEBUG=True
PG_DB_NAME=library_management
PG_USER=library_admin
PG_PASSWORD=<local-role-password>
PG_HOST=127.0.0.1
PG_PORT=5432
```

Set `PG_HOST` explicitly. The default hostname `db` refers to the Compose service.

### 3. Apply migrations and start the app

```sh
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8001
```

Visit [the catalog](http://127.0.0.1:8001/books/). The root path redirects there. No sample books are required.

## Try the catalog

1. Open [Add book](http://127.0.0.1:8001/add/) and enter `Django by Example`, author `Demo`, price `24.50`.
2. Open [a filtered search](http://127.0.0.1:8001/books/?query=django&min_price=20&max_price=30). The new book appears because the title matches and its price is in range.
3. Add the same title and author again. The form reports the duplicate and keeps the original row.
4. Edit the price to `31.00`. Repeat the filtered search. The book drops out of the results but remains in the unfiltered catalog.

| Query parameter | Behavior |
| --- | --- |
| `query` | Case-insensitive substring in the title or author |
| `min_price`, `max_price` | Inclusive lower and upper bounds |
| `publication_at` | Exact date in `YYYY-MM-DD` format. The model sets this to the date the row was created. |

## Request flow

| Route | Implementation |
| --- | --- |
| `/books/` | [The list view](./library/views.py) combines the filters and renders [the catalog template](./templates/library_home.html). |
| `/add/` and `/edit/{id}/` | [The book model](./library/models.py) enforces uniqueness of the title and author pair. The views report duplicate submissions. |
| `/delete/{id}/` | Removes the selected book and returns to the catalog. Only use this with disposable demo data. |

The [URL configuration](./library/urls.py) maps each route to a function-based view. The catalog has no access controls and the delete link acts immediately. Keep the demo on localhost.

## Docker notes

The [Dockerfile](./Dockerfile) installs the database driver during the image build. The [Compose file](./docker-compose.yml) defines `db` and `backend`, runs migrations before startup and publishes port `8001`. Its development settings are public. Use separate local credentials, keep secrets out of the build context and check database readiness before using that path. The walkthrough above uses native PostgreSQL.
