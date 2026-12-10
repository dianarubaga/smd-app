# smd-app

A personal finance ledger developed for the Software Management & Development course at IE University.

The application provides a command-line interface and a REST API for managing financial transactions, tracking account balances, analysing spending and generating monthly reports. Transactions are stored in a SQLite database.

## Features

- Account balances
- Spending reports by category
- Monthly net income and spending reports
- CSV transaction import
- Persistent SQLite database
- Transaction management
- REST API built with FastAPI
- Filtering transactions by account and category
- Request validation and HTTP error handling
- Automated testing and continuous integration

## Installation

Requirements:

- Python 3.14 or later
- uv
- Git

Clone the repository and install the dependencies:

```bash
git clone https://github.com/dianarubaga/smd-app.git
cd smd-app
uv sync --locked
```

## Command-line interface

Display account balances:

```bash
uv run ledger balance
```

Display spending by category:

```bash
uv run ledger spending
```

Display monthly net totals:

```bash
uv run ledger months
```

View available commands and options:

```bash
uv run ledger --help
```

## REST API

Start the FastAPI development server:

```bash
uv run fastapi dev src/ledger/api.py
```

The API is available at:

http://127.0.0.1:8000

Interactive Swagger documentation:

http://127.0.0.1:8000/docs

### API endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/accounts` | List account balances |
| GET | `/api/transactions` | List transactions |
| GET | `/api/transactions/{id}` | Retrieve a transaction |
| POST | `/api/transactions` | Create a transaction |
| DELETE | `/api/transactions/{id}` | Delete a transaction |
| GET | `/api/reports/spending` | Spending by category |
| GET | `/api/reports/months` | Monthly net totals |

Transactions can be filtered by account and category.

Examples:

```bash
curl http://127.0.0.1:8000/api/accounts
```

```bash
curl "http://127.0.0.1:8000/api/transactions?account=checking"
```

```bash
curl "http://127.0.0.1:8000/api/transactions?category=groceries"
```

The API uses Pydantic models for validation and serialization and returns appropriate HTTP status codes, including 400, 404 and 422 for invalid requests.

## Run with Docker

Requirements: Git and Docker, running.

Copy the example of the environment variables, and choose a password of your own
in `.env` (letters and numbers only; this file is never committed):

```bash
cp .env.example .env
```

Start the API, PostgreSQL and the web page:

```bash
docker compose up --build
```

- Web page: http://localhost:8080
- API: http://localhost:8000 (documentation at http://localhost:8000/docs)

The database starts empty. With the application running, load the CSV file from
another terminal, with your own password instead of `<password>` (this needs uv):

```bash
DATABASE_URL='postgresql://ledger:<password>@localhost:5432/ledger' uv run ledger import
```

Stop the application with `docker compose down`. The data stays in the volume
`pgdata`.

## Project structure

```text
smd-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   └── ledger/
│       ├── __init__.py
│       ├── api.py
│       ├── cli.py
│       ├── db.py
│       ├── models.py
│       ├── reports.py
│       └── storage.py
├── tests/
│   ├── conftest.py
│   ├── test_api.py
│   ├── test_reports.py
│   └── test_storage.py
├── pyproject.toml
├── uv.lock
└── README.md
```

The application separates its data models, database operations, financial calculations, command-line interface and HTTP interface into independent modules.

## Automated testing

The project contains 20 automated tests using pytest:

- 5 tests for financial calculations and reports.
- 4 tests for database storage and validation.
- 11 tests for REST API functionality, CORS and error handling.

Database and API tests use an isolated in-memory SQLite database.

Run the complete test suite:

```bash
uv run pytest
```

Run tests with detailed output:

```bash
uv run pytest -v
```

## Code quality

The project uses Ruff for linting and formatting.

```bash
uv run ruff check
uv run ruff format --check
```

To apply automatic fixes and formatting:

```bash
uv run ruff check --fix
uv run ruff format
```

## Continuous integration

GitHub Actions automatically runs the CI workflow on pull requests and pushes to the main branch.

The workflow:

1. Installs the project using locked dependencies.
2. Runs Ruff linting.
3. Checks code formatting.
4. Executes the complete pytest test suite.

## Roadmap

- [x] Command-line ledger
- [x] Account balances and spending reports
- [x] Monthly financial reports
- [x] SQLite database persistence
- [x] REST API with FastAPI
- [x] Automated testing
- [x] Continuous integration
- [x] Web dashboard
- [x] Docker Compose with PostgreSQL

## Technologies

- Python
- uv
- SQLite
- SQLAlchemy
- FastAPI
- Pydantic
- Rich
- pytest
- Ruff
- Git and GitHub Actions

## Author

dianarubaga