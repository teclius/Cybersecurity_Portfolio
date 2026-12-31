# Practical Lab: Perform a SQL Query

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Perform a SQL query  
**Database:** MariaDB — `organization`  
**Completion status shown in the supplied activity overview:** **3/3 tasks complete**

## Objective

Use basic SQL queries to retrieve employee device information, inspect login-attempt activity, and sort records by date and time. These are routine data-retrieval skills that can support security monitoring and investigation.

## Database tables

### `machines`

| Column | Description |
|---|---|
| `device_id` | Device identifier |
| `operating_system` | Operating system |
| `email_client` | Email client installed |
| `OS_patch_date` | Date of the latest recorded operating-system patch |
| `employee_id` | Employee identifier |

### `log_in_attempts`

| Column | Description |
|---|---|
| `event_id` | Login event identifier |
| `username` | Account used |
| `login_date` | Date of the attempt |
| `login_time` | Time of the attempt |
| `country` | Recorded country |
| `ip_address` | Source IP address |
| `success` | Result flag (1 = success, 0 = failure) |

## Task 1 — Retrieve employee device data

### Retrieve all machine records

```sql
SELECT *
FROM machines;
```

The lab dataset returned **200 rows**.

### Retrieve only the device ID and email client

```sql
SELECT device_id, email_client
FROM machines;
```

The third row's email client was **Email Client 2**.

### Retrieve operating system and patch information

```sql
SELECT device_id, operating_system, OS_patch_date
FROM machines;
```

The first row's patch date was **2021-09-01**.

**Security relevance:** Reviewing patch dates helps an analyst identify devices that may be running outdated operating systems. Older patch dates should be investigated against the organisation's patching policy and current vendor support status; the date alone does not prove that a device is vulnerable.

## Task 2 — Investigate login activity

### Review event IDs and countries

```sql
SELECT event_id, country
FROM log_in_attempts;
```

The lab question asked whether any login attempts came from Australia. The supplied activity answer indicates **No**. The supplied 200-row output also contains North American country labels and no Australia entry.

**Security relevance:** A login from a location outside an organisation's normal operating region can be a signal for investigation. Geographic location alone is not proof of account compromise; analysts should correlate it with the user, IP address, device, time, and success/failure status.

### Review usernames and login timestamps

```sql
SELECT username, login_date, login_time
FROM log_in_attempts;
```

The fifth-row username identified in the supplied lab answer is **jrafael**.

### Retrieve all login-attempt fields

```sql
SELECT *
FROM log_in_attempts;
```

The asterisk (`*`) returns all columns from the table. The `success` field helps distinguish successful attempts (`1`) from failed attempts (`0`).

## Task 3 — Sort login-attempt data

### Sort by login date

```sql
SELECT *
FROM log_in_attempts
ORDER BY login_date;
```

The first record identified in the supplied lab answer was **ivelasco — 2022-05-08**.

### Sort by date, then by time

```sql
SELECT *
FROM log_in_attempts
ORDER BY login_date, login_time;
```

The supplied MariaDB output shows the first row as:

| Username | Login date | Login time | Country | Success |
|---|---|---|---|---:|
| bsand | 2022-05-08 | 00:19:11 | USA | 0 |

The terminal transcript also includes this query:

```sql
SELECT *
FROM log_in_attempts
ORDER BY login_time;
```

This sorts by time across all dates, regardless of date order. For a chronological timeline across multiple days, sort first by `login_date` and then by `login_time`.

## SQL concepts practised

| SQL element | What it does |
|---|---|
| `SELECT` | Chooses the columns to retrieve |
| `*` | Selects every column |
| `FROM` | Identifies the table to query |
| `ORDER BY` | Sorts the returned rows |
| Comma-separated columns | Selects multiple named columns |
| Semicolon (`;`) | Terminates a SQL statement |

## Troubleshooting and data-quality observations

- End each SQL statement with a semicolon. Without it, the MariaDB prompt may continue waiting for the rest of the query.
- Use the exact table names shown in the database. The lab notes that table names may be case-sensitive in the environment.
- A query that returns no rows may contain a misspelled table or column name, or a search value that does not match the stored data.
- The login data uses variants such as `US` and `USA`, `CAN` and `CANADA`, and `MEX` and `MEXICO`. This is a data-standardisation issue worth noting: inconsistent country values can make filters and summaries incomplete unless values are normalised or all variants are accounted for.
- The terminal transcript supplied includes the complete 200-row output for time sorting and for the combined date/time sort. It does not preserve every earlier query statement or all of their output, so those earlier steps are documented from the lab instructions and completion material rather than presented as a full terminal transcript.

## Cybersecurity relevance

SQL allows analysts to retrieve and examine records from structured databases. In this activity:

- Device and patch information supports asset and patch-management reviews.
- Login countries can help identify attempts from unexpected locations.
- Login timestamps can surface activity outside expected working hours.
- The success flag can help distinguish successful logins from failed attempts.
- Multi-column sorting makes event timelines easier to review.

These are initial triage signals, not conclusive findings. A security analyst should investigate anomalies using additional context before declaring an incident.

## Evidence and completion

- **Google Skills activity overview supplied:** `3/3` tasks complete.
- **MariaDB output supplied:** includes 200-row login-attempt results and the final `ORDER BY login_date, login_time` query result.
## Screenshot evidence

The supplied Google Skills screenshot is preserved as two optimised views for readability:

**MariaDB terminal output**

![MariaDB output from the Perform a SQL Query lab](evidence/perform-sql-query-terminal.webp)

[Open terminal screenshot](evidence/perform-sql-query-terminal.webp)

**Google Skills completion confirmation**

![Google Skills Perform a SQL Query activity showing 3/3 completion](evidence/perform-sql-query-completion.webp)

[Open completion screenshot](evidence/perform-sql-query-completion.webp)

This is an introductory database-query lab completed in a training environment, not a production security investigation.
