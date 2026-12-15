
# pgWatchLite

**Lightweight, browser-based PostgreSQL monitoring**

pgWatchLite provides a browser-based dashboard for monitoring PostgreSQL activity, performance, replication, storage, and historical trends.

> **Project status:** Actively evolving. Features and configuration details may change as the project develops.

<img width="1678" height="736" alt="image" src="https://github.com/user-attachments/assets/55ecd30c-36e2-47f7-9e6b-83ddd5d59d44" />

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dashboard Tour](#dashboard-tour)
- [Historical Monitoring](#historical-monitoring)
- [Query Performance](#query-performance)
- [Alerts](#alerts)
- [Plugin Support](#plugin-support)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Create the pgwatchlite PG User](#create-the-pgwatchlite-pg-user)
- [Running pgWatchLite](#running-pgwatchlite)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

pgWatchLite brings PostgreSQL monitoring into a single interface without requiring a large monitoring stack. Multiple PostgreSQL monitoring contexts can be managed from the dashboard. 

## Features

- Browser-based monitoring dashboard.
- Multiple PostgreSQL monitoring contexts.
- Configurable dashboard refresh.
- Live sessions, blocking, locks, and transaction activity.
- Replication, WAL, and checkpoint monitoring.
- Database storage, table and index statistics, and bloat estimates.
- Query-performance statistics and temporary I/O monitoring.
- Historical metrics and charts backed by SQLite.
- Alert history.
- Plugin-based dashboard extensions.

## Dashboard Tour

The dashboard is organized into focused tabs:

- **Dashboard:** Server information, database size, connections, activity, blocking, TPS, cache hit ratio, tuple activity, and WAL/checkpoint metrics.
- **Live Sessions:** Current sessions with filtering and query details.
- **Blocking & Locks:** Blocking relationships and affected sessions.
- **Replication:** Standby connections, replication slots, configuration, WAL generation, and historical replication lag.
- **Storage & Objects:** Storage summaries, largest tables and indexes, growth history, and bloat estimates.
- **Query Performance:** Query statistics, execution time, call counts, temporary I/O, and top-query charts.
- **Alerts:** Recorded alert and clear events across monitoring contexts.
- **Plugin Tabs:** Additional graph and table views supplied by configured plugins.

## Historical Monitoring

Historical metrics are collected independently of the live dashboard refresh cycle and stored locally in SQLite:

```text
data/pgwatchlite_history.db
```

A global Timeline selector controls the historical time window across the dashboard. Available ranges include:

- Last 1 hour
- Last 6 hours
- Last 12 hours
- Last 24 hours
- Last 3 days
- Last 7 days
- Forever

The selected timeline is remembered independently for each monitoring context during the browser session.

For cumulative PostgreSQL counters, historical charts calculate changes between samples. Counter resets are handled to prevent negative activity from appearing in charts.

## Query Performance

The Query Performance tab uses PostgreSQL query statistics to identify statements contributing to database workload.

It includes execution-time and call-count summaries, top-query charts, and a detailed query list. Temporary I/O metrics include temporary bytes written and temporary files created, with a historical chart tracking changes over time.

Query-statistics availability depends on the `pg_stat_statements` extension being installed and configured on the monitored server.

## Alerts

pgWatchLite records alert and clear events by monitoring context.

The currently implemented alert is **activity overload**, triggered when active PostgreSQL sessions exceed the CPU-based threshold. The Alerts tab also provides an option to clear stored alert history.


## Plugin Support

Plugins extend the dashboard with additional graph and table tabs. They are configured in `pgwatchlite.ini` using sections named `[plugin:<plugin_id>]`.

### Plugin Configuration

| Setting | Description |
|---|---|
| `name` | Dashboard display name |
| `contexts` | Comma-separated PostgreSQL context IDs |
| `queries` | Path to the plugin's SQL query file |
| `enabled` | Enable or disable the plugin (`yes` or `no`) |
| `type` | Display type: `grid`, `graph_snapshot`, or `graph_timeseries` |
| `refresh` | Refresh interval in seconds |


### Plugin Examples

**Grid with realtime data**

```ini
[plugin:sample_people]
name = Sample People
contexts = michaelv2_pg18
queries = plugins/samplepeople.sql
enabled = yes
type = grid
refresh = 60
```

**Time-series graph with historical data**

```ini
[plugin:myapp table_counts]
name = Top Table Counts
contexts = mydb
queries = plugins/top_table_counts.sql
enabled = yes
type = graph_timeseries
refresh = 60
```

### Plugin Display Types

| Type | Display |
|---|---|
| `grid` | Displays query results as a table. |
| `graph_snapshot` | Displays a bar chart based on the current query result. |
| `graph_timeseries` | Displays a line chart using historical samples. |


### SQL Column Aliases for Graphs

Graph plugins use SQL result-column aliases to identify chart fields:

- `graph_x_<name>` identifies the X-axis or grouping field.
- `graph_y_<name>` identifies a Y-axis metric. Multiple Y columns create multiple chart series.
- The text following each prefix is used to derive the displayed label.

For `graph_snapshot`, the query supplies categories and metric values.

For `graph_timeseries`, sample timestamps provide the time axis, while the X and Y aliases identify grouping values and metric series.

Grid plugins display returned columns directly and do not require graph aliases.

## Architecture

pgWatchLite consists of several primary components:

- **Web application:** Python application built with Flask, providing the dashboard and API endpoints.
- **Web server:** Waitress WSGI server handles HTTP requests.
- **Database access layer:** Connects to configured PostgreSQL contexts.
- **SQL query definitions:** Supplies monitoring and query-statistics queries.
- **Historical collector:** Collects metrics and stores them in SQLite.
- **Dashboard frontend:** Displays live and historical information.
- **Plugins:** Extend the dashboard with additional content.

## Installation

Download the appropriate Windows or Linux ZIP file from the GitHub Releases page. Extract the distribution into your desired application directory and edit `pgwatchlite.ini` to configure your PostgreSQL monitoring contexts.

The Windows and Linux distributions are compiled from Python source using Nuitka. They include the Python runtime, Flask, Waitress, and all required application dependencies. No separate Python installation or pip package installation is required.

## Configuration

pgWatchLite uses an INI-style configuration file. The configuration file can also be specified through the `PGWATCHLITE_CONFIG` environment variable.

Configuration covers:

- Web listener address and port.
- Logging and log-file settings.
- Monitoring contexts and PostgreSQL connection parameters.
- Dashboard refresh and monitoring behavior.
- Historical collection.
- Alerts and notifications.
- Plugin definitions.

### Environment Variables

| Variable | Purpose |
|---|---|
| `PGWATCHLITE_HOME` | Overrides the application directory. |
| `PGWATCHLITE_CONFIG` | Specifies the configuration file location. |
| `PGWATCHLITE_SECRET_KEY` | Sets the Flask application secret key. |
| `PGWATCHLITE_SMTP_PASSWORD` | Supplies the SMTP authentication password. |
| `PGPASSFILE` | Specifies the PostgreSQL password file location. |

### Context Configuration

Each database connection has a unique context definition used throughout the application.

The `[contexts]` section specifies which contexts are enabled. Each context is then defined in its own `[context:<context_id>]` section.

**Example:**

```ini
[contexts]
enabled = production, development

[context:production]
name = Production PostgreSQL
host = postgres.example.com
port = 5432
dbname = production_db
user = pgwatchlite
sslmode = prefer
vcpus = 8
refresh = 30

[context:development]
name = Development PostgreSQL
host = localhost
port = 5432
dbname = development_db
user = pgwatchlite
sslmode = prefer
vcpus = 4
refresh = 60
```

## Create the pgwatchlite PG User

Create a PostgreSQL user dedicated to monitoring with pgWatchLite:
```sql 
CREATE ROLE pgwatchlite WITH LOGIN PASSWORD 'YourStrongPassword';
GRANT pg_monitor, pg_read_all_data TO pgwatchlite;
GRANT CONNECT ON DATABASE your_database TO pgwatchlite;
```

## Running pgWatchLite

Start the application using the release binary:

- Windows: Run the compiled `pgwatchlite.exe`.
- Linux:   Run the compiled `pgwatchlite.bin`.

For a local installation, reference it in the browser as:

```text
http://localhost:8080
```

### PostgreSQL Authentication

Database connections can use the following authentication methods:

- `PGPASSWORD` environment variable.
- User password files: `.pgpass` on Linux or `pgpass.conf` on Windows.
- `trust` authentication configured in `pg_hba.conf`.

On Windows, PowerShell can set the password-file location with:

```powershell
[Environment]::SetEnvironmentVariable("PGPASSFILE", "$env:APPDATA\postgresql\pgpass.conf", "User")
```

### SMTP Email Alerts

For Gmail SMTP, create a Google App Password:

1. Enable Two-Step Verification on your Google account.
2. Open Google App Passwords.
3. Create an app password named `pgWatchLite`.
4. Set the generated password in PowerShell:

```powershell
$env:PGWATCHLITE_SMTP_PASSWORD = "the password"
```

Other SMTP providers may use their regular account password, depending on their authentication requirements.

## Troubleshooting

### Dashboard Cannot Connect to PostgreSQL

Check that:

- The PostgreSQL server is running.
- Host and port settings are correct.
- TCP/IP connections are permitted where required.
- Credentials have the necessary permissions.
- Network firewalls permit the connection.

### Historical Charts Show No Data

Check that:

- Historical collection is enabled and running.
- The selected context is reachable.
- The SQLite history database can be created and written.
- Enough collection intervals have elapsed.
- The selected timeline includes available samples.

### Chart Is Waiting for Additional Samples

Some charts require multiple samples to calculate changes between observations. Allow the collector to gather additional samples.

### Query Statistics Are Missing or Incomplete

Verify that `pg_stat_statements` is installed, configured, and available to the monitoring user.

---

## Roadmap

Planned work will be documented here as project priorities are established.


## License

pgWatchLite is proprietary software. All rights are reserved by SQLExec LLC, the copyright holder.

Use of pgWatchLite is subject to the terms and conditions in the [LICENSE](LICENSE) file.

Modification, reverse engineering, redistribution, and resale are prohibited without prior written permission.

