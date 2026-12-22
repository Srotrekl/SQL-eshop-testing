# SQL E-shop Testing

[![CI](https://github.com/Srotrekl/SQL-eshop-testing/actions/workflows/tests.yml/badge.svg)](https://github.com/Srotrekl/SQL-eshop-testing/actions/workflows/tests.yml)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Database test suite for a fictional e-shop — automated SQL testing with pytest against a real PostgreSQL instance, transactional isolation per test, and CI/CD on every push.

**10 tests · INSERT / JOIN / GROUP BY / HAVING / subqueries / constraints · full CI**

---

## Why I built this

Many defects sit in the data layer, such as wrong joins, missing NULL handling or unenforced constraints. I built this project to practise SQL and to verify database behaviour with pytest against a real PostgreSQL instance.

---

## What this demonstrates

| Skill | How it shows up |
|---|---|
| **Database testing** | pytest against real PostgreSQL — no mocks, no SQLite |
| **SQL coverage** | INSERT, LEFT JOIN, GROUP BY, HAVING, subqueries, UNIQUE constraints |
| **Test isolation** | Each test runs in its own transaction with automatic ROLLBACK |
| **CI/CD** | GitHub Actions spins up a PostgreSQL service container on every push |
| **Fixture design** | `conftest.py` manages schema init, seed data, and connection lifecycle |

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **PostgreSQL** | Database under test |
| **pytest** | Test runner and fixtures |
| **psycopg2** | Python–PostgreSQL connector |
| **GitHub Actions** | CI/CD — runs tests against a real PostgreSQL service container |
| **DBeaver** | GUI for data exploration during development |

---

## Quick Start

```bash
# 1. Create the database
createdb -U postgres eshop_test

# 2. Configure credentials
cp .env.example .env

# 3. Install dependencies
pip install -r requirements.txt

# 4. Initialise schema and seed data
psql -U postgres -d eshop_test -f init_db.sql

# 5. Run tests
pytest test_db.py -v
```

---

## Project Structure

| File | Purpose |
|---|---|
| `init_db.sql` | Schema + seed data (10 users, 15 reservations) |
| `conftest.py` | Fixtures — DB connection, per-test transaction + ROLLBACK |
| `test_db.py` | 10 test scenarios |
| `.github/workflows/tests.yml` | CI pipeline with PostgreSQL service container |
| `.env.example` | DB connection template |

---

## Test Scenarios

| # | Scenario | SQL Concepts |
|---|---|---|
| 1 | Create reservation | `INSERT`, `RETURNING`, parameterised queries |
| 2 | Users without reservations | `LEFT JOIN`, `IS NULL` |
| 3 | Filter by price range | `CASE`, `GROUP BY`, `COUNT`, `MIN`, `MAX`, `BETWEEN` |
| 4 | Cancel reservation | `UPDATE`, `WHERE`, `RETURNING`, `LIMIT` |
| 5 | Missing phone number | `IS NULL`, `COALESCE`, `COUNT(*)` vs `COUNT(column)` |
| 6 | High-spending customers | `SUM`, `GROUP BY`, `HAVING`, `JOIN` |
| 7 | Most expensive customer | Subquery, `ORDER BY`, `LIMIT`, `MAX` |
| 8 | UNIQUE constraint violation | Integrity constraint handling in pytest |
| 9 | Reservations by status | `GROUP BY`, `COUNT`, `ORDER BY` on alias |
| 10 | Admins and their bookings | `LEFT JOIN`, role filter, `COUNT`, `GROUP BY` |

---

## How Test Isolation Works

- `conftest.py` runs `init_db.sql` once per session (creates tables + inserts seed data)
- Each test receives its own DB connection inside an open transaction
- After each test: automatic `ROLLBACK` — seed data stays intact
- Tests never interfere with each other

---

## What I learned

- `NULL` needs `IS NULL`, and `COUNT(column)` skips NULL values while `COUNT(*)` does not.
- Running each test in a transaction that is rolled back keeps the seed data unchanged, so tests can assert exact values.
- Constraint violations can be tested directly, for example by expecting `UniqueViolation` for a duplicate email.

## How I built it

This is a self-study project built with AI assistance (Claude Code). I designed the test scenarios, gave the instructions, and reviewed and verified the results.

## What I'd improve next

- Add tests for the `CHECK` and foreign key constraints in the schema.
- Add `ORDER BY` to queries that use `LIMIT 1`, so the selected row is deterministic.

---

## Author

**Štěpán Rotrekl**, QA Tester
[LinkedIn](https://www.linkedin.com/in/%C5%A1t%C4%9Bp%C3%A1n-rotrekl-41ba2b252) · [GitHub](https://github.com/Srotrekl)
