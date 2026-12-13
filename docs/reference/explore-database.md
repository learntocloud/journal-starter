# Explore Your Database

[Home](../../README.md) · [Capstone](../01-prerequisites.md) · **Optional**

Connect to the local PostgreSQL database with the Microsoft **PostgreSQL**
extension for VS Code (`ms-ossdata.vscode-pgsql`).

## 1. Check the Extension

The devcontainer installs the extension for you. Look for the PostgreSQL icon
in the VS Code Activity Bar.

If you do not see it, run **Dev Containers: Rebuild Container**. To use it
outside the devcontainer, install **PostgreSQL** by Microsoft from the
Extensions view.

## 2. Add the Connection

Open the Command Palette and run **PGSQL: Connect (PostgreSQL)**. Add a new
connection with these values:

| Setting | Value |
|---------|-------|
| Server name (host) | `postgres` |
| User name | `postgres` |
| Password | `postgres` |
| Port | `5432` |
| Database | `career_journal` |
| Connection name | `Journal Starter DB` |

Select **Save Password** if you do not want to enter it each time. Then select
**Connect**.

These values match the sample local environment. Use your configured values if
you changed them.

## 3. Query the Entries

Run **PGSQL: New Query** from the Command Palette. If VS Code asks for a
connection, select `Journal Starter DB`. In the new editor, type:

```sql
SELECT * FROM entries;
```

Put the cursor on the statement and press `Ctrl+Shift+Enter` (the same keys on
macOS). You can also run **PGSQL: Execute Query (PostgreSQL)**. This view lets
you inspect the schema and see how API entries are stored.
