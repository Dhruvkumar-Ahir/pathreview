## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/154

**Issue title:** Health check DB probe passes a raw SQL string, which fails under SQLAlchemy 2.x

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**

The database health check in `api/routes/health.py` executes the SQL query `"SELECT 1"` as a raw string. Under SQLAlchemy 2.x, textual SQL must be explicitly wrapped with `sqlalchemy.text()`, so the current probe raises an `ArgumentError` instead of successfully checking the database connection. As a result, the `/health` endpoint can report the database as down even when the database is actually reachable. A successful fix will update the health-check query to use the SQLAlchemy 2.x-compatible form so the database probe correctly reports the connection status.

**Branch name:** fix/154-health-check-db-probe-sqlalchemy-2

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger

### Issue selection notes

I selected this issue because the problem is clearly scoped to the database health-check logic in `api/routes/health.py`. The reproduction steps identify the specific failing query and the SQLAlchemy 2.x compatibility requirement, so the expected fix is straightforward to understand and verify. The change should be limited in scope and should not require changes across multiple unrelated parts of the application. I can reproduce the application's local environment successfully, which gives me a working setup for investigating and testing the health-check behavior.
