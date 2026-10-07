# SQL Completion

SQLFlick provides lightweight, schema-aware SQL completion using Neovim's
built-in omni-completion.

The goal is to provide useful table and column suggestions without requiring
an external completion plugin or a full SQL language server.

## Getting Started

Schema completion is enabled by default.

```lua
require("sqlflick").setup({
    completion = {
        enabled = true,
    },
})
```

In a SQL buffer, enter insert mode and press:

```text
<C-x><C-o>
```

`<C-x><C-o>` is Neovim's built-in insert-mode command for invoking
omni-completion through the buffer's `omnifunc`.

SQLFlick uses this standard Neovim entry point instead of defining a
plugin-specific completion key mapping. This keeps completion behavior
consistent with Neovim and allows users to remap it through their normal
Neovim configuration if desired.

SQLFlick currently provides schema-aware completion for:

- PostgreSQL
- MySQL
- SQLite

Redis and Oracle query execution continues to work, but schema-aware
completion is not currently provided for them.

## Available Suggestions

### Tables and views

After `FROM` or `JOIN`, SQLFlick suggests tables and views from the selected
database.

```sql
SELECT *
FROM ord<C-x><C-o>
```

This may suggest:

```text
orders
order_items
```

### Columns from referenced tables

When SQLFlick can identify the tables referenced by the current statement, it
limits column suggestions to those tables.

```sql
SELECT *
FROM users
WHERE em<C-x><C-o>
```

This may suggest `email` from the `users` table instead of columns from every
table in the database.

### Alias-aware columns

Table aliases declared after `FROM` or `JOIN` can be used as qualifiers.

```sql
SELECT u.na<C-x><C-o>
FROM users AS u
```

SQLFlick resolves `u` to `users` and may suggest `name`.

Aliases without `AS` are also supported:

```sql
SELECT o.total
FROM orders o
```

### SQL keywords

When schema metadata is unavailable or no schema-specific suggestion applies,
SQLFlick falls back to SQL keywords such as `SELECT`, `WHERE`, `JOIN`, and
`ORDER`.

## How It Works

SQLFlick separates schema collection from completion logic.

```text
Database
   |
   v
SQLFlick backend
   |
   | normalized table/view/column metadata
   v
Per-database schema cache
   |
   v
SQL context detection
   |
   v
Prefix filtering
   |
   v
Neovim omni-completion
```

The backend reads database metadata and returns a common schema structure.

```json
{
  "tables": [
    {
      "schema": "public",
      "name": "users",
      "type": "table",
      "columns": [
        {
          "name": "id",
          "data_type": "integer",
          "nullable": false
        },
        {
          "name": "email",
          "data_type": "text",
          "nullable": true
        }
      ]
    }
  ]
}
```

Metadata is loaded lazily on the first completion request and cached per
database. This avoids querying the database every time completion is invoked.

After tables, views, or columns are changed, reload the metadata with:

```vim
:SQLFlickRefreshSchema
```

If schema loading fails, SQLFlick retries on the next user-triggered completion.
After three consecutive failures, further schema requests are paused to avoid
repeating an unavailable request.

Resolve the database or backend problem and run
`:SQLFlickRefreshSchema` to try again.

## Lightweight Context Detection

SQLFlick intentionally uses lightweight context detection instead of building
a complete SQL Abstract Syntax Tree (AST).

It looks for practical patterns such as:

```sql
FROM users
FROM users AS u
JOIN orders o
u.name
```

This approach keeps the completion implementation small, fast, and independent
of a large SQL parser. It works well for common queries composed of ordinary
tables, joins, aliases, and expressions.

However, this also defines an important accuracy boundary: SQLFlick recognizes
useful patterns, but it does not fully understand every SQL query structure.

## Known Limitations

Completion is not guaranteed to resolve columns correctly for structures that
introduce their own query scope or derived schema.

### Common Table Expressions

```sql
WITH active_users AS (
    SELECT id, name
    FROM users
    WHERE active = true
)
SELECT au.na
FROM active_users AS au;
```

`active_users` is a derived relation and does not exist in the database schema
returned by the backend. Correctly resolving it requires analyzing the CTE
projection and making its output columns available in the outer query scope.

### Derived tables and subqueries

```sql
SELECT recent.name
FROM (
    SELECT name
    FROM users
) AS recent;
```

The columns of `recent` are determined by the inner query rather than database
metadata alone.

### Nested query scopes

```sql
SELECT *
FROM users u
WHERE EXISTS (
    SELECT 1
    FROM audit_users u
    WHERE u.id = 1
);
```

A full parser must distinguish the two separate `u` aliases and determine which
one is visible at each cursor position.

Other syntax that may not be resolved accurately includes:

- recursive CTEs;
- comma joins;
- `LATERAL` joins;
- table-valued functions;
- `UNION` result columns;
- complex quoted identifiers;
- dialect-specific relation syntax.

These limitations affect schema-aware suggestions only. They do not prevent
SQLFlick from executing the query.

## Future Direction

If SQLFlick grows and completion for complex queries becomes a common
requirement, the completion engine can evolve incrementally:

```text
Regular-expression context hints
    → SQL tokenizer
    → Query-block and scope tracking
    → Dialect-aware parser or AST
    → CTE and subquery output-column inference
```

A full parser would make CTEs, derived tables, nested aliases, and
dialect-specific syntax more accurate. It would also increase implementation
complexity and maintenance cost, particularly because PostgreSQL, MySQL, and
SQLite do not share exactly the same grammar.

For now, SQLFlick favors fast and useful completion for common SQL while
keeping these boundaries explicit.
