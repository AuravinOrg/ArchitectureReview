# Order History Dashboard

This dashboard helps an operations team check live order totals and review end-of-day totals for previous dates. The team groups orders by `OPEN` and `COMPLETED` and tracks the order count and total amount for each status.

## Interview

Use this README for a 60-minute conversation. Start by walking through how the dashboard gets its data. Then use the incident exhibits to explain what could have happened, how you would confirm it, and what you would change first. Be ready to discuss what you would expect to see after your change. [Optional code excerpts](reference.md) show the relevant implementation.

### What operations expects

- Oracle holds orders and their current status. Each order belongs to one UTC business date. Amounts are stored in cents.
- Snowflake holds daily summaries. A completed archive should reflect the source totals for that date at the time of the run. The dashboard should show figures from a complete published run.
- An operator can rerun a past date after operations corrects an order. Repeating an archive against the same source data should leave the displayed totals unchanged.

## Current architecture

Spring Boot serves the dashboard's REST API and hosts Quartz. Quartz runs at 02:00 UTC for the previous business date. The manual archive endpoint accepts a past date and calls the same Java service synchronously. Each Spring Boot instance has an in-memory Quartz job store.

```mermaid
flowchart LR
    Operator[Operations user] --> React[React dashboard]
    subgraph Backend[Spring Boot instance]
        Api[REST API]
        Quartz[Quartz scheduler]
        Archive[Java archive service]
    end
    React -->|Live orders and historical totals| Api
    React -->|Manual archive request| Api
    Api -->|Read current orders| Oracle[(Oracle orders)]
    Api -->|Read historical totals| Snowflake[(Snowflake daily summaries)]
    Api -->|Archive selected date| Archive
    Quartz -->|Archive yesterday at 02:00 UTC| Archive
    Archive -->|Read source orders| Oracle
    Archive -->|Insert summary rows| Snowflake
```

### Dashboard requests

The dashboard requests live orders and historical totals independently when the user selects a date. The history query adds up the stored rows for each status on that date.

```mermaid
sequenceDiagram
    actor User as Operations user
    participant UI as React dashboard
    participant API as Spring Boot API
    participant O as Oracle
    participant S as Snowflake
    User->>UI: Select a business date
    par Live orders
        UI->>API: GET /api/orders?date=...
        API->>O: Query orders for date
        O-->>API: Order rows
        API-->>UI: Live orders
    and Historical totals
        UI->>API: GET /api/history?date=...
        API->>S: Sum stored counts and amounts by status
        S-->>API: Totals by status
        API-->>UI: Historical totals
    end
```

### Scheduled and manual archive

The service groups the Oracle rows by status in Java. It issues one Snowflake insert per status in a separate auto-committed call, in `OPEN`, then `COMPLETED` order when both are present. A write error ends the insert loop. The service logs the exception and returns normally to the caller.

```mermaid
sequenceDiagram
    actor User as Operations user
    participant UI as React dashboard
    participant API as Spring Boot API
    participant Q as Quartz
    participant A as Java archive service
    participant O as Oracle
    participant S as Snowflake
    alt Manual run
        User->>UI: Run archive for a past date
        UI->>API: POST /api/archive?date=...
        API->>A: Archive selected date
    else Nightly run
        Q->>A: Archive previous UTC date
    end
    A->>O: Read orders for date
    O-->>A: Order rows
    A->>A: Group by status
    loop One insert for each status until done or a write fails
        A->>S: Insert a summary row
        S-->>A: Commit or report error
    end
    opt A write failed
        A->>A: Log exception
    end
    alt Manual run
        A-->>API: Return normally
        API-->>UI: HTTP 200, complete
    else Nightly run
        A-->>Q: Return normally
    end
```

## Incident exhibits

These are independent cases. Timestamps are UTC. The tables show counts and amounts in cents.

### Exhibit A · Re-running October 12

Oracle contained 40 `OPEN` orders totaling 160,000 cents and 80 `COMPLETED` orders totaling 400,000 cents for October 12. No orders changed during the timeline.

| Time on October 13 | Observation |
| --- | --- |
| 02:00 | Quartz archives October 12. |
| 08:55 | History shows 40 `OPEN` and 80 `COMPLETED`. |
| 09:00 | An operator reruns October 12 and sees `complete`. |
| 09:01 | History shows 80 `OPEN` and 160 `COMPLETED`. |

Snowflake rows for business date `2026-10-12` at 09:01:

| Recorded at | Status | Count | Amount in cents |
| --- | --- | ---: | ---: |
| 02:00 | `OPEN` | 40 | 160,000 |
| 02:00 | `COMPLETED` | 80 | 400,000 |
| 09:00 | `OPEN` | 40 | 160,000 |
| 09:00 | `COMPLETED` | 80 | 400,000 |

### Exhibit B · Missing status for October 19

Oracle contained 15 `OPEN` orders totaling 90,000 cents and 55 `COMPLETED` orders totaling 275,000 cents for October 19. The nightly trigger was paused during maintenance. The operator made the first archive attempt for that date, and Snowflake contained zero rows for it before the request.

| Time on October 20 | Observation |
| --- | --- |
| 09:15:00 | An operator starts the archive for October 19. |
| 09:15:01 | Snowflake accepts the `OPEN` insert. |
| 09:15:02 | The app logs a connection error while inserting `COMPLETED`. |
| 09:15:03 | The archive endpoint responds `HTTP 200` with `{"status":"complete"}`. |
| 09:16:00 | History shows 15 `OPEN` orders and no `COMPLETED` row. |

Snowflake rows for business date `2026-10-19` at 09:16:

| Recorded at | Status | Count | Amount in cents |
| --- | --- | ---: | ---: |
| 09:15:01 | `OPEN` | 15 | 90,000 |
