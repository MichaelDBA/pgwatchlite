# pgWatchLite

**Lightweight, browser-based PostgreSQL monitoring**

pgWatchLite is a browser-based monitoring dashboard for PostgreSQL. It brings live database activity, operational visibility, historical trends, and query-performance information together in one interface.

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
- [Running pgWatchLite](#running-pgwatchlite)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [License](#license)

---

## Overview

pgWatchLite is designed to make important PostgreSQL activity easy to observe without requiring a large monitoring stack. The application presents information through a web interface organized into focused tabs.

The dashboard includes live monitoring, historical data, query-performance analysis, replication visibility, storage information, and alert history. Multiple PostgreSQL monitoring contexts can be selected from the interface.

## Features

- Browser-based monitoring dashboard.
- Multiple PostgreSQL monitoring contexts.
- Configurable dashboard refresh interval.
- Live session and blocking information.
- Transaction throughput and database activity metrics.
- Replication and WAL visibility.
- Storage summaries, largest tables and indexes, and bloat information.
- Query-performance statistics and temporary I/O information.
- Historical metric collection and charts.
- Persistent historical data stored locally in SQLite.
- Alert history.
- Plugin-based dashboard extensions.

## Dashboard Tour

The interface is organized into tabs.

### Dashboard

The Dashboard provides a high-level view of the selected PostgreSQL context, including:

- Server and database information.
- Database size and PostgreSQL version.
- Connection, activity, blocking, TPS, and cache-hit indicators.
- Session activity, contention, and TPS history.
- Tuple activity.
- WAL and checkpoint activity.

### Live Sessions

The Live Sessions tab provides a view of current PostgreSQL sessions. It includes session summaries, filtering, and session details.

Available filters include session state and searches for username, database, and SQL text. The session list can display query text and session timing information.

### Blocking & Locks

The Blocking & Locks tab displays current blocking relationships and blocked sessions, including information about the blocked and blocking processes.

### Replication

The Replication tab provides visibility into PostgreSQL replication, including:

- Standby connections and replication state.
- Replication slots.
- Replication configuration.
- WAL generation information.
- Historical replication lag.

### Storage & Objects

The Storage & Objects tab provides database storage information, including:

- Storage summary and distribution.
- Storage growth history.
- Largest tables and indexes.
- Historical table growth.
- Historical table and index bloat estimates.

### Query Performance

The Query Performance tab presents query statistics and performance information, including:

- Tracked statements.
- Total execution time.
- Total calls.
- Temporary data written.
- Temporary files created.
- Top-query charts and a query detail table.

The Temporary I/O History chart tracks changes in PostgreSQL temporary I/O counters over time. It displays temporary bytes written and temporary files created together on a single logarithmic Y-axis. A timeline selector controls the historical time window.

### Alerts

The Alerts tab displays recorded alert and clear events across configured database contexts. The interface provides an option to clear stored alert history.


### Plugin Tabs

Configured plugins can add additional tabs to the dashboard. The application supports plugin-defined graph and table displays.

---

## Historical Monitoring

pgWatchLite incorporates historical data directly into the dashboard. Individual charts provide timeline selectors that allow users to view data over different time ranges.

Historical data is collected independently of the normal live dashboard refresh cycle and stored for later retrieval. This allows users to examine performance trends and activity over time without leaving the dashboard section they are working in.

Historical samples are persisted in a local SQLite database:

```text
data/pgwatchlite_history.db
```

The historical interface provides timeline selections such as:

- Last 1 hour
- Last 6 hours
- Last 12 hours
- Last 24 hours
- Last 3 days
- Last 7 days
- Forever

Some PostgreSQL statistics are cumulative counters. For these metrics, charts can display changes between samples rather than the lifetime counter total. Counter resets are handled so that negative changes are not presented as negative activity.

Historical collection intervals, retention behavior, and the exact set of collected metrics should be documented here from the current configuration and collector implementation.

## Query Performance

The Query Performance tab uses PostgreSQL query statistics to help identify statements contributing to database workload.

The view includes summary metrics, charts ranking queries by execution time and call count, and a detailed query list. Temporary I/O information is also available, including a historical view of temporary bytes written and temporary files created.

The availability and completeness of query statistics depend on the PostgreSQL statistics facilities enabled and configured on the monitored server.

## Alerts

pgWatchLite records alert and clear events and displays them in the Alerts tab. Events are associated with their database monitoring context.

Currently, the only implemented alert is: 
activity overload,  where the number of active transactions exceeds CPU capability.


## Plugin Support

pgWatchLite supports additional dashboard content through plugins. Plugin definitions can provide graph or table views that appear as their own dashboard tabs.

### Plugin Configuration

Plugins are defined in `pgwatchlite.ini` using a section named `[plugin:<plugin_id>]`. The plugin ID is the unique identifier used for that plugin.

The following settings are used in a plugin section:

| Setting | Description |
|---|---|
| `name` | Display name shown for the plugin in the dashboard |
| `contexts` | Comma-separated list of PostgreSQL context IDs where the plugin is available |
| `queries` | Path to the plugin's Python query file |
| `enabled` | Enables or disables the plugin (`yes` or `no`) |
| `type` | Selects the presentation type: `grid`, `graph_snapshot`, or `graph_timeseries` |
| `mode` | Selects the data mode: `realtime` or `historical` |
| `refresh` | Refresh interval, in seconds |

The `type` and `mode` settings control different aspects of the plugin:

- `type` determines how the plugin's results are displayed.
- `mode` determines whether the plugin uses live query results or historically collected results.

### Plugin Configuration Examples

**Grid with realtime data**

This example displays the query results in a table and runs the plugin query when the plugin is refreshed.

```ini
[plugin:sample_people]
name = Sample People
contexts = michaelv2_pg18
queries = plugins/samplepeople.py
enabled = yes
type = grid
mode = realtime
refresh = 60
```

**Time-series graph with historical data**

This example displays a time-series graph using historically collected plugin data.

```ini
[plugin:goapron_counts]
name = Top GoApron Counts
contexts = heroku
queries = plugins/goapron_counts.py
enabled = yes
type = graph_timeseries
mode = historical
refresh = 60
```

### Plugin Display Types

The supported `type` values are:

| Type | Display |
|---|---|
| `grid` | Displays query results as a table. |
| `graph_snapshot` | Displays a bar chart based on the current query result. |
| `graph_timeseries` | Displays a line chart using time-series samples. |

### Plugin Data Modes

The supported `mode` values are:

| Mode | Behavior |
|---|---|
| `realtime` | Executes the plugin query to obtain current results. |
| `historical` | Uses previously collected plugin samples. |

### SQL Column Aliases for Graphs

Graph plugins use SQL result-column aliases to identify the fields used for charting:

- `graph_x_<name>` identifies the X-axis or grouping field.
- `graph_y_<name>` identifies a Y-axis metric. A query can return multiple `graph_y_` columns to produce multiple chart series.
- The text after the prefix is used to derive the displayed field or metric label.

For `graph_snapshot`, the query result supplies the categories and metric values for the bar chart. The result must include an X field (`graph_x_...`) and at least one Y metric (`graph_y_...`).

For `graph_timeseries`, the sample timestamp supplies the time axis. The `graph_x_...` field identifies the grouping value, and each `graph_y_...` field supplies a metric series. This allows a plugin to display multiple metrics and/or groups over time.

A `grid` plugin displays the query's returned columns directly and does not require the graph aliases.

The examples above are taken from the current `pgwatchlite.ini` configuration. The exact SQL conventions and query examples should be expanded alongside the plugin query files.



## Architecture

At a high level, pgWatchLite consists of:

- **Web application:** Serves the dashboard and its API endpoints.
- **Database access layer:** Connects to configured PostgreSQL contexts and retrieves monitoring information.
- **SQL query definitions:** Contains the SQL used to collect PostgreSQL metrics and query statistics.
- **Historical collector:** Collects historical samples and stores them in SQLite.
- **Dashboard frontend:** Displays live and historical information in the browser, including charts.
- **Plugins:** Extend the dashboard with additional graph or table content.

The application uses Flask for its web interface. 

## Installation

Just download the files to a specific directory, making sure you have the subdirectories in place for:
data
plugins

Requires Flask:
`py -m pip install Flask`


## Configuration

pgWatchLite uses an INI-style configuration file. The application also supports selecting the configuration file through the `PGWATCHLITE_CONFIG` environment variable.

The configuration documentation should describe each supported section and option, including:

- Web listener address and port.
- Logging level and log-file location.
- Monitoring behavior and refresh settings.
- PostgreSQL monitoring contexts and connection parameters.
- Historical collection settings.
- Alert settings and notification configuration.
- Plugin configuration.



## Running pgWatchLite

The application is started using Python. The exact command, working-directory requirements, and production deployment recommendations should be confirmed for the release being documented.

Once running, open the configured web address and port in a browser.  If running locally:
`localhost:8080`

For deployments beyond localhost, review the listener address and network-access controls before exposing the dashboard to other machines.

For database connectivity, this program relies on:
- Setting **PGPASSWORD** environment variable from the shell where **pgwatchlite** is invoked.
- connection settings in user's **.pgpass** (Linux) or **pgpass.conf** (windows).
- **trust** in pg_hba.conf

On Windows, if running from PowerShell, set the location of the PG Password file:
`[Environment]::SetEnvironmentVariable("PGPASSFILE", "$env:APPDATA\postgresql\pgpass.conf", "User")`

For email alerts using SMTP (like Google), you must set the google apps password:
- Open Google App Passwords.
- Sign in to your google account.
- Make sure Two-Step Verification is enabled.
- Create an App Password. Name it pgWatchLite.
- Google will generate a 16-character password.
- Replace the environment variable in PowerShell:
- $env:PGWATCHLITE_SMTP_PASSWORD = "the password"

For other SMTP accounts, it may just be the user's email account password.


## Troubleshooting

### The dashboard cannot connect to PostgreSQL

Check that:

- The PostgreSQL server is running.
- The configured host and port are correct.
- The database is accepting TCP/IP connections where required.
- The configured credentials have the necessary access.
- Network firewalls permit the connection.

### Historical charts do not show data

Check that:

- Historical collection is enabled and running.
- The selected PostgreSQL context is reachable.
- The SQLite history database can be created and written.
- Enough collection intervals have elapsed to display a trend.
- The selected timeline includes the available samples.

### A chart reports that it is waiting for additional samples

Some historical charts need more than one sample to calculate changes between observations. Allow the collector to gather additional samples and check again.

### Query statistics are missing or incomplete

Verify that the PostgreSQL statistics features required by the query-performance view are installed and configured on the monitored server.

---

## Roadmap

Planned work will be documented here as project priorities are established.

## License

MIT License
