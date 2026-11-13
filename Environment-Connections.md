# Environment Connections

This guide covers the upcoming 0.8.0 release.

## Environment variable priority

During `setup()`, SQLFlick reads `vim.env.SQFLK_DB_URL` first. If it is unset or
empty, SQLFlick reads `vim.env.DATABASE_URL` instead. The selected variable adds
one connection to `:SQLFlickSelectDB`, named after that variable, alongside your
configured databases:

```sh
export SQFLK_DB_URL='postgresql://app@localhost:5432/app_dev?sslmode=require'
nvim
```

`DATABASE_URL` can be used in the same way when `SQFLK_DB_URL` is unset or empty.
If a nonempty `SQFLK_DB_URL` is invalid, unsupported, or conflicts with a manually
configured connection, SQLFlick warns and does not fall back to `DATABASE_URL`.

## Supported URL formats

The URL prefix determines the database type. Network connections support a
single host, percent-encoded credentials, and IPv6 addresses:

| Database   | Supported input examples                                                                                                  |
| ---------- | ------------------------------------------------------------------------------------------------------------------------- |
| PostgreSQL | `postgresql://user:pass@localhost:5432/app?sslmode=require`, `postgres://...`, `jdbc:postgresql://...`                    |
| MySQL      | `mysql://user:pass@localhost:3306/app?parseTime=true&tls=true`, `jdbc:mysql://localhost:3306/app?user=user&password=pass` |
| Redis      | `redis://default:pass@localhost:6379/2`, `rediss://...` for TLS                                                           |
| SQLite     | `file:./data/app.db?mode=ro`, `sqlite:///data/app.db`, `sqlite:////absolute/path/app.db`, `jdbc:sqlite:./data/app.db`     |
| Oracle     | `oracle://user:pass@localhost:1521/service`, `jdbc:oracle:thin:user/pass@//localhost:1521/service`                        |

## Connection options

Native connection options are passed to the corresponding Go driver. MySQL URLs
use go-sql-driver/mysql option names (such as `tls`, `parseTime`, and `timeout`);
Redis URLs preserve authentication, database number, and TLS. Redis pool limits
and cancellation settings remain managed by SQLFlick. Oracle URLs use go-ora
connection options. Driver-specific options are not interchangeable across
languages.

## SQLite paths

SQLite relative paths are resolved against Neovim's current working directory
during `setup()`, then sent as absolute file URIs to the backend. `file:` inputs
are interpreted as SQLite connections. In the SQLAlchemy-style syntax, three
slashes denote a relative path and four denote an absolute path. In-memory
databases are not supported by environment discovery.

## JDBC support

PostgreSQL JDBC parameters supported here are `user`, `password`,
`sslmode`, `ssl`, `sslcert`, `sslkey`, `sslrootcert`, `connectTimeout`,
`currentSchema`, `ApplicationName`, and `options`; unsupported JDBC parameters
produce a warning instead of being silently discarded. JDBC `ssl=true` maps to
`sslmode=verify-full`, and `ssl=false` maps to `sslmode=disable`.

MySQL JDBC supports `user`, `password`, `connectTimeout`, `socketTimeout`, and
`sslMode`. Timeouts are milliseconds; `socketTimeout` applies to both reads and
writes. Supported `sslMode` values are `DISABLED`, `REQUIRED` (TLS without
certificate verification), and `VERIFY_IDENTITY` (verified TLS). Other JDBC
options produce a warning. Oracle JDBC support is limited to the Thin
single-host service-name form shown above, with optional inline credentials
and no JDBC query options; SID, TNS, and descriptor forms are not supported.
Credentials supplied separately by an application are not discovered.

## Unsupported forms

URLs requiring multiple hosts, scheme-less DSNs (such as MySQL's
`user:pass@tcp(host)/db`), and SQLAlchemy `+driver` prefixes are not currently
supported by environment discovery. Use the existing `databases` configuration
for connections that cannot be expressed using the supported URL forms.

## Configuration and lifecycle

Set `database_url = false` in `setup()` to disable this feature. Missing or empty
variables add nothing; invalid or unsupported values produce a warning and leave
manual connections available. The selected variable's name and `env:`-prefixed ID
(for example, `SQFLK_DB_URL` and `env:SQFLK_DB_URL`) identify this connection.
Conflicting manual connection names or IDs prevent the environment entry from
being added. Only its ID is cached, never the
connection URL. This reads Neovim's process environment; `.env` files are not
loaded automatically. After changing either environment variable, call `setup()` again
to refresh the entry. Update the backend with `:SQLFlickInstall` and
`:SQLFlickRestart` when upgrading to use URL connections.
