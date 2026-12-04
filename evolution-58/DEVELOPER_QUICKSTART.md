# Developer quickstart

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install "psycopg[binary]==3.2.13" cryptography pytest httpx fastapi prometheus_client
python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git
python3 -m pytest -q tests/test_evolution58_fabric.py   # PostgreSQL case: CAIN58_PG_PORT + CAIN58_PG_OWNER_PW_FILE
```
Measured on the build host: PostgreSQL lab 34.2 s, Terraform/Git lab {'git': 1.1, 'terraform': 2.5} s.
Not measured from a clean machine by an outside engineer; no "five-minute" claim is made.
