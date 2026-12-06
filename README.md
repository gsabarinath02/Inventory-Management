<img src="./docs/assets/readme-banner.webp" width="100%" alt="A size-and-color grid made from mint textile swatches with a single amber swatch">

# Backstitch Inventory

An inventory and order workspace for apparel businesses. Track stock by size and color, record inbound stock and sales, and manage orders for customers and agencies.

[Quick start](#quick-start) · [Inventory workflows](#inventory-workflows) · [Development](#development) · [Reference](#reference)

## Quick start

Use Docker with Compose and run these commands in the repository root.

```bash
git clone https://github.com/gsabarinath02/Inventory-Management.git
cd Inventory-Management
docker compose up --build -d
```

Open the [inventory app](http://localhost:3000) or [interactive API docs](http://localhost:8000/docs). The backend entrypoint applies database migrations and runs [the admin initializer](backend/init_admin.py). The [authentication guide](AUTHENTICATION_README.md) explains local sign-in and roles.

## Inventory workflows

| Area | What you can do |
| --- | --- |
| **Catalog** | Define SKUs, prices, size and color variants, and store or agency restrictions. |
| **Stock** | View quantities by size and color, and record incoming shipments and sales. |
| **Orders** | Create and track orders, manage pending items, and export order data. |
| **Customers and agencies** | Maintain accounts, contact details, payment terms, and regional information. |
| **Imports and reporting** | Import spreadsheet data, review sales and stock, and track changes through audit logs. |

Admin, Manager, and Viewer roles provide different permissions. The [authentication guide](AUTHENTICATION_README.md) describes the access model.

## Development

Backstitch uses **React · TypeScript · FastAPI · SQLAlchemy · PostgreSQL**. The [development Compose file](docker-compose.dev.yml) supports hot reload.

```bash
docker compose -f docker-compose.dev.yml up --build -d
```

For a manual setup, create a PostgreSQL database and configure `DATABASE_URL` with a `postgresql+asyncpg://` connection string. Set `SECRET_KEY` and any administrator settings you need for the local environment. Start the API and frontend in separate terminals.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
python init_admin.py
uvicorn app.main:app --reload --port 8000
```

```bash
cd frontend
npm install
npm run dev
```

Run `pytest` in `backend/`, and `npm test` or `npm run build` in `frontend/`. Use `docker compose ps` and `docker compose logs backend postgres` to diagnose startup issues.

## Reference

| Resource | What it covers |
| --- | --- |
| [API docs](http://localhost:8000/docs) and [router](backend/app/api/v1/__init__.py) | Authentication, products, stock, sales, orders, customers, agencies, and audit endpoints under `/api/v1`. |
| [Backend models](backend/app/models) and [schemas](backend/app/schemas) | The application’s data models and API request and response formats. |
| [Authentication](AUTHENTICATION_README.md) and [audit logging](AUDIT_LOGGING_IMPROVEMENTS.md) | Sign-in, user roles, and activity tracking. |
| [Test summary](frontend/TEST_SUMMARY.md) and [migration history](MIGRATION_RESET_LOG.md) | Frontend testing and database changes. |
| [Docker startup troubleshooting](docs/docker-entrypoint-sh-troubleshooting.md) | Entrypoint and line-ending issues. |

Before deploying, review [the Compose configuration](docker-compose.yml), set production-specific database and signing credentials, and configure the admin account for that environment.

## License

MIT License
