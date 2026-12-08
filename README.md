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

pgWatchLite includes a historical collection component separate from the normal live dashboard refresh.

Historical samples are persisted in a local SQLite database:

```text
data/pgwatchlite_history.db
```

Historical data supports charts and trend views across monitoring contexts. The historical interface provides timeline selections such as:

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

Alert thresholds, notification channels, and delivery configuration should be described here after confirming the current alert configuration and implementation.

## Plugin Support

pgWatchLite supports additional dashboard content through plugins. Plugin definitions can provide graph or table views that appear as their own dashboard tabs.

Plugin configuration format, supported query types, and examples should be added here from the current plugin configuration and implementation.

## Architecture

At a high level, pgWatchLite consists of:

- **Web application:** Serves the dashboard and its API endpoints.
- **Database access layer:** Connects to configured PostgreSQL contexts and retrieves monitoring information.
- **SQL query definitions:** Contains the SQL used to collect PostgreSQL metrics and query statistics.
- **Historical collector:** Collects historical samples and stores them in SQLite.
- **Dashboard frontend:** Displays live and historical information in the browser, including charts.
- **Plugins:** Extend the dashboard with additional graph or table content.

The application uses Flask for its web interface. The exact module responsibilities and data flows should be expanded from the current source tree.

## Installation

> **Installation instructions to be completed against the current release.** The exact supported Python versions, operating systems, dependency list, and installation commands should be verified before publishing.

At a minimum, an installation guide should cover:

1. Supported operating systems and Python version.
2. Required Python packages.
3. Obtaining the pgWatchLite application files.
4. Creating and editing the configuration file.
5. Configuring PostgreSQL connection credentials securely.
6. Starting the application.
7. Opening the dashboard in a browser.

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

**A complete option-by-option reference should be added after validating it against the current sample INI file and configuration-loading code.**

## Running pgWatchLite

The application is started using Python. The exact command, working-directory requirements, and production deployment recommendations should be confirmed for the release being documented.

Once running, open the configured web address and port in a browser.

For deployments beyond localhost, review the listener address and network-access controls before exposing the dashboard to other machines.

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
